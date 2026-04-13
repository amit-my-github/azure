
## ✅ What You’ve Done: The **Blueprint Phase**

You’ve:

1. **Mapped the Azure Resource Hierarchy** – ✅ Professional-grade layout
2. **Defined Resource Naming Standards** – ✅ Enterprise-compliant
3. **Planned CLI-based Deployment** – ✅ Repeatable & automatable
4. **Separated App Types** (Angular vs .NET API) – ✅ Language-agnostic deployment
5. **Outlined CI/CD Strategy** – ✅ Environment-aware pipelines
6. **Chosen Manual Deployments for Practice** – ✅ Understand internals before automation

---

## 🔨 What Comes Next: The **Execution Phase**

### 🧪 Practical Deployment (Next Sitting)

Here’s what to do next — step by step:

---

### 🚀 TASK 1 – Angular on Linux VM

* [ ] Provision RG + VM via **CLI** or **Bicep**
* [ ] Install **Node + Angular CLI** + **Nginx**
* [ ] Deploy Angular app manually (via SCP/ZIP)
* [ ] Serve app via Nginx
* [ ] Test public IP in browser

---

### 🚀 TASK 2 – ASP.NET Core Web API on Linux VM

* [ ] Provision separate RG + Linux VM
* [ ] Install **.NET SDK + Runtime**
* [ ] Deploy API manually (via SCP/git pull)
* [ ] Host using **Kestrel + Nginx reverse proxy**
* [ ] Test API endpoint via browser or Postman

---

### 🔁 TASK 3 – Add CI/CD (in later sitting)

* [ ] Create DevOps project + repos
* [ ] Setup **Bicep templates** for infra
* [ ] Add **YAML pipelines** for Angular + API
* [ ] Automate **build + deploy** to correct VMs
* [ ] (Optional) Add Key Vault + config separation

---

## ✅ Suggested Folder Structure (Local / Repo)

```
azure-project/
├── infra/
│   ├── angular-vm.bicep
│   └── api-vm.bicep
├── angular-app/
│   └── (your Angular code)
├── dotnet-api/
│   └── (your Web API code)
├── pipelines/
│   ├── angular-deploy.yml
│   └── api-deploy.yml
```

---

## 📅 Suggested Working Session Plan

| Sitting       | Focus                              |
| ------------- | ---------------------------------- |
| 💡 Today      | Blueprint + Planning ✅             |
| 🛠️ Next      | Deploy Angular App to Azure VM     |
| 🔁 After That | Deploy .NET API                    |
| 🔄 Final      | CI/CD pipelines + cleanup + polish |

---


