# securegate

## Overview
- Infra as Code: Terraform + Ansible
- App: language-specific under `application/`

## Repo layout
- `infra/terraform`: provisioning
- `infra/ansible`: configuration management
- `infra/scripts`: bootstrap scripts
- `application/`: application code

## Quick start (example)
1) Terraform
- cd infra/terraform
- terraform init
- terraform plan
- terraform apply

2) Ansible
- cd infra/ansible
- ansible-playbook -i inventory/hosts.yml playbooks/site.yml

## Notes
- Do NOT commit secrets, tfstate, private keys.
