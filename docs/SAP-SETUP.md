# MSFlix — SAP integration: reproduction guide

*For demonstration purposes only; all SAP data is simulated. Proposed as `docs/SAP-SETUP.md`.*

This guide consolidates, in execution order, everything needed to rebuild the SAP part of the MSFlix demo from scratch. It replaces the need to read the historical sections of `IMPLEMENTATION-PLAN.md`. Data model and SQL contract remain in [SAP-DATA-MODEL.md](SAP-DATA-MODEL.md) and [SAP-ZERO-COPY.md](SAP-ZERO-COPY.md).

> Items marked **[TO CONFIRM]** are not documented in the repository today and must be validated with the repository owner before the guide is published.

---

## 0. What you are building

**There is no live SAP system.** Source `S4M` is a *simulated* S/4HANA 2023 delivered "as if" from SAP Datasphere: Python generators produce SAP-format files, which are published to a private ADLS landing zone and then processed by native Business Process Solutions (BPS).

```mermaid
flowchart LR
  GEN[Local generators<br/>sources/sap] -->|Parquet + deltas| ADLS[Private ADLS<br/>container 'datasphere']
  ADLS -->|OneLake shortcut<br/>workspace identity| MIR[SAP mirror<br/>provisioned by BPS]
  MIR -->|B2S 10:00 UTC| SIL[BPS SAP Silver]
  SIL -->|S2G 13:00 UTC| GOLD[BPS SAP Gold<br/>bps_gold_&lt;suffix&gt;.dbo]
  GOLD -->|zero-copy SQL| LIVE[MSFlixGold.sap_live<br/>30 views + 5 TVFs]
  LIVE --> COCKPIT[Cockpit Finance page]
```

Target state verified by the authors (26 Oct 2026): system `S4M`, companies **1710/EUR, 1720/CAD, 1730/CHF**, 1,092 invoice/credit items (4 baseline SVOD + 1,088 operational TVOD/EST), 700 customers, 7,642 GL lines, 35 `sap_live` interfaces.

| Layer | Owner | Where |
|---|---|---|
| Data generation | You (Python) | `sources/sap/*` |
| Landing | You (Azure) | Private ADLS, `datasphere` container |
| Mirror, Silver, Gold | Native BPS | Folder `02bis SAP BPS` in workspace MSFlix |
| Serving | You (SQL) | `MSFlixGold.sap_live` from `fabric/gold/sap-live-serving.v1.sql` |
| Consumption | Cockpit | `FinancePage` → `businessFinance` function |

---

## 1. Prerequisites

| Item | Requirement |
|---|---|
| Fabric | Capacity (demo used F16), workspace `MSFlix`, existing `MSFlixGold` Warehouse with the non-SAP Gold already loaded (Oracle, Salesforce, RTI) |
| BPS | Business Process Solutions available and onboarded in the tenant (portal actions may be required) |
| Azure | Subscription allowed to create a storage account with public network and shared-key access **disabled** |
| Identity | One approved operator (Entra object ID) with rights on the workspace, BPS and the storage container; workspace identity enabled |
| Local machine | Python 3.12+, ODBC Driver 18 for SQL Server (or `mssql-python`), Azure CLI login on the right tenant |
| Repository | `pip install -r sources/sap/requirements.txt` and `pip install -r fabric/requirements-deploy.txt` |

**Why the non-SAP Gold must exist first:** SAP customers and orders are cross-checked against `gold.dim_customer` (Salesforce) and `gold.fact_order_line` (Oracle/RTI). Without them, crosswalk and order-link qualifications fail.

---

## 2. Landing zone: ADLS Gen2 → OneLake shortcut → BPS source (step by step)

This is the part most people get wrong, because **the order matters** and because the storage account is private: once it is deployed, **nobody can write to it directly from a workstation** (not even an Azure Owner). The only write path is *through Fabric*, via the OneLake shortcut, using the workspace identity.

### 2.0 The big picture: one container, four names for the same files

