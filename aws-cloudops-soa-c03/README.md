# AWS Certified CloudOps Engineer – Associate (SOA-C03) Exam-Ready Guide


> **Unofficial community study guide.** This guide is not affiliated with or endorsed by the exam vendor. Exam objectives, versions, prices, and policies can change. Always verify the official exam page before booking.  
> **Last reviewed:** 2026-06-15

**Goal:** Learn enough CloudOps knowledge to sit the AWS Certified CloudOps Engineer – Associate exam with a realistic chance of passing.

**Honest answer:** Yes, you can use this document as your main study document. But do **not** book the exam until you can pass the readiness checklist near the end. AWS exams are scenario-based. Memorization alone is not enough; you must understand service choice, troubleshooting, and tradeoffs.

---

## 1. What this exam is testing

The AWS Certified CloudOps Engineer – Associate exam validates whether you can **deploy, manage, operate, monitor, secure, troubleshoot, automate, and recover workloads on AWS**.

The official exam domains are:

| Domain | Weight |
|---|---:|
| Monitoring, Logging, Analysis, Remediation, and Performance Optimization | 22% |
| Reliability and Business Continuity | 22% |
| Deployment, Provisioning, and Automation | 22% |
| Security and Compliance | 16% |
| Networking and Content Delivery | 18% |

The exam includes multiple-choice and multiple-response questions. AWS uses scored and unscored questions. The passing score is **720/1000**.

Official references:

- AWS SOA-C03 exam guide: https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/sysops-administrator-associate-03.html
- AWS SOA-C03 in-scope services: https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/soa-03-in-scope-services.html
- AWS certification page: https://aws.amazon.com/certification/certified-cloudops-engineer-associate/

---

## 2. The CloudOps mindset

In the exam, choose the answer that is:

1. **Managed by AWS** instead of manually maintained.
2. **Secure by default** instead of publicly exposed.
3. **Highly available** instead of single point of failure.
4. **Automated** instead of manual.
5. **Observable** instead of guessing.
6. **Cost-aware** without breaking requirements.
7. **Least privilege** instead of broad permissions.

### Bad vs better choices

| Avoid | Prefer |
|---|---|
| SSH into every instance | AWS Systems Manager |
| Store access keys on EC2 | IAM role / instance profile |
| Single EC2 instance | Auto Scaling Group + Load Balancer |
| One AZ architecture | Multi-AZ architecture |
| Public S3 bucket | Private bucket + policy / CloudFront OAC |
| Manual backup | AWS Backup / automated snapshots |
| Hardcoded password | Secrets Manager / Parameter Store |
| Guessing who changed something | CloudTrail |
| Guessing resource state | AWS Config |
| Custom cron scripts everywhere | EventBridge + Lambda / Systems Manager Automation |

---

## 3. AWS global infrastructure

### Region
A **Region** is a geographic AWS area, such as `us-east-1`, `eu-west-1`, or `ap-southeast-1`.

Use multiple Regions when you need:

- Disaster recovery from Regional failure
- Global low-latency application design
- Data residency in different countries

### Availability Zone
An **Availability Zone**, or AZ, is an isolated data center group inside a Region.

Use multiple AZs when you need high availability inside a Region.

Example:

- EC2 instances in two AZs
- ALB across two public subnets
- RDS Multi-AZ
- NAT Gateway per AZ for high availability

### Edge location
Edge locations are used by services such as:

- Amazon CloudFront
- Route 53
- AWS Global Accelerator
- AWS WAF with CloudFront

Use edge services when users are globally distributed.

### Exam rules

| Requirement | Likely answer |
|---|---|
| Survive one instance failure | Auto Scaling Group |
| Survive one AZ failure | Multi-AZ design |
| Survive Region failure | Multi-Region DR |
| Speed up global static content | CloudFront |
| Global DNS failover | Route 53 |
| Static anycast global IP acceleration | Global Accelerator |

---

## 4. IAM: Identity and Access Management

IAM controls **who can do what to which AWS resources**.

### IAM identities

| Identity | Meaning | Exam note |
|---|---|---|
| Root user | Account owner | Do not use for daily tasks |
| IAM user | Long-term identity | Avoid long-term keys where possible |
| IAM group | Collection of users | Attach policies to groups |
| IAM role | Temporary assumed identity | Best for AWS services and cross-account access |
| Policy | JSON permission document | Defines allow/deny |

### IAM policy evaluation

A request is allowed only when:

1. There is an applicable **Allow**.
2. There is **no explicit Deny**.

Most important rule:

> **Explicit Deny always wins.**

Example:

- A user has `Allow s3:*`.
- Another policy says `Deny s3:DeleteObject`.
- Result: the user cannot delete objects.

### Policy types

| Policy type | Attached to | Purpose |
|---|---|---|
| Identity-based policy | User, group, role | Grants actions to an identity |
| Resource-based policy | Resource | Grants access to principals |
| Permissions boundary | IAM user/role | Maximum permissions for that identity |
| SCP | AWS account / OU | Maximum permissions in AWS Organizations |
| Session policy | Temporary session | Limits assumed-role session |
| Key policy | KMS key | Controls KMS key usage |

### IAM roles

A role has:

1. **Trust policy**: who can assume the role.
2. **Permissions policy**: what the role can do after being assumed.

Exam examples:

| Scenario | Answer |
|---|---|
| EC2 needs S3 access | Attach IAM role to EC2 instance profile |
| Lambda needs DynamoDB access | Lambda execution role |
| ECS task needs AWS API access | ECS task role |
| Cross-account access | Role in target account with trust policy |
| Avoid storing keys | Use IAM role / temporary credentials |

### IAM Access Analyzer

Use IAM Access Analyzer to identify resources shared outside your account or organization.

Exam phrase:

> “Find unintended external access to S3 bucket, IAM role, KMS key, or Lambda function” → IAM Access Analyzer.

### AWS Organizations and SCPs

AWS Organizations manages multiple AWS accounts.

| Concept | Meaning |
|---|---|
| Organization | Collection of AWS accounts |
| Management account | Main org account |
| Member account | Account inside organization |
| OU | Organizational Unit, like a folder |
| SCP | Service Control Policy |

SCPs do not grant permissions. They only limit maximum permissions.

Example:

- IAM policy allows `ec2:*`.
- SCP denies `ec2:TerminateInstances`.
- Result: termination is denied.

---

## 5. Networking and VPC

A VPC is your private network in AWS.

### Core VPC components

| Component | Meaning |
|---|---|
| VPC | Isolated network |
| CIDR block | IP address range, e.g. `10.0.0.0/16` |
| Subnet | Smaller network inside one AZ |
| Route table | Controls where traffic goes |
| Internet Gateway | Internet access for public subnet |
| NAT Gateway | Outbound internet for private subnet |
| Security Group | Stateful firewall for ENI/instance |
| NACL | Stateless firewall for subnet |
| VPC Endpoint | Private access to AWS services |
| VPC Flow Logs | Network traffic logging |

### Public subnet

A subnet is public when its route table has:

```text
0.0.0.0/0 -> Internet Gateway
```

For an EC2 instance to be reachable from the internet, it also needs:

