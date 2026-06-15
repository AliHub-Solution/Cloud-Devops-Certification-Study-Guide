# HashiCorp Certified: Terraform Associate (004) — Exam-Ready Guide


> **Unofficial community study guide.** This guide is not affiliated with or endorsed by the exam vendor. Exam objectives, versions, prices, and policies can change. Always verify the official exam page before booking.  
> **Last reviewed:** 2026-06-15

**Goal:** Learn enough Terraform theory, commands, configuration syntax, workflow, state, modules, and HCP Terraform concepts to pass the **HashiCorp Certified: Terraform Associate (004)** exam and actually use Terraform in cloud engineering work.

**Important truth:** This document is designed to be your main study guide, but you should still practice Terraform commands locally. Terraform is easier to pass when you have typed the workflow yourself: `init`, `fmt`, `validate`, `plan`, `apply`, `state`, `import`, and `destroy`.

---

## 0. Current exam facts

Official HashiCorp exam details for **Terraform Associate (004)**:

| Item | Details |
|---|---|
| Certification | HashiCorp Certified: Terraform Associate (004) |
| Product version tested | Terraform 1.12 |
| Exam type | Multiple choice |
| Format | Online proctored |
| Duration | 1 hour |
| Price | $70.50 USD plus applicable taxes/fees |
| Language | English |
| Validity | 2 years |
| Target candidate | Cloud Engineer with foundational Terraform knowledge |
| Recommended prerequisites | Basic terminal skills and understanding of cloud/on-prem architecture |

HashiCorp says professional experience is recommended, but you can prepare by practicing the exam objectives in a personal demo setup.

Official references:

- HashiCorp certification page: https://developer.hashicorp.com/certifications/infrastructure-automation
- Terraform Associate 004 study path: https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-study-004

---

## 1. Official exam objectives, simplified

The Terraform Associate 004 exam covers 8 major areas:

1. **Infrastructure as Code with Terraform**
2. **Terraform fundamentals**
3. **Core Terraform workflow**
4. **Terraform configuration**
5. **Terraform modules**
6. **Terraform state management**
7. **Maintain infrastructure with Terraform**
8. **HCP Terraform**

The 004 version added or emphasizes newer topics including:

- `depends_on`
- `create_before_destroy`
- Custom conditions
- Ephemeral values
- Write-only arguments
- HCP Terraform workspaces and projects
- Terraform 1.12 behavior

---

# Part 1 — Infrastructure as Code

## 1.1 What is Infrastructure as Code?

Infrastructure as Code, or IaC, means you define infrastructure using text files instead of clicking manually in a web console.

Example infrastructure:

- AWS VPC
- EC2 instance
- Security group
- S3 bucket
- Kubernetes cluster
- Azure resource group
- DNS record

Instead of creating those by hand, you write code like:

```hcl
resource "aws_s3_bucket" "logs" {
  bucket = "my-company-logs-example"
}
```

Terraform reads this code and creates the real infrastructure.

## 1.2 Why IaC matters

IaC gives you:

| Benefit | Meaning |
|---|---|
| Repeatability | Same infrastructure can be created again |
| Version control | Store infrastructure in Git |
| Review | Pull requests before infrastructure changes |
| Automation | CI/CD can deploy infrastructure |
| Consistency | Less human clicking and fewer mistakes |
| Documentation | Code becomes infrastructure documentation |
| Disaster recovery | Rebuild environments from code |
| Collaboration | Teams can work on infrastructure safely |

Exam phrase:

> If the question says “repeatable,” “version-controlled,” “automated,” or “consistent,” think **Infrastructure as Code**.

## 1.3 Terraform vs manual deployment

Manual console deployment:

- Easy at first
- Hard to repeat
- Hard to audit
- Easy to forget steps
- Bad for teams

Terraform deployment:

- Written in files
- Stored in Git
- Can be reviewed
- Can be automated
- Tracks real resources in state

## 1.4 Terraform vs configuration management

Terraform is mostly for **provisioning infrastructure**.

Tools like Ansible, Chef, Puppet, or Salt are mostly for **configuring systems**.

| Tool type | Main purpose |
|---|---|
| Terraform | Create infrastructure resources |
| Ansible/Chef/Puppet | Configure OS/applications |
| Packer | Build machine images |
| Kubernetes | Orchestrate containers |
| Vault | Manage secrets |

Terraform can run provisioners, but that is not the preferred design. Use provisioners only as a last resort.

## 1.5 Multi-cloud and provider model

Terraform is cloud-agnostic because it uses **providers**.

Examples:

- AWS provider
- AzureRM provider
- Google provider
- Kubernetes provider
- Helm provider
- GitHub provider
- Vault provider

Terraform core does not know how to create an EC2 instance by itself. The AWS provider knows that.

---

# Part 2 — Terraform fundamentals

## 2.1 Terraform architecture

Terraform has:

| Component | Purpose |
|---|---|
| Terraform Core | Reads config, builds graph, manages state, plans changes |
| Providers | Plugins that talk to APIs |
| State | Mapping between config and real infrastructure |
| Modules | Reusable Terraform configurations |
| Backend | Where state is stored |
| Registry | Source for providers and modules |

## 2.2 Terraform files

Common files:

| File | Purpose |
|---|---|
| `main.tf` | Main resources |
| `variables.tf` | Input variables |
| `outputs.tf` | Output values |
| `providers.tf` | Provider configuration |
| `versions.tf` | Terraform and provider version constraints |
| `terraform.tfvars` | Variable values |
| `.terraform.lock.hcl` | Provider dependency lock file |

