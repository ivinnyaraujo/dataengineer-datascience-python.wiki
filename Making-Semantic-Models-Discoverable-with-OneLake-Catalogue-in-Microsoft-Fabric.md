In modern data-driven organisations, one of the biggest challenges is balancing accessibility of data with strong governance controls. Business users want to easily find and use trusted data, while data teams must ensure consistency, quality, and security.

Microsoft Fabric addresses this challenge with a powerful combination of semantic model (SM) sharing, OneLake Catalogue discoverability, and governance features, enabling organisations to scale self-service analytics with good governance practices.

## Decoupling Access from Control
A common misconception is that users need access to an entire workspace to consume data. In Fabric, this is not the case. Semantic models can be shared independently of the workspace, allowing:

* Users to connect via Power BI or Excel
* Access to trusted data without workspace visibility
* Centralised control over who can modify models

This aligns strongly with the principle of least privilege, where users only receive the access necessary to perform their role.
When granting access to a semantic model, permissions can be carefully configured. For example:

* Allow users to build content using the model
* Restrict their ability to edit or reshare
* Prevent unintended changes to governed data assets

This ensures that business users can confidently build insights while the integrity of the underlying data remains protected.

<img width="545" height="656" alt="image" src="https://github.com/user-attachments/assets/2b26dfd3-71c0-4a79-ac35-1fdc0ad7d82b" />

<img width="1086" height="661" alt="image" src="https://github.com/user-attachments/assets/dd2d9f18-f780-445c-b171-9d9cc8c6228e" />


## Building Trust Through Endorsement

Accessibility alone is not enough, as users also need to know which data to trust. Fabric provides endorsement mechanisms such as:

* Promoted: Indicates useful and widely adopted assets
* Certified: Highlights trusted, governed, and validated data

These endorsements surface directly in user tools, guiding users toward high-quality data and reducing reliance on unofficial or duplicated datasets.
The result is a shift from fragmented reporting to a single source of truth, where trusted semantic models become the foundation for analytics across the organisation.

<img width="1152" height="462" alt="image" src="https://github.com/user-attachments/assets/d242c7f6-bba7-48a3-93b6-a604ac65b6f5" />


## Solving the Discoverability Challenge
One of the most common pain points in large organisations is simple:

> “How do users know what data exists if they don’t already have access to it?”

Fabric addresses this through discoverability, powered by the OneLake Catalogue.

### What is Discoverability in Microsoft Fabric?
Discoverability allows data teams to make certain assets visible across the organisation without granting access to them. When enabled:

* Users can search and browse available semantic models
* Items appear even if users do not have permission to access them
* A clear message indicates restricted access, with an option to request it

This shifts the experience from “hidden data silos” to a transparent, searchable data ecosystem, particularly important in large organisations.

<img width="1210" height="188" alt="image" src="https://github.com/user-attachments/assets/c3933fe7-a221-454f-aec0-9ee6b26a69c2" />


## OneLake Catalogue in Action
The OneLake Catalogue acts as a centralised metadata layer across Fabric:

* A single location to explore available data assets
* Visibility into semantic models, reports, and other artefacts
* Seamless integration with governance controls

For example:
* A user may only have access to one semantic model
* Through the catalogue, they can discover additional models
* Even without access, they can see descriptions, ownership, and request permissions

This enables data democratisation without compromising data governance best practices.

<img width="1920" height="1005" alt="image" src="https://github.com/user-attachments/assets/fb6b0bf8-b212-4df0-a3e3-3abdac6d4636" />


## Controlled Visibility with Governance
Discoverability is not an “open everything” approach—it is tightly governed. Fabric provides controls at multiple levels:
1. Item-Level Control
Data owners decide:
* Which semantic models are discoverable
* Which remain restricted or hidden

Sensitive domains (e.g., workforce or confidential datasets) can remain undiscoverable, while broader datasets can be found in the catalogue.

2. Tenant-Level Control
Administrators can define:
* Who is allowed to mark items as discoverable
* Who can view discoverable items

This ensures consistency in how discoverability is applied across the organisation.

<img width="730" height="741" alt="image" src="https://github.com/user-attachments/assets/b629f2cd-cc4e-4755-9f62-d51f54318481" />


## Understanding Impact with Lineage
As adoption grows, understanding dependencies becomes critical. Fabric’s lineage view provides:

* Visibility of how semantic models are used
* Connections between datasets, reports, and downstream assets
* Insight into which teams or workspaces depend on a model

This allows data teams to:
* Assess impact before changes
* Identify widely used assets
* Strengthen governance through transparency

<img width="1852" height="819" alt="image" src="https://github.com/user-attachments/assets/0641cc93-05e9-41c3-ac95-c724c35bc14a" />


## Enabling Scalable Self-Service Analytics
By combining these capabilities, Fabric enables a modern data operating model:

### Centralised Governance
* Controlled semantic models
* Endorsement and certification
* Managed visibility

### Decentralised Consumption
* Users build reports independently
* Access via Power BI or Excel
* No need for workspace-level permissions

### Transparent Discovery of datasets across the organisation
* OneLake Catalog surfaces available assets
* Users can request access to the right data
* Reduced duplication and shadow datasets

## Key Takeaways
* Semantic models can be shared independently of workspaces, ensuring controlled access without granting modification rights
* Endorsement features guide users toward trusted data, improving quality and consistency
* OneLake Catalog introduces organisation-wide discoverability, making data easier to find without exposing sensitive assets
* Governance remains in place at every level, from permissions to tenant settings
* Lineage capabilities provide visibility into dependencies, supporting better change management

## Final Thoughts
Microsoft Fabric redefines how organisations balance data accessibility and governance. By separating access from control and enabling discoverability through the OneLake Catalog, it becomes possible to scale self-service analytics responsibly.
The outcome is a data ecosystem where:
* Users can find what they need
* Data teams can maintain control and trust
* And organisations can unlock the full value of their data assets

## Source:
* https://learn.microsoft.com/en-gb/power-bi/collaborate-share/service-discovery
* https://learn.microsoft.com/en-gb/power-bi/collaborate-share/service-discovery#how-to-set-up-semantic-model-discovery-in-an-organization
* https://learn.microsoft.com/en-gb/fabric/governance/onelake-catalog-overview?toc=%2Fpower-bi%2Fconnect-data%2Ftoc.json&bc=%2Fpower-bi%2Fconnect-data%2Fbreadcrumb%2Ftoc.json
* https://learn.microsoft.com/en-gb/power-bi/collaborate-share/service-discovery#how-to-set-up-semantic-model-discovery-in-an-organization