- Public IPv4 or Elastic IP
- Security group allowing inbound traffic
- NACL allowing traffic
- OS firewall allowing traffic

### Private subnet

A private subnet does not route directly to an Internet Gateway.

Private EC2 outbound internet route:

```text
0.0.0.0/0 -> NAT Gateway
```

NAT Gateway must be placed in a **public subnet**.

### Internet Gateway vs NAT Gateway

| Feature | Internet Gateway | NAT Gateway |
|---|---|---|
| Used by | Public subnet | Private subnet |
| Direction | Inbound and outbound | Outbound only |
| Requires public IP on EC2 | Yes | No |
| Allows internet to initiate connection | Yes | No |
| Common use | Public web server / ALB | Private EC2 software updates |

### Security Group vs NACL

| Feature | Security Group | NACL |
|---|---|---|
| Level | ENI / instance | Subnet |
| Stateful | Yes | No |
| Allow rules | Yes | Yes |
| Deny rules | No | Yes |
| Return traffic | Automatically allowed | Must be explicitly allowed |
| Rule order | All rules evaluated | Lowest rule number first |
| Default behavior | Deny inbound, allow outbound | Default NACL allows all; custom denies all |

Exam rule:

- Need instance firewall → Security Group.
- Need subnet-level allow/deny → NACL.
- Need explicit deny → NACL, SCP, IAM explicit deny, or resource policy explicit deny depending context.

### Ephemeral ports

Because NACLs are stateless, return traffic must be allowed.

Example: Web server allows inbound TCP 443. Return traffic to client uses ephemeral ports, usually high-numbered ports.

If NACL blocks ephemeral ports, connections fail even if security group is correct.

### VPC endpoints

VPC endpoints allow private access to AWS services without public internet.

| Endpoint type | Used for | Notes |
|---|---|---|
| Gateway endpoint | S3, DynamoDB | Route table target |
| Interface endpoint | Most AWS services | Creates ENIs, uses PrivateLink |
| Gateway Load Balancer endpoint | Security appliances | For inspection architectures |

Exam examples:

| Scenario | Answer |
|---|---|
| Private EC2 needs S3 without NAT | S3 Gateway Endpoint |
| Private EC2 needs DynamoDB without NAT | DynamoDB Gateway Endpoint |
| Private EC2 needs Systems Manager | Interface endpoints for SSM services |
| Private app needs Secrets Manager | Interface endpoint |
| Private app needs CloudWatch Logs | Interface endpoint |

### VPC peering

VPC peering connects two VPCs privately.

Limitations:

- No transitive routing.
- No overlapping CIDR blocks.
- Route tables must be updated.

Use for simple VPC-to-VPC connectivity.

### Transit Gateway

Transit Gateway is a hub for many VPCs and hybrid networks.

Use when:

- Many VPCs need to connect.
- On-premises network connects to many VPCs.
- You want centralized routing.

### VPN and Direct Connect

| Service | Use |
|---|---|
| Site-to-Site VPN | Encrypted tunnel over internet |
| Client VPN | Individual users connect to VPC |
| Direct Connect | Dedicated private network connection |
| Direct Connect Gateway | Connect Direct Connect to VPCs across Regions |

Exam rule:

- Need fast setup and encrypted connection → Site-to-Site VPN.
- Need consistent private bandwidth → Direct Connect.
- Need both resiliency and encryption → Direct Connect + VPN backup/encryption.

### VPC Flow Logs

VPC Flow Logs capture IP traffic metadata.

Use for:

- Troubleshooting network connectivity
- Security analysis
- Detecting rejected traffic
- Understanding traffic patterns

They do not capture packet payloads.

### Reachability Analyzer

Use VPC Reachability Analyzer to test whether a source can reach a destination through your network configuration.

Exam phrase:

> “Analyze network path between EC2 and RDS” → Reachability Analyzer.

---

## 6. Compute: EC2, AMIs, EBS, Auto Scaling

### EC2 basics

| Term | Meaning |
|---|---|
| AMI | Machine image |
| Instance type | CPU/memory/network capacity |
| User data | Boot-time script |
| Key pair | SSH/RDP credential |
| Security group | Firewall |
| Instance profile | IAM role attached to EC2 |

### EC2 purchasing options

| Option | Best for |
|---|---|
| On-Demand | Flexible workloads |
| Reserved Instance | Steady predictable workload |
| Savings Plans | Flexible commitment discount |
| Spot Instance | Interruptible, fault-tolerant workloads |
| Dedicated Host | Licensing/compliance requiring physical host |
| Dedicated Instance | Instance isolation on dedicated hardware |

Exam rules:

- Stable workload → Reserved Instance or Savings Plan.
- Batch/fault-tolerant → Spot.
- Cannot tolerate interruption → On-Demand/Reserved/Savings Plan.
- Bring your own license tied to sockets/cores → Dedicated Host.

### EBS

EBS is persistent block storage for EC2.

Important facts:

- Exists independently of EC2 lifecycle unless delete-on-termination is enabled.
- Can be encrypted with KMS.
- Can be snapshotted.
- Usually attached to one instance at a time.

EBS volume types:

| Type | Use |
|---|---|
| gp3 | General-purpose SSD, default choice |
| io1/io2 | High IOPS, critical workloads |
| st1 | Throughput-optimized HDD |
| sc1 | Cold HDD, lowest cost HDD |

### EBS snapshots

EBS snapshots are incremental backups stored in S3 internally.

Use snapshots for:

- Backup
- Restore
- Copy to another Region
- Create AMIs
- Disaster recovery

### Instance store

Instance store is temporary storage physically attached to host.

Use only for:

- Temporary cache
- Scratch data
- Data that can be recreated

It is lost when the instance stops/terminates or hardware fails.

### AMI

Use AMIs for:

- Golden images
- Faster scaling
- Consistent EC2 configuration
- Disaster recovery

### EC2 Image Builder

EC2 Image Builder automates creation, testing, and distribution of AMIs/container images.

Exam phrase:

> “Automatically build and patch golden AMIs” → EC2 Image Builder.

---

## 7. Load Balancing and Auto Scaling

### Load balancer types

| Type | Layer | Use |
|---|---|---|
| ALB | Layer 7 | HTTP/HTTPS, path/host routing |
| NLB | Layer 4 | TCP/UDP/TLS, high performance, static IP |
| Gateway Load Balancer | Layer 3/4 | Network/security appliances |
| Classic Load Balancer | Legacy | Avoid unless legacy scenario |

### Application Load Balancer

Use ALB for:

- HTTP/HTTPS
- Path routing such as `/api`
- Host routing such as `api.example.com`
- WebSocket
- ECS services
- Lambda targets

### Network Load Balancer

Use NLB for:

- TCP/UDP
- Very high performance
- Static IP support
- Low latency
- Preserving source IP
- Non-HTTP protocols

### Health checks

Load balancers use health checks to decide whether to send traffic to a target.

Common failure causes:

- Wrong health check path
- Wrong port
- App not running
- Security group blocks ALB to EC2
- NACL blocks traffic
- Target not registered

Exam phrase:

