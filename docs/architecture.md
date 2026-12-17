# Citrix Virtual Desktops Integration with Azure Windows PCs

> **Project case study:** Comcast — Citrix desktop integration with Windows PCs hosted in Azure  
> **Document type:** End-user computing architecture and integration workflow  
> **Status:** Reference architecture / portfolio case study  
>
> **Important architecture assumption:** “Integrating Citrix desktops into Windows PCs in Azure” can describe more than one design. This document covers a common enterprise pattern: Azure-hosted Windows virtual machines provide the desktop/session infrastructure, Citrix Virtual Apps and Desktops (CVAD) or Citrix DaaS brokers access, and users connect through Citrix Workspace. It also documents the alternative where an Azure Windows PC is only the endpoint used to launch an existing Citrix desktop. Confirm which pattern matches the actual Comcast project before publishing it as project history.

## 1. Executive summary

The solution integrates Citrix virtual desktop services with Windows desktop infrastructure hosted in Microsoft Azure. The objective is to provide secure, centrally managed desktop access while using Azure for compute, networking, storage, identity integration, and operational services.

A Citrix environment normally separates the **control plane** (brokering, policy, catalog and delivery-group management) from the **resource plane** (Windows machines running Citrix Virtual Delivery Agent, or VDA, and hosting user sessions). Depending on the Citrix deployment model, the control plane may be customer-managed or delivered as Citrix Cloud / Citrix DaaS.

The architecture must define whether users connect from physical Windows PCs to Citrix-hosted desktops, or whether Azure-hosted Windows PCs themselves launch a Citrix desktop. Those are related but different topologies.

## 2. Architecture patterns

### Pattern A — Azure-hosted Citrix desktops (common VDI design)

- Azure virtual machines run supported Windows client or Windows Server multi-session operating systems.
- Citrix VDA is installed on the machines.
- Machines are organized into machine catalogs and delivery groups.
- Citrix control plane brokers user sessions and applies policies.
- User devices run Citrix Workspace app and connect through the approved Citrix access path.
- User profiles and user data are stored on approved profile/file services, often using FSLogix profile containers or a Citrix-supported profile solution.

### Pattern B — Azure Windows PC as a Citrix access endpoint

- A Windows 10/11 Azure-hosted PC or Cloud PC is the user’s working desktop.
- Citrix Workspace app is installed and configured on that Windows endpoint.
- The user signs in and launches a separately hosted Citrix desktop or published application.
- The Citrix desktop resource may be on-premises, in Azure, or in another supported cloud.
- This is an endpoint integration design, not necessarily a migration of Citrix VDA workloads into Azure.

Do not combine the two patterns into one diagram unless the real solution used both.

## 3. Reference architecture — Pattern A

```mermaid
flowchart TB
    U["Users"]
    EP["Windows endpoint / Citrix Workspace app"]
    ID["Microsoft Entra ID / identity provider + MFA"]
    GW["Citrix Gateway / approved access service"]
    CP["Citrix Cloud / CVAD control plane"]
    subgraph AZ["Azure resource plane"]
      subgraph NET["Hub-spoke network"]
        FW["Firewall / NSGs / routing / DNS"]
        subgraph DESK["Desktop workload subnet"]
          MC["Machine catalog"]
          DG["Delivery group"]
          VDA1["Azure Windows VM with Citrix VDA"]
          VDA2["Azure Windows VM with Citrix VDA"]
          MC --> VDA1
          MC --> VDA2
          DG --> MC
        end
        PROF["Profile and user data service\nFSLogix / supported profile solution"]
        MON["Azure Monitor / Log Analytics"]
      end
      ST["Azure image / compute / managed disks"]
    end
    U --> EP
    EP --> ID
    EP --> GW
    GW --> CP
    CP --> DG
    VDA1 --> PROF
    VDA2 --> PROF
    VDA1 --> MON
    VDA2 --> MON
    ST --> VDA1
    ST --> VDA2
    FW --> DESK
```

### Component responsibilities