Terraform loads all `.tf` files in the current directory together. File names are for human organization.

## 2.3 HCL syntax

Terraform uses HCL: HashiCorp Configuration Language.

Basic structure:

```hcl
block_type "label1" "label2" {
  argument = value
}
```

Example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-1234567890abcdef0"
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }
}
```

Here:

- `resource` is the block type.
- `aws_instance` is the resource type.
- `web` is the local name.
- `ami`, `instance_type`, and `tags` are arguments.

## 2.4 Providers

A provider is a plugin Terraform uses to manage resources.

Example:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }

  required_version = ">= 1.6.0"
}

provider "aws" {
  region = "us-east-1"
}
```

Important:

- `required_providers` tells Terraform which provider to install.
- `provider` block configures the provider.
- `terraform init` downloads providers.
- `.terraform.lock.hcl` locks provider versions for consistency.

## 2.5 Provider version constraints

Common version constraints:

| Constraint | Meaning |
|---|---|
| `= 5.1.0` | Exactly this version |
| `!= 5.1.0` | Not this version |
| `> 5.1.0` | Greater than |
| `>= 5.1.0` | Greater than or equal |
| `< 6.0.0` | Less than |
| `~> 5.0` | Allows 5.x, not 6.x |
| `~> 5.1.0` | Allows 5.1.x, not 5.2 |

Exam favorite:

`~>` is the pessimistic constraint operator.

## 2.6 Provider aliases

Use aliases when you need multiple configurations of the same provider.

Example: deploy to two AWS Regions.

```hcl
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "west"
  region = "us-west-2"
}

resource "aws_s3_bucket" "east" {
  bucket = "example-east-bucket-123"
}

resource "aws_s3_bucket" "west" {
  provider = aws.west
  bucket   = "example-west-bucket-123"
}
```

Exam phrase:

> “Use the same provider with different regions/accounts/configurations” → **provider alias**.

## 2.7 Resources

A resource creates or manages infrastructure.

```hcl
resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Allow HTTP"

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

Resource address:

```text
aws_security_group.web
```

If using module:

```text
module.network.aws_vpc.main
```

## 2.8 Data sources

A data source reads existing information. It does not create infrastructure.

Example:

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}
```

Then use it:

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
}
```

Exam rule:

| Need | Use |
|---|---|
| Create/manage something | `resource` |
| Read/query existing info | `data` |

---

# Part 3 — Core Terraform workflow

Terraform workflow:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform destroy
```

## 3.1 `terraform init`

Initializes a Terraform working directory.

It:

- Downloads providers
- Downloads modules
- Initializes backend
- Creates `.terraform/`
- Creates or updates `.terraform.lock.hcl`

Command:

```bash
terraform init
```

Useful options:

```bash
terraform init -upgrade
terraform init -reconfigure
terraform init -migrate-state
```

| Option | Meaning |
|---|---|
| `-upgrade` | Upgrade modules/providers within version constraints |
| `-reconfigure` | Reconfigure backend, ignore saved backend config |
| `-migrate-state` | Move state to new backend |

Exam phrase:

> “First command in a new Terraform directory” → `terraform init`.

## 3.2 `terraform fmt`

Formats Terraform files.

```bash
terraform fmt
```

Recursive formatting:

```bash
terraform fmt -recursive
```

Exam phrase:

> “Apply style adjustments to configuration” → `terraform fmt`.

## 3.3 `terraform validate`

Checks whether configuration is syntactically valid and internally consistent.

```bash
terraform validate
```

It does not contact all provider APIs to verify real infrastructure.

Exam phrase:

> “Check configuration syntax/validity” → `terraform validate`.

## 3.4 `terraform plan`

Creates an execution plan.

```bash
terraform plan
```

It compares:

- Configuration
- State
- Real infrastructure

Then shows what Terraform will do.

Symbols:

| Symbol | Meaning |
|---|---|
| `+` | Create |
| `-` | Destroy |
| `~` | Update in-place |
| `-/+` | Destroy and recreate |
| `<=` | Read data source |

Save plan:

```bash
terraform plan -out=tfplan
```

Apply saved plan:

```bash
terraform apply tfplan
```

Exam phrase:

> “Preview changes before applying” → `terraform plan`.

## 3.5 `terraform apply`

Applies changes.

```bash
terraform apply
```

Auto-approve:

```bash
terraform apply -auto-approve
```

Use `-auto-approve` carefully, usually in automation only after review gates.

## 3.6 `terraform destroy`

Destroys Terraform-managed resources.

```bash
terraform destroy
```

Or preview destroy:

```bash
terraform plan -destroy
```

## 3.7 Refresh behavior

Terraform refreshes state by checking real infrastructure during plan/apply by default.

Older command:

```bash
terraform refresh
```

Modern safer option:

```bash
terraform apply -refresh-only
```

Use refresh-only to update state to match real infrastructure without proposing infrastructure changes.

---

# Part 4 — Terraform configuration

## 4.1 Variables

Variables are inputs.

```hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}
```

Use variable:

```hcl
resource "aws_instance" "web" {
  instance_type = var.instance_type
}
```

## 4.2 Variable types

Common types:

```hcl
string
number
bool
list(string)
set(string)
map(string)
object({ name = string, size = number })
tuple([string, number, bool])
any
```

Examples:

