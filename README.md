# Ansible-Installation-Deployment-Guide
---
This project sets up a basic Ansible control node and a target node, enabling automated server configuration using Ansible. You will:

Provision two Ubuntu instances

Install Ansible

Configure passwordless SSH authentication

Execute Ansible ad-hoc commands

Create and run Ansible playbooks

Understand inventory management, verbosity, and Ansible roles
---
🖥️ Step 1 — Provision Control Server
Provision an Ubuntu instance in the default AWS VPC (Sydney region).

<img width="940" height="405" alt="image" src="https://github.com/user-attachments/assets/a0e68b96-49bc-4661-ba5e-07a4b03ba135" />

SSH into the instance via port 22 using Mo and ran the command sudo apt update to fetch the latest information about available packages and updates. 

ssh ubuntu@<control-node-ip>

<img width="539" height="39" alt="image" src="https://github.com/user-attachments/assets/e4a17d42-7412-4ce0-a5df-6b013bae2f38" />
<img width="925" height="177" alt="image" src="https://github.com/user-attachments/assets/c19e7141-cf9b-40eb-ae00-b94ddcb981ae" />

sudo apt update
---

⚙️ Step 2 — Install Ansible
Install ansible with command - sudo apt install ansible 

<img width="940" height="291" alt="image" src="https://github.com/user-attachments/assets/a0b48fd6-bd66-4b11-afaa-fcdc60da4fe3" />

Run the command ansible --version to see that ansible had been install on the VM and the version 
<img width="940" height="186" alt="image" src="https://github.com/user-attachments/assets/74750590-bfdf-4450-af1a-730976d98163" />
---

🖥️ Step 3 — Provision Target Server
Create a second Ubuntu instance in the same VPC.

The first server = Ansible control node

The second server = Ansible target node

<img width="940" height="410" alt="image" src="https://github.com/user-attachments/assets/b761abe4-00a8-459c-a291-78844a7398ac" />
Provisioned a second ubuntu instance (target instance) 

<img width="940" height="130" alt="image" src="https://github.com/user-attachments/assets/e5adbd41-2c79-43c1-b09a-ed4a62758f64" />

There are two instances running in the default VPC
	The first ubuntu server will be used to configure the target ubuntu server
	Ansible requires a PASSWORDLESS authentication, so SSH key pairs must be configured. 
---

🔐 Step 4 — Configure Passwordless Authentication (Control Node)

Generate SSH keys:
ssh-keygen

<img width="940" height="188" alt="image" src="https://github.com/user-attachments/assets/84cfc8ec-83a7-463e-9011-b01456385a74" />

The screenshot above shows a failed ssh connection 

<img width="940" height="566" alt="image" src="https://github.com/user-attachments/assets/c0071730-6dd5-4736-873b-1460be2912c2" />
o	The command ssh-keygen generates a new SSH key pair (a public and private key) used for a secure authentication. 

The keys are stored in:
/home/ubuntu/.ssh/
├── id_rsa        # private key (keep safe)
└── id_rsa.pub    # public key (share with targets)

⚠️ Never share the private key.
✔️ Use the public key to authenticate to other machines.
---

🔐 Step 5 — Enable Passwordless Authentication on Target Node
On the target instance, repeat:

ssh-keygen
ls ~/.ssh/

<img width="577" height="103" alt="image" src="https://github.com/user-attachments/assets/a76c971d-b6b1-47f7-89b1-447f7e99e370" />

Open the authorized_keys file:

vim ~/.ssh/authorized_keys

<img width="677" height="39" alt="image" src="https://github.com/user-attachments/assets/c29ae0f2-0d13-4215-b818-6828ae15077f" />

Copy the public key from the first instance

<img width="940" height="40" alt="image" src="https://github.com/user-attachments/assets/0457a4bf-8024-4239-8002-a1d04c1049d5" />

paste the public key from the control server.

<img width="940" height="758" alt="image" src="https://github.com/user-attachments/assets/fa65d623-1873-4a8e-a709-fa2589ea2efe" />

SSH into the target instance from the first instance without any defined keys. 
This is possible because the public keys from the first instance had been copied into the authorized_keys file on the target instance enabling for a PASSWORDLESS authentication and connection. 

<img width="742" height="619" alt="image" src="https://github.com/user-attachments/assets/dd8c0d33-be0a-41c8-af58-1d04f9f1cd23" />

Passwordless authentication is now enabled — a requirement for Ansible automation.
---

⚙️ Step 6 — Using Ansible Ad-Hoc Commands

Ad-hoc commands allow quick, simple operations without using a playbook.

o	To create task with ansible without using playbook, task(s) can be created in the target instance/server examples files by running ansible commands known as Ansible Adhoc Commands
o	To run ansible adhoc command(s) can be completed with inventory file (inventory file is the location that stores the IP addresses of the target instance(s)/server(s)). 
o	By default, ansible stores inventory in /etc/ansible/hosts (default file for ansible) but it is not always convenient to use it from here.

