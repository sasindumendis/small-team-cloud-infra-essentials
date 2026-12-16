# Cloud Infrastructure Best Practice Essentials for Small Teams

> **Scope:** AWS-first guidance with brief equivalents for Google Cloud and Microsoft Azure. **Last reviewed:** December 2026. Review at least annually.

## TL;DR

- Isolate workloads and stages using separate accounts (AWS), projects (Google Cloud), or subscriptions (Azure). Within an account, use separate VPCs/VNets and deny-by-default controls.
- Provision individual identities with the minimum required privileges. Avoid shared credentials and long-lived access keys. Require phishing-resistant MFA (passkeys or security keys), and prefer short-lived, role-based credentials everywhere.
- Put servers and databases in private subnets by default. Do not expose SSH/RDP publicly. Close unused ports and allow traffic only between intended sources and destinations.
- Harden instances and containers, run them in a stateless and disposable manner when possible, rebuild or patch frequently, and scan and sign container images.
- Protect stored and in-transit data: classify it, encrypt it, keep it private by default, and restrict access to intended services and identities.
- Collect logs centrally, monitor key metrics, and alert on availability, security, and cost anomalies.
- Back up frequently and automatically, protect backups with immutable or air-gapped copies, and test restores. This is critical for business continuity, ransomware, and account compromise.
- Design infrastructure to be reproducible and disposable. Automate provisioning with infrastructure as code and deploy through CI/CD using short-lived credentials.
- Track cost from day one with budgets, anomaly detection, and a consistent tagging strategy.

## Cloud Computing Account Management

- Isolate different workloads (public-facing vs. management, development vs. production) with separate accounts, or at least separate VPCs/VNets and strong IAM boundaries.
- For multiple projects or teams under the same organization:
  - **AWS:** Create separate accounts per workload and environment under AWS Organizations. Use Service Control Policies (SCPs) and Resource Control Policies (RCPs) as guardrails. Optionally use AWS Control Tower (Landing Zone 4.x makes service integrations optional and OU structure flexible) or Account Factory for Terraform (AFT) for account provisioning.
  - **Google Cloud:** Create separate projects, organize them with folders, and enforce Organization Policies.
  - **Azure:** Create separate subscriptions under management groups and enforce Azure Policy.
- Establish a resource tagging strategy and enforce it through tag policies and infrastructure as code. Use cost allocation tags and ownership tags. Treat tags as a management and cost tool, not as a security boundary.
- Periodically review and remove unused resources and identities after taking necessary backups.
- Set up budgets and cost anomaly alerts for every account, project, or subscription.

### AWS

- Enable auditing by configuring an organization-wide AWS CloudTrail trail that delivers logs to a dedicated log-archive account, and enable AWS Config.
- Enable Amazon GuardDuty for threat detection, Amazon Inspector for vulnerability management, Amazon Macie for sensitive data discovery, and AWS Security Hub (the unified, OCSF-based service) and/or Security Hub CSPM for posture management. Use a delegated administrator account for organization-wide coverage.
- Block public access to S3 at the account and organization level, disable S3 ACLs, and block public sharing of EBS snapshots and AMIs.
- Remove root user credentials from member accounts using Organizations centralized root access management.
- Configure AWS Budgets and Cost Anomaly Detection, and enable cost allocation tags.

## Identity & Access Management

### General

- Give every person their own identity through a central identity provider with single sign-on. Do not use shared accounts or shared credentials.
- Enforce phishing-resistant MFA (passkeys/FIDO2 security keys), especially for administrators and privileged actions. Register more than one MFA device for critical accounts.
- Avoid long-lived credentials. Use roles, workload identity, or OIDC federation for applications and CI/CD. Eliminate long-lived access keys instead of merely rotating them.
- Attach permissions to groups or roles rather than individual identities, grant least privilege, and use permission guardrails (SCPs, organization policies, Azure Policy).
- Do not force periodic password rotation. Prefer passkeys or SSO; where passwords remain, require length, check against breached-password lists, and rotate only on compromise or offboarding. Rotate secrets and keys on compromise or when someone leaves.
- Conduct regular access reviews and maintain a joiner/mover/leaver process.
- Keep a monitored break-glass procedure for emergency access using hardware-backed MFA.

### AWS