| Component | Responsibility |
|---|---|
| User endpoint | Physical Windows PC, thin client, or approved Azure-hosted Windows endpoint |
| Citrix Workspace app | User-facing client for authentication, resource enumeration, and desktop/app launch |
| Identity provider | User authentication, conditional access, MFA, and group membership |
| Citrix Gateway / access layer | Secure external or internal access according to the chosen Citrix design |
| Citrix control plane | Authentication integration, brokering, policies, catalogs, delivery groups, and session lifecycle |
| Citrix VDA | Agent installed on each session host / desktop VM; communicates with the broker and enables HDX sessions |
| Machine catalog | Defines the machine type, provisioning method, and desktop VM collection |
| Delivery group | Assigns desktops or published applications to authorized users/groups |
| Azure compute | Runs the Windows VDA machines |
| Profile service | Preserves user profile and settings across sessions; design must account for profile locking, sizing, and availability |
| Network | Provides DNS, routing, access to domain controllers, profile storage, application backends, and Citrix services |
| Monitoring | Tracks VM health, session availability, resource utilization, and service health |

**Version and support note:** Citrix product names, licensing, control-plane options, supported Windows versions, Azure provisioning methods, and network requirements vary by release. Validate the current Citrix and Microsoft support matrices before implementing.

## 4. End-to-end user connection workflow

```mermaid
sequenceDiagram
    participant U as User
    participant W as Citrix Workspace
    participant I as Identity provider
    participant C as Citrix control plane
    participant V as Azure VM with VDA
    participant P as Profile service
    U->>W: Open Workspace and sign in
    W->>I: Authenticate user / MFA
    I-->>W: Authentication result and claims
    W->>C: Request available desktops/apps
    C-->>W: Enumerate authorized resources
    U->>W: Launch assigned desktop
    W->>C: Request session launch
    C->>V: Broker session to an available VDA
    V->>P: Attach or load user profile
    V-->>W: Establish HDX session
    W-->>U: Display desktop session
```

The exact authentication redirects, Gateway involvement, STA use, and HDX connection path depend on the selected Citrix architecture. Use the vendor's current reference design rather than assuming every deployment follows an identical packet flow.

## 5. Azure infrastructure architecture

### Network

A typical design uses a hub-and-spoke topology or an approved enterprise network topology:

- **Hub:** shared connectivity, firewall, DNS forwarding, and approved shared services.
- **Desktop spoke:** VDA session-host subnets and supporting services.
- **Management access:** restricted administrative path using approved jump-host, Bastion, or privileged access tooling.
- **Connectivity:** ExpressRoute or VPN to on-premises services where required.
- **DNS:** resolution for Active Directory domains, Citrix components, profile storage, and application services.
- **Security:** NSGs and firewall rules allow only documented required flows. Do not expose RDP or management interfaces publicly.

Create a port and flow matrix from the exact Citrix version and topology. Avoid copying generic port lists without validating the deployment.

### Identity and access

- Integrate with the organization's approved Active Directory / Microsoft Entra ID identity design.
- Define user groups and entitlement mapping to Citrix delivery groups.
- Enforce MFA and conditional access where supported by the chosen access path.
- Use separate standard-user and administrative accounts.
- Restrict Citrix administrator roles with least privilege.
- Define join method, computer-account lifecycle, domain-controller reachability, and service-account ownership.

### Desktop image and provisioning

1. Define a standard Windows image and supported OS edition.
2. Apply enterprise security baseline, endpoint protection, certificates, required applications, and Windows updates.
3. Install and configure the supported Citrix VDA version.
4. Validate VDA registration and communication with the Citrix broker/control plane.
5. Use an approved image lifecycle: build, test, version, publish, roll out, monitor, and roll back.
6. Provision desktops using the supported Citrix/Azure method for the selected release.
7. Separate non-persistent pooled desktops from persistent desktops because storage, profile, and lifecycle requirements differ.

### User profiles and data

- Select FSLogix Profile Containers or another Citrix-supported profile technology based on the actual design.
- Place profile storage on a supported, appropriately sized, resilient file service.
- Design permissions, profile exclusions, capacity, backup, and restore.
- Test concurrent sign-in, profile attach/detach, application settings, and profile recovery.
- Keep user data in approved storage locations rather than relying on the temporary OS disk of a non-persistent desktop.

## 6. Integration workflows

### A. Build and publish a Windows desktop image

```mermaid
flowchart TD
    A["Approved base Windows image"] --> B["Apply OS updates and security baseline"]
    B --> C["Install endpoint security and management agents"]
    C --> D["Install required enterprise applications"]
    D --> E["Install supported Citrix VDA"]
    E --> F["Configure domain / identity and machine settings"]
    F --> G["Run image validation and security tests"]
    G --> H{"Approval passed?"}
    H -- "No" --> I["Fix issues and rebuild"]
    I --> B
    H -- "Yes" --> J["Publish image / provision catalog machines"]
    J --> K["Register VDA and validate broker communication"]
```