```mermaid
flowchart LR
  PKG["Local package<br/>.state\sap-native\...\datasphere\S4M\&lt;OBJECT&gt;\..."] -->|"publish --apply<br/>(operator token, OneLake API)"| SC["Lakehouse MSFlixSAPLanding<br/>Files/datasphere/S4M/&lt;OBJECT&gt;/..."]
  SC -->|"shortcut 'datasphere'<br/>connection MSFlixSAPADLSRead<br/>(workspace identity)"| ADLS["ADLS Gen2 &lt;sap-storage-account&gt;<br/>container datasphere / S4M/&lt;OBJECT&gt;/..."]
  ADLS -->|"BPS shortcut<br/>Files/S4M → /datasphere/S4M"| BRZ["BPS Bronze lakehouse<br/>Files/S4M/&lt;OBJECT&gt;/..."]
  BRZ --> MIR["bps_mirrored_sap_db_S4M_&lt;suffix&gt;<br/>(SAP / Datasphere mirror)"]
```

| Where you look | Path of the same object folder |
|---|---|
| Local package (generator output) | `<package>\datasphere\S4M\<OBJECT>\` |
| Fabric, landing lakehouse | `MSFlixSAPLanding / Files / datasphere / S4M / <OBJECT> /` |
| Azure, storage account | container `datasphere` → `S4M/<OBJECT>/` |
| BPS source-system setting | relative container path `datasphere/S4M` |
| BPS Bronze lakehouse (created by BPS) | `Files/S4M/<OBJECT>/` |

Inside each object folder the layout mimics an **SAP Datasphere replication flow to object store**: `.sap.partfile.metadata`, then `initial/part-*` files, then `initial/_SUCCESS`, then delta files. The publisher always writes them in this order.

### Why two shortcuts?

| Shortcut | Created by | Purpose |
|---|---|---|
| `MSFlixSAPLanding/Files/datasphere` | **You** (§2.4) | **Write path only.** It replaces SAP Datasphere: the Python publisher writes the generated SAP files through it, and they land physically in the ADLS Gen2 container. It is needed because the storage is closed (no public access, no keys): only the Fabric workspace can reach it. |
| Bronze `Files/S4M` | **BPS**, automatically (§2.6) | **Read path.** The SAP mirror reads the files through it and converts them into Delta tables. |

In a real SAP landscape, the first shortcut does not exist: the Datasphere replication flow writes directly into ADLS Gen2, and BPS does the rest.

### 2.1 Before anything: workspace identity and configuration files

1. **Fabric capacity must be an F SKU** (trusted workspace access does not work on trial/P SKUs).
2. In workspace **MSFlix** → *Workspace settings* → *Workspace identity* → **+ Workspace identity**. Note:
   - the **workspace ID** (GUID in the workspace URL);
   - the **object ID of the workspace identity's service principal** (Entra ID → Enterprise applications → search the workspace name → *Object ID*). ⚠️ Not the application (client) ID.
3. Note the **operator's object ID** (`az ad signed-in-user show --query id -o tsv`).
4. Create the two ignored config files:

```powershell
Copy-Item fabric\target-policy.example.json fabric\target-policy.json        # tenant_id, subscription_id, resource_group, workspace_name...
Copy-Item sources\sap\target.example.json   .state\sap-native\target.local.json
```

`target.local.json` must contain **exactly** these 8 keys (the loader refuses anything else):

| Key | Value |
|---|---|
| `tenant_id`, `subscription_id` | Must be **identical** to `fabric\target-policy.json`, otherwise: *"SAP target is outside the approved MSFlix …"* |
| `workspace_id` | MSFlix workspace GUID — its display name must equal `workspace_name` in the policy and it must be on a capacity |
| `operator_id` | Object ID of the person who will run the publisher (checked against the `oid` of the Azure CLI token) |
| `source_system` | `S4M` (do not change) |
| `system_suffix` | BPS resource suffix — see the warning below |
| `landing_lakehouse_id` | ID of lakehouse `MSFlixSAPLanding` (created in §2.4) |
| `mirror_id` | ID of the BPS-created mirror (known only after §2.6) |

> ⚠️ **Hard-coded values — read before you start.** The current code only accepts the original environment:
> - `sources/sap/fabric_client.py` refuses any `system_suffix` other than `fea347cc` (*"Only the provisioned MSFlix SAP source is authorized"*). BPS generates a **new** suffix in every tenant, so this check must be changed (or made configurable) to reproduce the demo elsewhere.
> - `infra/sap-datasphere.bicep` only allows `location = southeastasia`.
> - The landing lakehouse **must** be named `MSFlixSAPLanding` and the workspace `MSFlix` (name checks in code).
>
> **[TO CONFIRM with the repository owner]** whether a parameterised version exists.

### 2.2 Deploy the ADLS Gen2 account (`infra/sap-datasphere.bicep`)

What the template creates — nothing else:

| Setting | Value | Why |
|---|---|---|
| Kind / options | StorageV2, **hierarchical namespace ON** (ADLS Gen2), Standard LRS, Hot | Required by OneLake shortcuts and BPS |
| Container | `datasphere`, private | Root of the simulated Datasphere landing |
| Auth | Entra only: `allowSharedKeyAccess=false`, `defaultToOAuthAuthentication=true` | No keys, no SAS |
| Network | `publicNetworkAccess=Disabled`, `defaultAction=Deny`, `bypass=None` | Fully closed… |
| Exception | **Resource-instance rule** for the Fabric workspace: `/subscriptions/00000000-0000-0000-0000-000000000000/resourcegroups/Fabric/providers/Microsoft.Fabric/workspaces/<workspaceId>` | …except for this workspace = **trusted workspace access** (no private endpoint needed) |
| RBAC — workspace identity | Storage Blob Data **Reader** on the account + Storage Blob Data **Contributor** on the `datasphere` container | Read for BPS/mirror, write for publication through the shortcut |
| RBAC — operator | Storage Blob Data Contributor on the account | Kept by the template, but direct access stays blocked by the firewall |

```powershell
New-Item -ItemType Directory .state\sap-azure -Force
Copy-Item infra\sap-datasphere.parameters.example.json .state\sap-azure\parameters.private.json
# fill: storageAccountName (globally unique), workspaceId, workspaceIdentityPrincipalId (SP object ID), operatorPrincipalId

