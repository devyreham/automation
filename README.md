Infrastucture as code
====


Goals
====

- Infrastructure as code: installation, configuration managed by code
- will soon replace deployment_scripts as a more advanced configuration repository
- allow easy installation and relaunch of services, for example if we launch, upgrade a server or in
  case of datacenter failure
- does not pretend to do everything (still things in Jenkins, Bash, Gradle)
- ideally would allow developpers to deploy on temporary environments

Folders
===
ansible: automation with ansible
jenkins_pipeleine: jenkins job definitions
Terraform: experimentail terraform

add more folders if another tool needed

Development guides
===

Use feature branch and merge to master

Use tag to indicate stable state

Use code quality tools and automated tests




