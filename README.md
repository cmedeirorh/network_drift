Ansible Automation Platform Network Drift Demo
=========
This repository includes Config-as-code to build the network drift demo on the Network Workshop lab found in demo.redhat.com.
The demo includes a workflow that checks for network drift by comparing running configurations against a Source of Truth in this repository housed in the hostvars of each managed device.

Notes
=========
1. Playbook in the CAC_playbooks directory will set up the Network Drift demo. Run the playbooks in numerical order. 1-3.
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
[INSTRUCTIONS]
1. Manually create a project in the your demo environment pointing to this repository.
Be sure to name it "Network Drift" and choose "Organization" "Red Hat network organization"
2. Manually create a vault credential
3. Add "controller_ip: FQDN of your AAP" to the localhost hostvars in the Demo inventory.
4. Change the username and password in the "registry.redhat.io credential" to use your credentials
5. Create templates using the following playbooks. Using the following inputs. <br>
   Inventory - "Demo Inventory" <br>
   Credentials - "Controller Credential" and "vault"<br>
   Project - "Network Drift" <br>
   Execution Environment - "Default Execution Environment <br>
   Playbooks - See below
   Once you make the first template, you can make 3 copies and just change the name and the playbooks to run. <br>
6. After running the templates, add "update_incident" as a skipped tag in the Push Config template and choose "network_drift execution environment" for the EE. Run it to initially to configure the switch/routers. After the inital run, remove the "update_incident" from skip_tags in the template and add "drift_alert" as a skipped tag. Go into the "Drift detect" template and add "patch" as a skipped tag.
7. Create a "Network Drift and Remediation workflow. It will run the "Drift Detect" template followed by a stop for approval, and then add the Push Config template.
8. ssh into the routers and make changes to ntp, global logging or snmp. Then run the workflow, it will detect the deviation from the host_vars in the repository and creating a ServiceNOW incident for each deviation. Look at the Incidents in Servicenow and it will tell you which AAP job_id to look at to see the violations. When ready go to Automation Execution -> Administration - Workflow Approvals and approve the workflow. It will then fix the issue and add a comment to each incident ticket stating what commands were run to remediate the drift.
   

**The playbooks**

[Create Credentials](https://gitlab.com/mlowcher/network_drift/-/blob/main/CAC_playbooks/1_add_credentials.yml?ref_type=heads "1_add_servicenow_credential.yml") <br>
[Clone Inventory](https://gitlab.com/mlowcher/network_drift/-/blob/main/CAC_playbooks/2_clone_inventory.yml?ref_type=heads "2_clone_inventory.yml") <br>
[Create network-ee](https://gitlab.com/mlowcher/network_drift/-/blob/main/CAC_playbooks/3_create_ee.yml?ref_type=heads "3_create_ee.yml") <br>
[Add Network Drift templates](https://gitlab.com/mlowcher/network_drift/-/blob/main/CAC_playbooks/4_add_network_drift_templates.yml?ref_type=heads "4_add_network_drift_templates.yml") <br>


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