$policy = Get-Content fabric\target-policy.json -Raw | ConvertFrom-Json
$parameters = '@.state\sap-azure\parameters.private.json'
az bicep build --file infra\sap-datasphere.bicep --outfile .state\sap-azure\template.json
az deployment group what-if --subscription $policy.subscription_id --resource-group $policy.resource_group `
  --template-file .state\sap-azure\template.json --parameters $parameters
az deployment group create  --subscription $policy.subscription_id --resource-group $policy.resource_group `
  --mode Incremental --name sap-foundation `
  --template-file .state\sap-azure\template.json --parameters $parameters
```

Check in the portal: *Networking* → Public network access **Disabled**, *Resource instances* lists `Microsoft.Fabric/workspaces` with your workspace ID; *Access control (IAM)* shows the three role assignments. RBAC can take a few minutes to propagate.

### 2.3 Create the Fabric folder and landing lakehouse

In workspace MSFlix:
1. Create folder **`02bis SAP BPS`**.
2. In it, create lakehouse **`MSFlixSAPLanding`** (exact name). Copy its ID from the URL → `landing_lakehouse_id`.

### 2.4 Create the ADLS connection and the shortcut

1. In `MSFlixSAPLanding` → *Files* → **New shortcut** → **Azure Data Lake Storage Gen2**.
2. New connection:
   - URL: `https://<sap-storage-account>.dfs.core.windows.net/datasphere`
   - Connection name: **`MSFlixSAPADLSRead`**
   - Authentication kind: **Workspace identity**
