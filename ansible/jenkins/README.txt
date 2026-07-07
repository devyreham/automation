Can configure jenkins here

Recreate known_host file for SSH on jenkins agent

```
ansible-playbook -i ../inventory/server_list.yml host_keys.yml
```

Add all secrets to jenkins host_keys

```
ansible-playbook -i ../inventory/server_list.yml ansible_keys.yml
```