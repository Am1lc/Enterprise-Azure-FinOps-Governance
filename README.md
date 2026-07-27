# Enterprise Azure FinOps & Governance Remediation

## 🔴 The Problem Statement
- **Uncontrolled Spending:** A legacy engineering pod deployed high-cost D-Series compute infrastructure (`Standard_D4s_v3`) alongside a 1 TB Premium SSD storage tier in the South Africa North region without architectural sign-off.
- **Zero Financial Tracking:** Resources lacked any identification metadata (Owner, Environment, CostCenter), preventing corporate accounting from identifying the department responsible for the spend.
- **Orphaned Asset Capital Waste:** A 1 TB Premium SSD data disk was provisioned and left unattached, generating static monthly storage invoices while yielding zero utilization.

## 🟢 The Solution & Technical Implementation
- **Automated Guardrails (Azure Policy):** Authored and assigned Azure Policies to enforce a mandatory `CostCenter` tag on all resource allocations. Implemented an SKU restriction policy limiting deployments strictly to cost-effective B-series workloads (`Standard_B1s`).
- **Resource Remediation:** Conducted an infrastructure sweep to safely decommission and delete the orphaned 1 TB storage asset, resized active unoptimized compute environments, and decreased projected operational idle costs by over 75%.
- **Proactive Budget Automation:** Established subscription-wide budget metrics triggering automated alerts at 50%, 80%, and 100% forecasting intervals to prevent cloud billing overruns.

### Step 1: Activating Cost Guardrails
I deployed automated triggers within Azure Cost Management to protect subscription capital. 
*   **Target Safe Budget Cap:** \$20.00
*   **Configured Triggers:** 50%, 80%, 100%
<img width="1320" height="847" alt="Screenshot 2026-07-27 120956" src="https://github.com/user-attachments/assets/edec19e9-ea70-4993-8039-ebb0ce21f3ce" />

### Step 2: Hardening Governance via Azure Policy
To enforce permanent architectural alignment, I designed and assigned two built-in Azure Policy definitions restricted strictly to the legacy environment scope:
1.  **Tag Enforcer:** `Require a tag on resources` (Parameter: `CostCenter`)
2.  **SKU Restrictor:** `Allowed virtual machine size SKUs` (Allowed: `Standard_B1s`, `Standard_B1ms`, `Standard_B2s`)
<img width="1721" height="856" alt="Screenshot 2026-07-27 121924" src="https://github.com/user-attachments/assets/6f110993-4038-4294-9781-f09f7683a649" />
<img width="1701" height="839" alt="Screenshot 2026-07-27 125135" src="https://github.com/user-attachments/assets/5106bdc4-f716-42c1-ba8a-4d005da2a029" />
<img width="1721" height="589" alt="Screenshot 2026-07-27 130257" src="https://github.com/user-attachments/assets/d0c4bf5e-d7dd-4713-9cfe-bcaac357bc1a" />

### Step 3: Verification Testing & Error Capture
To validate the guardrail's operational efficiency, I attempted to circumvent company policy by deploying a standard Public IP address and a Storage Account into the resource group while omitting the required tagging metadata. 
<img width="923" height="866" alt="Screenshot 2026-07-27 123819" src="https://github.com/user-attachments/assets/c8d2462a-2b81-45d9-8aa5-a460473edeb7" />
<img width="922" height="859" alt="Screenshot 2026-07-27 124622" src="https://github.com/user-attachments/assets/747e33b5-b0ad-44ef-80f9-055f7cd15a96" />

As engineered, the Azure Resource Manager (ARM) engine immediately intercepted the deployment during the validation pass, throwing a `DisallowedByPolicy` exception.

## 📷 
### Policy Guardrail intercepting Non-Compliant Deployments
Here is the visual confirmation showing the automated governance framework successfully blocking a resource deployment that did not provide the mandatory corporate tags.


### Step 4: Active Resource Remediation 
Once the governance policies were successfully enforced, I executed an infrastructure cleanup sweep to eliminate the existing financial waste created during Phase 1:

1. **Decommissioning Orphaned Assets:** Navigated to the Storage architecture layer, verified that `disk-orphaned-data-san` held an active state of `Unattached`, and permanently deleted the 1 TB asset to instantly eliminate its static monthly storage fees.
2. **Compute Right-Sizing:** With the compliance tags applied, I initiated a hardware deallocation (**Stop**) on the VM to halt compute hourly consumption, successfully resized the instance down to an approved burstable SKU tier (`Standard_B2s`), and restarted the environment in a fully optimized state.
<img width="1249" height="856" alt="Screenshot 2026-07-27 132606" src="https://github.com/user-attachments/assets/098a9706-366e-4f61-ab89-9a64da714783" />
<img width="1227" height="862" alt="Screenshot 2026-07-27 133032" src="https://github.com/user-attachments/assets/81e619e7-f60e-49a1-afea-64cf379e5dfa" />

---


***

## 💡 Key Takeaways & Learned Skills
*   **FinOps Mentality:** Right-sizing cloud assets and deleting unattached storage is the fastest way to save an enterprise capital.
*   **Infrastructure Governance:** Azure Policies act as automated compliance guards, stopping expensive human errors at the source before they can ever generate a bill.
*   **Error Resolution:** Learned how to remediate policy blocks on existing untagged resources by applying retrofitted metadata updates before structural modification.