3. Select the container root and create the shortcut under **Files**, named **`datasphere`** → `Files/datasphere`.

> Create this connection **from the shortcut wizard**, not from *Manage connections and gateways*: for firewall-protected storage the latter can show the connection as **Offline**. Never "fix" it by opening the storage firewall.

At this point the shortcut opens but is **empty** — that is expected.

### 2.5 Create the empty `S4M` directory — before configuring BPS

BPS needs `datasphere/S4M` to exist, otherwise the source creation fails with **`ShortcutCreationFailed`**. Since the storage is closed, create it through OneLake (the request goes through the shortcut with the workspace identity):

```powershell
$ws = '<workspace-id>'; $lh = '<landing-lakehouse-id>'
$token = az account get-access-token --resource https://storage.azure.com/ --query accessToken -o tsv
Invoke-RestMethod -Method Put -Headers @{ Authorization = "Bearer $token"; 'x-ms-version' = '2021-06-08' } `
  -Uri "https://onelake.dfs.fabric.microsoft.com/$ws/$lh/Files/datasphere/S4M?resource=directory"
```

(Alternative: OneLake file explorer, or *New subfolder* in the lakehouse UI under `Files/datasphere`.) Expected: HTTP 201, and the empty folder `S4M` is visible in the shortcut.

### 2.6 Create the BPS SAP source (portal)

1. Create the Business Process Solutions item **`MSFlixSAP`** (it may stay at workspace root: moving it returns `EntityNotFound`, which is harmless).
2. **MSFlixSAP → Configure source system → New source system** with exactly:

| Field | Value |
|---|---|
| Source type | SAP |
| Name | `S4M` |
| System type / version | SAP S/4HANA / SAP S/4HANA 2023 |
| Connection type | SAP Datasphere |
| Storage connection | `MSFlixSAPADLSRead` |
| SQL connection | new **Fabric SQL OAuth** connection `MSFlixSAPFabricSQL` — interactive sign-in in the portal (cannot be created by API) |
| Relative container path | **`datasphere/S4M`** |

Reference shape: `sources/sap/bps/source-system.example.json`.

3. If it fails with `ShortcutCreationFailed`: check §2.5, then **Edit → Update** on the same source. Do not delete and recreate.
4. When the source is **Succeeded**, BPS has created ~33 items with a suffix `<suffix>`: 7 pipelines, 15 notebooks, Bronze/Silver/Gold lakehouses, 1 environment, 1 SQL metadata DB, and the mirror **`bps_mirrored_sap_db_S4M_<suffix>`** (source type SAP, subtype Datasphere, root `Files/S4M` in Bronze). Note the suffix and mirror ID into `target.local.json`.
5. Move the native items into `02bis SAP BPS` (optional, cosmetic).

The mirror shows **Running with 0 tables** — normal, no files have been published yet. Then continue with dataset activation (§4) and the Runtime 1.3 fix (§4.3) **before** publishing data.

---

## 3. Configure the local machine

```powershell
pip install -r sources\sap\requirements.txt
pip install -r fabric\requirements-deploy.txt
az login --tenant <tenant-id>
az account set --subscription <subscription-id>
```

The publisher does **not** store any credential: it calls `az account get-access-token` for two audiences (`https://api.fabric.microsoft.com` and `https://storage.azure.com/`) and checks that each token belongs to `tenant_id` and `operator_id`. The operator therefore needs **Contributor (or higher) on the MSFlix workspace**. Never put passwords, SAS tokens, keys or access tokens in any file. All evidence stays under the ignored `.state\sap-native` folder.

### 3.1 Where the scripts run

All scripts run **from a local workstation** (Windows/PowerShell in this repo), not in a Fabric notebook or in Azure.

| Script | What the workstation actually does |
|---|---|
| `sources.sap.native` | Generates the SAP files **locally**, offline, under `.state\sap-native\...` |
| `sources.sap.publish --apply` | Uploads the files to OneLake, which writes them into ADLS Gen2 through the shortcut |
| `process`, `empty_dimensions`, `warehouse`… | **Orchestration only**: triggers BPS pipelines/notebooks through Fabric APIs; Spark/SQL compute runs in Fabric |

