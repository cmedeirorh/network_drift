Ansible Automation Platform Network Drift Demo
=========
This repository includes Config-as-code to build the network drift demo on the Network Workshop lab found in demo.redhat.com.
The demo includes a workflow that checks for network drift by comparing running configurations against a Source of Truth in this repository housed in the hostvars of each managed device.

Notes
=========
1. Playbook in the CAC_playbooks directory will set up the Network Drift demo. Run the playbooks in numerical order. 0-5.
2. This demo and Config-as-Code works with RHPDS "Network Workshop"
3. This demo includes integration with ServiceNow.

Day 0 - Configuration as code (CAC) a repeatable build process for this demo
=========
Configuration as code give you an easy way to recover/move your ansible related artifacts to a new platform.  That includes your hardcoded credentials.  The hardcoded credentials can be safely vaulted in an ansible vault file.  Check out the vault-example.yml to setup your vault.yml. 

[Using a remote vault file](https://github.com/ericcames/aap.dailydemo.windows/blob/main/playbooks/setup_demo.yml "Setup - Windows Daily Demo - CAC")<br>

Store your vault in another repository
```
timezone_id: America/Phoenix
vault.yml: Eric Ames
remote_vault: >-
  https://raw.githubusercontent.com/ericcames/sourcefiles/refs/heads/main/vault_ames.yml
vault.yml: Mark Lowcher
remote_vault: >-
  https://gitlab.com/mlowcher/ansible_controller/-/raw/main/vault?ref_type=heads

```

Day 1 - Run workflow for the Windows Daily Demo
=========

![alt text](https://github.com/ericcames/aap.dailydemo.windows/blob/main/images/windowswf.png "Start of workflow")

**The playbooks**

![alt text](https://github.com/ericcames/aap.dailydemo.windows/blob/main/images/ddwtemps.png "The job templates")

[Site Delete will clean everything up](https://github.com/ericcames/aap.dailydemo.windows/blob/main/playbooks/site_delete.yml "site_delete.yml")<br>

ServiceNow
========

**The playbooks**

[Create a CMDB record](https://github.com/ericcames/aap.dailydemo.windows/blob/main/playbooks/servicenow/create_ci.yml "create_ci.yml") <br>
[Create a CMDB relationship](https://github.com/ericcames/aap.dailydemo.windows/blob/main/playbooks/servicenow/create_cmdb_relationship.yml "create_cmdb_relationship.yml") <br>
[Create incident ticket](https://github.com/ericcames/aap.dailydemo.windows/blob/main/playbooks/servicenow/incident_create.yml "incident_create.yml") <br>
[Update requested item ticket](https://github.com/ericcames/aap.dailydemo.windows/blob/main/playbooks/servicenow/update_sn_req_itm.yml "update_sn_req_itm.yml") <br>

ServiceNow credential<br>
Input configuration
```
fields:
  - id: instance
    type: string
    label: Instance
  - id: username
    type: string
    label: username
  - id: password
    type: string
    label: password
    secret: true
required:
  - instance
  - username
  - password
```
Injector configuration
```
env:
  SN_HOST: '{{instance}}'
  SN_PASSWORD: '{{password}}'
  SN_USERNAME: '{{username}}'
```
# This repo includes files from the Managing Configuration Drift with Resource Modules Demo