```hcl
variable "allowed_ports" {
  type    = list(number)
  default = [80, 443]
}

variable "tags" {
  type = map(string)
  default = {
    Environment = "dev"
    Owner       = "cloud-team"
  }
}

variable "server" {
  type = object({
    name = string
    size = string
  })
}
```

## 4.3 Variable value precedence

Terraform loads variables from multiple places.

Common order from lower to higher priority:

1. Default value in `variable` block
2. Environment variables: `TF_VAR_name`
3. `terraform.tfvars`
4. `*.auto.tfvars`
5. `-var` and `-var-file` command-line options

Highest priority wins.

Example:

```bash
terraform apply -var="instance_type=t3.small"
```

## 4.4 Sensitive variables

```hcl
variable "db_password" {
  type      = string
  sensitive = true
}
```

Important:

- `sensitive = true` hides value in CLI output.
- It does **not** automatically encrypt state.
- Sensitive values can still exist in Terraform state.
- Use remote encrypted backend and proper access control.
- Use Vault or cloud secret managers where possible.

Exam trap:

> Marking a variable sensitive does not remove it from state.

## 4.5 Ephemeral values and write-only arguments

Terraform 1.10+ introduced ephemeral values, and Terraform 1.11+ introduced write-only arguments in some providers/resources.

Idea:

- **Ephemeral values** are available during execution but not stored in state or plan files.
- **Write-only arguments** let Terraform send a value to a provider without storing it in state.

Why this matters:

- Better handling for passwords, tokens, and temporary secrets.
- Reduces secret exposure in state.

Exam mindset:

| Scenario | Best concept |
|---|---|
| Hide value in CLI output | `sensitive = true` |
| Avoid storing temporary secret in state/plan | Ephemeral value / write-only argument |
| Manage production secrets centrally | Vault / Secrets Manager / secure secret system |

## 4.6 Outputs

Outputs show values after apply and can expose data to other configurations.

```hcl
output "instance_ip" {
  value = aws_instance.web.public_ip
}
```

Sensitive output:

```hcl
output "password" {
  value     = var.db_password
  sensitive = true
}
```

View outputs:

```bash
terraform output
terraform output instance_ip
terraform output -json
```

## 4.7 Locals

Locals define reusable expressions inside a module.

```hcl
locals {
  common_tags = {
    Project = "cloudops"
    Owner   = "team-a"
  }
}

resource "aws_s3_bucket" "logs" {
  bucket = "example-logs-123"

  tags = local.common_tags
}
```

Use locals for computed values, not user inputs.

## 4.8 References

Reference a resource attribute:

```hcl
aws_instance.web.id
```

Reference a variable:

```hcl
var.instance_type
```

Reference a local:

```hcl
local.common_tags
```

Reference data source:

```hcl
data.aws_ami.ubuntu.id
```

Reference module output:

```hcl
module.vpc.vpc_id
```

## 4.9 Expressions and functions

Terraform has built-in functions.

Examples:

```hcl
upper("dev")
lower("PROD")
length(var.subnets)
join(",", var.names)
split(",", "a,b,c")
merge(var.tags, local.extra_tags)
lookup(var.tags, "Environment", "dev")
file("userdata.sh")
templatefile("user_data.tpl", { name = "web" })
```

Common functions:

| Function | Use |
|---|---|
| `length()` | Count items |
| `merge()` | Merge maps |
| `lookup()` | Get map value with default |
| `join()` | Join list into string |
| `split()` | Split string into list |
| `file()` | Read file content |
| `templatefile()` | Render template with variables |
| `toset()` | Convert to set |
| `tolist()` | Convert to list |
| `try()` | Return first successful expression |
| `can()` | Test if expression succeeds |

## 4.10 Dependencies

Terraform automatically builds a dependency graph using references.

Example:

```hcl
resource "aws_instance" "web" {
  subnet_id = aws_subnet.public.id
}
```

Terraform knows the subnet must exist before the instance.

## 4.11 Explicit dependency: `depends_on`

Use `depends_on` only when Terraform cannot infer the dependency.

```hcl
resource "aws_instance" "web" {
  ami           = "ami-123456"
  instance_type = "t3.micro"

  depends_on = [aws_iam_role_policy.web]
}
```

Exam rule:

- Prefer implicit dependencies through references.
- Use `depends_on` for hidden dependencies.

## 4.12 Meta-arguments

Meta-arguments are special arguments available across resource types.

Common ones:

| Meta-argument | Use |
|---|---|
| `count` | Create multiple similar resources by number |
| `for_each` | Create multiple resources by map/set |
| `depends_on` | Explicit dependency |
| `provider` | Choose provider alias |
| `lifecycle` | Customize lifecycle behavior |

## 4.13 `count`

```hcl
resource "aws_instance" "web" {
  count         = 3
  ami           = "ami-123456"
  instance_type = "t3.micro"

  tags = {
    Name = "web-${count.index}"
  }
}
```

Addresses:

```text
aws_instance.web[0]
aws_instance.web[1]
aws_instance.web[2]
```

Use `count` when resources are nearly identical and index-based identity is okay.

## 4.14 `for_each`

```hcl
resource "aws_iam_user" "users" {
  for_each = toset(["alice", "bob", "charlie"])
  name     = each.key
}
```

Addresses:

```text
aws_iam_user.users["alice"]
aws_iam_user.users["bob"]
```

Use `for_each` when each item has a stable key.

Exam rule:

| Situation | Use |
|---|---|
| Simple number of identical resources | `count` |
| Named resources with stable identity | `for_each` |

## 4.15 Dynamic blocks

Dynamic blocks generate nested blocks.

Example:

```hcl
variable "ports" {
  type    = list(number)
  default = [80, 443]
}

resource "aws_security_group" "web" {
  name = "web-sg"

  dynamic "ingress" {
    for_each = var.ports

    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```

Use dynamic blocks when you need repeated nested blocks.

## 4.16 Lifecycle rules

```hcl
resource "aws_instance" "web" {
  ami           = "ami-123456"
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
    prevent_destroy       = true
    ignore_changes        = [tags]
  }
}
```

| Lifecycle rule | Meaning |
|---|---|
| `create_before_destroy` | Create replacement before destroying old resource |
| `prevent_destroy` | Block accidental destruction |
| `ignore_changes` | Ignore changes to selected attributes |
| `replace_triggered_by` | Replace when another resource/attribute changes |

Exam patterns:

- Avoid downtime during replacement → `create_before_destroy`.
- Protect critical resource from deletion → `prevent_destroy`.
- Ignore externally managed tags → `ignore_changes`.

## 4.17 Custom conditions

Custom conditions validate assumptions.

### Variable validation

```hcl
variable "environment" {
  type = string

  validation {
    condition     = contains(["dev", "stage", "prod"], var.environment)
    error_message = "Environment must be dev, stage, or prod."
  }
}
```

### Preconditions and postconditions

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  lifecycle {
    precondition {
      condition     = var.instance_type != "t2.nano"
      error_message = "t2.nano is not allowed."
    }
  }
}
```

### Check blocks

Check blocks validate infrastructure without blocking normal resource lifecycle the same way preconditions do.

```hcl
check "health_check" {
  assert {
    condition     = true
    error_message = "Health check failed."
  }
}
```

Exam idea:

| Need | Use |
|---|---|
| Validate input variable | `validation` block |
| Validate before/after resource operation | `precondition` / `postcondition` |
| Validate infrastructure assumptions | `check` block |

---

# Part 5 — Terraform state

## 5.1 What is state?

Terraform state maps your configuration to real resources.

State contains:

- Resource IDs
- Metadata
- Dependencies
- Attribute values
- Sometimes sensitive values

Default local state file:

```text
terraform.tfstate
```

Exam phrase:

> Terraform uses state to map configuration to real-world infrastructure.

## 5.2 Why state is important

Terraform needs state to know:

- What it created
- What exists now
- What changed
- What to create/update/destroy next

Without state, Terraform may not know that a resource already exists.

## 5.3 Local backend

By default, state is local.

Pros:

- Simple
- Good for learning

Cons:

- Bad for teams
- Easy to lose
- No collaboration locking by default
- May expose secrets on local machine

## 5.4 Remote backend

Remote backend stores state somewhere shared.

Examples:

- S3 backend
- HCP Terraform backend
- Azure Storage
- Google Cloud Storage
- Consul

AWS S3 backend example:

```hcl
terraform {
  backend "s3" {
    bucket = "my-terraform-state-bucket"
    key    = "prod/network/terraform.tfstate"
    region = "us-east-1"
  }
}
```

Best practices:

- Enable encryption.
- Enable versioning.
- Restrict access.
- Use state locking when available.
- Do not commit state to Git.

## 5.5 State locking

State locking prevents multiple people or processes from modifying state at the same time.

Why it matters:

- Prevents corruption
- Prevents race conditions
- Helps team collaboration

Exam phrase:

> “Prevent simultaneous state operations” → **state locking**.

## 5.6 State security

State may contain secrets. Protect it.

Do:

- Store state remotely
- Encrypt state
- Restrict backend access
- Use least privilege
- Avoid putting secrets directly in Terraform when possible
- Use Vault or cloud secret systems

Do not:

- Commit `terraform.tfstate` to Git
- Share state publicly
- Store long-term secrets in plain `.tfvars`

## 5.7 Inspecting state

Commands:

```bash
terraform state list
terraform state show aws_instance.web
terraform state pull
```

| Command | Use |
|---|---|
| `state list` | List resources in state |
| `state show` | Show one resource in state |
| `state pull` | Download current state to stdout |

## 5.8 Modifying state

Commands:

```bash
terraform state mv old.address new.address
terraform state rm aws_instance.web
terraform state replace-provider old new
```

| Command | Use |
|---|---|
| `state mv` | Rename/move resource address in state |
| `state rm` | Remove resource from state, not real infrastructure |
| `replace-provider` | Update provider source address in state |

Important:

`terraform state rm` does **not** destroy the real resource. It only makes Terraform forget it.

## 5.9 Drift

Drift means real infrastructure changed outside Terraform.

Example:

- Terraform says EC2 type is `t3.micro`.
- Someone manually changed it to `t3.small` in AWS console.

Terraform can detect drift during `plan`.

Options:

- Change Terraform code to match reality.
- Run `terraform apply` to restore desired config.
- Use `terraform apply -refresh-only` to update state only.
- Import or remove resources from state if needed.

Exam phrase:

> “Infrastructure changed outside Terraform” → **drift**.

---

# Part 6 — Modules

## 6.1 What is a module?

A module is a container for Terraform configuration.

Every Terraform directory is a module.

| Module type | Meaning |
|---|---|
| Root module | Directory where you run Terraform |
| Child module | Module called by another module |
| Published module | Module from registry or Git |

## 6.2 Why use modules?

Modules give you:

- Reuse
- Standardization
- Cleaner code
- Team patterns
- Easier maintenance

Example:

You create one VPC module and reuse it in dev, staging, and production.

## 6.3 Module structure

Typical module:

```text
modules/vpc/
  main.tf
  variables.tf
  outputs.tf
  README.md
