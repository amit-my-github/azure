| **Aspect**              | **User Authentication**                    | **Machine Authentication**                              |
| ----------------------- | ------------------------------------------ | ------------------------------------------------------- |
| **Who/What?**           | A real human logging in (admin/dev)        | Scripts, automation tools, CI/CD, VMs, apps             |
| **Login Method**        | `az login`, `az login --use-device-code`   | `az login --service-principal` or `az login --identity` |
| **Credential Type**     | Username/password or browser-based login   | App ID + Secret (or certificate) / Managed Identity     |
| **Interaction Needed?** | Yes (browser or device code)               | No (non-interactive for automation)                     |
| **Used In**             | Development, troubleshooting, Azure Portal | CI/CD pipelines, automated scripts, VMs, Functions      |

