Steps:
* `ssh deploy@jumpbox.rcos.io`
* 'cd Observatory3`
* 'git pull`
* Test on https://staging.rcos.io/
  * `ansible-playbook deploy/deploy.yml -vvv -e "domain_name='staging.rcos.io' variable_host='rcos-staging'"`
* Deploy to https://rcos.io/
  * `ansible-playbook deploy/deploy.yml -vvv -e "domain_name='rcos.io' variable_host='rcos'"`
`
