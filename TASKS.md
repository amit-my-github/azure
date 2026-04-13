## ✅ **TASK 1: CLI → Linux VM → Angular App (Manual Deployment)**

* Azure CLI: VM provisioning (with Bicep or ARM)
* Resource hierarchy:

  * `mg-dev → sub-dev → rg-angular-dev → vm-angular-dev`
* Manual upload of Angular app via SCP or ZIP
* Host using NGINX

---

## ✅ **TASK 2: CLI → Linux VM → ASP.NET Core Web API**

* Similar setup to Task 1
* ASP.NET Core runtime installed
* Deployed manually via `scp` or Git pull
* Hosted via Kestrel + NGINX reverse proxy

---

## ✅ **TASK 3: CI/CD Pipeline (Azure DevOps)**

* YAML pipelines for Angular and ASP.NET Core
* Resource structure respected:
* `rg-angular-dev`, `rg-api-dev`
* Bicep/ARM included in pipeline to provision resources (infra + app deployment)
* Uses Azure DevOps CLI and YAML