- Do not use the AWS root user for operations other than billing or support tasks that require it. Never create root access keys.
- AWS now requires MFA for root users of all account types. Use a passkey or security key (FIDO2), and register multiple MFA devices.
- Prefer AWS IAM Identity Center (with an external identity provider) over IAM users for human access. Use permission sets that map to IAM roles in member accounts.
- For any remaining IAM users, enforce MFA, avoid per-user policies, and attach policies to groups or roles. Prefer temporary credentials and roles.
- Use roles for service-to-service and workload access: EC2 instance profiles, ECS task roles, EKS Pod Identity or IRSA, and Lambda execution roles. Never embed access keys in code or on instances.
- Authenticate CI/CD to AWS using OIDC federation with short-lived credentials instead of stored access keys. For workloads outside AWS, use IAM Roles Anywhere.
- Use IAM Access Analyzer, last-accessed information, and permissions boundaries to refine least privilege. Enable automatic rotation for KMS keys.

### Google Cloud

- Use Cloud Identity or Google Workspace with IAM, Organization Policies, and groups. Enforce 2-Step Verification with passkeys/security keys.
- Use Workload Identity Federation for external workloads and Workload Identity for GKE. Grant service accounts least privilege and avoid service account keys.
- Use IAM Recommender, access reviews, and deny policies where appropriate.

### Azure

- Use Microsoft Entra ID with Conditional Access and phishing-resistant MFA/passkeys. Use Privileged Identity Management (PIM) for just-in-time privileged access.
- Use managed identities for workloads and federated credentials/OIDC for CI/CD. Avoid stored secrets and keys.
- Assign Azure RBAC at the smallest scope and review access regularly.

## Network Security

### General

- Treat accounts, projects, and subscriptions as the primary isolation and security boundary; VPCs/VNets are the network boundary. Use separate networks for different workloads and stages, and avoid using the default VPC/VNet as-is.
- Place application servers and databases in private subnets by default. Avoid public IP addresses unless required, and restrict outbound egress.
- Use private connectivity such as VPC endpoints/AWS PrivateLink, Google Cloud Private Service Connect, or Azure Private Endpoints to reach managed services without traversing the internet.
- Do not expose SSH or RDP to the internet. Use AWS Systems Manager Session Manager or EC2 Instance Connect Endpoint (or equivalent platform tooling). A hardened bastion host is a last resort.
- Use security groups/firewalls with fine-grained inbound and outbound rules and a default-deny posture. Do not use the default security group. Network ACLs are coarse-grained and stateless, not a substitute for security groups.
- Accept only TLS 1.2+ (prefer TLS 1.3) on internet-facing resources such as load balancers, API gateways, CDNs, and any bastion. Redirect HTTP to HTTPS, enable HSTS, and automate certificate renewal with AWS Certificate Manager or Let's Encrypt.
- Protect web endpoints with a WAF using managed rule groups and rate-based rules, especially on login and abuse-prone endpoints. AWS Shield Standard is enabled by default. If using Cloudflare, restrict origin access to Cloudflare so the origin cannot be bypassed.
- Enable and centralize VPC flow logs, DNS logs, and firewall logs.

### AWS

- Use AWS WAF on load balancers, API Gateway, and CloudFront. Use ACM for certificates.
- Use VPC endpoints to keep traffic to S3, ECR, KMS, and other services private. Restrict the default security group.
- Reference: [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) and [Organizing Your AWS Environment Using Multiple Accounts](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html).

### Google Cloud

- Use VPC firewall policies and hierarchical firewall policies, VPC Service Controls for data-exfiltration boundaries, Cloud Armor for WAF/DDoS protection, Private Service Connect, and Cloud NAT. Use Google-managed certificates on load balancers.

### Azure

- Use network security groups, Azure Firewall, Azure Bastion or native private access, Private Link, and Application Gateway or Front Door with WAF. Use Microsoft-managed certificates.

## Server Setup & Maintenance

- Prefer managed services, serverless, or containers over self-managed VMs. If you run VMs:
  - Set the timezone to UTC and confirm NTP (chrony or the Amazon Time Sync Service) is working correctly.
  - Use a minimal, supported operating system. Examples: Ubuntu 26.04 LTS (standard support through May 2031) or 24.04 LTS; Amazon Linux 2023 (supported through June 2029). Amazon Linux 2 reached end of support on June 30, 2026 and no longer receives security updates.
  - Consider CIS hardened images where practical.
  - Enforce IMDSv2 on EC2 and avoid long-lived credentials on instances by using instance profiles.
  - Disable password-based SSH. Prefer no inbound SSH at all by using SSM Session Manager or EC2 Instance Connect Endpoint. If SSH keys are required, use per-user keys and never share EC2 key pairs.
  - Automate patching with AWS Systems Manager Patch Manager, unattended-upgrades (Ubuntu/Debian), or dnf-automatic (Amazon Linux/RHEL). Prefer immutable image pipelines: rebuild golden AMIs with EC2 Image Builder on a schedule and redeploy, rather than only patching long-lived hosts in place. Note that Amazon Linux 2023 locks repositories to the AMI version by default and does not apply security updates automatically.
  - Configure log rotation or ship logs to a central platform with explicit retention.
  - Install Fail2Ban only where exposed SSH or services remain; it is defense in depth, not a substitute for removing public access.
  - Run a monitoring agent (CloudWatch agent, Google Cloud Ops Agent, or Azure Monitor agent) and encrypt attached volumes.