> “ALB returns 503” → likely no healthy targets.

### Auto Scaling Group

An ASG maintains EC2 capacity.

| Setting | Meaning |
|---|---|
| Minimum | Lowest allowed instances |
| Desired | Current target instances |
| Maximum | Highest allowed instances |

Scaling policy types:

| Type | Use |
|---|---|
| Target tracking | Keep metric near a target, e.g. CPU 50% |
| Step scaling | Scale based on alarm thresholds |
| Scheduled scaling | Scale at known times |
| Predictive scaling | Forecast-based scaling |

Exam rules:

- Need replace unhealthy instance → ASG.
- Need handle variable load → ASG.
- Need distribute app across AZs → ASG subnets in multiple AZs.
- Need route traffic only to healthy instances → ALB/NLB health checks.

---

## 8. Storage: S3, EFS, FSx, Backup

### S3 basics

S3 is object storage.

| Concept | Meaning |
|---|---|
| Bucket | Container for objects |
| Object | File + metadata |
| Key | Object path/name |
| Version ID | Unique version identifier |

Important facts:

- Object max size: 5 TB.
- Single PUT max: 5 GB.
- Use multipart upload for large objects.
- S3 has strong read-after-write consistency.

### S3 storage classes

| Class | Best for |
|---|---|
| S3 Standard | Frequent access |
| S3 Intelligent-Tiering | Unknown/changing access |
| S3 Standard-IA | Infrequent access, rapid retrieval |
| S3 One Zone-IA | Re-creatable infrequent data |
| S3 Glacier Instant Retrieval | Archive with instant access |
| S3 Glacier Flexible Retrieval | Archive, minutes/hours retrieval |
| S3 Glacier Deep Archive | Cheapest long-term archive |

Exam rules:

- Unknown access pattern → Intelligent-Tiering.
- Infrequent but immediate access → Standard-IA.
- Re-creatable, low-cost infrequent → One Zone-IA.
- Cheapest archive → Glacier Deep Archive.

### S3 security

Access can be controlled by:

- IAM policy
- Bucket policy
- Access Point policy
- VPC endpoint policy
- KMS key policy
- Block Public Access
- SCPs

Exam troubleshooting for S3 AccessDenied:

1. Check IAM policy.
2. Check bucket policy.
3. Check explicit Deny.
4. Check Block Public Access.
5. Check KMS key policy if encrypted with SSE-KMS.
6. Check VPC endpoint policy.
7. Check SCP.

### S3 encryption

| Encryption | Meaning |
|---|---|
| SSE-S3 | S3-managed keys |
| SSE-KMS | KMS-managed keys |
| SSE-C | Customer-provided keys |
| Client-side | Encrypt before upload |

Use SSE-KMS when you need:

- Key usage audit
- Customer managed key
- Fine-grained key permissions

### S3 versioning

Versioning protects against accidental overwrite/delete.

Delete behavior:

- Delete adds a delete marker.
- Old versions remain.
- Remove delete marker to restore latest previous version.

### S3 replication

| Type | Meaning |
|---|---|
| CRR | Cross-Region Replication |
| SRR | Same-Region Replication |

Requirements:

- Versioning enabled on source and destination.
- IAM role for replication.

Use for:

- Disaster recovery
- Compliance
- Lower latency in another Region
- Account separation

### S3 lifecycle

Lifecycle policies automate:

- Transition to cheaper storage class
- Expire old objects
- Delete old versions
- Delete incomplete multipart uploads

### S3 Object Lock

Object Lock provides WORM retention.

| Mode | Meaning |
|---|---|
| Governance | Special permission can override |
| Compliance | Cannot be overridden until retention expires |

Use for compliance records that must not be deleted.

### EFS

EFS is managed shared Linux file storage.

Use when:

- Multiple EC2 instances need shared file system.
- Linux workloads need NFS.
- Storage should grow automatically.

### FSx

Amazon FSx provides managed file systems.

Examples:

- FSx for Windows File Server
- FSx for Lustre
- FSx for NetApp ONTAP
- FSx for OpenZFS

Exam rule:

- Windows shared file system → FSx for Windows File Server.
- High-performance compute file system → FSx for Lustre.

### AWS Backup

AWS Backup centralizes backups across services.

Use for:

- Central backup plans
- Backup policies across accounts
- Cross-Region backup
- Cross-account backup
- Compliance reporting

Exam phrase:

> “Centralized backup management across AWS services and accounts” → AWS Backup.

---

## 9. Databases

### RDS

RDS is managed relational database.

Supports engines such as:

- MySQL
- PostgreSQL
- MariaDB
- Oracle
- SQL Server
- Db2
- Amazon Aurora

### RDS Multi-AZ

Purpose: **High availability**.

Facts:

- Synchronous standby in another AZ.
- Automatic failover.
- Used for availability, not normal read scaling.

Exam phrase:

> “Minimize downtime if DB instance/AZ fails” → RDS Multi-AZ.

### RDS Read Replica

Purpose: **Read scaling**.

Facts:

- Asynchronous replication.
- Can be same Region or cross-Region.
- Can be promoted.

Exam phrase:

> “Offload read traffic” → RDS Read Replica.

### RDS backup

| Backup type | Use |
|---|---|
| Automated backup | Point-in-time recovery |
| Manual snapshot | Kept until manually deleted |
| Cross-Region snapshot copy | DR |
| AWS Backup | Central backup plans |

### Aurora

Aurora is AWS-optimized relational database.

Important:

- Storage automatically grows.
- Replicates across multiple AZs.
- Supports Aurora Replicas.
- Aurora Global Database supports global reads and DR.
- Aurora Serverless v2 scales capacity automatically.

### DynamoDB

DynamoDB is managed NoSQL.

| Feature | Use |
|---|---|
| Partition key | Data distribution |
| Sort key | Sort/query within partition |
| GSI | Alternative query pattern |
| LSI | Alternative sort key for same partition |
| On-demand capacity | Unknown/unpredictable traffic |
| Provisioned capacity | Predictable traffic |
| Streams | Capture changes |
| TTL | Auto-expire items |
| Global Tables | Multi-Region active-active |
| DAX | In-memory cache for DynamoDB |

Exam rules:

- Serverless NoSQL → DynamoDB.
- Automatic item expiration → TTL.
- React to item changes → DynamoDB Streams + Lambda.
- Multi-Region active-active NoSQL → Global Tables.
- Microsecond read cache → DAX.

### ElastiCache

ElastiCache provides Redis or Memcached.

Use for:

- Cache database queries
- Session store
- Low-latency data access
- Pub/sub with Redis

Exam rules:

- Reduce RDS read load → ElastiCache.
- Need persistence, replication, advanced data structures → Redis.
- Simple cache → Memcached.

### RDS Proxy

RDS Proxy pools database connections.

Use when:

- Lambda or apps create too many DB connections.
- Need improve DB connection management.
- Need reduce failover impact.

---

## 10. Monitoring, logging, and observability

### CloudWatch

CloudWatch handles metrics, logs, alarms, dashboards, and insights.

Use CloudWatch for:

