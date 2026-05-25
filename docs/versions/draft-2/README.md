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
| [Aggregator](#aggregator) | A system that retrieves service information from one or more ORUK-compliant publishers, stages that information, and reconciles it to produce a consistent, combined view across multiple sources. It supports activities such as deduplication, normalisation, and alignment to common classifications, but does not own the authoritative service records or define the original publication of those records. |
| [Service Directory](#service-directory) | A system that holds and manages a curated set of service records, including their attributes, classifications, and relationships, as the authoritative source of service information for a defined scope (such as a place, organisation, or theme). It supports the creation, maintenance, assurance, and classification of service information. It may provide local or audience-specific publishing of that information, but does not define interoperable publication for reuse across multiple directories or systems. |
| [Service Finder](#service-finder) | A system that enables an enquirer to discover services by gathering inputs that may take the form of explicit structured search queries descriptions of a person’s situation and needs, interpreting those inputs as required … to then query one or more service sources, and present relevant results. An enquirer may be a person seeking services for themselves or a professional acting on behalf of another person. The system provides the interaction for service discovery, but does not own service records or define how those records are published. |
| [Service Insight & Analysis](#service-insight-analysis) | A system that analyses service information across one or more Service Directories, Publishers, or Aggregators to derive insights about service provision, coverage, demand, and gaps within a defined locality or scope. |
| [Service Publisher](#service-publisher) | A system that transforms service information into ORUK-compliant representations and exposes interoperable web methods for retrieving that information. It enables consistent, standardised publication of service data for reuse across multiple directories and systems. It may source service information from one or more Service Directories or other content stores, but does not own the authoritative service records. |
| [Vocabulary Management](#vocabulary-management) | A system that manages and publishes controlled vocabularies used to classify service information across multiple Service Directories. It supports version control, distribution, and change notification for vocabularies so that directories, publishers, finders, and aggregators can apply and interpret classifications consistently. |
| [Web & AI Publishing Interface](#web-ai-publishing-interface) | A system that publishes service directory content as publicly accessible web resources, including directory index pages and service landing pages, designed for both human consumption and machine interpretation. It provides stable, crawlable representations of services, including structured data, to support discovery and reuse by search engines, applications, and AI systems. It may source content from one or more Service Publishers, but does not own the authoritative service records or define interoperable publication through ORUK interfaces. |

### Roles

| Role | Type | Description |
|------|------|-------------|
| [Aggregator](#aggregator) | organisation | An organisation that retrieves service information from multiple ORUK Publishers and reconciles it to produce a combined view for reuse or further publication. |
| [Commissioner](#commissioner) | human | A person who is responsible for planning, funding, or arranging services based on identified needs, priorities, and available provision. |
| [Coordinator](#coordinator) | organisation | An organisation that coordinates the alignment of standards, vocabularies, and practices across multiple Service Publishers and Service Directories to ensure that service information can be consistently published, discovered, and aggregated. |
| [Enquirer](#enquirer) | human | A person who seeks to discover services relevant to a set of needs, either for themselves or on behalf of another person. |
| [Link Worker](#link-worker) | human | A front-line professional who helps a person to identify needs and discover services that may be relevant to them. |
| [ORUK Publisher](#oruk-publisher) | organisation | An organisation that makes service information available through ORUK-compliant interfaces for reuse by other directories and systems. |
| [Person with Needs](#person-with-needs) | human | A person who seeks to discover services relevant to their own situation, circumstances, or needs. |
| [Service Directory Curator](#service-directory-curator) | organisation | An organisation responsible for managing the quality, completeness, and relevance of service records within a Service Directory. |
| [Service Provider](#service-provider) | organisation | An organisation that delivers one or more services that may be described, classified, and included in a Service Directory. |

### Capabilities

| Capability | System | Type |
|------------|--------|------|
| [Analyse Service Provision](#analyse-service-provision) | Service Insight & Analysis | Activity |
| [Assure Service Information](#assure-service-information) | Service Directory | Activity |
| [Classify Service Information](#classify-service-information) | Service Directory | Activity |
| [Expose MCP Server Interface](#expose-mcp-server-interface) | Web & AI Publishing Interface |  |
| [Expose ORUK Service Endpoints](#expose-oruk-service-endpoints) | Service Publisher | Interface |
| [Gather Enquiry Input](#gather-enquiry-input) | Service Finder | Digital |
| [Gather Service Information](#gather-service-information) | Service Directory | Activity |
| [Interpret Enquiry](#interpret-enquiry) | Service Finder | Digital |
| [Manage Service Information](#manage-service-information) | Service Directory | Activity |
| [Manage Vocabularies](#manage-vocabularies) | Vocabulary Management |  |
| [Notify Vocabulary Changes](#notify-vocabulary-changes) | Vocabulary Management |  |
| [Present Service Results](#present-service-results) | Service Finder | Digital |
| [Produce Decision Support Insights](#produce-decision-support-insights) | Service Insight & Analysis | Activity |
| [Provide Service Discovery](#provide-service-discovery) | Service Finder | Digital |
| [Provide Service Retrieval](#provide-service-retrieval) | Service Publisher | Digital |
| [Publish Directory Index Page](#publish-directory-index-page) | Web & AI Publishing Interface | Digital |
| [Publish Service Landing Pages](#publish-service-landing-pages) | Web & AI Publishing Interface | Digital |
| [Publish Structured Service Metadata](#publish-structured-service-metadata) | Web & AI Publishing Interface | Digital |
| [Publish Vocabularies](#publish-vocabularies) | Vocabulary Management |  |
| [Reconcile Service Data](#reconcile-service-data) | Aggregator | Activity |
| [Retrieve Matching Services](#retrieve-matching-services) | Service Finder | Digital |
| [Retrieve Service Data](#retrieve-service-data) | Aggregator | Digital |
| [Stage Service Data](#stage-service-data) | Aggregator | Digital |
| [Store Service Data](#store-service-data) | Service Directory | Digital |
| [Transform Service Data to ORUK](#transform-service-data-to-oruk) | Service Publisher | Digital |

### Participations

| Participation | Role | Capability | Type |
|---------------|------|------------|------|
| [manages](#manages) | Service Directory Curator | Manage Service Information | initiation |
| [manages vocabularies](#manages-vocabularies) | Coordinator | Manage Vocabularies | initiation |
| [publishes service data through](#publishes-service-data-through) | ORUK Publisher | Provide Service Retrieval | initiation |
| [reconciles](#reconciles) | Aggregator | Reconcile Service Data | initiation |
| [supplies service information](#supplies-service-information) | Service Provider | Gather Service Information | communication |
| [uses](#uses) | Enquirer | Provide Service Discovery | initiation |
| [uses insights](#uses-insights) | Commissioner | Produce Decision Support Insights | initiation |

## Systems

### Aggregator

A system that retrieves service information from one or more ORUK-compliant publishers, stages that information, and reconciles it to produce a consistent, combined view across multiple sources.

It supports activities such as deduplication, normalisation, and alignment to common classifications, but does not own the authoritative service records or define the original publication of those records.

**Capabilities:**

- [Reconcile Service Data](#reconcile-service-data)
- [Retrieve Service Data](#retrieve-service-data)
- [Stage Service Data](#stage-service-data)

**Participations:**

- [reconciles](#reconciles)

![Aggregator](./systems/69e77f642f9c85da4fb26bbd/image.svg)

---

### Service Directory

A system that holds and manages a curated set of service records, including their attributes, classifications, and relationships, as the authoritative source of service information for a defined scope (such as a place, organisation, or theme).

It supports the creation, maintenance, assurance, and classification of service information. It may provide local or audience-specific publishing of that information, but does not define interoperable publication for reuse across multiple directories or systems.

**Capabilities:**

- [Assure Service Information](#assure-service-information)
- [Classify Service Information](#classify-service-information)
- [Gather Service Information](#gather-service-information)
- [Manage Service Information](#manage-service-information)
- [Store Service Data](#store-service-data)

**Participations:**

- [manages](#manages)
- [supplies service information](#supplies-service-information)

![Service Directory](./systems/69933f19f751de507ccbb675/image.svg)

---

### Service Finder

A system that enables an enquirer to discover services by gathering inputs that may take the form of

* explicit structured search queries
* descriptions of a person’s situation and needs, interpreting those inputs as required

... to then query one or more service sources, and present relevant results.

An enquirer may be a person seeking services for themselves or a professional acting on behalf of another person. The system provides the interaction for service discovery, but does not own service records or define how those records are published.

**Capabilities:**

- [Gather Enquiry Input](#gather-enquiry-input)
- [Interpret Enquiry](#interpret-enquiry)
- [Present Service Results](#present-service-results)
- [Provide Service Discovery](#provide-service-discovery)
- [Retrieve Matching Services](#retrieve-matching-services)

**Participations:**

- [uses](#uses)

![Service Finder](./systems/69933103f751de507ccbb36f/image.svg)

---

### Service Insight & Analysis

A system that analyses service information across one or more Service Directories, Publishers, or Aggregators to derive insights about service provision, coverage, demand, and gaps within a defined locality or scope.

**Capabilities:**

- [Analyse Service Provision](#analyse-service-provision)
- [Produce Decision Support Insights](#produce-decision-support-insights)

**Participations:**

- [uses insights](#uses-insights)

![Service Insight & Analysis](./systems/69f6129aea1f7a349306903c/image.svg)

---

### Service Publisher

A system that transforms service information into ORUK-compliant representations and exposes interoperable web methods for retrieving that information.

It enables consistent, standardised publication of service data for reuse across multiple directories and systems. It may source service information from one or more Service Directories or other content stores, but does not own the authoritative service records.

**Capabilities:**

- [Expose ORUK Service Endpoints](#expose-oruk-service-endpoints)
- [Provide Service Retrieval](#provide-service-retrieval)
- [Transform Service Data to ORUK](#transform-service-data-to-oruk)

**Participations:**

- [publishes service data through](#publishes-service-data-through)

![Service Publisher](./systems/698c94aef751de507ccac96b/image.svg)

---

### Vocabulary Management

A system that manages and publishes controlled vocabularies used to classify service information across multiple Service Directories.

It supports version control, distribution, and change notification for vocabularies so that directories, publishers, finders, and aggregators can apply and interpret classifications consistently.

**Capabilities:**

- [Manage Vocabularies](#manage-vocabularies)
- [Notify Vocabulary Changes](#notify-vocabulary-changes)
- [Publish Vocabularies](#publish-vocabularies)

**Participations:**

- [manages vocabularies](#manages-vocabularies)

![Vocabulary Management](./systems/69f60d92ea1f7a3493068a36/image.svg)

---

### Web & AI Publishing Interface

A system that publishes service directory content as publicly accessible web resources, including directory index pages and service landing pages, designed for both human consumption and machine interpretation.

It provides stable, crawlable representations of services, including structured data, to support discovery and reuse by search engines, applications, and AI systems. It may source content from one or more Service Publishers, but does not own the authoritative service records or define interoperable publication through ORUK interfaces.

**Capabilities:**

- [Expose MCP Server Interface](#expose-mcp-server-interface)
- [Publish Directory Index Page](#publish-directory-index-page)
- [Publish Service Landing Pages](#publish-service-landing-pages)
- [Publish Structured Service Metadata](#publish-structured-service-metadata)

![Web & AI Publishing Interface](./systems/69e794c02f9c85da4fb273c2/image.svg)

## Roles

### Organisation Roles

#### Aggregator

**Type:** organisation  

An organisation that retrieves service information from multiple ORUK Publishers and reconciles it to produce a combined view for reuse or further publication.

*Specialises: [ORUK Publisher](#oruk-publisher)*

**Participations:**

- [reconciles](#reconciles)

![Aggregator](./roles/69e781e12f9c85da4fb26d35/image.svg)

---

#### Coordinator

**Type:** organisation  

An organisation that coordinates the alignment of standards, vocabularies, and practices across multiple Service Publishers and Service Directories to ensure that service information can be consistently published, discovered, and aggregated.

**Participations:**

- [manages vocabularies](#manages-vocabularies)

![Coordinator](./roles/69f60d2bea1f7a34930689b0/image.svg)

---

#### ORUK Publisher

**Type:** organisation  

An organisation that makes service information available through ORUK-compliant interfaces for reuse by other directories and systems.

**Specialised by:**

- [Aggregator](#aggregator)

**Participations:**

- [publishes service data through](#publishes-service-data-through)

![ORUK Publisher](./roles/698c9141f751de507ccac8fc/image.svg)

---

#### Service Directory Curator

**Type:** organisation  

An organisation responsible for managing the quality, completeness, and relevance of service records within a Service Directory.

**Participations:**

- [manages](#manages)

![Service Directory Curator](./roles/69e786d52f9c85da4fb27127/image.svg)

---

#### Service Provider

**Type:** organisation  

An organisation that delivers one or more services that may be described, classified, and included in a Service Directory.

**Participations:**

- [supplies service information](#supplies-service-information)

![Service Provider](./roles/698c91a4f751de507ccac90d/image.svg)

### Human Roles

#### Commissioner

**Type:** human  

A person who is responsible for planning, funding, or arranging services based on identified needs, priorities, and available provision.

**Participations:**

- [uses insights](#uses-insights)

![Commissioner](./roles/69f61433ea1f7a3493069228/image.svg)

---

#### Enquirer

**Type:** human  

A person who seeks to discover services relevant to a set of needs, either for themselves or on behalf of another person.

**Specialised by:**

- [Link Worker](#link-worker)
- [Person with Needs](#person-with-needs)

**Participations:**

- [uses](#uses)

![Enquirer](./roles/69ad6a49c3a89f06e19ff2aa/image.svg)

---

#### Link Worker

**Type:** human  

A front-line professional who helps a person to identify needs and discover services that may be relevant to them.

*Specialises: [Enquirer](#enquirer)*

![Link Worker](./roles/698c901cf751de507ccac8e0/image.svg)

---

#### Person with Needs

**Type:** human  

A person who seeks to discover services relevant to their own situation, circumstances, or needs.

*Specialises: [Enquirer](#enquirer)*

![Person with Needs](./roles/698c909bf751de507ccac8ed/image.svg)

## Capabilities

### Analyse Service Provision

**System:** [Service Insight & Analysis](#service-insight-analysis)  

**Type:** Activity  

Analyse service data to understand the distribution, types, and characteristics of services across a locality or domain.

**Dependencies:**

- *requires* → [Transform Service Data to ORUK](#transform-service-data-to-oruk)

**Depended on by:**

- [Produce Decision Support Insights](#produce-decision-support-insights)

![Analyse Service Provision](./capabilities/69f6130cea1f7a34930690d9/image.svg)

---

### Assure Service Information

**System:** [Service Directory](#service-directory)  

**Type:** Activity  

Verify and maintain the quality of service information, including its accuracy, completeness, timeliness, and suitability for publication.

**Depended on by:**

- [Manage Service Information](#manage-service-information)

![Assure Service Information](./capabilities/69934310f751de507ccbb8e5/image.svg)

---

### Classify Service Information

**System:** [Service Directory](#service-directory)  

**Type:** Activity  

Assign classifications, categories, or tags to service records to support consistent organisation, filtering, and discovery.

**Dependencies:**

- *can use* → [Publish Vocabularies](#publish-vocabularies)

**Depended on by:**

- [Manage Service Information](#manage-service-information)

![Classify Service Information](./capabilities/699343f5f751de507ccbb9c5/image.svg)

---

### Expose MCP Server Interface

**System:** [Web & AI Publishing Interface](#web-ai-publishing-interface)  

Provide a Model Context Protocol interface that allows authorised AI agents or applications to retrieve service information, directory metadata, and related structured resources in a controlled, machine-actionable form.

**Dependencies:**

- *requires* → [Publish Structured Service Metadata](#publish-structured-service-metadata)

![Expose MCP Server Interface](./capabilities/69f617f0ea1f7a34930695a5/image.svg)

---

### Expose ORUK Service Endpoints

**System:** [Service Publisher](#service-publisher)  

**Type:** Interface  

Provide standardised web methods for accessing service information, including retrieval of service collections and individual service records.

**Dependencies:**

- *requires* → [Transform Service Data to ORUK](#transform-service-data-to-oruk)

**Depended on by:**

- [Provide Service Retrieval](#provide-service-retrieval)
- [Retrieve Matching Services](#retrieve-matching-services)
- [Retrieve Service Data](#retrieve-service-data)

![Expose ORUK Service Endpoints](./capabilities/698c9579f751de507ccac9a5/image.svg)

---

### Gather Enquiry Input

**System:** [Service Finder](#service-finder)  

**Type:** Digital  

Collect input from an enquirer describing their needs, which may be expressed as structured search criteria or as a description of a person’s situation.

**Depended on by:**

- [Provide Service Discovery](#provide-service-discovery)

![Gather Enquiry Input](./capabilities/6993397cf751de507ccbb4e9/image.svg)

---

### Gather Service Information

**System:** [Service Directory](#service-directory)  

**Type:** Activity  

Obtain service information from service providers or other sources through communication, submission, or import, for inclusion in the directory.

**Depended on by:**

- [Manage Service Information](#manage-service-information)

**Participations:**

- [supplies service information](#supplies-service-information)

![Gather Service Information](./capabilities/6993426cf751de507ccbb85d/image.svg)

---

### Interpret Enquiry

**System:** [Service Finder](#service-finder)  

**Type:** Digital  

Interpret the enquirer’s input to identify relevant search criteria, classifications, or filters that can be used to match services.

**Depended on by:**

- [Provide Service Discovery](#provide-service-discovery)

![Interpret Enquiry](./capabilities/69e7ae0b2f9c85da4fb285ba/image.svg)

---

### Manage Service Information

**System:** [Service Directory](#service-directory)  

**Type:** Activity  

Create, update, and maintain service records as a coherent and curated set, ensuring that service information remains accurate, complete, and relevant for its defined scope.

**Dependencies:**

- *requires* → [Store Service Data](#store-service-data)
- *requires* → [Gather Service Information](#gather-service-information)
- *requires* → [Assure Service Information](#assure-service-information)
- *requires* → [Classify Service Information](#classify-service-information)

**Participations:**

- [manages](#manages)

![Manage Service Information](./capabilities/69933f72f751de507ccbb6ae/image.svg)

---

### Manage Vocabularies

**System:** [Vocabulary Management](#vocabulary-management)  

Create, update, version, and retire controlled vocabularies used to classify service information.

**Depended on by:**

- [Notify Vocabulary Changes](#notify-vocabulary-changes)
- [Publish Vocabularies](#publish-vocabularies)

**Participations:**

- [manages vocabularies](#manages-vocabularies)

![Manage Vocabularies](./capabilities/69f60ddcea1f7a3493068ac1/image.svg)

---

### Notify Vocabulary Changes

**System:** [Vocabulary Management](#vocabulary-management)  

Alert subscribing organisations and systems when vocabularies are created, changed, deprecated, or withdrawn.

**Dependencies:**

- *requires* → [Manage Vocabularies](#manage-vocabularies)

![Notify Vocabulary Changes](./capabilities/69f60e6aea1f7a3493068be3/image.svg)

---

### Present Service Results

**System:** [Service Finder](#service-finder)  

**Type:** Digital  

Present matching services to the enquirer in a clear and usable form to support understanding, comparison, and referral.

**Depended on by:**

- [Provide Service Discovery](#provide-service-discovery)

![Present Service Results](./capabilities/69933c72f751de507ccbb5fb/image.svg)

---

### Produce Decision Support Insights

**System:** [Service Insight & Analysis](#service-insight-analysis)  

**Type:** Activity  

Present insights in a form suitable for commissioners and planners, such as reports, dashboards, or data extracts.

**Dependencies:**

- *requires* → [Analyse Service Provision](#analyse-service-provision)

**Participations:**

- [uses insights](#uses-insights)

![Produce Decision Support Insights](./capabilities/69f613abea1f7a349306917e/image.svg)

---

### Provide Service Discovery

**System:** [Service Finder](#service-finder)  

**Type:** Digital  

Coordinate the end-to-end process of gathering an enquirer’s input, interpreting that input, retrieving matching services, and presenting results to support service discovery.

**Dependencies:**

- *requires* → [Gather Enquiry Input](#gather-enquiry-input)
- *requires* → [Interpret Enquiry](#interpret-enquiry)
- *requires* → [Retrieve Matching Services](#retrieve-matching-services)
- *requires* → [Present Service Results](#present-service-results)

**Participations:**

- [uses](#uses)

![Provide Service Discovery](./capabilities/6993318cf751de507ccbb395/image.svg)

---

### Provide Service Retrieval

**System:** [Service Publisher](#service-publisher)  

**Type:** Digital  

Respond to requests for service information by retrieving and returning ORUK-compliant representations based on the exposed endpoints.

**Dependencies:**

- *requires* → [Expose ORUK Service Endpoints](#expose-oruk-service-endpoints)

**Participations:**

- [publishes service data through](#publishes-service-data-through)

![Provide Service Retrieval](./capabilities/69e784132f9c85da4fb26eef/image.svg)

---

### Publish Directory Index Page

**System:** [Web & AI Publishing Interface](#web-ai-publishing-interface)  

**Type:** Digital  

Publish a publicly accessible entry point to the directory that presents directory-level information and supports discovery of the services it contains.

**Dependencies:**

- *can use* → [Publish Structured Service Metadata](#publish-structured-service-metadata)

![Publish Directory Index Page](./capabilities/69e78f482f9c85da4fb2731b/image.svg)

---

### Publish Service Landing Pages

**System:** [Web & AI Publishing Interface](#web-ai-publishing-interface)  

**Type:** Digital  

Publish publicly accessible pages for individual services that present service information in a stable, human-readable form suitable for linking, discovery, and referral.

**Dependencies:**

- *requires* → [Publish Structured Service Metadata](#publish-structured-service-metadata)
- *requires* → [Transform Service Data to ORUK](#transform-service-data-to-oruk)

![Publish Service Landing Pages](./capabilities/69e78e8d2f9c85da4fb272a8/image.svg)

---

### Publish Structured Service Metadata

**System:** [Web & AI Publishing Interface](#web-ai-publishing-interface)  

**Type:** Digital  

Publish structured representations of directory and service information to support machine interpretation, indexing, and reuse by search engines, applications, and AI systems.

**Depended on by:**

- [Expose MCP Server Interface](#expose-mcp-server-interface)
- [Publish Directory Index Page](#publish-directory-index-page)
- [Publish Service Landing Pages](#publish-service-landing-pages)

![Publish Structured Service Metadata](./capabilities/69e7ab842f9c85da4fb28314/image.svg)

---

### Publish Vocabularies

**System:** [Vocabulary Management](#vocabulary-management)  

Make controlled vocabularies available to organisations and systems that need to classify, validate, search, aggregate, or interpret service information.

**Dependencies:**

- *requires* → [Manage Vocabularies](#manage-vocabularies)

**Depended on by:**

- [Classify Service Information](#classify-service-information)
- [Reconcile Service Data](#reconcile-service-data)

![Publish Vocabularies](./capabilities/69f60e24ea1f7a3493068b50/image.svg)

---

### Reconcile Service Data

**System:** [Aggregator](#aggregator)  

**Type:** Activity  

Combine and harmonise service data from multiple sources by deduplicating records, resolving inconsistencies, and aligning classifications to produce a consistent view.

**Dependencies:**

- *requires* → [Stage Service Data](#stage-service-data)
- *can use* → [Publish Vocabularies](#publish-vocabularies)

**Participations:**

- [reconciles](#reconciles)

![Reconcile Service Data](./capabilities/69e77fd92f9c85da4fb26c12/image.svg)

---

### Retrieve Matching Services

**System:** [Service Finder](#service-finder)  

**Type:** Digital  

Query one or more service sources to retrieve services that match the interpreted enquiry.

**Dependencies:**

- *calls* → [Expose ORUK Service Endpoints](#expose-oruk-service-endpoints)

**Depended on by:**

- [Provide Service Discovery](#provide-service-discovery)

![Retrieve Matching Services](./capabilities/69933aeff751de507ccbb56b/image.svg)

---

### Retrieve Service Data

**System:** [Aggregator](#aggregator)  

**Type:** Digital  

Retrieve service information from one or more ORUK-compliant publishers using standard interfaces.

**Dependencies:**

- *calls* → [Expose ORUK Service Endpoints](#expose-oruk-service-endpoints)

**Depended on by:**

- [Stage Service Data](#stage-service-data)

![Retrieve Service Data](./capabilities/69e7a9be2f9c85da4fb27f14/image.svg)

---

### Stage Service Data

**System:** [Aggregator](#aggregator)  

**Type:** Digital  

Store retrieved service data in a controlled environment to support processing, reconciliation, and reuse.

**Dependencies:**

- *requires* → [Retrieve Service Data](#retrieve-service-data)

**Depended on by:**

- [Reconcile Service Data](#reconcile-service-data)
- [Transform Service Data to ORUK](#transform-service-data-to-oruk)

![Stage Service Data](./capabilities/69e780a72f9c85da4fb26c74/image.svg)

---

### Store Service Data

**System:** [Service Directory](#service-directory)  

**Type:** Digital  

Persist service records, including their attributes, classifications, and relationships, in a structured form that supports retrieval, update, and reuse.

**Depended on by:**

- [Manage Service Information](#manage-service-information)
- [Transform Service Data to ORUK](#transform-service-data-to-oruk)

![Store Service Data](./capabilities/69933fb4f751de507ccbb6ea/image.svg)

---

### Transform Service Data to ORUK

**System:** [Service Publisher](#service-publisher)  

**Type:** Digital  

Transform service information from one or more source systems into ORUK-compliant representations suitable for interoperable publication.

**Dependencies:**

- *can use* → [Store Service Data](#store-service-data)
- *can use* → [Stage Service Data](#stage-service-data)

**Depended on by:**

- [Analyse Service Provision](#analyse-service-provision)
- [Expose ORUK Service Endpoints](#expose-oruk-service-endpoints)
- [Publish Service Landing Pages](#publish-service-landing-pages)

![Transform Service Data to ORUK](./capabilities/698c93a2f751de507ccac936/image.svg)

## Participations

### manages

**Role:** [Service Directory Curator](#service-directory-curator)  
**Capability:** [Manage Service Information](#manage-service-information)  
**Type:** initiation  

![manages](./participations/69e787262f9c85da4fb27198/image.svg)

---

### manages vocabularies

**Role:** [Coordinator](#coordinator)  
**Capability:** [Manage Vocabularies](#manage-vocabularies)  
**Type:** initiation  

![manages vocabularies](./participations/69f60fb3ea1f7a3493068e4b/image.svg)

---

### publishes service data through

**Role:** [ORUK Publisher](#oruk-publisher)  
**Capability:** [Provide Service Retrieval](#provide-service-retrieval)  
**Type:** initiation  

![publishes service data through](./participations/698c93d8f751de507ccac952/image.svg)

---

### reconciles

**Role:** [Aggregator](#aggregator)  
**Capability:** [Reconcile Service Data](#reconcile-service-data)  
**Type:** initiation  

![reconciles](./participations/69e782432f9c85da4fb26da7/image.svg)

---

### supplies service information

**Role:** [Service Provider](#service-provider)  
**Capability:** [Gather Service Information](#gather-service-information)  
**Type:** communication  

![supplies service information](./participations/6993436df751de507ccbb97a/image.svg)

---

### uses

**Role:** [Enquirer](#enquirer)  
**Capability:** [Provide Service Discovery](#provide-service-discovery)  
**Type:** initiation  

![uses](./participations/699339e4f751de507ccbb53e/image.svg)

---

### uses insights

**Role:** [Commissioner](#commissioner)  
**Capability:** [Produce Decision Support Insights](#produce-decision-support-insights)  
**Type:** initiation  

![uses insights](./participations/69f61471ea1f7a34930692cf/image.svg)
