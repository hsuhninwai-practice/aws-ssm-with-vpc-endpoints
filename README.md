# AWS SSM Session Manager with VPC Endpoints

This Terraform project creates a private Amazon EC2 demo environment that is accessed through AWS Systems Manager Session Manager without public IP addresses or an SSH bastion host.

## Architecture

- One VPC in `ap-northeast-1`
- Three public subnets and three private subnets across the available Availability Zones
- Three Ubuntu 24.04 EC2 instances in the private subnets
- One EC2 IAM instance profile attached to `AmazonSSMManagedInstanceCore`
- Interface VPC endpoints for:
  - `ssm`
  - `ssmmessages`
  - `ec2messages`
- Security groups that restrict EC2 HTTPS egress to the VPC endpoint security group

```text
AWS CLI / local workstation
            |
            | AWS Session Manager API
            v
        AWS SSM
            |
            | Private connectivity
            v
+---------------------------+
| Interface VPC endpoints   |
| ssm / ssmmessages /       |
| ec2messages               |
+------------+--------------+
             |
             | HTTPS
             v
+---------------------------+
| Private EC2 instances     |
| Ubuntu 24.04              |
+---------------------------+
```

The EC2 instances do not need public IP addresses or direct inbound SSH access. The private subnets have route tables, but this configuration does not create a NAT gateway or internet gateway.

## Prerequisites

Install and configure:

- [Terraform](https://developer.hashicorp.com/terraform/downloads) 1.16.6 or newer
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [Session Manager plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html)
- An AWS account with permission to create VPC, EC2, IAM, and endpoint resources

The provider is configured to use the AWS CLI profile `frontend-network-acc`:

```hcl
provider "aws" {
  region  = "ap-northeast-1"
  profile = "frontend-network-acc"
}
```

Update `providers.tf` if your AWS profile or region is different. Verify AWS credentials before applying:

```bash
aws sts get-caller-identity --profile frontend-network-acc
```

## Deployment

Initialize the provider and modules:

```bash
terraform init
```

Review the planned changes:

```bash
terraform plan
```

Create the resources:

```bash
terraform apply
```

Terraform prints the instance IDs and ready-to-use AWS CLI commands after a successful apply.

## Configuration

The default values are defined in `variables.tf`.

| Variable | Default | Purpose |
|---|---|---|
| `region` | `ap-northeast-1` | Region used in resource names and endpoint service names |
| `frontend_vpc_address_space` | `10.0.0.0/16` | VPC CIDR block |
| `frontend_prefix` | `frontend` | Name prefix for resources |
| `frontend_environment` | `dev` | Environment tag |
| `frontend_public_subnet_cidr` | Three `10.0.x.0/24` CIDRs | Public subnet CIDRs |
| `frontend_private_subnet_cidr` | Three `10.0.25x.0/24` CIDRs | Private subnet CIDRs |
| `fe_instance_type` | `t3.micro` | EC2 instance type |

Override values with a `.tfvars` file:

```hcl
# example.tfvars
region           = "ap-northeast-1"
fe_instance_type = "t3.small"
```

```bash
terraform apply -var-file="example.tfvars"
```

## Project Files

| File | Purpose |
|---|---|
| `variables.tf` | Defines the region, naming, CIDR, environment, and EC2 instance variables |
| `providers.tf` | Configures the AWS provider region and AWS CLI profile |
| `versions.tf` | Sets the Terraform and AWS provider version constraints |
| `fe-vpc.tf` | Creates the VPC, public/private subnets, and private route table associations |
| `session-manager.tf` | Creates the IAM role, instance profile, Session Manager security groups, and interface VPC endpoints |
| `fe-private-instances.tf` | Finds the Ubuntu 24.04 AMI and creates three private EC2 instances |
| `outputs.tf` | Exposes instance IDs, the IAM role ARN, endpoint IDs, and Session Manager commands |
| `.terraform.lock.hcl` | Locks provider dependencies used by Terraform |

## Connecting with Session Manager

After the instances register with Systems Manager, get the connection commands:

```bash
terraform output -json session_manager_commands
```

Start a shell on an instance:

```bash
aws ssm start-session --target <instance-id> --profile frontend-network-acc
```

To extract one command with `jq`:

```bash
terraform output -json session_manager_commands | jq -r '.instance01'
```

If an instance is not immediately available, wait for the SSM agent to register:

```bash
aws ssm describe-instance-information \
  --filters Key=PingStatus,Values=Online \
  --profile frontend-network-acc
```

## Verification

Use an EC2 instance session to verify private connectivity:

```bash
ping ssm.ap-northeast-1.amazonaws.com
curl -I https://ssm.ap-northeast-1.amazonaws.com
```

Private DNS for the interface endpoints should resolve inside the VPC. The environment does not create an internet route, so commands that require public internet access may not work.

## Cleanup

Remove the demo infrastructure:

```bash
terraform destroy
```

Review the destroy plan carefully before confirming.

## Cost and Security Notes

- Interface VPC endpoints incur hourly and data-processing charges.
- The three EC2 instances and any attached EBS volumes incur charges while running.
- The EC2 security group allows HTTPS egress only to the VPC endpoint security group.
- The demo does not configure SSH inbound access or public IP addresses.
- IAM permissions should be limited to the resources and environments that the operator is authorized to manage.