1. New Development and Clean Core Principles

We fully support the adoption of clean core principles for all net-new development and are committed to aligning new objects accordingly. However, as per the current approach—where GUI-based transactions will continue to be used for lift-and-shift objects—there are several implications and risks that need to be considered.

 

a. Forms

Adobe forms leveraging OData services (clean core-compatible) require BRF+ output types.
BRF+ output types are supported only with FIORI applications based on FIORI elements, not with GUI-based transactions. Without migrating to Fiori based transactions, even new form would be developed using classical approach.
As a result, clean core-aligned form development will not be possible for lift-and-shift and most of the new objects.
 

b. Reports

For FIORI-based analytical reports, we can follow a clean core approach.
However, if we do not use the Custom Fields and Logic app to extend standard tables, additional effort will be required to develop CDS views.
In many cases, extending standard analytical reports may not even be feasible.
 

c. Extensions

Classical Extensions (Not Clean Core): For most user exit requirements, classical user exits will likely be used due to reliance on GUI transactions. Additionally, it remains unclear how many truly new business processes have been identified that are not currently supported in the existing system and would use FIORI element-based transactions.
Key User Extensions (Clean Core - Limited Use): Extensions via the Custom Fields and Logic app are in scope. Additionally, retrofitting existing fields into “Custom Fields and Logic app” app fields would require rework and may lead to unintended side effects.
Developer Extensions using RAP (Clean Core): Can only be used for standalone applications. Cloud BAdIs are not compatible with GUI-based apps.
Side-by-Side Extensions on BTP AppDev using CAP (Clean Core): Also limited to standalone use cases.
Custom Tables: In a clean core approach, custom tables should ideally be created using Custom Business Objects (CBOs), which integrate well with FIORI and offer streamlined data maintenance (e.g., Excel uploads). However, this could result in maintaining two separate table entry methods—SM30 for GUI and Fiori for CBOs—which may not be practical or acceptable for business users.
 

d. Workflows

Process Automation (Clean Core): Suitable for cross-application scenarios if supported by OData services. We only have couple of requirements.
Flexible Workflow (Clean Core): Primarily designed for FIORI applications. Most of the standard out of the box flexible workflows are meant to work with Fiori elements based transactions. This limits its usage since we not have many new Fiori based transactions in Scope.
Classical Workflow (Not Clean Core): While usable with GUI, they often don’t perform reliably within the FIORI shell. We’ve encountered issues at other clients, requiring workaround-heavy implementations with functional limitations.
 

e. Integrations

MDG Integrations: Custom field extension via the Custom Fields and Logic app is not supported for Vendor/Customer in FPS 2.0 (available only in FPS 3.0), which will necessitate classical enhancement techniques in the interim.
Other Integrations (Event-based, OData, SOAP): These must ensure that all custom fields are extended using the Custom Fields and Logic app to remain within clean core principles.
 

2. Evaluation of Clean Core Extension Techniques

We are currently evaluating the Custom Fields and Logic app to retrofit custom fields into standard tables. While this approach aligns with clean core, it is not a straightforward solution. It would require code adjustments, re-testing, and re-validation efforts.

 

3. SAP BTP Scope and Alignment with Clean Core

SAP BTP spans five major capability areas. Here's how we currently align:

Application Development (Clean Core): We plan to utilize this for side-by-side extensions using CAP, in line with clean core principles.
Automation (Clean Core): Tools such as SAP Build Process Automation and SAP Intelligent RPA can help automate cross-application automation processes, this is applicable for some scenarios in our current scope.
Integration (Clean Core): We aim to follow clean core principles by leveraging APIs and event-based integrations.
Data and Analytics: Currently not in scope for Project Eagle.
Artificial Intelligence: Also not part of the current scope.
 

4. Key Risks and Strategic Considerations

Given the limitations of using GUI-based transactions, we foresee the following risks:

Limited Applicability of Clean Core: Many foundational clean core techniques (like RAP, BRF+, Flexible Workflows) cannot be used effectively with GUI-based transactions. This limits our ability to fully realize the benefits of a clean core strategy.
Dual Maintenance Effort: Maintaining two parallel paradigms (GUI vs. FIORI) increases technical complexity, overhead, and risk of inconsistency.
User Training and Experience: Business users will need to learn and adapt to both GUI-based and FIORI-based screens, which could lead to confusion and additional training costs.
Future Scalability: As SAP continues to evolve the clean core strategy, reliance on classical techniques may hinder future upgrades, cloud transition, or adoption of SAP’s evolving digital roadmap.