```

## 6.4 Calling a local module

```hcl
module "vpc" {
  source = "./modules/vpc"

  cidr_block = "10.0.0.0/16"
  environment = "dev"
}
```

## 6.5 Calling a registry module

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.0.0"

  name = "my-vpc"
  cidr = "10.0.0.0/16"
}
```

Exam rule:

> Registry modules should use explicit version constraints.

## 6.6 Module sources

Module source can be:

- Local path: `./modules/vpc`
- Terraform Registry
- Git repo
- HTTP URL
- S3 bucket
- GCS bucket

Examples:

```hcl
source = "./modules/vpc"
source = "terraform-aws-modules/vpc/aws"
source = "git::https://github.com/example/modules.git//vpc?ref=v1.0.0"
```

## 6.7 Module variables and outputs

Child module variable:

```hcl
variable "cidr_block" {
  type = string
}
```

Root module passes value:

```hcl
module "vpc" {
  source     = "./modules/vpc"
  cidr_block = "10.0.0.0/16"
}
```

Child module output:

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}
```

Root module uses output:

```hcl
module.vpc.vpc_id
```

## 6.8 Module scope

Variables and resources inside a module are scoped to that module.

A child module cannot automatically access parent variables unless passed in.

A parent module cannot directly access child resources except through outputs.

Exam rule:

> Pass values into modules using variables; expose values out using outputs.

---

# Part 7 — Maintaining infrastructure

## 7.1 Import existing infrastructure

Import brings an existing real resource under Terraform management.

Classic command:

```bash
terraform import aws_s3_bucket.logs my-existing-bucket-name
```

Modern import block:

```hcl
import {
  to = aws_s3_bucket.logs
  id = "my-existing-bucket-name"
}
```

Important:

- Import adds resource to state.
- You still need matching Terraform configuration.
- Import does not automatically write full config in older workflows.

Exam phrase:

> “Bring existing infrastructure under Terraform management” → `terraform import`.

## 7.2 Taint and replace

Older command:

```bash
terraform taint aws_instance.web
```

Modern preferred method:

```bash
terraform apply -replace="aws_instance.web"
```

Use when you want Terraform to destroy and recreate a resource.

Exam phrase:

> “Force replacement of a resource” → `terraform apply -replace`.

## 7.3 Workspaces CLI

Terraform CLI workspaces allow multiple state files for the same configuration.

Commands:

```bash
terraform workspace list
terraform workspace new dev
terraform workspace select prod
terraform workspace show
```

Use carefully.

Workspaces are not always the best way to separate production and development. Many teams prefer separate directories, separate backends, or separate repos for strong environment isolation.

## 7.4 Verbose logging

Terraform uses the `TF_LOG` environment variable.

```bash
export TF_LOG=DEBUG
terraform plan
```

Log levels:

```text
TRACE
DEBUG
INFO
WARN
ERROR
```

Write logs to file:

```bash
export TF_LOG=TRACE
export TF_LOG_PATH=terraform.log
terraform apply
```

Exam phrase:

> “Troubleshoot Terraform in detail” → `TF_LOG`.

## 7.5 Environment variables

Common Terraform environment variables:

| Variable | Use |
|---|---|
| `TF_VAR_name` | Set input variable |
| `TF_LOG` | Enable logging |
| `TF_LOG_PATH` | Write logs to file |
| `TF_CLI_ARGS` | Add default CLI args |
| `TF_WORKSPACE` | Set workspace |
| `TF_IN_AUTOMATION` | Indicate automation environment |

Example:

```bash
export TF_VAR_instance_type=t3.small
terraform apply
```

---

# Part 8 — HCP Terraform

## 8.1 What is HCP Terraform?

HCP Terraform is HashiCorp’s managed Terraform platform.

It provides:

- Remote runs
- Remote state
- State locking
- Collaboration
- Workspaces
- Projects
- VCS integration
- Policy as code
- Private module registry
- Variable management
- Run history
- Governance features

Terraform Enterprise is the self-hosted enterprise version.

## 8.2 Terraform Community vs HCP Terraform

| Feature | Terraform Community | HCP Terraform |
|---|---|---|
| CLI | Yes | Yes |
| Local runs | Yes | Optional |
| Remote state | Depends on backend | Built in |
| Remote runs | No | Yes |
| Team collaboration | Manual | Built in |
| Policy as code | Manual/external | Built in features |
| Private module registry | No native hosted service | Yes |
| Run history | Local/manual | Built in |
| VCS-driven workflow | External CI needed | Built in |

Exam phrase:

> “Collaboration, governance, remote execution, private registry, policy checks” → **HCP Terraform**.

## 8.3 HCP Terraform workflow

Common VCS workflow:

1. User opens pull request.
2. HCP Terraform speculative plan runs.
3. Team reviews plan.
4. Merge to main branch.
5. HCP Terraform performs plan.
6. User approves apply if required.
7. HCP Terraform applies changes.
8. State is updated remotely.

## 8.4 Workspaces in HCP Terraform

An HCP Terraform workspace is where runs, variables, state, and settings live.

Workspace contains:

- State
- Variables
- Run history
- VCS connection
- Execution mode
- Terraform version
- Team access settings

Do not confuse:

| Type | Meaning |
|---|---|
| CLI workspace | Multiple local state namespaces |
| HCP Terraform workspace | Remote run/state/collaboration unit |

## 8.5 Projects in HCP Terraform

Projects organize workspaces.

Use projects for:

- Grouping related workspaces
- Access control organization
- Team boundaries
- Environment grouping

Example:

```text
Project: ecommerce
  Workspace: ecommerce-dev
  Workspace: ecommerce-staging
  Workspace: ecommerce-prod