- Use automated vulnerability and dependency scanning (Amazon Inspector, ECR enhanced scanning, Dependabot/Renovate, Trivy) with patch SLAs by severity, instead of relying only on manual security advisory mailing lists.

## Deployments & Software Supply Chain

- Never commit sensitive data to a repository. Enable secret scanning and push protection, and run pre-commit/CI scanning (for example gitleaks or trufflehog).
- Do not hardcode secrets in pipeline scripts. Store runtime secrets in AWS Secrets Manager, SSM Parameter Store (SecureString), Google Secret Manager, or Azure Key Vault with encryption, rotation, and access control. Use CI/CD environment variable stores only for non-sensitive configuration.
- Authenticate CI/CD with short-lived OIDC or workload identity federation rather than stored cloud access keys. Give deployment roles least privilege and require approvals for production.
- Containers:
  - Pin base images by digest, use minimal images, and refresh them frequently.
  - Run as non-root, use a read-only root filesystem where possible, drop unnecessary capabilities, and do not use privileged containers or mount the container runtime socket.
- Scan images in CI and in the registry, generate an SBOM, and sign images (Sigstore/cosign, AWS Signer/ECR signing). Deploy only scanned, signed images. Configure registry lifecycle policies.
- If using Kubernetes: apply Pod Security Standards (restricted), default-deny NetworkPolicies, least-privilege RBAC, secret encryption with KMS, and EKS Pod Identity/IRSA (or Workload Identity on GKE, Microsoft Entra Workload ID on AKS).
- Provision infrastructure as code using Terraform, OpenTofu, AWS CloudFormation/CDK, Pulumi, or the Google Cloud/Azure equivalents. Store state remotely with encryption and locking, review plans in pull requests, detect and remediate drift, and avoid manual console changes. OpenTofu is a common open-source alternative to Terraform.
- Release immutable, versioned artifacts rather than mutable `latest` tags. Use signed Git tags/commits, artifact provenance/SBOM, and a tested rollback plan.

## Logging, Monitoring & Alerting

- Collect and centralize application, system, and infrastructure logs in a dedicated log-archive account, project, or subscription. Use structured logs and OpenTelemetry where possible, redact sensitive data, and set explicit retention periods.
- Options include AWS CloudWatch, Google Cloud Observability (Cloud Logging, Cloud Monitoring, Cloud Trace, Error Reporting), Azure Monitor/Log Analytics, and third-party platforms such as Datadog, New Relic, or Grafana Cloud.
- Alert on availability and latency (load balancer 4xx/5xx, response times), saturation (CPU, memory, disk, database connections/storage), backup failures, certificate expiry, unusual authentication activity, and billing anomalies. Route alerts to an on-call channel or ticketing system with runbooks.

### AWS

- If no dedicated platform exists, send logs to CloudWatch log groups with explicit retention configured (the default never expires). Forward security and audit logs to a central log-archive account.
- Collect organization CloudTrail logs (delivered to S3 with Object Lock and KMS encryption), AWS Config, VPC Flow Logs, S3 access logs/data events, and load balancer/WAF/CloudFront logs.
- Route GuardDuty, Inspector, Macie, and Security Hub findings to tickets or on-call via EventBridge. Do not rely on dashboards alone.
- Use CloudWatch alarms, traces with AWS X-Ray/OpenTelemetry, and CloudWatch Application Signals where useful.

### Google Cloud

- Export Cloud Audit Logs with organization-level log sinks to a dedicated log-archive project. Use Cloud Monitoring alerting policies, uptime checks, and Security Command Center findings routed to your incident workflow.

### Azure

- Send activity and resource logs to a central Log Analytics workspace. Use Azure Monitor alerts and action groups, and route Microsoft Defender for Cloud findings to your incident workflow.

## Backups, Recovery & Automation

