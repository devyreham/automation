Inventories
==
Use ../inventory/xxx.yml file to target the specific server you want to install
(comment the other servers if needed)

Recommended order
===
By design ansible tasks can be run in any order but here is the recommended:

- system_limits
- authorizedkey_all
- create-system-user

- Restart VM: log into VM manually, update OS and restart on OVH manager

- python3_install
- java17_install
- node_install
- helvetica_lua
- services_firewall_rules
- awscli_setup (optional)
- setup_texlive (long process, see the task for the details)
- crontab_jobs

Example of command
```
ansible-playbook -i ../inventory/rec.yml system_limits.yml
```

Next steps
===
Once theses steps you can install tailscale (see vpn/tailscale) and deploy application and services
Other steps:

** Add vault agent **
Target your server in dev_agents, rec_agents or app_agents in  file ../vault/inventory.yml
And run the plays

```
../vault/playbooks/install.yml
../vault/playbooks/configure_agent.yml
../vault/playbooks/mailjet.yml
```

Once vault agent is up, it creates the user/password environment variables in
/etc/environment.d/{{ ENV }}-vault-env.conf
It is important to have this setup for the deployment of services


** Add telemetry **
```
../telemetry/javaagent.yml
../telemetry/otelcol.yml
```
This send telemetry to elasticsearch

** add tailscale **

```
../vpn/tailscale
```
Then verify in admin dashboard if the server is now on tailnet