```

## 8.6 HCP Terraform variable types

Variables can be:

| Type | Meaning |
|---|---|
| Terraform variable | Passed to Terraform as input variable |
| Environment variable | Set in run environment |

Sensitive variables can be hidden in UI and logs.

Examples:

- Terraform variable: `instance_type = t3.micro`
- Environment variable: `AWS_ACCESS_KEY_ID`

## 8.7 Execution modes

HCP Terraform can run Terraform remotely or coordinate local execution depending configuration.

Remote execution benefits:

- Consistent environment
- Centralized logs
- Shared state
- Governance checks
- No need for local cloud credentials in every laptop

## 8.8 HCP Terraform governance

Governance features may include:

- Role-based access control
- Team permissions
- Policy as code
- Run tasks
- Cost estimation, depending plan/features
- Private registry

Exam idea:

| Need | HCP Terraform feature |
|---|---|
| Central state and locking | Workspaces/state management |
| Team review and approval | Remote runs/run workflow |
| VCS integration | Workspace VCS connection |
| Enforce rules | Policy as code |
| Share internal modules | Private module registry |
| Organize many workspaces | Projects |

---

# Part 9 — Commands you must know

## 9.1 Core workflow commands

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform destroy
```

## 9.2 Common command table

| Command | Purpose |
|---|---|
| `terraform init` | Initialize directory, providers, modules, backend |
| `terraform fmt` | Format code |
| `terraform validate` | Validate config syntax |
| `terraform plan` | Preview changes |
| `terraform apply` | Apply changes |
| `terraform destroy` | Destroy managed infrastructure |
| `terraform output` | Show outputs |
| `terraform show` | Show state or plan |
| `terraform providers` | Show provider requirements |
| `terraform version` | Show Terraform version |
| `terraform state list` | List resources in state |
| `terraform state show` | Show resource state |
| `terraform state mv` | Move resource address in state |
| `terraform state rm` | Remove resource from state |
| `terraform import` | Import existing resource |
| `terraform workspace list` | List CLI workspaces |
| `terraform workspace new` | Create workspace |
| `terraform workspace select` | Select workspace |
| `terraform graph` | Generate dependency graph |
| `terraform console` | Evaluate expressions interactively |
| `terraform login` | Authenticate to HCP Terraform/registry |

## 9.3 Important options

| Option | Command | Meaning |
|---|---|---|
| `-upgrade` | `init` | Upgrade providers/modules |
| `-reconfigure` | `init` | Reconfigure backend |
| `-migrate-state` | `init` | Migrate state to new backend |
| `-out=tfplan` | `plan` | Save plan file |
| `-destroy` | `plan` | Plan destruction |
| `-refresh-only` | `plan/apply` | Refresh state only |
| `-replace=ADDR` | `apply` | Force replacement |
| `-auto-approve` | `apply/destroy` | Skip approval prompt |
| `-var` | `plan/apply` | Set variable |
| `-var-file` | `plan/apply` | Load variable file |
| `-recursive` | `fmt` | Format child dirs too |

---

# Part 10 — Exam decision rules

Memorize these.

## 10.1 Resource vs data

| Question asks | Answer |
|---|---|
| Create/manage infrastructure | `resource` |
| Read existing infrastructure/info | `data` |

## 10.2 Input vs output vs local

| Need | Use |
|---|---|
| User-provided value | `variable` |
| Return value from module | `output` |
| Reusable computed expression | `locals` |

## 10.3 Count vs for_each

| Need | Use |
|---|---|
| Create N identical resources | `count` |
| Create resources based on stable keys | `for_each` |
| Avoid index shifting problems | `for_each` |

## 10.4 Implicit vs explicit dependency

| Situation | Use |
|---|---|
| Resource references another resource | Implicit dependency |
| Hidden dependency not visible in references | `depends_on` |

## 10.5 State commands

| Need | Command |
|---|---|
| See resources in state | `terraform state list` |
| See one resource state | `terraform state show` |
| Rename resource address | `terraform state mv` |
| Make Terraform forget resource | `terraform state rm` |
| Import existing resource | `terraform import` |
| Force replacement | `terraform apply -replace` |

## 10.6 Sensitive data

| Need | Best answer |
|---|---|
| Hide value in CLI output | `sensitive = true` |
| Avoid storing temporary secret | Ephemeral values/write-only args |
| Store production secrets | Vault or secure secrets manager |
| Protect state | Remote encrypted backend with access control |

## 10.7 HCP Terraform

| Need | Use |
|---|---|
| Remote state and locking | HCP Terraform workspace |
| VCS-driven runs | HCP Terraform VCS integration |
| Team access controls | HCP Terraform teams/projects |
| Enforce policy | Policy as code |
| Share private modules | Private module registry |
| Organize workspaces | Projects |

---

# Part 11 — Hands-on mini lab

You should practice at least this small local workflow. You can use any cloud provider, but this example uses the `local` provider so you do not spend money.

