# Ansible Project Template

## 📌 Overview
This project uses **Ansible** to automate the deployment of applications and services.  
The structure is organized into multiple **playbooks** and **roles** to make it easy to maintain and extend for different environments like `dev`, `test`, and `prod`.

---

## 📂 Project Structure
```bash
ansible-project/
├── ansible.cfg              # Ansible configuration
├── inventory/               # Inventory for each environment
│   ├── dev/
│   │   └── hosts.ini
│   ├── test/
│   │   └── hosts.ini
│   └── prod/
│       └── hosts.ini
├── group_vars/              # Group variables
│   ├── all.yml
│   └── test.yml
├── playbooks/               # Playbooks for deployment
│   ├── deploy_app.yaml
│   ├── deploy_postgres.yaml
│   ├── deploy_mongo.yaml
│   └── site.yaml            # Master playbook to run all deployments
├── roles/                   # Reusable roles
│   ├── app/
│   │   ├── tasks/main.yml
│   │   └── templates/
│   ├── postgres_docker/
│   │   └── tasks/main.yml
│   └── mongo_docker/
│       └── tasks/main.yml
└── README.md
```


## ⚙️ Configuration

``` bash
# ansible.cfg
[defaults]
roles_path = ./roles
inventory = ./inventory/dev/hosts.ini
host_key_checking = False
```

``` bash
# inventory/dev/hosts.ini

[app_servers]
10.2.21.100 ansible_user=ubuntu ansible_password=123456 ansible_become_password=123456

[db_servers]
10.2.21.176 ansible_user=ubuntu ansible_password=123456 ansible_become_password=123456

```
## 🚀 Usage
### Check connection

``` bash
ansible all -m ping
```
### Run a single playbook

``` bash
ansible-playbook playbooks/deploy_postgres.yaml -i inventory/test/hosts.ini
```

### Run all playbooks (using site.yaml)

``` bash
ansible-playbook playbooks/site.yaml -i inventory/prod/hosts.ini
```
## 🧩 Example site.yaml

``` bash
# site.yaml
- import_playbook: deploy_postgres.yaml
- import_playbook: deploy_mongo.yaml
- import_playbook: deploy_app.yaml
```

