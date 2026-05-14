# ODA-Remediation-Runbook
ODA Remediation Runbook (Aligned with Microsoft SetupAssessment Guide)

# I’ve reviewed the **official Microsoft guide you shared** and rebuilt your remediation so it is **aligned with Microsoft Services Hub ODA setup guidance** (connector + workspace).  
Here is a **clean, audit‑ready remediation runbook**, strictly based on what the guide actually describes.

***

# **ODA Remediation Runbook (Aligned with Microsoft SetupAssessment Guide)**

**Scope:** Rebuild connector + new Log Analytics workspace + relink to Services Hub

***

# **1. Key Architecture (From Microsoft Guide)**

* ODA relies on:
  * **Azure Subscription**
  * **Log Analytics Workspace (LAW)**
  * **Data Collection Machine (collector server)**
  * **Monitoring Agent (MMA / AMA)**
  * **Services Hub linkage** [\[learn.microsoft.com\]](https://learn.microsoft.com/en-us/services-hub/health/assessment_prereq_docs/setupassessment.pdf)

* Core workflow:
  1. Link Azure + Services Hub
  2. Deploy agent
  3. Configure assessment
  4. Collect data into Log Analytics [\[learn.microsoft.com\]](https://learn.microsoft.com/en-us/services-hub/health/assessment_prereq_docs/setupassessment.pdf)

***

# **2. Remediation Strategy (New Connector + New Workspace)**

## **Why this remediation is valid**

* Microsoft explicitly requires:
  * Linking a **Log Analytics workspace to Services Hub**
  * Installing **Microsoft Monitoring Agent on a collection machine**
  * Configuring assessment after connection [\[learn.microsoft.com\]](https://learn.microsoft.com/en-us/services-hub/unified/health/getting-started-with-on-demand-assessments)

***

# **3. Phase 1 – Create New Log Analytics Workspace**

### **Steps**

* Azure Portal → Log Analytics Workspace → Create
* Define:
  * Subscription (mandatory)
  * Region
  * Workspace name

### **Important**

* ODA **requires Azure subscription + workspace** to ingest assessment data [\[learn.microsoft.com\]](https://learn.microsoft.com/en-us/services-hub/unified/health/getting-started-with-on-demand-assessments)

***

# **4. Phase 2 – Link Workspace to Services Hub (CRITICAL STEP)**

### **Steps**

* Go to Services Hub
* Navigate:
  * Health → On-Demand Assessments
* Perform:
  * **Link Azure Subscription**
  * **Link Log Analytics Workspace**

### **Purpose**

* Enables:
  * Assessment provisioning
  * Data ingestion flow to Azure

### **Microsoft Requirement**

* “Provision Services Hub Connector and link Log Analytics Workspace” [\[learn.microsoft.com\]](https://learn.microsoft.com/en-us/services-hub/unified/health/getting-started-with-on-demand-assessments)

***

# **5. Phase 3 – Deploy New Connector (Data Collection Machine)**

## **Collector Server Requirements**

* Dedicated Windows Server (recommended)
* Supported OS:
  * Windows Server 2012 R2 or newer [\[learn.microsoft.com\]](https://learn.microsoft.com/en-us/services-hub/unified/health/assessment-prereq-docs)

***

## **Install Monitoring Agent (Connector)**

### **Steps**

1. Install **Microsoft Monitoring Agent (MMA)**
2. During setup:
   * Select:
     * Connect to Azure Log Analytics
3. Input:
   * Workspace ID
   * Workspace Key

### **Purpose**

* Acts as:
  * **Connector between on‑prem environment and Azure Log Analytics**

### **Microsoft Reference**

* “Install the Microsoft Monitoring Agent on a data collection machine” [\[learn.microsoft.com\]](https://learn.microsoft.com/en-us/services-hub/health/assessment_prereq_docs/AssessmentSetupandConfiguration.pdf)

***

# **6. Phase 4 – Configure Connectivity**

## **Network Requirements**

* Outbound HTTPS (TCP 443) to Azure endpoints:
  * Azure Resource Manager
  * Azure AD
  * Azure Monitor endpoints [\[learn.microsoft.com\]](https://learn.microsoft.com/en-us/services-hub/unified/health/assessment-prereq-docs)

## **Optional (if restricted networks)**

* Deploy:
  * Log Analytics Gateway

***

# **7. Phase 5 – Configure Assessment**

### **Steps**

* In Services Hub:
  * Add Assessment (AD / ADCS / Security, etc.)
* Provide:
  * Collector server
  * Credentials
* Run configuration scripts

### **Microsoft Flow**

* “Add the Assessment(s) in Services Hub” after linking workspace [\[learn.microsoft.com\]](https://learn.microsoft.com/en-us/services-hub/health/assessment_prereq_docs/setupassessment.pdf)

***

# **8. Phase 6 – Validation**

## **Check 1 – Agent**

* Ensure:
  * Service: `HealthService` running

## **Check 2 – Log Analytics**

* Validate ingestion:
  * Heartbeat data present

## **Check 3 – Services Hub**

* Assessment status:
  * Data collection active

***

# **9. Phase 7 – Clean Up Old Connector**

### **Recommended**

* Remove old agent or disconnect it
* Avoid:
  * Duplicate ingestion
  * Reporting conflicts

***

# **10. Common Root Causes (From Guide Behaviour)**

### **Issue: No data uploaded**

* Missing workspace linkage
* Agent not properly connected

### **Issue: Assessment not visible**

* Workspace not linked to Services Hub

### **Issue: Connectivity failures**

* Firewall blocking Azure endpoints

***

# **11. Rollback Plan (Important for Your Practice)**

## **Trigger**

* No ingestion after deployment
* Broken assessment pipeline

## **Rollback Steps**

* Reconnect old workspace
* Re-enable previous agent
* Restart HealthService

***

# **12. Quick Operational Checklist**

* [ ] Azure Subscription validated
* [ ] New Log Analytics Workspace created
* [ ] Workspace linked to Services Hub
* [ ] Collector server prepared
* [ ] MMA / AMA agent installed
* [ ] Connectivity validated (TCP 443)
* [ ] Assessment configured
* [ ] Data ingestion verified
* [ ] Old connector removed

***

# **13. Key Takeaways (Strictly from Microsoft Model)**

* ODA is **not just agent deployment**
  * It is:
    * Workspace + Services Hub + collector
* The **most critical step** is:
  * Linking **Log Analytics Workspace to Services Hub**
* The **connector = agent on collector server**

***

## **Next step (optional)**

If you want, I can convert this into:

* **Word audit-ready runbook (customer delivery)**
* **PowerShell deployment + validation script (MMA/AMA + LAW auto-linking)**

Just tell me which format you need.
