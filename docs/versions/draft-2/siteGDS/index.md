# solution: ORUK Component Architecture

> ## Version: draft 2
>
> *Created: 3 May 2026*
>
> For presentation to GMCA for ORUK Pilots.
>

![ORUK Component Architecture](./image.svg)

## Renditions

| Format | Link |
|--------|------|
| Graphviz DOT | [viz.dot](./viz.dot) |
| XMI (UML) | [solution.xmi](./solution.xmi) |
| DSD JSON | [dsd.json](./dsd.json) |

## Index

### Systems

| System | Description |
|--------|-------------|
| [Aggregator](./systems/69e77f642f9c85da4fb26bbd/index.html) | A system that retrieves service information from one or more ORUK-compliant publishers, stages that information, and reconciles it to produce a consistent, combined view across multiple sources. It supports activities such as deduplication, normalisation, and alignment to common classifications, but does not own the authoritative service records or define the original publication of those records. |
| [Service Directory](./systems/69933f19f751de507ccbb675/index.html) | A system that holds and manages a curated set of service records, including their attributes, classifications, and relationships, as the authoritative source of service information for a defined scope (such as a place, organisation, or theme). It supports the creation, maintenance, assurance, and classification of service information. It may provide local or audience-specific publishing of that information, but does not define interoperable publication for reuse across multiple directories or systems. |
| [Service Finder](./systems/69933103f751de507ccbb36f/index.html) | A system that enables an enquirer to discover services by gathering inputs that may take the form of explicit structured search queries descriptions of a person’s situation and needs, interpreting those inputs as required … to then query one or more service sources, and present relevant results. An enquirer may be a person seeking services for themselves or a professional acting on behalf of another person. The system provides the interaction for service discovery, but does not own service records or define how those records are published. |
| [Service Insight & Analysis](./systems/69f6129aea1f7a349306903c/index.html) | A system that analyses service information across one or more Service Directories, Publishers, or Aggregators to derive insights about service provision, coverage, demand, and gaps within a defined locality or scope. |
| [Service Publisher](./systems/698c94aef751de507ccac96b/index.html) | A system that transforms service information into ORUK-compliant representations and exposes interoperable web methods for retrieving that information. It enables consistent, standardised publication of service data for reuse across multiple directories and systems. It may source service information from one or more Service Directories or other content stores, but does not own the authoritative service records. |
| [Vocabulary Management](./systems/69f60d92ea1f7a3493068a36/index.html) | A system that manages and publishes controlled vocabularies used to classify service information across multiple Service Directories. It supports version control, distribution, and change notification for vocabularies so that directories, publishers, finders, and aggregators can apply and interpret classifications consistently. |
| [Web & AI Publishing Interface](./systems/69e794c02f9c85da4fb273c2/index.html) | A system that publishes service directory content as publicly accessible web resources, including directory index pages and service landing pages, designed for both human consumption and machine interpretation. It provides stable, crawlable representations of services, including structured data, to support discovery and reuse by search engines, applications, and AI systems. It may source content from one or more Service Publishers, but does not own the authoritative service records or define interoperable publication through ORUK interfaces. |

### Roles

| Role | Type | Description |
|------|------|-------------|
| [Aggregator](./roles/69e781e12f9c85da4fb26d35/index.html) | organisation | An organisation that retrieves service information from multiple ORUK Publishers and reconciles it to produce a combined view for reuse or further publication. |
| [Commissioner](./roles/69f61433ea1f7a3493069228/index.html) | human | A person who is responsible for planning, funding, or arranging services based on identified needs, priorities, and available provision. |
| [Coordinator](./roles/69f60d2bea1f7a34930689b0/index.html) | organisation | An organisation that coordinates the alignment of standards, vocabularies, and practices across multiple Service Publishers and Service Directories to ensure that service information can be consistently published, discovered, and aggregated. |
| [Enquirer](./roles/69ad6a49c3a89f06e19ff2aa/index.html) | human | A person who seeks to discover services relevant to a set of needs, either for themselves or on behalf of another person. |
| [Link Worker](./roles/698c901cf751de507ccac8e0/index.html) | human | A front-line professional who helps a person to identify needs and discover services that may be relevant to them. |
| [ORUK Publisher](./roles/698c9141f751de507ccac8fc/index.html) | organisation | An organisation that makes service information available through ORUK-compliant interfaces for reuse by other directories and systems. |
| [Person with Needs](./roles/698c909bf751de507ccac8ed/index.html) | human | A person who seeks to discover services relevant to their own situation, circumstances, or needs. |
| [Service Directory Curator](./roles/69e786d52f9c85da4fb27127/index.html) | organisation | An organisation responsible for managing the quality, completeness, and relevance of service records within a Service Directory. |
| [Service Provider](./roles/698c91a4f751de507ccac90d/index.html) | organisation | An organisation that delivers one or more services that may be described, classified, and included in a Service Directory. |

