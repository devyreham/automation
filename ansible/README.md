Directory for ansible playbooks and inventories

Updates 2025
===
Beware that ansible 2.18 is not compatible with some collections (use ansible 2.16 to 2.17 maximum)

Additional documentations
===

[Inventory](https://docs.ansible.com/ansible/latest/inventory_guide/index.html)

[Playbook documentation](https://docs.ansible.com/ansible/latest/playbook_guide/index.html)

[Collections](https://docs.ansible.com/ansible/latest/collections_guide/index.html)

[Jinja 2 templating](https://jinja.palletsprojects.com/en/latest/templates/)

Directories
==
nginx
Inventory for VM having nginx installed. It aslo set basic security settings
- fail2ban: limit brute force attacks by banning IP
- firewalld: enforce same firewall rules on all VM

webservices
Inventory for VM hosting backend services.

databases
Inventory for VM hosting database engines

jenkins
Inventory for VM hosting jenkins controller and nodes

Code Guidelines
==

Directory and file convention
--

- YAML files: use short filename with underscore all lowercase (snake_case)
- Use the existing top level directories for plays related to the directory goal (for example a new service goes in webservices)
- Create a new top level directory for uncovered cases (for example PHP stack, ontologies) 
- The "learning" directory is there to familiarize with the concepts. You can create any playbooks, inventories
- start inventory name with "inventory_" or "inv_". Because everything is a YAML file, it helps other users know which one to use.
  
CI/CD
--
- Jenkins servers are also ansible controllers. We can run ansible from Jenkins jobs.
- when running on Jenkins the controller user is "jenkins".  
- A jenkins node cannot configure itself using ssh (you can only ssh other servers). 
  If you intend to run on the controller VM use the "ansible_connection : local" setting

Code quality
--
There are many IDE plugins and support for YAML. Intellij as builtin support. [YAML](https://yaml.org/spec/1.2.2/)
Run Ansible lint to detect basic syntax errors

```
ansible-lint <yaml file>
```

Installations
==

Some requirements:
- ssh keys are needed to access the actual hosts. If you can log by ssh, ansible will be able to.
- have a global working python3 setup

Verify PIP installation
---
reference: https://docs.ansible.com/ansible/latest/

python3 -m pip -V

Installing
---
A more secure way to install ansible is using pipx instead of system wide pip
https://pipx.pypa.io/stable/

https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html

```
$ pipx install --include-deps ansible==10.7.0
```

Activate binary path
```
$ source ${user.home}/.local/share/pipx/venvs/ansible/bin/activate
```

Additonal Collection and Roles
==
Install specific version of nginx role (for installing nginx on server)

```
$ ansible-galaxy role install nginxinc.nginx,0.24.3
```

[Promotheus](https://galaxy.ansible.com/ui/repo/published/prometheus/prometheus/content/role/prometheus/)
[Grafana](https://galaxy.ansible.com/ui/repo/published/grafana/grafana/)

```
$ ansible-galaxy collection install prometheus.prometheus
$ ansible-galaxy collection install grafana.grafana==6.0.5
```

Verify Ansible installation
---
ansible --version

ansible [core 2.17.13]
  config file = None
  configured module search path =
  ansible python module location =
  ansible collection location =
  executable location =
  python version = 3.13.7
  jinja version = 3.1.6
  libyaml = True

Create a custom configuration file
---

ansible-config init --disabled > ansible.cfg

Run a playbook
---
ansible-playbook -i [inventory] [playbookfile]

Example
```
ansible-playbook -v -i inventory_dev.yml --extra-vars "target_hosts=docservers" ./playbooks/sshkey.yml
```
Using a tag to launch specific tasks
```
ansible-playbook -v -i inventory_dev.yml --extra-vars "target_hosts=docservers" ./playbooks/sshkey.yml --tags tag_name
```

Verify playbook file
---
Many IDE plugins and support for YAML.

Ansible lint

```
$ pipx install --include-deps ansible-lint
```

ansible-lint [playbookfile]

Start at a specific task
---
<code>--start-at-task</code>

Containers
---
TODO