- EC2 CPU metrics
- ALB request count / latency / 5xx
- Lambda duration/errors
- RDS metrics
- Custom metrics
- Logs
- Alarms
- Dashboards

### CloudWatch Agent

EC2 memory and disk usage are not default basic metrics. Use CloudWatch Agent.

CloudWatch Agent collects:

- Memory
- Disk
- Swap
- Process metrics
- System logs
- Application logs

Exam phrase:

> “Monitor EC2 memory utilization” → Install and configure CloudWatch Agent.

### CloudWatch Logs

| Feature | Use |
|---|---|
| Log group | Collection of logs |
| Log stream | Individual source stream |
| Retention | How long logs remain |
| Metric filter | Convert log pattern into metric |
| Subscription filter | Send logs to Lambda/Kinesis/OpenSearch |
| Logs Insights | Query and analyze logs |

Exam examples:

- Alert when log contains `ERROR` → Metric filter + CloudWatch Alarm.
- Search logs → CloudWatch Logs Insights.
- Stream logs elsewhere → Subscription filter.

### CloudWatch Alarms

Alarm states:

- OK
- ALARM
- INSUFFICIENT_DATA

Alarm actions:

- Notify SNS
- Trigger Auto Scaling
- EC2 recovery/stop/terminate/reboot action
- EventBridge integration

### CloudTrail

CloudTrail records AWS API activity.

Use CloudTrail for:

- Who changed a security group
- Who deleted an object or snapshot
- Who disabled encryption
- API audit
- Compliance investigation

Event types:

| Event type | Meaning |
|---|---|
| Management events | Control plane actions |
| Data events | Resource-level data events, e.g. S3 object access |
| Insights events | Unusual API activity |

Exam phrase:

> “Who performed this AWS API action?” → CloudTrail.

### AWS Config

AWS Config records resource configuration history and evaluates compliance.

Use Config for:

- Detect public S3 buckets
- Detect unrestricted SSH
- Track security group changes
- Check encryption compliance
- Detect drift from desired rules
- Automatic remediation with Systems Manager Automation

Exam phrase:

> “Which resources are noncompliant?” → AWS Config.

### CloudTrail vs CloudWatch vs Config

| Need | Service |
|---|---|
| Metrics | CloudWatch |
| Logs | CloudWatch Logs |
| Alarm | CloudWatch Alarm |
| Who did API action | CloudTrail |
| Resource configuration history | AWS Config |
| Compliance rule | AWS Config |
| Network metadata | VPC Flow Logs |
| App tracing | AWS X-Ray |

### EventBridge

EventBridge routes events to targets.

Use for:

- Scheduled jobs
- Reacting to AWS state changes
- Triggering Lambda or Systems Manager Automation
- Event-driven remediation

Exam examples:

| Scenario | Answer |
|---|---|
| Run Lambda every night | EventBridge schedule |
| React to EC2 state change | EventBridge rule |
| Trigger remediation when Config detects issue | Config + EventBridge/SSM Automation |

### X-Ray

X-Ray traces distributed applications.

Use for:

- Request tracing
- Latency analysis
- Service maps
- Finding bottlenecks

Exam phrase:

> “Trace requests across microservices” → AWS X-Ray.

### Managed Grafana and Managed Prometheus

Know high-level only:

- Amazon Managed Grafana: dashboards/visualization.
- Amazon Managed Service for Prometheus: Prometheus-compatible monitoring for metrics, common with containers/Kubernetes.

---

## 11. Systems Manager

Systems Manager is one of the most important CloudOps services.

### Main features

| Feature | Use |
|---|---|
| Session Manager | Shell access without SSH/RDP |
| Run Command | Run commands on many instances |
| Patch Manager | Patch OS/applications |
| State Manager | Keep desired configuration |
| Automation | Multi-step operational workflows |
| Parameter Store | Store config/simple secrets |
| Inventory | Collect instance software/config inventory |
| OpsCenter | Manage operational issues |
| Maintenance Windows | Schedule operations |
| Distributor | Package distribution |

### Requirements for EC2 to be managed by SSM

1. SSM Agent installed and running.
2. IAM instance profile with SSM permissions.
3. Network path to Systems Manager endpoints.
4. Correct Region.

If EC2 is in private subnet without NAT, create interface endpoints for:

- `ssm`
- `ssmmessages`
- `ec2messages`

Often also useful:

- CloudWatch Logs endpoint
- S3 endpoint
- KMS endpoint if using encryption

### Session Manager

Use when:

- You need shell access without opening port 22/3389.
- You need audit logs of sessions.
- You want no bastion host.

### Run Command

Use when:

- Run a command across many instances.
- Install package.
- Restart service.
- Collect diagnostics.

### Patch Manager

Use when:

- Patch EC2 fleet on schedule.
- Define patch baselines.
- Use maintenance windows.

### Automation

Use when:

- Multi-step remediation.
- Stop/start instances.
- Create AMI.
- Remediate noncompliant resources.

### Parameter Store

Use for:

- App config
- Simple secrets
- Hierarchical values like `/prod/web/db_host`
- SecureString encrypted with KMS

---

## 12. Secrets and encryption

### KMS

AWS KMS manages encryption keys.

Use KMS with:

- S3
- EBS
- RDS
- Secrets Manager
- Parameter Store SecureString
- CloudTrail logs
- Lambda environment variables

Key types:

| Key type | Meaning |
|---|---|
| AWS owned key | Managed entirely by AWS |
| AWS managed key | Managed by AWS for a service/account |
| Customer managed key | You control policy/rotation/permissions |

Exam rule:

If access to encrypted data fails, check both:

1. Permission to the resource.
2. Permission to the KMS key.

Example:

A user has `s3:GetObject` but cannot read an SSE-KMS object. Why? They likely lack `kms:Decrypt` on the KMS key.

### Secrets Manager

Use for:

- Database passwords
- API keys
- Automatic rotation
- RDS/Aurora integration

### Parameter Store vs Secrets Manager

| Feature | Parameter Store | Secrets Manager |
|---|---|---|
| Best for | Config/simple secrets | Sensitive secrets |
| Rotation | Not built-in like Secrets Manager | Built-in rotation |
| Hierarchical paths | Excellent | Not primary feature |
| Typical example | `/prod/api/url` | DB password |

### CloudHSM

CloudHSM gives dedicated hardware security modules.

Use only when the question requires:

- Dedicated HSM
- Full key control
- Specific compliance requiring HSM

Most normal encryption questions → KMS.

---

## 13. Security services

### GuardDuty

Threat detection service.

Detects things like:

- Suspicious API calls
- Compromised credentials
- Crypto mining behavior
- Unusual network activity
- Malicious IP communication

Exam phrase:

> “Detect suspicious activity or compromised credentials” → GuardDuty.

### Security Hub

Security Hub aggregates findings and provides security posture management.

Use when:

- Need central security dashboard.
- Need aggregate findings from GuardDuty, Inspector, Macie, Config.
- Need compliance/security standards view.

### Inspector

Inspector scans for vulnerabilities.

Use for:

- EC2 vulnerability scanning
- ECR image scanning
- Lambda vulnerability scanning

Exam phrase:

> “Find software vulnerabilities in EC2/container images/Lambda” → Inspector.

