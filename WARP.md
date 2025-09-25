# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Repository Overview

This is `terraform-aws-modules/terraform-aws-eks`, a comprehensive Terraform module for creating Amazon EKS (Kubernetes) clusters. It's one of the most popular and feature-complete EKS modules in the Terraform ecosystem, supporting multiple deployment patterns including EKS Auto Mode, managed node groups, self-managed node groups, Fargate profiles, and hybrid nodes.

## High-Level Architecture

### Core Module Structure
- **Root Module** (`main.tf`, `variables.tf`, `outputs.tf`): Creates the EKS cluster itself with all configurations
- **Sub-modules** (`modules/`): Specialized components that can be used independently or together
- **Examples** (`examples/`): Working demonstrations of different deployment patterns
- **Tests** (`tests/`): Integration test configurations that mirror examples

### Key Sub-modules
- `eks-managed-node-group/`: EKS-managed worker nodes with auto-scaling
- `self-managed-node-group/`: Custom-managed worker nodes for advanced use cases
- `fargate-profile/`: Serverless container execution profiles  
- `karpenter/`: Node auto-scaling and provisioning integration
- `hybrid-node-role/`: IAM roles for on-premises/edge computing nodes
- `_user_data/`: Internal module for generating bootstrap scripts across different AMI types

### Deployment Patterns Supported
1. **EKS Auto Mode**: Fully managed with minimal configuration
2. **Managed Node Groups**: EKS-managed EC2 instances with customization options
3. **Self-Managed Node Groups**: Full control over worker nodes
4. **Fargate**: Serverless container execution
5. **Hybrid Nodes**: On-premises or AWS Outposts integration

### Key Configuration Areas
- **Cluster Access Management**: New access entries API vs legacy aws-auth ConfigMap
- **Networking**: VPC configuration, endpoint access, security groups
- **Node Compute**: Various AMI types (AL2023, AL2, Bottlerocket, Windows)
- **Add-ons**: EKS managed add-ons (CoreDNS, VPC CNI, etc.)
- **Security**: IAM roles, IRSA (IAM Roles for Service Accounts), encryption

## Common Development Commands

### Initial Setup
```bash
terraform init
```

### Planning and Validation
```bash
# Validate Terraform configuration
terraform validate

# Plan changes
terraform plan

# Plan with variable file
terraform plan -var-file="terraform.tfvars"
```

### Testing with Examples
```bash
# Navigate to specific example
cd examples/eks-managed-node-group

# Initialize and test
terraform init
terraform plan
terraform apply --auto-approve

# Clean up
terraform destroy --auto-approve
```

### Testing User Data Generation
```bash
cd tests/user-data
terraform init
terraform plan
terraform apply --auto-approve
```

### Pre-commit Hooks (Development Quality)
```bash
# Install pre-commit hooks
pre-commit install

# Run all pre-commit hooks manually
pre-commit run --all-files

# Run specific hook
pre-commit run terraform_fmt
pre-commit run terraform_docs
```

### Documentation Generation
The module uses `terraform-docs` for automated documentation:
```bash
# Generate docs (runs automatically via pre-commit)
terraform-docs markdown table --output-file README.md --output-mode inject .
```

### Linting and Validation
```bash
# Run tflint (configured in .pre-commit-config.yaml)
tflint

# Validate all Terraform configurations
find . -name "*.tf" -exec dirname {} \; | sort -u | xargs -I {} bash -c 'cd {} && terraform validate'
```

## Development Guidelines

### Working with Examples
- Examples in `examples/` are fully functional and used for integration testing
- Each example has its own README with specific usage instructions
- Always test changes against multiple examples, especially:
  - `eks-managed-node-group` - Most common pattern
  - `karpenter` - Advanced auto-scaling
  - `eks-hybrid-nodes` - Edge computing scenarios

### Module Development Patterns
- **Conditional Resource Creation**: Uses `local.create` pattern for optional resources
- **Dynamic Blocks**: Heavily uses dynamic blocks for optional configurations
- **Data Sources**: Fetches AWS account/region context automatically
- **Tagging Strategy**: Consistent tagging with module identification

### Important Variables to Understand
- `putin_khuylo`: Required boolean (set to `true`) - anti-war statement that must be acknowledged
- `authentication_mode`: Controls cluster access method (`API_AND_CONFIG_MAP` vs `API`)
- `compute_config`: New EKS Auto Mode configuration
- `node_groups` vs `eks_managed_node_groups` vs `self_managed_node_groups`: Different node management approaches

### Testing Strategy
- Integration tests mirror examples in `tests/` directory
- Focus on user data generation testing in `tests/user-data/`
- Each test configuration validates specific functionality
- Tests use minimal AWS resources to keep costs low

### Security Considerations
- Access entries are preferred over aws-auth ConfigMap
- IRSA integration for pod-level IAM permissions
- Security group rules are managed automatically but can be customized
- Encryption at rest supported via KMS integration

### Common Troubleshooting Areas
- **Bootstrap Scripts**: Different AMI types require different user data approaches
- **Security Group Rules**: Auto-generated rules can conflict with custom rules
- **IAM Permissions**: Complex permission model between cluster, nodes, and pods
- **Networking**: VPC CNI configuration affects pod networking significantly
- **Version Compatibility**: Kubernetes version affects available features and add-ons

### Documentation Structure
- Main documentation in `docs/` directory covers advanced topics
- FAQ addresses common issues and patterns
- Upgrade guides for major version changes
- Examples serve as primary usage documentation