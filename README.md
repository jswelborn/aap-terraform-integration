# aap-terraform-integration

This repository contains integration and event-driven automation for **HCP Terraform** and **Red Hat Ansible Automation Platform (AAP)**.

The repository provides the automation layer that receives events from external platforms, determines the appropriate action, and launches the corresponding Ansible playbooks or AAP workflows.

> **Note:** The repository is currently named `aap-terraform-integration`, but its scope is expanding beyond Terraform integrations. The repository will eventually be renamed to `aap-integration`.

## Architecture

### HCP Terraform

```text
HCP Terraform
      ↓
Run Task / Webhook
      ↓
AAP Event-Driven Ansible
      ↓
Terraform Rulebook
      ↓
Post-Apply Automation
      ↓
AAP Job Templates / Workflows
      ↓
AWS / Azure
```

Terraform automation determines what infrastructure changed and routes the request to the appropriate AAP workflow or playbook.

### Datadog

```text
Datadog Monitor
      ↓
Datadog Webhook
      ↓
AAP Event Stream
      ↓
Datadog Rulebook
      ↓
AAP Job Template
      ↓
Ansible Remediation Playbook
      ↓
Target Server
```

Datadog automation can respond to infrastructure alerts and launch targeted remediation against the affected server.

## Repository Structure

```text
.
├── README.md
├── collections/
├── playbooks/
│   ├── actions/
│   │   ├── linux/
│   │   ├── windows/
│   │   └── windows_disk_space.yaml
│   ├── aws_terraform_cloud_post_apply.yaml
│   ├── azure_terraform_cloud_post_apply.yaml
│   ├── eda_launch_post_apply.yaml
│   ├── linux_bootstrap_aws_dispatcher.yaml
│   ├── terraform_cloud_post_apply.yaml
│   └── test_workflow_node_credential.yaml
└── rulebooks/
    ├── datadog.yaml
    └── terraform.yaml
```

## Rulebooks

Rulebooks define how external events are received and what automation should be triggered.

| Rulebook | Purpose |
|---|---|
| `rulebooks/terraform.yaml` | Listens for HCP Terraform events and triggers the appropriate post-apply automation. |
| `rulebooks/datadog.yaml` | Listens for Datadog webhook events and evaluates them against automation conditions. |

### Terraform

Terraform events are routed into AAP workflows that determine which infrastructure changed and which cloud-specific automation should run.

### Datadog

The current implementation handles Windows C: drive disk-space alerts for AAP-managed Azure servers and launches the corresponding remediation Job Template.

## Playbooks

### Terraform Integration

The Terraform-related playbooks handle post-apply processing and cloud-specific routing.

| Playbook | Purpose |
|---|---|
| `terraform_cloud_post_apply.yaml` | Processes Terraform plan information, determines resource changes, and routes automation based on cloud provider and operating system. |
| `aws_terraform_cloud_post_apply.yaml` | Handles Terraform post-apply processing for AWS infrastructure. |
| `azure_terraform_cloud_post_apply.yaml` | Handles Terraform post-apply processing for Azure infrastructure. |
| `eda_launch_post_apply.yaml` | Supports launching post-apply automation from Event-Driven Ansible. |
| `linux_bootstrap_aws_dispatcher.yaml` | Routes AWS Linux bootstrap requests based on the target environment and required credentials. |
| `test_workflow_node_credential.yaml` | Supports testing AAP workflow node credential behavior. |

## Server Actions

The `playbooks/actions/` directory contains reusable server-level actions that can be triggered by event-driven automation.

Actions are organized by operating system:

```text
playbooks/actions/
├── linux/
└── windows/
```

Current actions include:

- Windows disk-space remediation
- Additional Linux and Windows actions will be added as automation use cases are developed

Server actions are intended to be reusable by multiple event sources rather than being tightly coupled to a specific integration.

For example:

```text
Datadog
   ↓
datadog.yaml
   ↓
Windows - Disk Space Remediation
   ↓
windows_disk_space.yaml
```

## Terraform Routing

Terraform automation does not directly perform all server configuration.

Instead, Terraform changes are evaluated and routed to the appropriate AAP automation.

```text
HCP Terraform
      ↓
terraform.yaml
      ↓
terraform_cloud_post_apply.yaml
      ↓
Determine:
  - Cloud provider
  - Operating system
  - Resource changes
      ↓
Appropriate AAP workflow
      ↓
Bootstrap / configuration automation
```

This allows the same Terraform integration to support different execution paths for AWS and Azure infrastructure.

AWS Linux provisioning also uses a dispatcher to select the appropriate downstream automation based on the target environment and credentials.

## Datadog Remediation

Datadog can trigger AAP remediation when infrastructure alerts meet defined conditions.

The current Windows disk-space workflow uses Datadog tags and event data to identify eligible servers.

For the initial Azure implementation:

```text
Datadog
      ↓
Composite disk-space alert
      ↓
Datadog Webhook
      ↓
AAP Event Stream
      ↓
datadog.yaml
      ↓
Windows - Disk Space Remediation
      ↓
Azure Inventory
      ↓
Affected Windows host
```

The remediation Job Template receives the affected hostname from the Datadog event and uses it as the AAP job limit, ensuring that the automation targets the server that generated the alert.

The current remediation playbook performs controlled cleanup of the Windows `C:\Temp` directory.

Future remediation capabilities may include:

- Additional cleanup operations
- DISM component cleanup
- Post-remediation verification
- ServiceTeam / SupportTeam escalation when automated remediation cannot resolve the issue

## Design Principles

### Event-Driven Automation

External systems generate events that trigger AAP automation rather than relying on polling or manual intervention.

### Separation of Routing and Execution

Rulebooks determine **when and why** automation should run.

Playbooks determine **what** should happen to the target system.

### Targeted Execution

Automation should be restricted to the system that generated the event whenever possible.

For example, Datadog remediation passes the affected hostname to AAP as the job limit.

### Multi-Cloud Support

Terraform automation currently supports:

- AWS
- Azure

Additional platforms, including vCenter, can be integrated through the same routing model.

### Reusable Server Actions

Common server operations are maintained separately from event-specific integrations so that the same remediation can eventually be triggered by multiple sources.

## Requirements

- Red Hat Ansible Automation Platform
- Event-Driven Ansible enabled
- AAP Event Streams and Rulebook Activations
- HCP Terraform
- HCP Terraform Run Task / webhook integration
- Datadog Webhooks for Datadog-driven automation
- Appropriate AAP Job Templates and Workflow Templates
- Cloud inventories and credentials configured in AAP

## Current Integrations

| Integration | Event Source | AAP Automation |
|---|---|---|
| Terraform | HCP Terraform | Post-apply routing and bootstrap workflows |
| Datadog | Datadog Webhooks | Windows disk-space remediation |

Additional integrations and remediation actions will be added as the platform expands.

## Future Direction

This repository is evolving into a broader **AAP integration and event-driven automation platform**.

Planned capabilities include:

- Additional Windows remediation actions
- Additional Linux remediation actions
- AWS remediation
- Azure remediation
- vCenter remediation
- Dynamic routing based on cloud provider
- Dynamic routing based on operating system
- ServiceTeam / SupportTeam escalation
- Automated remediation verification
- Additional event sources

The long-term goal is to provide a common event-driven automation layer where external systems can trigger standardized, targeted Ansible automation.

## Contributing

1. Create a feature branch.
2. Add or modify the appropriate rulebook or playbook.
3. Test the automation manually where possible.
4. Open a pull request.
5. Ensure required checks pass.
6. Merge into the appropriate branch.

## Ownership

**HTS SRE**

This repository is maintained as part of the Hearst Technology Services SRE automation platform.