### Macie

Macie discovers sensitive data in S3.

Exam phrase:

> “Find PII or sensitive data in S3” → Macie.

### WAF

AWS WAF protects web applications.

Use for:

- SQL injection protection
- XSS protection
- IP block/allow lists
- Rate-based rules
- Bot control

Attach to:

- CloudFront
- ALB
- API Gateway
- AppSync

### Shield

| Service | Use |
|---|---|
| Shield Standard | Automatic basic DDoS protection |
| Shield Advanced | Enhanced DDoS protection and support |

### Network Firewall

AWS Network Firewall is managed network firewall for VPC traffic inspection.

Use when:

- Need managed network-level filtering.
- Need centralized inspection.
- Need domain/IP/protocol filtering at network boundary.

### ACM

AWS Certificate Manager manages TLS certificates.

Use for:

- ALB HTTPS certificates
- CloudFront HTTPS certificates
- API Gateway custom domains

Exam note:

CloudFront requires ACM certificates in `us-east-1`.

---

## 14. Deployment, provisioning, and automation

### CloudFormation

CloudFormation provisions infrastructure from templates.

Important concepts:

| Concept | Meaning |
|---|---|
| Template | YAML/JSON infrastructure definition |
| Stack | Deployed template |
| Parameter | Input value |
| Output | Export/result value |
| Change set | Preview changes before applying |
| Drift detection | Detect manual changes |
| StackSet | Deploy stacks across accounts/Regions |
| Nested stack | Reusable child stack |
| Rollback | Revert after failure |

Exam rules:

- Repeatable AWS infrastructure → CloudFormation.
- Preview update impact → Change set.
- Deploy same stack to many accounts/Regions → StackSets.
- Detect resources changed manually → Drift detection.

### CDK

AWS CDK lets you define infrastructure using programming languages and synthesizes CloudFormation.

Exam level: know what it is, but CloudFormation concepts matter more.

### Service Catalog

Service Catalog lets organizations create approved products/templates for users to deploy.

Exam phrase:

> “Allow teams to deploy only approved infrastructure products” → Service Catalog.

### CodeDeploy

CodeDeploy automates deployments.

Deployment types:

| Type | Meaning |
|---|---|
| In-place | Update existing instances |
| Blue/green | Shift traffic to new environment |
| Canary | Shift small traffic first |
| Linear | Shift gradually |
| All-at-once | Shift immediately |

Supports:

- EC2/on-prem
- Lambda
- ECS

Exam rules:

- Minimize downtime/risk → Blue/green or canary.
- Rollback failed app deploy → CodeDeploy.
- Shift Lambda traffic gradually → CodeDeploy.

### Elastic Beanstalk

Elastic Beanstalk is a platform service for deploying apps without manually managing infrastructure.

Use when:

- Developers want simple app deployment.
- AWS should manage EC2/ALB/ASG environment.

### DataSync

AWS DataSync transfers data between storage systems.

Use for:

- On-premises to S3/EFS/FSx
- AWS storage-to-storage transfers
- Scheduled data migration/sync

---

## 15. Containers

### ECR

Elastic Container Registry stores container images.

Use for:

- Private Docker image registry
- Image scanning
- Pull images into ECS/EKS

### ECS

Elastic Container Service runs containers.

| Concept | Meaning |
|---|---|
| Cluster | Logical group |
| Task definition | Container blueprint |
| Task | Running container workload |
| Service | Maintains desired number of tasks |
| Fargate | Serverless container compute |
| EC2 launch type | You manage EC2 container hosts |

Exam rules:

- Run containers without managing servers → ECS Fargate.
- Need host-level control/custom AMI/GPU → ECS on EC2.
- Store container image → ECR.
- Container logs → CloudWatch Logs.
- Load balance ECS service → ALB.

### EKS

Elastic Kubernetes Service is managed Kubernetes.

Know:

- AWS manages control plane.
- Worker nodes can be EC2 or Fargate.
- Used when Kubernetes is required.

---

## 16. Serverless and application integration

### Lambda

Lambda runs code without managing servers.

Use for:

- Event-driven processing
- Automation/remediation
- Scheduled tasks
- Lightweight backend logic

Common triggers:

- EventBridge
- S3 events
- SQS
- API Gateway
- DynamoDB Streams
- CloudWatch Logs subscription

Exam rules:

- Small event-driven remediation → Lambda.
- Run on schedule → EventBridge + Lambda.
- Process uploaded S3 object → S3 event + Lambda.

### SQS

SQS is a queue for decoupling.

| Queue type | Meaning |
|---|---|
| Standard | High throughput, at-least-once, best-effort ordering |
| FIFO | Ordered, exactly-once processing |

Important terms:

| Term | Meaning |
|---|---|
| Visibility timeout | Message hidden while being processed |
| DLQ | Dead-letter queue for failed messages |
| Long polling | Reduces empty responses |

Exam rules:

- Decouple app tiers → SQS.
- Failed messages after retries → DLQ.
- Need ordered messages → FIFO.

### SNS

SNS is pub/sub messaging.

Use for:

- Fanout
- Notifications
- CloudWatch alarm emails
- Send same event to multiple SQS queues/Lambda functions

Exam rule:

- One message to many subscribers → SNS.

### Step Functions

Step Functions orchestrates workflows.

Use for:

- Multi-step process
- Retries
- Error handling
- Human approval
- Long-running workflows

Exam rule:

- Coordinate many Lambda functions/services → Step Functions.

### EventBridge vs SNS vs SQS

| Need | Service |
|---|---|
| Event routing from AWS/SaaS/custom apps | EventBridge |
| Fanout notification | SNS |
| Durable queue and decoupling | SQS |
| Workflow orchestration | Step Functions |

---

## 17. Reliability and disaster recovery

### High availability

High availability means the workload continues running when a component fails.

Use:

- Multiple AZs
- Load balancers
- Auto Scaling
- RDS Multi-AZ
- NAT Gateway per AZ
- Health checks
- Managed services

### RTO and RPO

| Term | Meaning |
|---|---|
| RTO | How fast you must recover |
| RPO | How much data loss is acceptable |

### DR strategies

| Strategy | Cost | Recovery speed | Meaning |
|---|---:|---:|---|
| Backup and restore | Low | Slow | Restore from backups |
| Pilot light | Low-medium | Medium | Core components running |
| Warm standby | Medium-high | Faster | Scaled-down full environment |
| Active-active multi-site | Highest | Fastest | Full production in multiple Regions |

Exam rules:

- Lowest cost DR → Backup and restore.
- Very low RTO/RPO → Active-active.
- Core infra running but not full scale → Pilot light.
- Scaled-down working copy → Warm standby.

### Route 53 routing policies

| Routing policy | Use |
|---|---|
| Simple | Basic single record |
| Weighted | Split traffic by percentage |
| Latency | Lowest latency Region |
| Failover | Active-passive DR |
| Geolocation | Based on user location |
| Geoproximity | Location plus bias |
| Multi-value answer | Return multiple healthy records |

Exam rules:

