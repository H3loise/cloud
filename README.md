
# Démarrer le projet

```bash
docker compose up -d
```


# Mise en place Docker


# Mise en place Kubernetes

https://helene-coullon.fr/pages/ue-nuage-login-23-24/tuto-gke/

# Terraform
## Docker
https://helene-coullon.fr/pages/ue-terraform-fil-24-25/tuto-docker/

After first main.tf file :
```bash
terraform init
```

Run terraform locally :
```bash
terraform plan
terraform apply
```

Debug running terraform :
```bash
docker ps # watch running containers
terraform state list # show all containers
terraform state show docker_container.db
```

Shutdown service :
```bash
terraform destroy
```

## GKP
