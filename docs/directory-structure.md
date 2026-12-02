## Directory Structure

aws-network-ecs-terraform/
├── .github/
│   └── workflows/
│       └── terraform-ci.yml
├── docs/
│   └── architecture.md
├── envs/
│   └── dev/
│       ├── backend.tf
│       ├── main.tf
│       ├── outputs.tf
│       ├── providers.tf
│       ├── terraform.tfvars.example
│       └── variables.tf
├── modules/
│   ├── ecs-service/
│   │   ├── main.tf
│   │   ├── outputs.tf
│   │   └── variables.tf
│   └── vpc/
│       ├── main.tf
│       ├── outputs.tf
│       └── variables.tf
├── .gitignore
├── .pre-commit-config.yaml
└── README.md