- Active-passive failover → Failover routing.
- Gradual migration or A/B test → Weighted routing.
- Route to lowest latency endpoint → Latency routing.
- Route by country/continent → Geolocation routing.

### Application Recovery Controller

Amazon Application Recovery Controller helps manage recovery readiness and failover for applications.

Know high-level:

- Readiness checks
- Routing controls
- Zonal shift / recovery features

---

## 18. Content delivery

### CloudFront

CloudFront is AWS CDN.

Use for:

- Static content acceleration
- Video/image delivery
- Global caching
- API acceleration
- Secure content delivery

Important concepts:

| Concept | Meaning |
|---|---|
| Distribution | CloudFront configuration |
| Origin | Source, such as S3/ALB/EC2 |
| Cache behavior | Rules by path/pattern |
| TTL | Cache duration |
| Invalidation | Remove cached object |
| OAC | Secure S3 origin access |

Exam rules:

- Global static content → CloudFront.
- Private S3 content through CDN → CloudFront Origin Access Control.
- Remove updated cached file → Invalidation.
- HTTPS certificate for CloudFront → ACM in `us-east-1`.

### Global Accelerator

Global Accelerator uses AWS global network and static anycast IPs.

Use when:

- Need static global IPs.
- Need accelerate TCP/UDP apps.
- Need fast regional failover.

CloudFront is for caching/content. Global Accelerator is for network acceleration without caching.

---

## 19. Cost and performance optimization

### Cost tools

| Tool | Use |
|---|---|
| Cost Explorer | Analyze spending trends |
| AWS Budgets | Alerts for cost/usage/reservation/Savings Plans |
| Cost and Usage Report | Detailed billing data |
| Trusted Advisor | Recommendations |
| Compute Optimizer | Right-size EC2/EBS/Lambda/ASG |
| Savings Plans | Commitment discount |
| Reserved Instances | Instance reservation discount |

Exam rules:

- Alert when cost exceeds threshold → AWS Budgets.
- Analyze past spending → Cost Explorer.
- Detailed cost data to S3 → Cost and Usage Report.
- Right-size resources → Compute Optimizer.
- General AWS recommendations → Trusted Advisor.

### Performance optimization examples

| Problem | Likely solution |
|---|---|
| EC2 CPU high | Scale out/increase size/check app |
| EC2 memory high | CloudWatch Agent + scale/tune |
| RDS read-heavy | Read replicas / ElastiCache |
| Static content slow globally | CloudFront |
| DynamoDB latency | DAX / key design / capacity |
| App trace bottleneck | X-Ray |
| ALB 5xx errors | Check target health/app errors |

---


## 19.5 Lower-frequency in-scope AWS services and features

The SOA-C03 service list is broad. You do not need deep specialization in every service, but you should know what these lower-frequency in-scope services are for.

| Service or feature | Exam-level meaning |
|---|---|
| Athena | Query data in S3 with SQL; common for log analysis and ad hoc investigation |
| AWS Data Firehose | Deliver streaming data to destinations such as S3, OpenSearch, Redshift, and third-party endpoints |
| Amazon SES | Managed email sending service for application or notification email |
| AWS Control Tower | Multi-account landing zone setup and governance |
| AWS Resource Access Manager | Share supported AWS resources across accounts or within AWS Organizations |
| VPC IPAM | Plan, monitor, and manage IP address allocations across VPCs and accounts |
| Route 53 Resolver DNS Firewall | Filter and control DNS queries from VPCs |
| Egress-only internet gateway | IPv6 outbound-only internet access for private subnets |
| AWS Storage Gateway | Hybrid storage bridge between on-premises environments and AWS storage |
| Amazon Macie | Discover and help protect sensitive data in S3 |
| AWS Audit Manager | Collect evidence and map AWS usage to compliance frameworks |
| Amazon Inspector | Automated vulnerability management for EC2, container images, and Lambda |
| AWS Health | Account-specific events and operational notifications |
| Service Quotas | View and request quota increases |

Fast distinction table:

| Requirement | Likely answer |
|---|---|
| SQL over S3 logs | Athena |
| Stream logs/events into S3/OpenSearch | Data Firehose |
| Govern many AWS accounts from a landing zone | Control Tower |
| Share a subnet, Transit Gateway, or other supported resource | AWS RAM |
| Manage overlapping or growing VPC CIDR needs | VPC IPAM |
| Block malicious domains at DNS layer | Route 53 Resolver DNS Firewall |
| Private IPv6 instances need outbound internet only | Egress-only internet gateway |
| On-premises app needs AWS-backed file/tape/volume storage | Storage Gateway |

---

## 20. Troubleshooting playbooks

### EC2 cannot reach internet

For public subnet:

1. Route table has `0.0.0.0/0 -> Internet Gateway`.
2. Instance has public IP/EIP.
3. Security group allows outbound.
4. NACL allows outbound and return traffic.
5. OS firewall allows.

For private subnet:

1. Route table has `0.0.0.0/0 -> NAT Gateway`.
2. NAT Gateway is in public subnet.
3. NAT Gateway has Elastic IP.
4. Public subnet routes to Internet Gateway.
5. NACL and security group allow traffic.

### Cannot SSH to EC2

Check:

1. Security group inbound TCP 22 from your IP.
2. NACL inbound 22 and outbound ephemeral ports.
3. Instance has public IP or private network path.
4. Correct key pair.
5. Correct username.
6. OS firewall.
7. Route table.

Better exam answer often:

> Use Systems Manager Session Manager instead of SSH.

### ALB returns 503

Likely cause: no healthy targets.

Check:

1. Target group health.
2. Health check path.
3. Health check port.
4. App running.
5. ALB security group outbound to target.
6. Target security group inbound from ALB security group.
7. NACLs.

### RDS connection fails

Check:

1. App security group can reach RDS security group.
2. Correct DB port.
3. Correct subnet routing.
4. NACLs.
5. RDS public accessibility if external access needed.
6. Credentials.
7. DNS endpoint.
8. KMS permissions if encrypted operation fails.

### S3 AccessDenied

Check:

1. IAM policy.
2. Bucket policy.
3. Explicit Deny.
4. Block Public Access.
5. Object ownership.
6. KMS key policy and `kms:Decrypt`.
7. VPC endpoint policy.
8. SCP.

### Systems Manager instance not managed

Check:

1. SSM Agent installed/running.
2. IAM role attached.
3. Required SSM permissions.
4. Network path to SSM endpoints.
5. VPC endpoints if private.
6. Correct Region.

### CloudFormation stack failed

Check:

1. Stack events.
2. Failed resource reason.
3. IAM permissions.
4. Resource quotas.
5. Invalid parameters.
6. Dependencies.
7. Rollback state.
8. Drift/manual changes.

---

## 21. Fast service-selection table

