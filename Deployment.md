Observatory deployment currently uses an Ansible Playbook located in the home directory for redeployment. 
With Ansible installed add a hosts file in the root directory that looks like:
```
[observatory]
rcos.io
```
Run this command and 'v0.0.2' will be installed and live.
```
ansible-playbook deploy.yml -i hosts --extra-vars release=v0.0.2
```

Be aware that this will bring down the site for a short period of time as the switchover happens. 

This script relies on the server to already be configured with npm, forever, node, and mongo.