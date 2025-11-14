Ansible Automation Platform Network Drift Demo
=========
This repository includes Config-as-code to build the network drift demo on the Network Workshop lab found in demo.redhat.com.
The demo includes a workflow that checks for network drift by comparing running configurations against a Source of Truth in this repository housed in the hostvars of each managed device.

Notes
=========
1. Playbook in the CAC_playbooks directory will set up the Network Drift demo. Run the playbooks in numerical order. 1-5.
2. This demo and Config-as-Code works with RHPDS "Network Workshop"
3. This demo includes integration with ServiceNow.

Day 0 - Configuration as code (CAC) a repeatable build process for this demo
=========
Configuration as code give you an easy way to recover/move your ansible related artifacts to a new platform.  That includes your hardcoded credentials.  The hardcoded credentials can be safely vaulted in an ansible vault file.  Check out the files/vault-example.yml to setup your vault.yml. 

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

Deploy the Network Drift demo from CAC_playbooks
=========

1. Manually create a project in the your demo environment pointing to this repository.
Be sure to name it "Network Drift" and choose "Organization" "Red Hat compute organization"
2. Create templates using the following playbooks. Using the following inputs. <br>
   Inventory - "Demo Inventory" <br>
   Credentials - "Controller Credential" <br>
   Project - "Network Drift" <br>
   Execution Environment - "Default Execution Environment <br>
   Playbooks - See below
   Once you make the first template, you can make several copies and just change the playbook to run. <br>
   The "Create ServiceNOW credential" template will also need a vault credential attached to add your SNOW password.
3. Change the username and password in the "registry.redhat.io credential" to use your credentials
4. Add "controller_ip: FQDN of your AAP" to the localhost hostvars in the Demo inventory.

**The playbooks**

[Create a ServiceNOW credential type](https://gitlab.com/mlowcher/network_drift/-/blob/main/CAC_playbooks/1_add_cred_types.yml?ref_type=heads "1_add_cred_types.yml") <br>
[Create ServiceNOW credential](https://gitlab.com/mlowcher/network_drift/-/blob/main/CAC_playbooks/2_add_credentials.yml?ref_type=heads "2_add_credentials.yml") <br>
[Clone Inventory](https://gitlab.com/mlowcher/network_drift/-/blob/main/CAC_playbooks/3_clone_inventory.yml?ref_type=heads "3_clone_inventory.yml") <br>
[Create network-ee](https://gitlab.com/mlowcher/network_drift/-/blob/main/CAC_playbooks/4_create_ee.yml?ref_type=heads "4_create_ee.yml") <br>
[Add Drift Detect and Push Config templates](https://gitlab.com/mlowcher/network_drift/-/blob/main/CAC_playbooks/5_add_network_drift_templates.yml?ref_type=heads "5_add_network_drift_templates.yml") <br>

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