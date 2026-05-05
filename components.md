# MAGIC SDI - Components

## Core

### Data storage

Systems used to store data at rest, typically for long timescales.

Used directly by [Data Processing](#data-processing) and [Data Access](#data-access) components, and indirectly by other
components (for example, for configuration data).

#### SAN

A self-hosted Storage Area Network (SAN) for file storage.

Used to store geospatial and non-geospatial data, and to host file-based application data and configuration.

Default on-premise file storage solution.

#### PostgreSQL database

A self-hosted, open source, PostgreSQL relational database cluster with geospatial support via the PostGIS extension.

Used to store geospatial and non-geospatial data, and to host database-backed application data and configuration.

Default on-premise database solution.

- [Product](https://www.postgresql.org)

#### Oracle database

A self-hosted, proprietary, Oracle relational database.

Used to store mainly scientific data (geospatial and non-geospatial).

Previous default on-premise database solution. Supported to allow access data from other teams within BAS.

- [Product](https://www.oracle.com/uk/database/)

### Data processing

Systems used to transform data for downstream use.

Use [Data Storage](#data-storage) components and/or external data sources to produce outputs that are then stored.

Includes internally hosted components and external processing services or platforms.

#### Data pipelines

Automated scripts, tools and workflows that run predefined tasks regularly to process data.

Steps may include data acquisition, standardisation and management (download, rolling retention, etc.). Pipelines run 
on a schedule and/or are triggered by events.

Typically implemented in Python or shell using open source libraries such as GDAL.

#### Processing scripts

Ad-hoc scripts and tools for one-off or irregular processing tasks.

Tasks vary in complexity and run on local, central on-premise or cloud compute depending on their size, complexity and 
maturity.

Typically written in Python or shell, as either scripts or notebooks, using open source libraries such as GDAL. 

#### Desktop GIS

A mix of proprietary and open-source GIS software such as 
[ArcGIS Pro](https://www.esri.com/en-us/arcgis/products/arcgis-pro/overview), [QGIS](https://qgis.org) and other 
specialist tools run locally for creating, processing and analysing data.

Used to produce maps, standalone layers and other data products from internal and external sources.

#### Processing platforms

Cloud or on-premise platforms used for batch, distributed or large-scale processing (for example, a HPC cluster or
cloud processing services, such as Google Earth Engine).

### Data access

Systems used to serve data from [Data Storage](#data-storage) components.

#### ArcGIS Server

A self-hosted, proprietary geospatial server deployed as part of ArcGIS Enterprise. 

Used to serve on-premise, restricted and unrestricted spatial data for use in [ArcGIS Online](#arcgis-online) or 
other applications and GIS clients via OGC and ArcGIS-specific protocols.

- [Product](https://enterprise.arcgis.com/en/server/)

#### GeoServer

A self-hosted, open-source geospatial server.

Used to serve on-premise, unrestricted, spatial data for use in applications and GIS clients via OGC protocols.

> [!IMPORTANT]
> In most cases GeoServer is being replaced by [ArcGIS Server](#arcgis-server) or [ArcGIS Online](#arcgis-online).

- [Product](https://geoserver.org)

#### Apollo IWS

A self-hosted, proprietary geospatial server for serving imagery datasets.

Used to serve on-premise, unrestricted, imagery data for use in applications and GIS clients via OGC and other 
proprietary protocols.

- [Product](https://hexagon.com/products/erdas-apollo)

#### Apache HTTP Server

A self-hosted, open-source web server.

Used to provide access to some restricted and unrestricted on-premise spatial data not deposited with the UK Polar Data
Centre. Access to restricted data is controlled via basic authentication using either a `.htaccess` file or [LDAP](#ldap).

- [Product](https://httpd.apache.org)

#### Ramadda

A self-hosted, open-source data access server.

Used by the UK Polar Data Centre for serving unrestricted on-premise spatial and non-spatial datasets.

- [Product](https://github.com/geodesystems/ramadda)

### Data discovery

Systems used to find data and services.

#### ArcGIS Portal

A self-hosted, proprietary content management and administration application deployed as part of ArcGIS Enterprise. 

Used to manage on-premise, restricted and unrestricted spatial data, either directly uploaded or from a federated
[ArcGIS Server](#arcgis-server), for use in [ArcGIS Online](#arcgis-online).

> [!NOTE]
> Access to ArcGIS Portal is restricted to administrators only. [ArcGIS Online](#arcgis-online) is used to access all
> content via a collaboration.

- [Product](https://enterprise.arcgis.com/en/portal/)

#### BAS Data Catalogue

A cloud hosted, open source and internally developed website for discovering data, products, services and other 
resources produced, managed or held by BAS - https://data.bas.ac.uk/collections/magic.

Uses a Python static-site generator for ISO 19115 based metadata records stored in [GitLab](#bas-gitlab), linking to
[Data Access Systems](#data-access), focused [Data Portals](#data-portals-web-maps-etc) or other external resources.

> [!IMPORTANT]
> This catalogue is replacing the existing DMS catalogue on the same `data.bas.ac.uk` domain.

- [Product](https://github.com/antarctica/lantern)

#### Data portals, web maps, etc.

Websites, interactive maps and applications to visualise, discover and analyse geospatial data for specific tasks,
projects or user communities.

Interactive maps and simple applications are typically built using [ArcGIS Online](#arcgis-online). More complex 
solutions use JavaScript frameworks (for example, React and the ArcGIS SDK). Other solutions include pre-configured 
desktop GIS projects for remote or disconnected environments.

These solutions use services from [Data access systems](#data-access-systems), external providers and non-geospatial 
data.

Examples:

- https://www.icelogistics.info
- https://polarview.aq
- https://siis.sda.bas.ac.uk 🛡️
- https://opsgis.web.bas.ac.uk/opsgis 🛡️
- https://add.scar.org

### Data analysis systems

Systems used to perform analysis on data.

#### GIS Clients

Desktop and specialised GIS clients used for analysis of BAS and external resources. See [Desktop GIS](#desktop-gis).

These analysis products may themselves be stored and served as resources themselves.

#### Web maps, data portals, etc.

[Data portals, web maps and applications](#data-portals-web-maps-and-applications) with analysis functions 
(route planning for example).

### Platforms

Software used across all or most component categories (i.e. storing, processing, accessing, discovering and analysing 
geospatial data).

#### ArcGIS Online

A proprietary cloud (SaaS) offering of the ArcGIS system (with similar functionality to ArcGIS Enterprise [Server]
(#arcgis-server) and [Portal](#arcgis-portal)).

Used to serve on-premise, restricted and unrestricted spatial data for use in [ArcGIS Online](#arcgis-online) or 
other applications and GIS clients via OGC and ArcGIS-specific protocols.

Used to serve spatial data and create web maps, 3D scenes and applications as items within a 
[BAS organisation](https://bas.maps.arcgis.com).

Items may be restricted and unrestricted with optional group-based sharing. 

> [!TIP]
> Some unrestricted content is included in the ArcGIS Living Atlas of the World, and some of this in the Esri
> Community Maps Program, as part of their default base maps.

- [Product](https://www.arcgis.com)

#### Microsoft 365

A proprietary cloud (SaaS) business collaboration platform. including data storage (SharePoint/OneDrive) and workflow automation 
(Power Automate).

- [Product](https://support.microsoft.com/en-us/sharepoint)

## Supporting

### Infrastructure

Systems used to run compute resources and associated services.

#### vSphere

A self-hosted, proprietary virtual machine management platform.

Used to run Windows and Linux VMs underpinning on-premise components (for example, workstations, GitLab, PostgreSQL
and ArcGIS Server).

- [Product](https://www.vmware.com/products/cloud-infrastructure/vsphere)

#### AWS

A general-purpose public cloud platform (IaaS/PaaS/SaaS).

Used primarily for static web hosting (S3, CloudFront, Route53, ACM).

- [Product](https://aws.amazon.com)

#### Azure

A general-purpose public cloud platform (IaaS/PaaS/SaaS).

Used primarily for identity management via [Entra](#entra) and for prototyping integrations within Microsoft 365.

- [Product](https://azure.microsoft.com/en-gb)

### Identity providers

Systems used to authenticate and authorise users and applications.

#### Entra ID

A proprietary cloud (SaaS) identity provider (IdP) within [Azure](#azure).

Contains users and other principals (for example, application registrations), organised into groups, with support for
OAuth/SAML protocols and other identity related features.

Used to control which users and applications can access which resources, and permissions within them. Resources include 
Microsoft services, internally developed applications and other components such as [GitLab](#gitlab).

- [Product](https://www.microsoft.com/en-gb/security/business/identity-access/microsoft-entra-id)

#### LDAP

A self-hosted, open-source, Lightweight Directory Access Protocol (LDAP) directory.

Contains users and principals organised into groups. 

Used to authenticate and authorise users in some components such as [PostgreSQL](#postgresql-database).

- [Product](https://ldap.com)

### Deployment tools

Systems used to provision infrastructure, build/package/deploy applications and configure services.

#### GitLab (CD)

A self-hosted, open-core, Continuous Integration and Deployment (CI/CD) platform within [GitLab](#gitlab).

Used to build, lint, scan, test and deploy most internally developed applications using pipelines.

Pipelines run container based jobs, which trigger deployments via [Ansible](#ansible). Packages are published
within GitLab, or to public registries (e.g. PyPI, NPM).

- [Product](https://docs.gitlab.com/topics/build_your_application/)

#### Ansible

A self-hosted, open-source, Python provisioning and configuration tool.

Used to deploy internally developed applications and some other components such as [GitLab](#gitlab) using playbooks.

Playbooks run idempotent tasks against servers, which may include reading secrets from [1Password](#1password).

- [Product](https://docs.ansible.com)

### Monitoring tools

Systems used to detect issues with applications or collect metrics on their operation and/or performance.

#### Sentry

An open-source cloud (SaaS) error and performance monitoring tool.

Used for error monitoring, performance analysis, log aggregation, uptime monitoring and scheduled task checks of
internally developed applications and other components such as [GitLab](#gitlab).

- [Product](https://sentry.io/)

#### Nagios

A self-hosted, open-source, infrastructure monitoring tool.

Used to monitor URL endpoints, HTTPS certificate expiry and log file changes. Overlaps with Sentry in some respects
but has useful alerting behaviours.

- [Product](https://www.nagios.org)

#### Plausible

An open-source cloud (SaaS) website analytics tool.

Used as a privacy respecting alternative to Google Analytics in internally developed applications.

- [Product](https://plausible.io/)

### Development tools

Systems used to support and manage software development generally.

#### GitLab

A self-hosted, open-core, platform for developing internal applications and managing non-software projects.

Used for source code management, CI/CD, package and container registries, releases, issues and wiki's.

Default knowledge management tool, including for non-software projects (via issues and wiki's).

Restricted to BAS staff and a limited number of external collaborators.

- [Product](https://about.gitlab.com)

#### GitHub

A proprietary cloud (SaaS) platform for releasing open-source internally developed applications publicly.

Used to mirror projects from GitLab to GitHub within [BAS organisation](https://github.com/antarctica).

> [!NOTE]
> Unfortunately this mirroring does not include issues.

- [Product](https://github.com)

### Networking tools

Systems used to manage application endpoints and access.

#### HAProxy

A self-hosted, open-core, load balancer and proxy.

Used as a reverse proxy to decouple user-facing endpoints from the underlying infrastructure that provides them.

For example, a request for a service at `example.data.bas.ac.uk` may be routed to one or more internal backend services. 

- [Product](https://www.haproxy.org)

#### Cloudflare

A networking and application security focused cloud platform (IaaS/PaaS/SaaS).

Used for bot detection for some public facing applications using 
[Turnstile](https://developers.cloudflare.com/turnstile/).

- [Product](https://www.cloudflare.com/en-gb/)

### Security tools

Systems used for managing passwords and other secrets.

#### 1Password

A proprietary cloud (SaaS) passwords and secrets management tool.

Used for personal and team-wide shared credentials, server/API keys, documents and other secrets.

Includes developer features such as a CLI, SSH agent integration, `.env` templating and service accounts for 
automated deployments.

- [Product](https://1password.com)