Create a folder:

```bash
mkdir terraform-practice
cd terraform-practice
```

Create `main.tf`:

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

variable "filename" {
  type    = string
  default = "hello.txt"
}

variable "content" {
  type    = string
  default = "Hello from Terraform"
}

resource "local_file" "example" {
  filename = var.filename
  content  = var.content
}

output "file_path" {
  value = local_file.example.filename
}
```

Run:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform output
terraform state list
terraform state show local_file.example
terraform destroy
```

You must understand what each command does.

---

# Part 12 — Practice questions

## Question 1

Which command initializes a Terraform working directory and downloads required providers?

A. `terraform plan`  
B. `terraform init`  
C. `terraform validate`  
D. `terraform apply`

**Answer:** B

---

## Question 2

Which command previews infrastructure changes without applying them?

A. `terraform fmt`  
B. `terraform show`  
C. `terraform plan`  
D. `terraform state list`

**Answer:** C

---

## Question 3

What does Terraform state do?

A. Stores only provider versions  
B. Maps Terraform configuration to real infrastructure  
C. Replaces cloud credentials  
D. Stores only variable defaults

**Answer:** B

---

## Question 4

A team wants to prevent two engineers from applying Terraform changes at the same time. What feature helps?

A. State locking  
B. `terraform fmt`  
C. Local variables  
D. Provider aliases

**Answer:** A

---

## Question 5

Which block creates infrastructure?

A. `data`  
B. `output`  
C. `resource`  
D. `locals`

**Answer:** C

---

## Question 6

Which block reads information from existing infrastructure?

A. `resource`  
B. `data`  
C. `variable`  
D. `terraform`

**Answer:** B

---

## Question 7

What command formats Terraform configuration files?

A. `terraform validate`  
B. `terraform fmt`  
C. `terraform show`  
D. `terraform output`

**Answer:** B

---

## Question 8

Which command checks whether Terraform configuration is syntactically valid?

A. `terraform validate`  
B. `terraform import`  
C. `terraform graph`  
D. `terraform login`

**Answer:** A

---

## Question 9

What is the purpose of `.terraform.lock.hcl`?

A. Store Terraform state  
B. Lock provider dependency selections  
C. Store cloud credentials  
D. Store output values only

**Answer:** B

---

## Question 10

A resource must be created with a specific provider alias. Which meta-argument is used?

A. `count`  
B. `provider`  
C. `depends_on`  
D. `lifecycle`

**Answer:** B

---

## Question 11

You need to create one IAM user for each username in a set. Which is usually better?

A. `for_each`  
B. `depends_on`  
C. `terraform fmt`  
D. `output`

**Answer:** A

---

## Question 12

You need three identical test instances and do not care about stable names. Which can you use?

A. `count`  
B. `output`  
C. `terraform login`  
D. `backend`

**Answer:** A

---

## Question 13

What does `terraform state rm` do?

A. Destroys the real resource  
B. Removes the resource from Terraform state only  
C. Formats state file  
D. Imports resource into state

**Answer:** B

---

## Question 14

What command brings existing infrastructure under Terraform state management?

A. `terraform import`  
B. `terraform destroy`  
C. `terraform console`  
D. `terraform providers`

**Answer:** A

---

## Question 15

A resource changed manually in the cloud console outside Terraform. What is this called?

A. Provider aliasing  
B. Drift  
C. Formatting  
D. Module sourcing

**Answer:** B

---

## Question 16

Which lifecycle rule helps avoid downtime by creating a replacement before destroying the old resource?

A. `ignore_changes`  
B. `prevent_destroy`  
C. `create_before_destroy`  
D. `depends_on`

**Answer:** C

---

## Question 17

Which lifecycle rule prevents accidental destruction of a critical resource?

A. `prevent_destroy`  
B. `create_before_destroy`  
C. `count`  
D. `for_each`

**Answer:** A

---

## Question 18

A variable should only allow `dev`, `stage`, or `prod`. What should you use?

A. Output block  
B. Variable validation block  
C. Provider alias  
D. State locking

**Answer:** B

---

## Question 19

You want to hide a variable from normal CLI output. Which argument helps?

A. `hidden = true`  
B. `private = true`  
C. `sensitive = true`  
D. `secret = true`

**Answer:** C

---

## Question 20

Does `sensitive = true` guarantee the value is not stored in state?

A. Yes  
B. No

**Answer:** B

---

## Question 21

Which is the best place to store shared team state?

A. Git repository  
B. Local laptop only  
C. Remote backend with locking and encryption  
D. Plain text email

**Answer:** C

---

## Question 22

What is a module?

A. A cloud provider plugin  
B. A reusable container for Terraform configuration  
C. A state lock  
D. A command alias

**Answer:** B

---

## Question 23

How should a child module expose a value to the parent module?

A. Variable  
B. Output  
C. Provider block  
D. Backend block

**Answer:** B

---

## Question 24

How should a parent module pass a value into a child module?

A. Output  
B. Variable/input argument  
C. State lock  
D. `terraform show`

**Answer:** B

---

## Question 25

Which command can force Terraform to recreate a resource during apply?

A. `terraform apply -replace="resource.address"`  
B. `terraform fmt -recursive`  
C. `terraform output -json`  
D. `terraform init -upgrade`

**Answer:** A

---

## Question 26

Which environment variable enables detailed Terraform logs?

A. `TF_DEBUG`  
B. `TF_LOG`  
C. `TERRAFORM_TRACE`  
D. `TF_STATE`