### Capabilities

| Capability | System | Type |
|------------|--------|------|
| [Analyse Service Provision](./capabilities/69f6130cea1f7a34930690d9/index.html) | Service Insight & Analysis | Activity |
| [Assure Service Information](./capabilities/69934310f751de507ccbb8e5/index.html) | Service Directory | Activity |
| [Classify Service Information](./capabilities/699343f5f751de507ccbb9c5/index.html) | Service Directory | Activity |
| [Expose MCP Server Interface](./capabilities/69f617f0ea1f7a34930695a5/index.html) | Web & AI Publishing Interface |  |
| [Expose ORUK Service Endpoints](./capabilities/698c9579f751de507ccac9a5/index.html) | Service Publisher | Interface |
| [Gather Enquiry Input](./capabilities/6993397cf751de507ccbb4e9/index.html) | Service Finder | Digital |
| [Gather Service Information](./capabilities/6993426cf751de507ccbb85d/index.html) | Service Directory | Activity |
| [Interpret Enquiry](./capabilities/69e7ae0b2f9c85da4fb285ba/index.html) | Service Finder | Digital |
| [Manage Service Information](./capabilities/69933f72f751de507ccbb6ae/index.html) | Service Directory | Activity |
| [Manage Vocabularies](./capabilities/69f60ddcea1f7a3493068ac1/index.html) | Vocabulary Management |  |
| [Notify Vocabulary Changes](./capabilities/69f60e6aea1f7a3493068be3/index.html) | Vocabulary Management |  |
| [Present Service Results](./capabilities/69933c72f751de507ccbb5fb/index.html) | Service Finder | Digital |
| [Produce Decision Support Insights](./capabilities/69f613abea1f7a349306917e/index.html) | Service Insight & Analysis | Activity |
| [Provide Service Discovery](./capabilities/6993318cf751de507ccbb395/index.html) | Service Finder | Digital |
| [Provide Service Retrieval](./capabilities/69e784132f9c85da4fb26eef/index.html) | Service Publisher | Digital |
| [Publish Directory Index Page](./capabilities/69e78f482f9c85da4fb2731b/index.html) | Web & AI Publishing Interface | Digital |
| [Publish Service Landing Pages](./capabilities/69e78e8d2f9c85da4fb272a8/index.html) | Web & AI Publishing Interface | Digital |
| [Publish Structured Service Metadata](./capabilities/69e7ab842f9c85da4fb28314/index.html) | Web & AI Publishing Interface | Digital |
| [Publish Vocabularies](./capabilities/69f60e24ea1f7a3493068b50/index.html) | Vocabulary Management |  |
| [Reconcile Service Data](./capabilities/69e77fd92f9c85da4fb26c12/index.html) | Aggregator | Activity |
| [Retrieve Matching Services](./capabilities/69933aeff751de507ccbb56b/index.html) | Service Finder | Digital |
| [Retrieve Service Data](./capabilities/69e7a9be2f9c85da4fb27f14/index.html) | Aggregator | Digital |
| [Stage Service Data](./capabilities/69e780a72f9c85da4fb26c74/index.html) | Aggregator | Digital |
| [Store Service Data](./capabilities/69933fb4f751de507ccbb6ea/index.html) | Service Directory | Digital |
| [Transform Service Data to ORUK](./capabilities/698c93a2f751de507ccac936/index.html) | Service Publisher | Digital |

### Participations

| Participation | Role | Capability | Type |
|---------------|------|------------|------|
| [manages](./participations/69e787262f9c85da4fb27198/index.html) | Service Directory Curator | Manage Service Information | initiation |
| [manages vocabularies](./participations/69f60fb3ea1f7a3493068e4b/index.html) | Coordinator | Manage Vocabularies | initiation |
| [publishes service data through](./participations/698c93d8f751de507ccac952/index.html) | ORUK Publisher | Provide Service Retrieval | initiation |
| [reconciles](./participations/69e782432f9c85da4fb26da7/index.html) | Aggregator | Reconcile Service Data | initiation |
| [supplies service information](./participations/6993436df751de507ccbb97a/index.html) | Service Provider | Gather Service Information | communication |
| [uses](./participations/699339e4f751de507ccbb53e/index.html) | Enquirer | Provide Service Discovery | initiation |
| [uses insights](./participations/69f61471ea1f7a34930692cf/index.html) | Commissioner | Produce Decision Support Insights | initiation |