The workstation never talks to the storage account directly (it is closed); it only calls `api.fabric.microsoft.com` and `onelake.*.fabric.microsoft.com`.

Requirements: Python + repo dependencies, Azure CLI signed in as the `operator_id` account on the right tenant, outbound access to the Fabric/OneLake endpoints, Contributor (or higher) on the workspace.

> If the Fabric workspace restricts public inbound access (Private Link), run the scripts from a machine inside the private network (e.g. a VM).

---

## 4. Activate BPS for SAP

Prerequisite: the BPS source `S4M` is **Succeeded** (§2.6). In item **`MSFlixSAP`**, activate these datasets:

| Dataset | Content |
|---|---|
| Finance | GL (`I_GLACCOUNTLINEITEMRAWDATA`), chart of accounts, fiscal calendar, hierarchies |
| Accounts Receivable | `I_OPERATIONALACCTGDOCITEM` (customer side) |
| Accounts Payable | `I_OPERATIONALACCTGDOCITEM` (supplier side) |
| Order-to-Cash Billing | `C_BILLINGDOCITEMBASICDEX_1` |
| `MSFlixSubscriptionsAndContracts` (custom) | The seven `ZMSF_*` objects |

**BPS provisions the SAP mirror itself.** Do not create a second mirror and do not replace native processing with local Parquet reads.

### 4.1 Register the custom objects

Register and import the seven custom `ZMSF_*` objects through the **native BPS UI** (not by writing to BPS internal metadata):
`ZMSF_CUSTOMER_LINK`, `ZMSF_PLAN`, `ZMSF_SUBSCRIPTION`, `ZMSF_RIGHTS_CONTRACT`, `ZMSF_RIGHTS_COVERAGE`, `ZMSF_BILLING_LINK`, `ZMSF_CONTRACT_CHARGE` — plus `ZMSF_ORDER_LINK` for the operational TVOD/EST flow **[TO CONFIRM: registration of ZMSF_ORDER_LINK and its relationship to I_CUSTOMER]**.

### 4.2 Register the custom relationships — mandatory

Importing tables does **not** create the cube configuration. In `MSFlixSubscriptionsAndContracts`, use **Manage relationship**:

| Fact | Dimension | Predicate (BPS tuple syntax) | Surrogate column |
|---|---|---|---|
| `ZMSF_BILLING_LINK` | `ZMSF_SUBSCRIPTION` | `[("SUBSCRIPTION_ID", "SUBSCRIPTION_ID", "==")]` | `_key_ZMSFSUBSCRIPTION` |
| `ZMSF_CONTRACT_CHARGE` | `ZMSF_RIGHTS_CONTRACT` | `[("CONTRACT_ID", "CONTRACT_ID", "=="), ("VERSION", "VERSION", "==")]` | `_key_ZMSFRIGHTSCONTRACT` |

Join order `0`, equality predicates, `DimColumns = []`. Keep the composite contract/version key (joining on contract alone multiplies charges).

> Symptom if forgotten: S2G fails on the custom facts with an empty `p_cubeConfig`.

### 4.3 Fix the Spark runtime — mandatory

Publish the **dedicated SAP environment on Runtime 1.3** (keep libraries and other compute settings). Library `ei_common_lib-1.0.5` imports `_to_seq`, which does not exist in Runtime 2.0.

> Symptom if forgotten: B2S fails repeatedly at import. Runtime 1.3 is a demo workaround, not a production strategy.

Native BPS creates two daily schedules under the operator: **B2S 10:00 UTC** and **S2G 13:00 UTC**. Leave them enabled.

---

## 5. Generate and publish the SAP source data

### 5.1 Baseline November SVOD scenario (company 1710)

**Step 1 — generate locally (offline, nothing is sent):**