- Back up anything that cannot be easily reproduced and lost: databases, user-uploaded data, DNS configurations, application configuration, and infrastructure state. Automate backups on a schedule appropriate to the business.
- Test restores periodically and document recovery time and recovery point objectives (RTO/RPO).
- Protect backups from deletion and ransomware: encrypt them, keep them in a separate account/project/subscription with restricted access, and use immutability (S3 Object Lock, AWS Backup Vault Lock in compliance mode) or logically air-gapped vaults. Consider multi-party approval for recovery from a compromised account.
- High availability is not backup. RDS Multi-AZ, Aurora replicas, and similar synchronous replicas protect against AZ failure but do not protect against deletion or corruption. Configure automated backups and point-in-time recovery separately.
- For database portability and lower environments, keep logical backups (for example pg_dump or mysqldump) in addition to snapshots. Sanitize PII before restoring production data to non-production.
- Tag and version all releases to long-running environments in Git. Prefer immutable artifacts with provenance over redeploying from a mutable branch.
- Decide an off-site disaster recovery strategy for data-center or availability-zone failure, region outage, cloud account compromise, or account suspension. Keep code, data, configuration, and provisioning steps ready. Design each layer for replacement using DNS failover, autoscaling, database failover, and IaC as needed.
- Automate infrastructure provisioning with AWS CloudFormation, Terraform, OpenTofu, CDK, or Pulumi so an identical environment can be recreated. Store state securely and back it up.

### AWS

- Configure S3 versioning, lifecycle/archival policies (for example Intelligent-Tiering or Glacier), and Object Lock where required. Block public access.
- Back up stateful EC2 data with AWS Backup or EBS snapshots, including cross-account and cross-region copies where needed. Use EBS Snapshot Lock or archive tiers for long-term retention.
- Use AWS Backup centrally with tag-based backup policies, delegated administration, cross-account/cross-region copies, AWS Backup Audit Manager, Vault Lock in compliance mode, and logically air-gapped vaults for ransomware and account-compromise resilience.
- Enable automated backups and point-in-time recovery on RDS/Aurora, ElastiCache, DynamoDB, and EFS as applicable. Restore snapshots to a separate account for testing where practical.
- AWS-managed RDS backups are instance-level. Keep logical dumps for individual databases, off-site copies, and non-production refreshes.

## Data Protection

- Classify data by sensitivity, encrypt it at rest and in transit, keep it private by default, and allow access only through intended services and identities. Define retention and deletion policies, and account for privacy/data-residency obligations (for example GDPR or CCPA).
- Use customer-managed keys only where key control, cross-account access, or audit requirements justify the additional cost and operational overhead. Prefer automatic key rotation.

### AWS

- AWS now encrypts most storage services by default (for example S3, EBS, RDS, and ElastiCache). Verify defaults rather than treating encryption as optional, and use AWS KMS customer-managed keys where required. Enable automatic key rotation.
- Use S3 Block Public Access (account and bucket level), disable ACLs, and block public snapshots and AMIs. Enable versioning and Object Lock for data requiring immutability.
- Enable deletion protection and termination protection where available. Use Amazon Macie to discover sensitive data in S3, and store secrets in Secrets Manager or SSM Parameter Store rather than in code or configuration files.
- Use VPC endpoints and bucket policies to restrict access to intended services and identities. Enable CloudTrail data events for sensitive buckets.

### Google Cloud

- Use Cloud KMS/CMEK where required, Organization Policies, Sensitive Data Protection for discovery/redaction, and VPC Service Controls for data-perimeter protection.

### Azure

- Use Key Vault or Managed HSM with customer-managed keys, Private Endpoints, and Microsoft Defender for Cloud for posture and data-security recommendations.

## Cost Management (FinOps)

- Set budgets and cost anomaly alerts per account, project, or subscription, and route them to the team that owns the workload.
- Enforce cost allocation and ownership tags through tag policies and IaC. Review costs monthly.
- Right-size resources, use Graviton/ARM where compatible, and use Savings Plans, Reserved Instances, or committed-use discounts for steady workloads.
- Apply storage lifecycle policies and explicit log retention. Delete idle or orphaned resources regularly.
- Track unit costs (for example cost per customer or per request) alongside total spend.

## Incident Response, Access Operations & Governance

- Define an incident severity model, on-call rotation, and runbooks for common and high-severity scenarios (leaked credential, compromised account, ransomware, data exposure).
- Keep a monitored security contact and vulnerability disclosure process. Ensure the root-account email reaches a team distribution list, not an individual.
- Rehearse break-glass access and run periodic incident tabletop exercises. Conduct blameless post-incident reviews.
- Alert on high-risk events: root user sign-in, IAM/policy changes, CloudTrail or logging changes, high-severity GuardDuty findings, and configuration drift.
- Conduct quarterly access reviews, remove unused credentials and permissions, and disable access immediately on offboarding.
- Map controls to a recognized framework such as the [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html), CIS Benchmarks, SOC 2, or ISO 27001 as appropriate, and record accepted risks.
