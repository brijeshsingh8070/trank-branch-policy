# Azure Resource Group Deployment using Terraform

## Overview

This project demonstrates how to deploy multiple Azure Resource Groups using Terraform with the `for_each` meta-argument and a `map` variable. This approach eliminates duplicate code and enables scalable, reusable, and maintainable Infrastructure as Code (IaC).

## Workflow

1. Configure the Azure provider.
2. Define Resource Group details in a map variable.
3. Terraform iterates through the map using `for_each`.
4. A Resource Group is created for each map entry.
5. Validate the configuration.
6. Review the execution plan.
7. Apply the configuration to provision resources.

## Benefits

- Reusable Infrastructure as Code
- No duplicate resource definitions
- Easy to add or remove Resource Groups
- Scalable and maintainable design
- Enterprise-ready deployment approach

## Prerequisites

- Azure Subscription
- Azure CLI
- Terraform
- Appropriate Azure permissions

## Terraform Commands

- Initialize
- Validate
- Plan
- Apply
- Destroy (when required)

## Learning Outcomes

- Terraform Basics
- Azure Resource Groups
- `for_each`
- `map` Variables
- Infrastructure as Code (IaC)

---
**Author:** Brijesh Pratap Singh  
**Technology:** Azure | Terraform | Infrastructure as Code