```powershell
python -m sources.sap.native `
  --metadata .state\sap-native\native-contract-with-custom.json `
  --output   .state\sap-native\november-2026-native-v3
```

The output folder is a *package*: `manifest.json` (synthetic flag, `source_system`, SHA per file), `batches.json` (initial load then delta batches) and the tree `datasphere\S4M\<OBJECT>\...`. `native-contract-with-custom.json` is the **captured** native BPS metadata after §4.1 (92 business objects + `DD03ND`). **[TO CONFIRM]** the command that captures it; it is not a hand-written file.

**Step 2 — preview, then copy to ADLS through the shortcut:**

```powershell
python -m sources.sap.publish --target .state\sap-native\target.local.json `
  --package .state\sap-native\november-2026-native-v3 --evidence .state\sap-native\publication.json
# same command + --apply to actually write
```

What `--apply` does, file by file:
1. checks the package (manifest synthetic, checksums, no unsafe path, every `initial/` has its `_SUCCESS`);
2. resolves the OneLake path of `MSFlixSAPLanding/Files` via the Fabric API;
3. writes to `…/Files/datasphere/S4M/<OBJECT>/…` with the **OneLake blob endpoint** (`*.blob.fabric.microsoft.com`, Put Blob, `If-None-Match: *`) — OneLake forwards it through the shortcut to the ADLS container with the workspace identity;
4. order: all `.sap.partfile.metadata` → all `initial/part-*` → all `_SUCCESS` → deltas in `batches.json` order;
5. reads each file back and compares bytes; an identical existing file is "unchanged", a **different** existing file stops the run (no overwrite, by design).

> Do **not** try `azcopy`, Storage Explorer or `az storage` against the account: public access is disabled, so they fail with 403 *AuthorizationFailure* even for an Owner. The OneLake route is the only one.

Never reset or replace source files to recover from a processing failure; use a new output folder.

> Do not use the PR 1 package (`python -m sources.sap`, 20 objects, `native_bps_ready=false`): it is a local contract only and is not BPS-ready.

### 5.2 Operational TVOD/EST flow (companies 1710/1720/1730, 1,088 items)

This flow converts the existing Gold orders into SAP invoices, credits, GL and AR/AP postings via `ZMSF_ORDER_LINK`. Modules: `sources/sap/coherent_finance.py` (finance simulation), `sources/sap/native_operational.py` (append-only native adapter), `sources/sap/native_delta_publish.py` (reviewed, immutable append publication).

**[TO CONFIRM — currently undocumented]** exact commands, inputs (Gold order snapshot), approval file and run order. Expected outcome: 1,088 bridge rows matching order/customer/currency, 1,092 invoice items in total.

### 5.3 Check the mirror

In the SAP mirror, every table must be **Replicating** with no error. Mirroring "processed rows" are cumulative events, not table counts — check with SQL instead.

---

## 6. Run native processing

### 6.1 B2S (Bronze → Silver)

```powershell
python -m sources.sap.process `
  --target .state\sap-native\target.local.json `
  --stage b2s --evidence .state\sap-native --apply
```

Then qualify Silver:

```powershell
$b2s = Get-Content .state\sap-native\b2s-job.json -Raw | ConvertFrom-Json
python -m sources.sap.warehouse `
  --target .state\sap-native\target.local.json `
  --processing-evidence .state\sap-native `
  --catalog ".state\sap-native\silver-qualified-$($b2s.job_id).json" `
  --run-id "<SAP_PUBLICATION_RUN_ID>" --inspect-silver
```

### 6.2 Empty dimensions — mandatory before S2G

The scenario has no plants, employees, etc. BPS B2S skips empty sources without creating a Silver table, and S2G then fails (`CubeConfigValidationFailed` on `I_PLANT`, `I_PERSONWORKAGREEMENT_1`, …) — sometimes while showing *Succeeded*.

```powershell
python -m sources.sap.empty_dimensions `
  --target .state\sap-native\target.local.json `
  --evidence .state\sap-native --apply