### B. Onboard a desktop machine to Citrix

1. Create or update the Azure VM / machine image using the approved provisioning method.
2. Confirm subnet, DNS, routing, domain connectivity, and required Citrix service reachability.
3. Install the compatible Citrix VDA and complete required configuration.
4. Confirm the VDA registers successfully with the correct Citrix site or Cloud Connector / control-plane design.
5. Add the machine to the correct machine catalog.
6. Assign it through a delivery group to the correct user or directory group.
7. Validate that the user can enumerate and launch the desktop.
8. Confirm profile loading, application access, printing/peripheral behavior, and session performance.

### C. User access from a Windows PC

1. Deploy Citrix Workspace app to the Windows PC using the organization's endpoint-management platform (for example, Intune, Configuration Manager, or another approved tool).
2. Configure the correct Workspace discovery / store / account URL and certificate trust.
3. Apply version controls, update rings, and required Workspace policies.
4. User authenticates through the approved identity flow and MFA.
5. Workspace enumerates entitled desktops and applications.
6. User launches the resource; the Citrix broker selects a suitable VDA.
7. The HDX session opens and the profile service attaches the user's profile.
8. Session policies control clipboard, drive mapping, printing, USB, and other peripherals.

### D. Endpoint deployment integration

| Stage | Endpoint management workflow | Validation |
|---|---|---|
| Package | Obtain the approved Citrix Workspace installer and deployment switches | Installer signature, version, and source verified |
| Pilot | Deploy to a small IT / business pilot group | Install, upgrade, launch, and authentication tests |
| Policy | Apply approved Workspace settings and access URL | Correct store/account and security controls |
| Rollout | Deploy in phased rings | Success/failure rate and help-desk tickets monitored |
| Update | Maintain supported versions and controlled update policy | Compatibility and rollback tested |
| Support | Publish user guidance and troubleshooting runbook | Service desk can diagnose common failures |

## 7. Security, performance, and resilience

### Security

- Enforce MFA and least-privilege administration.
- Use approved network segmentation and restrict management access.
- Validate TLS certificates and secure communication paths.
- Apply Windows hardening, endpoint detection, vulnerability management, and patching.
- Control clipboard, drive mapping, printing, USB, and local-device redirection according to data classification.
- Protect profile storage with access controls, encryption, backup, and audit logging.
- Store secrets in an approved vault; never commit credentials, tokens, private keys, or connection strings to GitHub.

### Performance and capacity

Measure and tune based on concurrent users and workload profile:

- CPU and memory per session host.
- Storage IOPS, throughput, and latency.
- Profile attach time and profile-container capacity.
- Logon duration and application launch time.
- Network latency, packet loss, and HDX session quality.
- Host density and concurrency during peak hours.

Do not choose VM sizes or user density from generic estimates alone; use pilot measurements and Citrix sizing guidance.

### Resilience

- Define availability requirements for control-plane connectivity, session hosts, profile storage, DNS, and identity.
- Spread workloads across appropriate availability constructs where supported.
- Maintain image versions and a tested rollback procedure.
- Back up profile data and critical configuration according to policy.
- Define what happens to active sessions during host, zone, or service failures.
- Test recovery and user reconnection rather than relying only on infrastructure status.

## 8. Monitoring and support model

| Area | What to monitor | Example evidence |
|---|---|---|
| Azure VM | Availability, CPU, memory, disk, network | Azure Monitor metrics and alerts |
| Citrix brokering | VDA registration, machine state, launch failures | Citrix Director / Citrix monitoring views, depending on product |
| User experience | Logon duration, session latency, HDX quality | Citrix session analytics and service-desk reports |
| Profiles | Attach failures, profile size, storage latency | FSLogix logs / profile-service telemetry |
| Identity | Authentication failures, MFA and conditional-access results | Identity sign-in logs |
| Network | DNS, routing, packet loss, firewall denies | Network monitoring and firewall logs |
| Endpoint | Workspace installation/version, crash and policy status | Intune / Configuration Manager or enterprise endpoint tool |

### Troubleshooting sequence

1. Determine whether the issue affects one user, one endpoint, one desktop, one delivery group, or all users.
2. Verify user entitlement and identity/MFA result.
3. Check Workspace app version and configured account/store.
4. Check VDA machine state and broker registration.
5. Check DNS, routes, firewall denies, and control-plane reachability.
6. Check profile attach logs and profile-storage access.
7. Check VM resource saturation and session metrics.
8. Check application-specific dependencies.
9. Record findings, remediation, and user confirmation in the ITSM incident.

