# Awesome-Enterprise-Data-Architecture

## Top Enterprise Data Architecture Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Enterprise & Data Architecture Modeling (TOGAF, ArchiMate, C4 Model), Architecture-as-Code, Automated Data Lineage & Metadata Graphs, Application Portfolio Management & System Diagramming*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Data Architecture**. These tools help enterprise and data architects map business capabilities to application portfolios, model C4 and ArchiMate system blueprints, visualize end-to-end data lineage and schema dependencies, track technology lifecycles and technical debt, and maintain version-controlled Architecture-as-Code repositories.



**Examples** include Palantir Foundry Enterprise Architecture (Ontology & Lineage), SAP LeanIX, Ardoq, Bizzdesign Horizzon, OrbusInfinity (Orbus Software), MEGA HOPEX, Sparx Systems Enterprise Architect, IcePanel, Structurizr, and Lucidchart (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, ArchiMate and UML enterprise modeling tools (Archi, Essential Architecture Manager, Modelio, Papyrus), Architecture-as-Code & C4 diagramming engines (Structurizr Lite/DSL, D2, Mermaid, PlantUML, LikeC4, Diagrams), automated data lineage and metadata graphs (OpenMetadata, DataHub, OpenLineage/Marquez), and whiteboarding suites (Excalidraw, Draw.io) — ideal for enterprise architects, data architects, principal engineers, and CTOs.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Foundry Enterprise Architecture](https://palantir.com)** | Enterprise data architecture and semantic modeling layer mapping organizational objects, cross-system data pipelines, end-to-end lineage graphs, and access governance into a live digital twin. | Starts ~$250,000/yr (typical enterprise deals $500K–$2M/yr) | No public free tier or self-serve trial; paid pilots (AIP Bootcamps) or G-Cloud formal trial frameworks upon request | Market Cap: ~$500B–$530B (Revenue: ~$4.48B FY25 / $7.28B TTM) |
| **[SAP LeanIX](https://leanix.net)** | Leading SaaS Enterprise Architecture Management (EAM) platform providing automated application portfolio discovery, technology obsolescence tracking, cloud transformation roadmaps, and AI agent mapping. | Quote-based per application tracked (unlimited users) | No self-serve free tier; guided PoC / free trial available upon sales request | Market Cap: ~$230B–$250B (SAP SE Revenue: ~€36.8B / $42B+) |
| **[Lucidchart & Lucidscale](https://lucidchart.com)** | Cloud visual collaboration and automated cloud architecture diagramming platform for mapping ERDs, data flows, AWS/GCP/Azure topologies, and enterprise blueprints. | Lucidchart Individual: $9/mo (annual) or Team: $10/user/mo (min 3); Lucidscale: ~$2,000+/yr | Lucidchart Free ($0): 3 editable docs, 60–75 shapes/doc, 100 basic templates | Valuation: ~$3B–$4.5B (Revenue: ~$145M+ ARR) |
| **[Ardoq](https://ardoq.com)** | Data-driven Enterprise Architecture platform utilizing a flexible graph database to model business capabilities, data flows, application dependencies, and automated stakeholder surveys. | Quote-based per application managed (unlimited users; Quick Start & Full Platform) | No self-serve free trial; guided PoC / pilot available via sales or partners | Valuation: ~$300M–$336M (Revenue: ~$35M–$50M ARR) |
| **[OrbusInfinity (Orbus Software)](https://orbussoftware.com)** | Cloud Enterprise Architecture suite tightly integrated with Microsoft 365, Visio, and Azure to govern application portfolios, data architectures, and sustainability/risk compliance. | Quote-based modular platform (pay per active author/manager; unlimited viewers) | No free tier or self-serve trial; custom demo walkthrough upon sales request | Valuation: ~$109M–$152M (Revenue: ~$25M–$27M ARR) |
| **[Bizzdesign Horizzon](https://bizzdesign.com)** | Collaborative enterprise architecture and strategic portfolio platform supporting ArchiMate, TOGAF, BPMN modeling, impact analysis, and investment prioritization. | Starts ~€5,000+/yr for basic setups (role-based: Consume, Contribute, Design, Admin) | No self-serve free trial; custom live demos & guided PoCs upon sales request | Revenue: ~€110M (~$120M+ USD consolidated; private) |
| **[MEGA HOPEX](https://mega.com)** | Integrated Enterprise Architecture, IT portfolio, data governance, and GRC platform connecting business processes, data dictionaries, and system landscapes. | Quote-based by module (EA, BPA, Data Governance, GRC) & user count | No self-serve free trial; custom product demo upon sales request | Revenue: ~$24M–$118M est. (private; acquired by Bizzdesign) |
| **[Sparx Systems Enterprise Architect](https://sparxsystems.com)** | Comprehensive visual modeling and design tool supporting UML, ArchiMate, BPMN, SysML, and database schema engineering across large enterprise teams. | One-time perpetual: Professional $245, Corporate $320, Unified $535, Ultimate $750 USD | 30-day fully functional free trial (no credit card required; all editions) | Revenue: ~$4M–$8.3M est. (private) |
| **[IcePanel](https://icepanel.io)** | Collaborative C4 model architecture diagramming and documentation tool allowing engineering teams to zoom seamlessly from high-level system context down to containers and components. | Growth: $40/editor/mo (annual) or $50/mo; Scale: $80/editor/mo (annual) | Free ($0): 1 editor, unlimited viewers, 100 model objects, unlimited diagrams, 2 tag groups, 1 flow/diagram | Valuation: ~$417K–$833K est. (Revenue: ~$278K–$440K ARR; $500K YC seed) |
| **[Structurizr (Cloud & On-Premises Commercial)](https://structurizr.com)** | C4 model tooling created by Simon Brown enabling teams to generate multiple synchronized architecture diagrams from a single text-based DSL model. | Prebuilt server: £300/mo (1–20 users, annual), £600/mo (21–50 users) | Free if built from source (open-core; no prebuilt enterprise binaries or auth) | Bootstrapped / Unfunded (private, revenue undisclosed) |



## Open-Source GitHub Projects



- **[Archi (`archimatetool/archi`)](https://github.com)**  

  Flagship open-source ArchiMate modeling toolkit for enterprise architects to create, visualize, and analyze business, application, data, and technology architecture layers with Git collaboration (`coArchi`).



- **[Structurizr Lite & Structurizr DSL (`structurizr/dsl` & `structurizr/lite`)](https://github.com)**  

  Industry-standard open-source "Diagrams as Code" engine implementing the C4 model—compiling a single human-readable `.dsl` text model into interactive system context, container, and component views.



- **[LikeC4 (`likec4/likec4`)](https://github.com)**  

  Modern, developer-first open-source Architecture-as-Code toolkit written in TypeScript providing a clean DSL, live VS Code preview, interactive web explorer, and React component exports.



- **[D2 (`terrastruct/d2`)](https://github.com)**  

  Modern, declarative open-source diagram scripting language written in Go that turns text definitions into crisp, cleanly routed software and data architecture diagrams.



- **[Mermaid (`mermaid-js/mermaid`)](https://github.com)**  

  Ubiquitous open-source JavaScript diagramming and charting tool rendering flowcharts, ERDs, C4 diagrams, sequence flows, and architecture graphs natively inside GitHub, GitLab, and Notion Markdown.



- **[PlantUML (`plantuml/plantuml`)](https://github.com)**  

  Battle-tested open-source text-to-diagram engine supporting C4-PlantUML, ArchiMate, UML sequence/component diagrams, and ER models in CI/CD documentation pipelines.



- **[Diagrams (`mingrammer/diagrams`)](https://github.com)**  

  Popular open-source "Diagram as Code" Python library allowing cloud and data architects to prototype AWS, GCP, Azure, Kubernetes, and data-pipeline architectures in pure Python.



- **[Draw.io / diagrams.net (`jgraph/drawio`)](https://github.com)**  

  Comprehensive, self-hostable open-source visual diagramming application supporting AWS/Azure/GCP/Kubernetes stencil libraries, ERDs, ArchiMate, and offline desktop usage.



- **[Excalidraw (`excalidraw/excalidraw`)](https://github.com)**  

  Sleek, open-source virtual hand-drawn-style whiteboard with real-time end-to-end encrypted collaboration and Mermaid-to-Excalidraw conversion for rapid system design sessions.



- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com)**  

  Unified open-source enterprise data catalog and architecture metadata graph providing automated column-level data lineage, schema evolution tracking, and glossary governance.



- **[DataHub (`datahub-project/datahub`)](https://github.com)**  

  Extensible, stream-based open-source metadata platform originally created at LinkedIn mapping cross-system data architecture, lineage graphs, ownership, and impact analysis.



- **[OpenLineage & Marquez (`OpenLineage/OpenLineage` & `MarquezProject/marquez`)](https://github.com)**  

  CNCF open-source standard and reference metadata server collecting real-time lineage telemetry from Airflow, Spark, dbt, Flink, and Dagster into a unified data architecture graph.



- **[Essential Architecture Manager (`enterprise-architecture/essential-os`)](https://github.com)**  

  Mature open-source Enterprise Architecture Management (EAM) platform providing a rich meta-model for business, information/data, application, and technology layers with analytical views.



- **[Backstage (`backstage/backstage`)](https://github.com)**  

  CNCF open-source Internal Developer Portal featuring a centralized Software Catalog (`catalog-info.yaml`) that maps microservices, APIs, data pipelines, ownership, and TechDocs.



- **[NetBox (`netbox-community/netbox`)](https://github.com)**  

  Industry-standard open-source Infrastructure Resource Modeling (IRM) and DCIM/IPAM source-of-truth platform documenting physical, virtual, and network architecture topologies.



- **[Modelio (`ModelioOpenSource/Modelio`)](https://github.com)**  

  Open-source modeling environment supporting UML2, BPMN2, ArchiMate, SysML, and SQL database schema modeling with XMI interoperability.



- **[Eclipse Papyrus (`eclipse-papyrus/org.eclipse.papyrus`)](https://github.com)**  

  Industrial-grade open-source modeling platform built on Eclipse providing customizable UML, SysML, and domain-specific enterprise architecture modeling.



- **[SchemaSpy (`schemaspy/schemaspy`)](https://github.com)**  

  Open-source Java CLI tool that introspects live relational databases and generates interactive HTML Entity-Relationship diagrams, foreign-key graphs, and anomaly reports.



- **[DBML (`holistics/dbml`)](https://github.com)**  

  Open-source Database Markup Language and CLI toolkit (`@dbml/cli`) enabling data architects to define, version-control, and convert database schemas between SQL and visual ERDs.



- **[Graphviz (`ellson/graphviz`)](https://github.com)**  

  Foundational open-source graph visualization engine (`DOT` language) powering automated dependency graphs, lineage trees, and layout engines across architecture tools.



### Additional Strong Open-Source Options