```

Deploys notebook `MSFlixSAPEmptyDimensionSchemas` and creates **only** missing zero-row typed Silver tables (12 objects). Silver must then list **92 business tables**.

### 6.3 S2G (Silver → Gold)

```powershell
python -m sources.sap.process `
  --target .state\sap-native\target.local.json `
  --stage s2g --evidence .state\sap-native --apply
```

Then qualify Gold (read-only):

```powershell
python -m sources.sap.warehouse `
  --target .state\sap-native\target.local.json `
  --processing-evidence .state\sap-native `
  --catalog .state\sap-native\warehouse-qualified-v1.json `
  --run-id "<SAP_PUBLICATION_RUN_ID>" --inspect-source
```

**A green pipeline is not proof.** Managed notebooks can capture errors in `exitValue` without failing. Always check Gold rows, surrogate keys and totals.

### 6.4 Re-run rules

| Situation | Flag |
|---|---|
| Retry a failed/cancelled job | `--retry-failed-job <exact latest job id>` |
| Re-run after a completed job | `--after-completed-job <job id>` |
| Follow a scheduled run already in progress | `--adopt-scheduled-job <job id>` |
| Ambiguous submission | Stop and reconcile; never POST again blindly |

If the SQL endpoint lags after processing, refresh **that SAP endpoint's metadata** only.

---

## 7. Deploy the zero-copy serving layer

Render and deploy `fabric/gold/sap-live-serving.v1.sql` into `MSFlixGold` (schema `sap_live`), pointing to `bps_gold_<system_suffix>.dbo`. It creates:

- 24 native projection views (`gl_line`, `invoice_line`, `customer`, `order_link`, …);
- 6 business views (`invoice_customer`, `customer_invoice_item`, `subscription_contract`, `gl_account_balance`, `calendar`, `account_roles`);
- 5 inline TVFs with **mandatory** cutoff: `monthly_finance`, `ar_open_items`, `ap_open_items`, `balances`, `payment_journal`.

**[TO CONFIRM]** the deploy command (renderer `sources/sap/zero_copy_serving.py` and `sources.sap` deploy module) and the SQL permissions needed by the cockpit identity on both `MSFlixGold` and the BPS Gold item.

Do **not** run the retired Warehouse publisher (`sources.sap.warehouse --apply`, `sap-ddl.sql`, `sap-views.sql`): it is refused by design.

---

## 8. Validate end to end

### 8.1 Automated tests

```powershell
python -m unittest discover -s tests\sap -p "test_*.py"
```

Reference: 339 tests, 2 skips. These SQLite tests validate logic, not the Fabric engine.

### 8.2 SQL smoke tests

```sql
DECLARE @as_of date = '2026-11-30';

-- 1. Invoice items by linkage type: expect subscription + operational_order, no 'unlinked'
SELECT billing_linkage_type, COMPANYCODE, TRANSACTIONCURRENCY, COUNT_BIG(*) AS items
FROM sap_live.customer_invoice_item
GROUP BY billing_linkage_type, COMPANYCODE, TRANSACTIONCURRENCY;

-- 2. Monthly finance: account_completeness_status must be complete
SELECT COMPANYCODE, calendar_year, calendar_month, currency,
       recognized_total_revenue, account_completeness_status, native_state_status
FROM sap_live.monthly_finance(@as_of) WHERE SOURCELEDGER = '0L';