**Answer:** B

---

## Question 27

Which environment variable format passes a value to Terraform variable `region`?

A. `TERRAFORM_region`  
B. `TF_VAR_region`  
C. `VAR_region`  
D. `TF_INPUT_region`

**Answer:** B

---

## Question 28

What is HCP Terraform especially useful for?

A. Manual server patching only  
B. Remote runs, collaboration, governance, and remote state  
C. Replacing all cloud providers  
D. Running containers only

**Answer:** B

---

## Question 29

What HCP Terraform concept stores state, variables, run history, and execution settings?

A. Provider  
B. Workspace  
C. Local variable  
D. Data source

**Answer:** B

---

## Question 30

What HCP Terraform feature is used to organize many workspaces?

A. Projects  
B. Count  
C. Dynamic blocks  
D. Provider aliases

**Answer:** A

---

## Question 31

Which provider version constraint allows patch updates within 5.1.x but not 5.2.0?

A. `~> 5.1.0`  
B. `~> 5.1`  
C. `>= 5.1.0`  
D. `> 5.1.0`

**Answer:** A

---

## Question 32

Which command upgrades providers and modules within version constraints during initialization?

A. `terraform init -upgrade`  
B. `terraform plan -upgrade`  
C. `terraform apply -upgrade`  
D. `terraform validate -upgrade`

**Answer:** A

---

## Question 33

Which feature should be used when Terraform cannot infer a dependency from references?

A. `depends_on`  
B. `output`  
C. `terraform login`  
D. `state list`

**Answer:** A

---

## Question 34

What is the safest general answer for protecting Terraform state in a team?

A. Commit it to Git  
B. Use local state on one engineer laptop  
C. Use encrypted remote state with access control and locking  
D. Send state file through chat

**Answer:** C

---

## Question 35

What is the main purpose of `terraform plan -out=tfplan`?

A. Format code  
B. Save a specific execution plan to apply later  
C. Delete state  
D. Import infrastructure

**Answer:** B

---

## Question 36

A team wants all infrastructure changes reviewed from Git pull requests and then applied centrally. What fits best?

A. HCP Terraform VCS-driven workflow  
B. Local-only Terraform with no backend  
C. Manual cloud console  
D. `terraform fmt`

**Answer:** A

---

## Question 37

What command shows Terraform outputs?

A. `terraform output`  
B. `terraform providers`  
C. `terraform login`  
D. `terraform graph`

**Answer:** A

---

## Question 38

What does `terraform apply -refresh-only` do?

A. Destroys resources  
B. Updates state to match real infrastructure without changing infrastructure  
C. Formats code  
D. Creates provider lock file only

**Answer:** B

---

## Question 39

A module is sourced from the Terraform Registry. What should you normally specify?

A. `version`  
B. `count.index` only  
C. `TF_LOG`  
D. `terraform state rm`

**Answer:** A

---

## Question 40

Which statement is true about Terraform providers?

A. Providers are unnecessary for cloud resources  
B. Providers are plugins Terraform uses to interact with APIs  
C. Providers only store state  
D. Providers are the same as modules

**Answer:** B

---

# Part 13 — Final exam memory sheet

Read this right before exam.

## Terraform core workflow

```bash
init → fmt → validate → plan → apply
```

Destroy:

```bash
terraform destroy
```

## Main definitions

| Term | Meaning |
|---|---|
| Provider | Plugin for API/resource type |
| Resource | Creates/manages infrastructure |
| Data source | Reads existing information |
| State | Maps Terraform config to real resources |
| Backend | Where state is stored |
| Module | Reusable Terraform configuration |
| Variable | Input |
| Output | Returned value |
| Local | Internal computed value |

## Most important commands

| Need | Command |
|---|---|
| Initialize | `terraform init` |
| Format | `terraform fmt` |
| Validate | `terraform validate` |
| Preview | `terraform plan` |
| Apply | `terraform apply` |
| Destroy | `terraform destroy` |
| Import | `terraform import` |
| List state | `terraform state list` |
| Show state item | `terraform state show` |
| Force replacement | `terraform apply -replace` |
| Enable logs | `TF_LOG=DEBUG` |

## Exam traps

- `terraform validate` does not guarantee cloud resources can actually be created.
- `sensitive = true` hides CLI output but does not automatically remove values from state.
- `terraform state rm` does not delete real infrastructure.
- `terraform import` imports into state; you still need configuration.
- Terraform loads all `.tf` files in a directory as one module.
- Provider aliases are for multiple configurations of the same provider.
- `for_each` is better than `count` when resource identity matters.
- State should not be committed to Git.
- HCP Terraform workspace is not the same thing as a CLI workspace.
- Use remote encrypted state with locking for teams.

## Final readiness checklist

You are ready when you can explain these without looking:

- What IaC is and why Terraform is useful
- What providers do
- What resources and data sources are
- `init`, `fmt`, `validate`, `plan`, `apply`, `destroy`
- What state is and why it matters
- Local vs remote backend
- State locking
- Drift
- Import
- `count` vs `for_each`
- Variables, outputs, locals
- Sensitive variables and state risk
- Modules and module sources
- Provider version constraints
- Provider aliases
- Lifecycle rules
- Custom validation
- HCP Terraform workspaces, projects, VCS workflow, and governance

If you understand this guide and score at least **85%** on the practice questions without checking answers, you are in a strong position for the Terraform Associate exam.

