Ansible deployment for Recipeee (fullstack)

This folder contains an opinionated Ansible playbook and roles to deploy the Recipeee fullstack app (frontend + backend) to one or more Ubuntu servers.

High-level features:
- Build frontend (Vite) and backend (Maven) locally or on the target host (controlled by vars)
- Deploy backend WAR into Tomcat 10.x
- Deploy frontend static files to nginx
- Option to install MySQL on the target host (defaults to disabled)

See `playbook.yml` and `inventory/hosts.ini` for example usage.

Quick start
1. Edit `inventory/hosts.ini` to replace `REPLACE_WITH_IP` and user if needed.
2. Decide whether to build locally (control machine) or on the remote host by setting `frontend_build_local` / `backend_build_local` in `playbook.yml`. NOTE: building locally requires Node and Maven on the control node.
3. Run the playbook from this folder (example):

```powershell
cd ansible
ansible-playbook -i inventory/hosts.ini playbook.yml --extra-vars "frontend_build_local=true backend_build_local=true"
```

If you prefer to build on the remote server (recommended if your control machine is Windows and you don't have a Linux-like build environment), set `*_build_local=false` and ensure `maven`/`node` are installed on the server or change the playbook to install them before building.

Useful variables in `playbook.yml` (change as needed):

- `app_user` / `app_group`: Linux user which will own deployed files and run Tomcat
- `deploy_dir`: base directory for app files
- `tomcat_install_dir`: where Tomcat will be installed (defaults to /opt/tomcat)
- `tomcat_service_name`: the systemd service name that will be created
- `tomcat_version`: version of Tomcat tarball used for deployment
- `install_mysql`: whether the playbook should install MySQL on the target server

Notes about DB and credentials
- The application's `application.properties` currently uses a MySQL connection at `localhost:3306`. If you want to use a managed DB or a separate DB host, update `recipeee/src/main/resources/application.properties` or override via environment variables. When `install_mysql=true`, the playbook will install a local MySQL server — you must update the DB user/password accordingly and create a database/schema for `recipeee`.

Next steps / TODOs you may want to add:
- Add TLS (Let's Encrypt) configuration in nginx role
- Run the backend app as a self-contained Spring Boot jar (if you prefer not to use external Tomcat)
- Add health checks, monitoring (Prometheus/Alerting), and zero-downtime deployments



Important: This playbook is a starting point — adapt host names, credentials and secrets to your environment before running.

Supported OS (tested): Ubuntu 20.04/22.04 (apt-based). It can be adapted for other distros.