-- 3. AR/AP balances
SELECT * FROM sap_live.balances(@as_of);
```

### 8.3 Expected figures — baseline November scenario (company 1710, EUR, cutoff 2026-11-30)

| Measure | Expected |
|---|---|
| FI documents / journal lines | 10 / 25 |
| Net billings = recognized revenue | 28.00 |
| Content cost | 13.60 |
| Contribution after content cost | 14.40 |
| Customer receivable | 12.00 |
| Supplier payable | 8.16 |
| Net bank movement | 13.44 |
| Net VAT liability | 2.88 |

**[TO CONFIRM]** expected totals per company/currency for the full operational dataset (the authors' 72 reconciled monthly cells are kept in an ignored local folder).

---

## 9. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ShortcutCreationFailed` when creating the BPS source | `datasphere/S4M` directory missing | Create it through OneLake (§2.5), then **Edit → Update** the source |
| ADLS connection shows *Offline* | Created from *Manage connections*, storage firewall closed | Create it from the shortcut wizard with Workspace identity (§2.4); never open the firewall |
| Shortcut returns 403 / empty forever | Resource-instance rule or RBAC missing, wrong object ID (app ID used) | Check storage *Networking → Resource instances* and the 3 role assignments (§2.2) |
| `azcopy` / Storage Explorer 403 | Public network disabled by design | Publish only via `sources.sap.publish` through OneLake (§5.1) |
| *"SAP target is outside the approved MSFlix …"* | `target.local.json` ≠ `fabric\target-policy.json` | Align tenant/subscription (§2.1) |
| *"Only the provisioned MSFlix SAP source is authorized"* | New BPS suffix ≠ hard-coded `fea347cc` | Code change required (§2.1 warning) |
| *"Cached token does not belong to the approved SAP operator"* | Wrong `az login` account/tenant | `az login --tenant …` with the operator in `operator_id` |
| Mirror Running with 0 tables | Nothing published yet, or files outside `S4M/` | Publish (§5.1), check path mapping (§2.0) |
| B2S fails at import (`_to_seq`) | Runtime 2.0 | Publish SAP environment on Runtime 1.3 (§4.3) |
| S2G fails, `p_cubeConfig` empty | Custom relationships missing | Manage relationship (§4.2) |
| S2G `CubeConfigValidationFailed` on `I_PLANT`… | Empty dimensions without Silver table | `sources.sap.empty_dimensions --apply` (§6.2) |
| Pipeline green but Gold empty/wrong | Managed notebook swallowed the error | Inspect child activities in native monitor + Gold qualification |
| Charges multiplied | Join on `CONTRACT_ID` only | Join on contract **and** version |
| Customer not found / Key = -1 | Missing system or crosswalk | Join on `(_SystemName, CUSTOMER)`; check `ZMSF_CUSTOMER_LINK` vs `gold.dim_customer` |
| TVF returns nothing | NULL cutoff | Always pass an explicit `@as_of` |
| Revenue doubled | GL + AR/AP or order + invoice added together | Same journal / same sale: never add them |
| Publisher refuses a file | Differing file already published | New output folder; never overwrite |
| `sap_live` objects missing after refresh | SQL endpoint metadata lag | Refresh the SAP endpoint metadata |

---

## 10. Known limits

- All SAP companies, suppliers, contracts and amounts are fictional; 20% tax and content cost are illustrative; no FX.
- Invoicing at order time, recognition at first playback; ordered ≠ invoiced ≠ recognized ≠ collected.
- The cockpit Finance page defaults the cutoff to **today (UTC)** when none is supplied, while the SQL contract requires an explicit cutoff: pass a date for reproducible figures.
- Planning is not implemented. Flixy has no SAP objects.
- Demo region was Southeast Asia (Fabric quota); Runtime 1.3 is a compatibility workaround.

---

## Appendix — repository documentation fixes proposed with this guide

1. README: remove "native ORDER_ID link … not populated" and "moving to"; state that `ZMSF_ORDER_LINK` is populated (1,088 items) and zero-copy is live.
2. README, SAP-DATA-MODEL, SAP-ZERO-COPY: replace "cockpit not integrated" with a description of the Finance page (commit of 2 Nov 2026).
3. README diagram: SAP → BPS Gold → `sap_live` (not SAP → `gold.*`).
4. Add this guide to the README *Deep dives* list next to Oracle and Salesforce/BPS.
5. Document the operational TVOD/EST generation flow (§5.2) and the `sap_live` deploy command (§7).
