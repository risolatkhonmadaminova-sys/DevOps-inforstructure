# DevOps Infrastructure Repository

## Project Goal
Create a complete DevOps repository including Terraform, Ansible, Kubernetes, Docker, Monitoring, and CI/CD workflow.

## Structure
- terraform/ : Infrastructure as Code with Terraform
- ansible/ : Configuration management with Ansible
- kubernetes/ : Kubernetes manifests
- docker/ : Docker images
- monitoring/ : Prometheus monitoring config
- .github/workflows/ : GitHub Actions CI/CD workflow

## How to Use
1. Apply Terraform: `terraform init && terraform apply`
2. Run Ansible playbook: `ansible-playbook ansible/playbook.yml`
3. Deploy Kubernetes manifests: `kubectl apply -f kubernetes/`
4. Build Docker image: `docker build -t my-app docker/`
5. Monitor with Prometheus: `prometheus --config.file=monitoring/prometheus.yml`

conflict line
different line