| Scenario | Service |
|---|---|
| Who changed/deleted resource | CloudTrail |
| Metrics/alarms | CloudWatch |
| Logs | CloudWatch Logs |
| Query logs | CloudWatch Logs Insights |
| EC2 memory/disk metrics | CloudWatch Agent |
| Resource compliance | AWS Config |
| Network metadata logs | VPC Flow Logs |
| Network path analysis | Reachability Analyzer |
| Threat detection | GuardDuty |
| Vulnerability scanning | Inspector |
| Sensitive data in S3 | Macie |
| Central security findings | Security Hub |
| Web attack filtering | WAF |
| DDoS protection | Shield |
| Encryption keys | KMS |
| Rotating secrets | Secrets Manager |
| Config/simple secrets | Parameter Store |
| Private EC2 shell | Session Manager |
| Commands on many EC2 | Run Command |
| Patch EC2 | Patch Manager |
| Automated remediation | SSM Automation / Lambda |
| Repeatable infrastructure | CloudFormation |
| Preview infra update | Change set |
| Multi-account stacks | StackSets |
| Detect infra manual change | Drift detection |
| Approved infra catalog | Service Catalog |
| Container registry | ECR |
| Serverless containers | ECS Fargate |
| Kubernetes | EKS |
| Queue | SQS |
| Pub/sub fanout | SNS |
| Workflow orchestration | Step Functions |
| Event routing/schedule | EventBridge |
| Public subnet internet | Internet Gateway |
| Private subnet outbound internet | NAT Gateway |
| Private S3 access | Gateway VPC Endpoint |
| Private AWS API access | Interface VPC Endpoint |
| Many VPC connections | Transit Gateway |
| Two VPC connections | VPC Peering |
| Dedicated on-prem connection | Direct Connect |
| Encrypted tunnel | Site-to-Site VPN |
| DNS | Route 53 |
| CDN | CloudFront |
| Global static IP acceleration | Global Accelerator |
| HTTP/HTTPS load balancing | ALB |
| TCP/UDP load balancing | NLB |
| Auto replace EC2 | Auto Scaling Group |
| Relational DB | RDS/Aurora |
| DB high availability | RDS Multi-AZ |
| DB read scaling | Read Replica |
| NoSQL | DynamoDB |
| DynamoDB cache | DAX |
| DB/app cache | ElastiCache |
| Shared Linux file system | EFS |
| Windows file system | FSx for Windows |
| Central backup | AWS Backup |
| Cost alert | AWS Budgets |
| Cost analysis | Cost Explorer |
| Right sizing | Compute Optimizer |
| Recommendations | Trusted Advisor |

---

## 22. Exam decision rules

### Rule 1: CloudWatch vs CloudTrail vs Config

| Question asks | Answer |
|---|---|
| What is happening now? | CloudWatch |
| What did logs say? | CloudWatch Logs |
| Who made this API call? | CloudTrail |
| What changed in resource config? | AWS Config |
| Is resource compliant? | AWS Config |

### Rule 2: RDS Multi-AZ vs Read Replica

| Need | Answer |
|---|---|
| Automatic failover | Multi-AZ |
| Higher availability | Multi-AZ |
| Read scaling | Read Replica |
| Reporting workload | Read Replica |
| Cross-Region disaster recovery with readable copy | Cross-Region Read Replica |

### Rule 3: NAT vs VPC endpoint

| Need | Answer |
|---|---|
| Private EC2 needs general internet | NAT Gateway |
| Private EC2 needs S3/DynamoDB only | Gateway Endpoint |
| Private EC2 needs AWS API privately | Interface Endpoint |

### Rule 4: SQS vs SNS vs EventBridge

| Need | Answer |
|---|---|
| Queue and decouple | SQS |
| Fanout notifications | SNS |
| Route events from AWS/SaaS/custom apps | EventBridge |
| Workflow steps/retries | Step Functions |

### Rule 5: ALB vs NLB

| Need | Answer |
|---|---|
| HTTP path routing | ALB |
| Host-based routing | ALB |
| TCP/UDP | NLB |
| Static IP for load balancer | NLB |
| Extreme performance | NLB |

### Rule 6: IAM access problem

When access is denied, check:

1. Identity policy.
2. Resource policy.
3. Explicit deny.
4. Permissions boundary.
5. SCP.
6. Session policy.
7. KMS key policy, if encrypted.

---

## 23. Practice questions

### Question 1
An EC2 instance in a private subnet needs to download software updates. It must not be reachable from the internet. What should you configure?

**Answer:** NAT Gateway in a public subnet and route private subnet outbound traffic to it.

### Question 2
A company needs to know which IAM principal deleted an S3 bucket policy.

**Answer:** CloudTrail.

### Question 3
You need an alarm when application logs contain `ERROR`.

**Answer:** CloudWatch Logs metric filter + CloudWatch Alarm + SNS.

### Question 4
A company wants to detect public S3 buckets automatically.

**Answer:** AWS Config rule.

### Question 5
An application must automatically replace unhealthy EC2 instances.

**Answer:** Auto Scaling Group.

### Question 6
A web application must run across multiple AZs and route users only to healthy instances.

**Answer:** ALB + target group health checks + Auto Scaling Group across multiple AZs.

### Question 7
A database must automatically fail over if the primary AZ fails.

**Answer:** RDS Multi-AZ.

### Question 8
A database has too many read queries.

**Answer:** Add read replicas and send read traffic to them.

### Question 9
Private EC2 instances need access to S3 without using NAT Gateway.

**Answer:** S3 Gateway VPC Endpoint.

### Question 10
Private EC2 instances need access to Systems Manager without internet.

**Answer:** Interface VPC endpoints for SSM, SSMMessages, and EC2Messages.

### Question 11
A company needs shell access to EC2 without opening SSH.

**Answer:** Systems Manager Session Manager.

### Question 12
A company needs to run a command on 500 EC2 instances.

**Answer:** Systems Manager Run Command.

### Question 13
A company needs to patch instances every Sunday.

**Answer:** Systems Manager Patch Manager with Maintenance Window.

### Question 14
A company needs repeatable infrastructure and wants to preview changes.

**Answer:** CloudFormation with change sets.

### Question 15
A company must deploy the same stack to many accounts and Regions.

**Answer:** CloudFormation StackSets.

### Question 16
An S3 object encrypted with SSE-KMS gives AccessDenied even though the user has `s3:GetObject`.

**Answer:** The user likely lacks KMS `Decrypt` permission or key policy access.

### Question 17
A company needs automatic rotation of a database password.

**Answer:** AWS Secrets Manager.

### Question 18
A company needs to store application configuration paths like `/prod/app/db_url`.

**Answer:** Systems Manager Parameter Store.

### Question 19
A company needs to find PII in S3.

**Answer:** Amazon Macie.

### Question 20
A company needs vulnerability scanning for ECR images.

**Answer:** Amazon Inspector.

### Question 21
A company needs one event sent to multiple SQS queues.

**Answer:** SNS fanout to SQS queues.

### Question 22
A company needs durable decoupling between order service and payment service.

**Answer:** SQS.

### Question 23
A company needs an ordered queue.

**Answer:** SQS FIFO.

### Question 24
A company needs a multi-step serverless workflow with retries.

**Answer:** Step Functions.

### Question 25
A company needs to run a cleanup Lambda every day.

**Answer:** EventBridge scheduled rule.

### Question 26
A company needs global low-latency delivery of images.

**Answer:** CloudFront.

### Question 27
A company needs static global IPs and acceleration for TCP traffic.