## 9. Documentation and tooling set

| Activity | Example tool / artifact | Evidence to retain |
|---|---|---|
| Architecture | diagrams.net, Visio, Mermaid | Control-plane and resource-plane diagrams |
| Azure infrastructure | Azure portal, Azure CLI, Terraform / Bicep where used | Resource inventory and reviewed configuration |
| Citrix administration | Citrix Studio / Citrix Cloud console, Director or current monitoring tools | Catalog, delivery-group, VDA and session evidence |
| Endpoint deployment | Microsoft Intune, Configuration Manager, software distribution tooling | Workspace package, deployment rings and compliance |
| Identity | Active Directory, Microsoft Entra ID, MFA / conditional access | Group mapping and authentication test |
| Profiles | FSLogix tooling / supported Citrix profile solution | Profile design, storage permissions and test results |
| Network | IPAM, DNS, firewall management, packet diagnostics | Port/flow matrix and connectivity test |
| ITSM | ServiceNow or enterprise service desk | Incidents, changes, approvals and knowledge articles |
| Operations | Azure Monitor, Log Analytics, Citrix monitoring | Dashboards, alerts and support runbooks |
| Documentation | GitHub Markdown, Wiki, SharePoint / Confluence | Version-controlled architecture and procedures |

These are representative tools. Keep only the tools that were actually used or that you can confidently explain.

## 10. Test plan and acceptance criteria

| Test area | Test | Expected result |
|---|---|---|
| Authentication | Sign in with an authorized test user and complete MFA | User authenticates successfully |
| Entitlement | Check desktop/app enumeration for authorized and unauthorized users | Only assigned resources are visible |
| VDA | Verify machine registration and availability | VDA is registered and available |
| Launch | Launch desktop from Workspace | Session establishes successfully |
| Profile | Sign in, change a test setting, sign out, sign in again | Profile persists as designed |
| Applications | Launch required business applications | Applications work and reach dependencies |
| Network | Validate DNS and required service paths | Only approved flows are required and successful |
| Peripheral policy | Test clipboard, drive, printer, USB behavior | Behavior matches security policy |
| Performance | Run representative concurrent-user pilot | Meets agreed logon and session targets |
| Recovery | Simulate a supported host/profile failure | Recovery behavior matches runbook |
| Support | Raise a test incident | Service desk can triage using runbook |

## 11. Suggested GitHub repository layout

```text
comcast-citrix-azure-desktop-integration/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── identity-and-access.md
│   ├── network-and-port-matrix.md
│   ├── desktop-image-lifecycle.md
│   ├── workspace-endpoint-deployment.md
│   ├── profile-management.md
│   ├── test-and-acceptance-plan.md
│   └── operations-runbook.md
├── diagrams/
│   ├── azure-citrix-reference-architecture.mmd
│   └── user-session-sequence.mmd
├── templates/
│   ├── desktop-onboarding-checklist.md
│   ├── test-results.csv
│   └── incident-triage.md
└── decisions/
    └── ADR-001-citrix-deployment-pattern.md
```

## 12. Interview explanation

“I worked on an end-user computing integration project involving Citrix desktops and Windows PCs hosted in or connected to Azure. The key architecture areas were the user access path, identity and MFA, Citrix Workspace deployment, Citrix brokering, Windows desktop or session-host configuration, VDA registration, profile handling, and network connectivity. The workflow included preparing the Windows image, deploying the Citrix components, validating machine registration and user entitlements, deploying Workspace to Windows endpoints, and testing end-to-end desktop launch and user experience. I would distinguish whether the Azure Windows PC was the Citrix endpoint or whether the Citrix VDA desktops themselves were hosted in Azure, because those are different deployment patterns.”

## 13. References

- Citrix product documentation: https://docs.citrix.com/
- Citrix DaaS documentation: https://docs.citrix.com/en-us/citrix-daas/
- Citrix Virtual Apps and Desktops documentation: https://docs.citrix.com/en-us/citrix-virtual-apps-desktops/
- Citrix Workspace app for Windows: https://docs.citrix.com/en-us/citrix-workspace-app-for-windows/
- Microsoft Learn — Azure Virtual Desktop (for comparison; not a substitute for Citrix): https://learn.microsoft.com/azure/virtual-desktop/
- Microsoft Learn — FSLogix: https://learn.microsoft.com/fslogix/

Confirm current Citrix documentation for your exact product, release, licensing, and Azure integration method.
