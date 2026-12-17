# IT Tenaris

<br>

**Project:** Incident [NUMERO TICKET]


## Solution Specification

<br>

**[SOLMAN], [TITULO]**

<br>

**Version 2.0**

© Tenaris Information Technology – Confidential. For internal use only.

---

[[_TOC_]]

---

# Solution Specification

**[SOLMAN], [TITULO]**

> Use this specification when the change has limited complexity and requires a concise but complete view of business context, scope, solution, testing and key risks. Complete all mandatory sections with decision-oriented information and mark non-applicable items as **Not Applicable**, including a short justification.

# 🟩 1. Context & Objective

## 1.1 Business Context

> **Mandatory**  
> Briefly describe the business need, problem or opportunity, the affected users/processes, and the expected business outcome. This section must clearly explain why the change is being requested, including the business reason, pain point, risk, regulatory need, process limitation or decision criteria that justifies it. Avoid describing only what needs to be changed or what the solution will do.

<br>

## 1.2 Objective

[OBJETIVO]

<br>

## 1.3 Impact

> **Mandatory**  
> Specify the business scope impacted by the change, including Business Unit, Profit Center, Company, Cost Center, plant, geography, process or user group when applicable. Clarify both the included and excluded scope if needed.

| Scope dimension | Impact description |
|---|---|
| Business Unit / Profit Center |Product Warehouse-Barrancabermeja |
| Company / Cost Center |Tenaris TuboCaribe|
| Plant / Location / Geography |Colombia.Cartagena |
| Process / User Group /Other |[USUARIO AFECTADO] |

## 1.4 Out of scope

> **Mandatory**  
> Describe what is explicitly excluded from this solution to avoid ambiguity in expectations, design decisions and testing scope.

# 🟩 2. General Definitions

> **Mandatory**  
> Identify the source requirement or ticket related to this solution, including the linked solution proposal and the affected application or module. This section ensures traceability between the original request and the proposed solution.

## 2.1 Requirement

| Requirement nr | Requirement Title | Solution Proposal Nr | Solution Proposal Title |
|---|---|---|---|
|[TICKET] |[TITULO] |**[SOLMAN]**|[TITULO]|

## 2.2 Application / Module

| Application | Module | Platform |
|---|---|---|
|SICRAM|Avisos de Salida|WEB|

## 2.3 Existing reference solution

> **Optional**  
> Include previous related tickets or solution proposals when they can provide useful background or support reuse of an existing approach.

| Requirement nr | Requirement Title | Solution Proposal Nr | Solution Proposal Title |
|---|---|---|---|
|7253634|Cierre avisos de Sicram|8000117792|Cierre avisos de Sicram|
|9138603 |CIERRE AVISOS SICRAM |**8000170990**|CIERRE AVISOS SICRAM|

# 🟩 3. Functional Specification

Se requiere dar cierre a los siguientes avisos de salidas:

Avisos de salida:    
[LISTA AVISOS]

Se adjunta evidencia:

[IMAGEN EVIDENCIA]

## 3.1 Description

Como primer paso se validó la información actual de los avisos dentro de la tabla CKN_OUTPUT_ADS para identificar el estado actual de cada registro y obtener un respaldo previo a la intervención.
~~~SQL
SELECT AD_ID,
       AD_STATE,
       AUTHORIZED,
       CLOSE_OBSERVATIONS,
       AD_OBSERVATIONS,
       LAST_UPDATED_DATE
FROM CKNTCO_OWNER.CKN_OUTPUT_ADS
WHERE AD_ID IN ([NUMERO DE AVISO])
ORDER BY AD_ID;
~~~

[IMAGEN CONSULTA]

> **Solution detail** 

Tomando como referencia el procedimiento aplicado en incidentes previos para cierre de avisos SICRAM, se realizará la actualización del estado de los avisos a valor 9 (Cerrado).

~~~sql
[SOURCE PROCEDURE]
~~~

**Respaldos:**


## 3.2 Key scenarios

> **Mandatory**  
> Identify the key business scenarios, including the business situation, expected behavior and rationale for each scenario.

| # Id | Business Scenario | Business Process |
|---|---|---|
| | | |

# 🟩 4. Data & Integration

## 4.1 Data objects

> **Optional**  
> List the main data objects created, modified, consumed or impacted by the solution, including only those relevant for design, integration, testing or auditability.

<br>

## 4.2 Interfaces involved

> **Optional**  
> List the interfaces or data flows created, modified or impacted by the solution, including source system, target system, flow name and type when relevant for design, testing or impact analysis.

| # Id | Source system | Target system | Interface/flow name | Type |
|---|---|---|---|---|
| | | | | |

# 🟩 5. Non-functional requirements

> **Optional**  
> Complete this section only when the change has relevant non-functional considerations such as performance, security, availability, logging, error handling, scalability or compliance. The objective is to make quality expectations explicit so they can be reviewed, designed and tested when applicable.

<br>

# 🟩 6. Test cases

> **Mandatory. Traceability criteria.**  
> Each test scenario should be linked to a requirement or business scenario and include the expected result and evidence needed to confirm successful validation. Test cases should validate both the expected system behavior and the business rationale behind the rule or condition when applicable.

## 6.1 Functional Execution Conditions

> Describe the functional tests required to validate that the change was implemented correctly, covering the main positive, negative and exception scenarios where applicable. If no test is needed, indicate **Not Applicable** and justify why.

<br>

## 6.2 Test Scenario

| # Id | Test Cases Description | Input Data | Step to Follow | Expected Result |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

# 🟩 7. Dependencies & risks

> **Optional**  
> List dependencies, assumptions and risks that may affect delivery, testing, deployment, auditability or business adoption, including the owner or mitigation when known.

## 7.1 Dependencies & assumptions

<br>

## 7.2 Risks

<br>

# 🟩 8. Technical notes

> **Optional**  
> Description of the technical definitions, architecture notes or technical constraints.

## 8.1 Technical definitions

<br>

---

© Tenaris Information Technology – Confidential. For internal use only.