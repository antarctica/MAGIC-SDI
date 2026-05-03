# MAGIC SDI - Components

## Core

### Data storage

Systems used to store data at rest, typically for long timescales.

Used directly by [Data Processing](#data-processing) and [Data Access](#data-access) components, and indirectly by other
components (e.g. for configuration data).

#### SAN

Storage Area Network (SAN) - network accessible file storage.

Used to store a wide range of geospatial and non-geospatial data, typically for long periods, including as an archive. 
Also used to host application data and configuration where this is file based.

Default file storage solution for Unix based components.

#### Postgres database

Relational database with geospatial support via PostGIS extension.

Used to store a wide range of geospatial and non-geospatial data, typically for long periods, including as an archive. 
Also used to host application data and configuration where this is database based.

Default database solution.

- [Product](https://www.postgresql.org)

#### Oracle database

Relational database. Limited to use via data access system such as [GeoServer](#geoserver) or 
[ArcGIS Server](#arcgis-server).

Used to store a mainly scientific data (both geospatial and non-geospatial), typically for long periods. Also used to 
host application data and configuration where this is Oracle based.

> [!IMPORTANT]
> Must not be used within MAGIC. Supported to support other teams (primarily PDC).

- [Product](https://www.oracle.com/uk/database/)

### Data processing

Systems used to transform data for other purposes.

Use [Data Storage](#data-storage) components and/or external data sources to generate output back to data storage.

Includes internally hosted components and external processing services/platforms. 

#### Data pipelines

Scripts, tools and workflows used to run a pre-defined set of tasks automatically and regularly to process information 
on a recurring basis. 

Steps may include data acquisition, standardisation and management (storage, rolling retention, etc.).

Pipelines may run on a fixed schedule and/or due to a trigger event.

Typically written in Python or Bash/shell using libraries such as GDAL.

#### Processing scripts

Scripts, tools and workflows used to run ad-hoc tasks, or set of tasks, either once or irregularly.

Typically written in Python or Bash/shell using libraries such as GDAL. Tasks vary in complexity and novelty.

May be run from central or local compute. depending on size/complexity/maturity.

#### Desktop GIS

Software such as [ArcGIS Pro](https://www.esri.com/en-us/arcgis/products/arcgis-pro/overview), [QGIS](https://qgis.org),
and more specialist software for creating, processing and analysing data interactively.

Used process a range of internal and external data into outputs (including maps, standalone layers and other data).

#### Processing platforms

...

### Data access

Systems used to serve data from [Data Storage](#data-storage) components.

#### ArcGIS Server

Proprietary geospatial services server, supporting OGC and ArcGIS specific protocols for accessing and/or updating 
spatial data.

Deployed on-premise as part of ArcGIS Enterprise for on-premise data sources only. Uses CPU core based licencing.

Hosted layers can be used in [ArcGIS Online](#arcgis-online) either directly as services, or as managed content items 
via a collaboration with a federated [ArcGIS Portal](#arcgis-portal).

> [!NOTE]
> ArcGIS Server is replacing [GeoServer](#geoserver).

- [Product](https://enterprise.arcgis.com/en/server/)

#### GeoServer

Open-source geospatial services server, supporting OGC protocols for accessing and/or updating spatial data.

Deployed on-premise for accessing on-premise data sources.

> [!IMPORTANT]
> GeoServer is being replaced by [ArcGIS Server](#arcgis-server) and must not be used for new use cases.

- [Product](https://enterprise.arcgis.com/en/server/)

#### Apollo IWS

Proprietary geospatial services server, specialising in serving imagery. Supports OGC and proprietary protocols for 
accessing spatial data.

Deployed on-premise for accessing on-premise data sources. Uses CPU core based licencing.

Single instance, operated by MAGIC.

- [Product](https://hexagon.com/products/erdas-apollo)

#### Apache HTTP Server

General purpose web server, with optional directory listings and authentication/authorisation.

Used to provide access to some datasets not deposited with the UK Polar Data Centre.

Some instances use basic authentication via a `.htaccess` file, or LDAP.

- [Product](https://httpd.apache.org)

#### PDC Ramadda

Software used by the UK Polar Data Centre for accessing datasets. 

- [Product](https://github.com/geodesystems/ramadda)

### Data discovery

Systems used to find data and services.

#### ArcGIS Portal

Collaboration and management layer for ArcGIS Enterprise via Restful APIs through ArcGIS Pro and a web interface.

Deployed on-premise as part of ArcGIS Enterprise for on-premise data sources only. Uses user based licencing.

Hosted layers can be used in [ArcGIS Online](#arcgis-online) as managed content items via a collaboration with a 
federated [ArcGIS Server Site](#arcgis-server).

> [!NOTE] 
> ArcGIS Portal is used as a management layer only. [ArcGIS Online](#arcgis-online) should be used to access content.

- [Product](https://enterprise.arcgis.com/en/portal/)

#### BAS Data Catalogue

A [website](https://data.bas.ac.uk/collections/magic) for discovering data, products, services and other resources 
produced, managed or held by MAGIC and BAS more widely.

Implemented using an internally developed Python static site generator for ISO 19115 metadata records.

Uses [GitLab](#bas-gitlab) as a record store and links to [Data access systems](#data-access-systems) and/or more 
focused [Data portals](#data-portals-web-maps-etc) for specific resources (such as aerial photography) as relevant.

- [Product](https://github.com/antarctica/lantern)

#### Data portals, web maps, etc.

A range of websites, applications, interactive maps and other solutions to visualise, discover and/or analyse 
geospatial data for a particular task, project and/or user community.

Solutions range in complexity based on need, capacity and priority.

Interactive web maps and simple web applications are typically built using [ArcGIS Online](#arcgis-online). More 
complex applications are typically built using a JavaScript (React and the ArcGIS SDK). Other solutions include 
pre-configured desktop GIS projects for use in remote/disconnected environments.

Solutions use services from [Data access systems](#data-access-systems) and external or non-geospatial data.

Some solutions include authentication/authorisation to limit access to restricted information.

Some examples:

- https://www.icelogistics.info
- https://polarview.aq
- https://siis.sda.bas.ac.uk 🛡️
- https://opsgis.web.bas.ac.uk/opsgis 🛡️
- https://add.scar.org

### Data analysis systems

Systems used perform analysis tasks on data.

#### GIS Clients

Used across MAGIC for various analysis tasks using both BAS and non-BAS data.

See [Desktop GIS](#desktop-gis).

#### Web maps, data portals,  etc.

Some applications include analysis functions, such as route planning.

See [Data portals, web maps, etc](#web-maps-data-portals-etc).

## Platforms

Software used across all/most component categories (i.e. storing, processing, accessing, discovering and analysing data).

### ArcGIS Online

A cloud (SAAS) version of the ArcGIS system (including broadly similar functionality to ArcGIS Enterprise 
([Server][#arcgis-server] and [Portal](#arcgis-portal))).

Used to host geospatial content, create web maps and 3D scenes, and using applications in a 
[BAS Organisation](https://bas.maps.arcgis.com).

Supports restricted and unrestricted content, with broad and group based sharing permissions (managed manually). 

Some unrestricted content is shared in the ArcGIS Living Atlas of the World. Some of this is part of the ArcGIS 
Community Maps programme.

- [Product](https://www.arcgis.com/index.html)

### Microsoft 365

A cloud (SAAS) business collaboration platform. Performs multiple functions, of which data storage (via 
SharePoint/OneDrive), and workflow automation (via Power Automate) are most relevant to the SDI.

SharePoint/OneDrive stores primarily restricted business information, some of which may be geospatial. Acts as the 
backing store for other Microsoft services, including Teams and Office. Supports complex permissions (managed manually 
and via [Entra ID](#entra-id)).

Power Automate is a low-code process automation tool, where connectors and actions are assembled into 'flows'. These
can include conditional logic, integration with Microsoft tools and generic HTTP request/responses. Can run based on a
trigger event or on a schedule.

- [Product](https://support.microsoft.com/en-us/sharepoint)

## Supporting

### Infrastructure

Systems used to run compute resources and associated services.

#### vSphere

A self hosted virtual machine management platform.

Used to run Windows and Linux VMs within BAS underpinning other on-premise components (including central workstations,
GitLab, Postgres, ArcGIS Server, etc.).

- [Product](https://www.vmware.com/products/cloud-infrastructure/vsphere)

#### AWS

A general purpose, public, cloud platform (PAAS).

Used primarily for static web hosting using AWS S3, CloudFront, Route53 and ACM (for automatic HTTPS certificates).

- [Product](https://aws.amazon.com)

#### Azure

A general purpose, public, cloud platform (PAAS).

Used primarily for identity management via [Entra](#entra), and for prototyping integrations with Microsoft 365. 

- [Product](https://azure.microsoft.com/en-gb)

### Identity providers

Systems used to authenticate and/or authorise users and other systems to access resources. 

#### Entra ID

A cloud (SAAS) identity provider (IdP) within [Azure](#azure), enabling Single Sign On (SSO).

Contains users and other principles (such as applications registrations), organised into groups, with support for
OAuth and other identity specific protocols.

Used to control which users and applications can access other applications, and the information or functions within
these (for example, whether a user is a member of MAGIC and should have administrative permissions).

Includes first party (Microsoft) applications within [Azure](#azure) and [Microsoft 365](#microsoft-365) and third 
party applications developed internally.

- [Product](https://www.microsoft.com/en-gb/security/business/identity-access/microsoft-entra-id)

#### LDAP

A self-hosted (Lightweight Directory Access Protocol) directory, containing users/principles organised into groups.

Used for authenticating and authorising users to on-premise applications and other infrastructure 
(such as [Postgres](#postgres-database)).

- [Product](https://ldap.com)

### Deployment tools

Systems used to provision infrastructure, build/package/deploy applications and configure services.

#### GitLab (CD)

Continuous integration (CI) and deployment (CD) tool built into [GitLab](#gitlab).

Used to test, build and/or deploy most MAGIC applications, typically automatically based on tagged releases.

Uses YAML based configuration to run jobs run within Docker containers, organised into stages within a pipeline.

Pipelines typically build application packages and publish to language specific registries (PyPi, NPM, etc.) or to an
internal package registry hosted within GitLab.

Some pipelines then trigger deployments via [Ansible](#ansible) and/or access secrets from [1Password](#1password).

- [Product](https://docs.gitlab.com/topics/build_your_application/)

#### Ansible

Python based Infrastructure and application provisioning tool.

Used via a centralised infrastructure project shared with other projects to deploy MAGIC applications.

Uses YAML based configuration to run tasks, organised into playbooks and roles, against a set of servers.

Tasks can include conditional logic and are intended to be idempotent for repeatable deployments. Tasks can read 
secret values from [1Password](#1password).

- [Product](https://docs.ansible.com)

### Monitoring tools

Systems used to detect issues with applications or collect metrics on their operation and/or performance.

#### Sentry

A cloud (SAAS) application error and performance monitoring tool.

Used for error monitoring, performance analysis, uptime and scheduled task checks, and log aggregation.

In the process of being used across MAGIC applications for consistent error tracking and monitoring.

- [Product](https://sentry.io/)

#### Nagios

A self-hosted infrastructure monitoring tool.

Used to monitor URL endpoints, HTTPS certificate expiry and when log files were last updated. 

Traditional monitoring tool used within BAS. Partially overlaps with Sentry (for URL and cron monitors) but use 
different and useful implementations (e.g. alerting behaviour).

- [Product](https://www.nagios.org)

#### Plausible

A cloud (SAAS) privacy focused website analytics tool.

In the process of being used across MAGIC websites and web applications for consistent and comparable metrics.

- [Product](https://plausible.io/)

### Development tools

Systems used to support and manage software development generally.

#### GitLab

A self-hosted software development platform for (internal) code discovery, source control and project management.

Primary knowledge management system within MAGIC. Used to manage both software and non-software projects (via issues).

For software projects, used for source control, packages and containers, CI/CD, issues, releases and other tasks.

- [Product](https://about.gitlab.com)

#### BAS GitHub

A cloud (SAAS) software development platform for code discovery, source control and project management.

Used to host open source projects and information in a [BAS Organisation](https://github.com/antarctica).

> [!NOTE]
> Most projects use automatic mirroring from GitLab to GitHub. Unfortunately this does not include access to issues.

- [Product](https://github.com)

### Networking tools

Systems used to manage application endpoints and access.

#### HAProxy

General purpose load balancer and proxy software.

Typically used as a reverse proxy to decouple user-facing endpoints to applications and services from the underlying 
infrastructure that provide them.

- [Product](https://www.haproxy.org)

#### Cloudflare

A networking and application security focused public cloud platform (PAAS).

Used for detecting bot traffic (via [Turnstile](https://developers.cloudflare.com/turnstile/)) within some applications.

- [Product](https://www.cloudflare.com/en-gb/)

### Security tools

Systems used for managing passwords and other secrets.

#### 1Password

Passwords and secrets manager.

Used for personal and shared logins, database/server/API credentials, documents and other information.

Includes developer features such as a CLI, SSH agent integration, `.env` file templating and service accounts for
continuous deployment.

- [Product](https://1password.com)