**Answer:** AWS Global Accelerator.

### Question 28
A company needs web protection against SQL injection.

**Answer:** AWS WAF.

### Question 29
A company needs centralized backup policies across AWS services.

**Answer:** AWS Backup.

### Question 30
A company needs to restore an accidentally deleted S3 object.

**Answer:** Enable/use S3 Versioning and restore previous version or remove delete marker.

### Question 31
A company needs objects to be undeletable for compliance until a retention date.

**Answer:** S3 Object Lock in compliance mode.

### Question 32
A company has unknown S3 access patterns and wants automatic cost optimization.

**Answer:** S3 Intelligent-Tiering.

### Question 33
A company wants to analyze historical AWS spending.

**Answer:** Cost Explorer.

### Question 34
A company wants alerts when monthly spend exceeds a threshold.

**Answer:** AWS Budgets.

### Question 35
A company wants EC2 right-sizing recommendations.

**Answer:** Compute Optimizer.

### Question 36
A company wants to detect suspicious credential use.

**Answer:** GuardDuty.

### Question 37
A company wants aggregate security findings from multiple AWS services.

**Answer:** Security Hub.

### Question 38
A company needs route traffic to a standby Region only if primary fails.

**Answer:** Route 53 failover routing with health checks.

### Question 39
A company wants to gradually shift 10% of users to a new endpoint.

**Answer:** Route 53 weighted routing.

### Question 40
A company wants to analyze request latency across microservices.

**Answer:** AWS X-Ray.

---

## 24. Readiness checklist before exam

You are ready to book the exam only when you can explain these without looking:

### Networking

- Public subnet vs private subnet
- Internet Gateway vs NAT Gateway
- Security Group vs NACL
- Gateway endpoint vs interface endpoint
- VPC peering vs Transit Gateway
- VPN vs Direct Connect
- Route 53 routing policies
- CloudFront vs Global Accelerator

### Operations

- CloudWatch vs CloudTrail vs Config
- CloudWatch Agent use cases
- CloudWatch Logs metric filters
- EventBridge automation
- Systems Manager Session Manager, Run Command, Patch Manager, Automation
- VPC Flow Logs and Reachability Analyzer

### Compute

- EC2 user data, AMI, EBS, snapshots
- Auto Scaling Group min/desired/max
- ALB vs NLB
- Health check troubleshooting
- Spot vs On-Demand vs Reserved/Savings Plans

### Storage and database

- S3 storage classes
- S3 versioning, lifecycle, replication, Object Lock
- SSE-S3 vs SSE-KMS
- EFS vs EBS vs FSx
- RDS Multi-AZ vs Read Replica
- RDS backups and snapshots
- DynamoDB basics, TTL, Streams, Global Tables, DAX
- ElastiCache use cases

### Security

- IAM role, trust policy, permissions policy
- Explicit Deny behavior
- SCP behavior
- KMS key policy and `kms:Decrypt`
- Secrets Manager vs Parameter Store
- GuardDuty, Inspector, Macie, Security Hub, WAF, Shield

### Automation and deployment

- CloudFormation stacks, change sets, StackSets, drift detection
- CodeDeploy deployment types
- ECS, ECR, Fargate basics
- Lambda, SQS, SNS, EventBridge, Step Functions

### Practice score gate

Before taking the real exam, you should be able to answer at least **32 out of the 40 practice questions** above correctly without looking. That is 80%.

If you score below 32, review the weak sections and retest yourself.

---

## 25. Final one-page memory sheet

| If the question says... | Think... |
|---|---|
| Who did it? | CloudTrail |
| Metric/alarm/log? | CloudWatch |
| Resource compliance/config? | AWS Config |
| EC2 memory/disk? | CloudWatch Agent |
| Private shell access? | Session Manager |
| Run commands fleet-wide? | Run Command |
| Patch fleet? | Patch Manager |
| Automated remediation? | SSM Automation or Lambda |
| Private subnet internet? | NAT Gateway |
| Public internet route? | Internet Gateway |
| Private S3/DynamoDB? | Gateway endpoint |
| Private AWS API? | Interface endpoint |
| Explicit subnet deny? | NACL |
| Instance firewall? | Security Group |
| HTTP/HTTPS routing? | ALB |
| TCP/UDP/static IP? | NLB |
| Replace unhealthy EC2? | Auto Scaling Group |
| DB failover? | RDS Multi-AZ |
| DB read scaling? | Read Replica |
| Rotating password? | Secrets Manager |
| Config values? | Parameter Store |
| Encryption key? | KMS |
| S3 accidental delete? | Versioning |
| S3 compliance retention? | Object Lock |
| Unknown S3 access? | Intelligent-Tiering |
| Central backups? | AWS Backup |
| Repeatable infra? | CloudFormation |
| Preview infra change? | Change set |
| Multi-account infra? | StackSets |
| Container image? | ECR |
| Serverless containers? | ECS Fargate |
| Queue? | SQS |
| Fanout? | SNS |
| Event routing/schedule? | EventBridge |
| Workflow? | Step Functions |
| Global static content? | CloudFront |
| DNS failover? | Route 53 |
| Web attack filtering? | WAF |
| Threat detection? | GuardDuty |
| Vulnerability scanning? | Inspector |
| Sensitive data in S3? | Macie |
| Cost alert? | Budgets |
| Cost analysis? | Cost Explorer |
| Right sizing? | Compute Optimizer |

---

## 26. Final exam strategy

During the exam:

1. Read the last sentence first. It usually tells you the real requirement.
2. Look for keywords: highly available, least operational overhead, cost-effective, secure, private, automated, compliant.
3. Eliminate manual answers unless the question specifically asks for manual steps.
4. Eliminate insecure answers such as public access, hardcoded keys, or broad permissions.
5. For multiple-response questions, select exactly the number required.
6. Do not leave blanks. There is no penalty for guessing.
7. Prefer AWS managed services.
8. Prefer least privilege.
9. Prefer multi-AZ when availability is required.
10. Prefer automation for operations.

---

## 27. Can you take the certificate after this document?

Yes, if all three are true:

1. You understand every table and rule in this document.
2. You can answer at least 32/40 practice questions without looking.
3. You can mentally troubleshoot VPC, IAM, CloudWatch, RDS, S3, and Systems Manager scenarios.

No, not yet, if:

- You only memorized names but cannot explain why an answer is correct.
- You confuse CloudTrail/CloudWatch/Config.
- You confuse NAT Gateway/Internet Gateway/VPC endpoints.
- You confuse RDS Multi-AZ/read replica.
- You cannot troubleshoot AccessDenied.
- You cannot explain Systems Manager requirements.

If you fail the readiness gate, do not panic. The fix is simple: reread weak sections and redo the questions until the answers feel obvious.

---

## Official reference sources used to build this document

- AWS Certified CloudOps Engineer – Associate certification page: https://aws.amazon.com/certification/certified-cloudops-engineer-associate/
- AWS Certified CloudOps Engineer – Associate SOA-C03 exam guide: https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/sysops-administrator-associate-03.html
- AWS SOA-C03 in-scope services: https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/soa-03-in-scope-services.html