<img width="554" height="36" alt="image" src="https://github.com/user-attachments/assets/1648cbb5-8c41-48f6-8d68-2435e99e1acc" />

For one IP instance/server use the following command:
<img width="670" height="48" alt="image" src="https://github.com/user-attachments/assets/5809be13-33a5-4a17-bc20-3d022a45f1dc" />

For multiple IP instances/servers use the following command:
<img width="670" height="48" alt="image" src="https://github.com/user-attachments/assets/ad340bce-1fbf-4092-8fa6-8cae7cc826b7" />

The command below is used to create a file in the target server:
<img width="689" height="47" alt="image" src="https://github.com/user-attachments/assets/6bdaa3bf-e20f-4f32-9324-36af2996e75d" />

Ansible indicates a change has occurred and the yellow lines means everything is good, a red line will indicate an error has occurred. 
<img width="255" height="42" alt="image" src="https://github.com/user-attachments/assets/9ece8b7b-38a1-4bf0-843e-0ee8eb54a88d" />

The screenshot indicates the devopsclass file was created in the target instance/server. 
<img width="614" height="102" alt="image" src="https://github.com/user-attachments/assets/6af4bd0e-ff40-4b03-9098-b139dc642741" />

Note – ansible adhoc commands is for simple task (like the above task) and ansible playbook is for more complex tasks. For more information check https://docs.ansible.com/

This command shows the number of processes on the target instance/server indicating the server has only 1(one) CPU.
<img width="874" height="81" alt="image" src="https://github.com/user-attachments/assets/ca893525-9ba9-469b-a7be-27de3849e93e" />

Check disk info: ansible all -a "df -h"

<img width="698" height="209" alt="image" src="https://github.com/user-attachments/assets/ccc9fb71-c290-4bfb-9626-8b4351aa373f" />

The command indicates information on the target instance/server disc.

<img width="319" height="170" alt="image" src="https://github.com/user-attachments/assets/92bc30b7-44c5-4529-a5dc-55a369e348de" />

Grouping servers enables teams to use a different set of servers illustrated in the screenshot above.

<img width="859" height="239" alt="image" src="https://github.com/user-attachments/assets/44d2b57e-e95f-4289-8693-d16344901356" />

DB server information as highlighted in the command. 
---

📘 Step 7 — Building an Ansible Playbook

Ansible Playbook example - install Nginx, restart nginx, to accomplish this task a playbook is written as illustrated with the screenshot below. The yml indicates it is a YAML file which an ansible playbook is written. 

<img width="445" height="539" alt="image" src="https://github.com/user-attachments/assets/62b61419-b589-46a0-b2aa-c7b2a87a69f6" />

Run the Playbook: ansible-playbook install-nginx.yml

<img width="972" height="247" alt="image" src="https://github.com/user-attachments/assets/bc426fdb-7881-4d88-905c-c826b0464046" />

(The screenshot above shows a complete/correct ansible-playbook execution).

From the screenshot the first task that was executed by ansible-playbook was 
i.	gathering facts, 
ii.	followed by Install nginx 
iii.	and start nginx. 

Verify nginx:

<img width="940" height="420" alt="image" src="https://github.com/user-attachments/assets/8c111791-178d-4590-9a1a-d7bd59505c15" />

The screenshot above shows that nginx is running on the target instance/server with the command sudo systemctl status nginx

To increase the verbosity, add -vvv (the number of Vs will determine levels of verbosity. 

<img width="940" height="39" alt="image" src="https://github.com/user-attachments/assets/3891e7a0-f92c-48cc-8da8-7a75261a3d8f" />

Note: 

This is a basic installation for using ansible to install nginx and start it (nginx) in a target server.
There are cases where you can use ansible to configure your Kubernetes clusters like in job environment. 

<img width="644" height="325" alt="image" src="https://github.com/user-attachments/assets/9a3150bb-b39b-4155-ad7d-a229020cda55" />


---
📂 Ansible Roles (For Complex Projects)

For large automation tasks (e.g., Kubernetes cluster setup with 60–80 tasks), use Ansible roles to organize code.

Create a new role:

ansible-galaxy role init <role_name>

<img width="400" height="41" alt="image" src="https://github.com/user-attachments/assets/91a3e3fa-497d-43d4-8e88-275ef8c29f46" />

Roles provide a structured directory layout with:

tasks/
handlers/
templates/
vars/
files/

<img width="925" height="605" alt="image" src="https://github.com/user-attachments/assets/d5776616-4bfd-43d5-9c2b-9298cdbec611" />

This makes large automation projects more scalable and maintainable.
---


📌 Summary

This project demonstrated:

Setting up an Ansible control node and target node

Configuring secure passwordless SSH

Using Ansible ad-hoc commands

Writing and executing playbooks

Understanding roles for large-scale automation
---

Ansible is a powerful automation tool useful for DevOps, cloud operations, and infrastructure orchestration at scale.
---























































