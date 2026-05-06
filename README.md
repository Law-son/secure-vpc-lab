# Secure Multi-AZ VPC Lab

**Author:** Lawson Buabassah
**Lab:** AWS VPC High Availability Lab

A highly available, secure, multi-AZ VPC deployed entirely with AWS CloudFormation. The architecture demonstrates fault-tolerant network design, controlled internet access, and EC2 access exclusively via AWS Systems Manager Session Manager — no SSH keys anywhere.

---

## Architecture Overview

```
Region
└── VPC (10.0.0.0/16)
    ├── Availability Zone 1
    │   ├── Public Subnet (10.0.1.0/24)
    │   │   ├── NAT Gateway 1 (+ Elastic IP)
    │   │   └── Web Server 1  [Apache · HTTP · SSM]
    │   └── Private Subnet (10.0.11.0/24)
    │       └── App Server 1  [SSM only]
    │
    └── Availability Zone 2
        ├── Public Subnet (10.0.2.0/24)
        │   ├── NAT Gateway 2 (+ Elastic IP)
        │   └── Web Server 2  [Apache · HTTP · SSM]
        └── Private Subnet (10.0.12.0/24)
            └── App Server 2  [SSM only]

Internet Gateway → attached to VPC
Public Route Table  → 0.0.0.0/0 → Internet Gateway  (shared by both public subnets)
Private Route Table 1 → 0.0.0.0/0 → NAT Gateway 1   (AZ-1 private subnet only)
Private Route Table 2 → 0.0.0.0/0 → NAT Gateway 2   (AZ-2 private subnet only)
```

---

## Resources Deployed

| Resource | Count | Notes |
|---|---|---|
| VPC | 1 | 10.0.0.0/16, DNS enabled |
| Internet Gateway | 1 | Attached to VPC |
| Public Subnets | 2 | One per AZ, auto-assign public IP |
| Private Subnets | 2 | One per AZ, no public IP |
| Elastic IPs | 2 | One per NAT Gateway |
| NAT Gateways | 2 | One per AZ, in public subnets |
| Route Tables | 3 | 1 public (shared), 2 private (per-AZ) |
| Security Groups | 2 | Web tier (HTTP + ICMP), App tier (ICMP only) |
| IAM Role | 1 | AmazonSSMManagedInstanceCore |
| EC2 Instances | 4 | 2 web (public), 2 app (private) |

---

## Security Design

**No SSH access is permitted anywhere.** All EC2 access is through AWS Systems Manager Session Manager.

| Security Group | Inbound | Outbound |
|---|---|---|
| Web Tier | TCP 80 from `0.0.0.0/0`, ICMP from VPC CIDR | All |
| App Tier | ICMP from VPC CIDR only | All (via NAT GW) |

Private instances have **egress-only** internet access through their AZ-local NAT Gateway. They cannot be reached directly from the internet.

---

## Deployment

### Prerequisites

- AWS CLI configured (`aws configure`)
- IAM permissions to create VPC, EC2, IAM, and CloudFormation resources

### Deploy

```bash
aws cloudformation deploy \
  --template-file template.yaml \
  --stack-name secure-vpc-lab \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
      StudentName="Lawson Buabassah" \
      LabName="AWS VPC High Availability Lab" \
      ProjectTag="secure-vpc-lab"
```

### Get outputs (public IPs, instance IDs)

```bash
aws cloudformation describe-stacks \
  --stack-name secure-vpc-lab \
  --query "Stacks[0].Outputs" \
  --output table
```

### Tear down

```bash
aws cloudformation delete-stack --stack-name secure-vpc-lab
```

> **Note:** Delete the stack before removing manually — CloudFormation must release the Elastic IPs and NAT Gateways in the correct order.

---

## Validation Steps

### 1. Web tier — browser test

Copy `WebServer1URL` and `WebServer2URL` from the stack outputs and open each in a browser. You should see the Apache page showing your name, lab name, instance ID, AZ, and IP addresses.

### 2. Public ↔ Private ping (Session Manager)

Open Session Manager for any web instance and ping a private app instance:

```bash
ping <AppServer1PrivateIP>
ping <AppServer2PrivateIP>
```

Both should respond — ICMP from the VPC CIDR is allowed on the App Tier security group.

### 3. Outbound internet from private instances

Open Session Manager for an app instance and verify outbound internet through the NAT Gateway:

```bash
# Ping a public DNS server
ping -c 4 8.8.8.8

# Traceroute — the NAT Gateway EIP should appear early in the path
traceroute 8.8.8.8

# Install a package — confirms full outbound connectivity
sudo dnf install -y bind-utils
```

---

## Design Decisions

### Why two NAT Gateways instead of one?

A single NAT Gateway placed in one AZ creates a cross-AZ dependency: if that AZ fails, private instances in the other AZ lose outbound internet access. By placing one NAT Gateway in each AZ and configuring each AZ's private route table to point only to its local NAT Gateway, the two AZs are fully independent. An AZ failure takes down at most half the capacity, not the whole stack.

### AZ-scoped NAT vs AWS Regional NAT Gateway

| | AZ-scoped (this lab) | Regional NAT Gateway |
|---|---|---|
| **Count** | 2 (one per AZ) | 1 |
| **HA managed by** | You (separate route tables) | AWS internally |
| **Cross-AZ traffic charges** | None (each AZ uses its own) | None (AWS handles routing) |
| **Cost** | 2× hourly NAT GW charge | 1× hourly NAT GW charge |
| **Config complexity** | 2 route tables, 2 EIPs | 1 route table, 1 EIP |

**AWS Regional NAT Gateway** (introduced 2024) is a single NAT Gateway that AWS manages for high availability across AZs internally. You provision one resource, point all private route tables at it, and AWS ensures it remains available even during AZ failures. In this lab the same result is achieved manually with two AZ-scoped NAT Gateways and two separate private route tables — one per AZ. Replacing this lab's setup with a Regional NAT Gateway would reduce the resource count from two NAT Gateways and two EIPs to one of each, simplify routing to a single route table entry, and halve the hourly NAT Gateway cost.

### Why no VPC Endpoints for SSM?

SSM Session Manager requires the agent to reach three endpoints: `ssm`, `ec2messages`, and `ssmmessages`. In this lab the private instances reach those endpoints via the NAT Gateway, which keeps the template simpler and demonstrates that NAT Gateway egress is working correctly. In a production environment you would replace the NAT path with three VPC Interface Endpoints to keep SSM traffic off the public internet entirely and eliminate NAT Gateway data-transfer costs for SSM traffic.

### Amazon Linux 2023 + SSM Parameter Store AMI

The AMI is resolved at deploy time via SSM Parameter Store (`/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64`). This means re-deploying the stack always uses the latest AL2023 AMI without any manual AMI ID lookups. The SSM agent is pre-installed and starts automatically on AL2023, so no additional installation is needed on private instances.
