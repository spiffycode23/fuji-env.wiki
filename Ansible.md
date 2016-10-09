# O god kill me now!

- I installed ansible, configured the hosts (had ipa in place so I used fqhn)

```
[ubuntu16servers]
spaceman.example.com
docs.example.com
postman.example.com
#mormont.example.com
```

- performed [ssh operations](https://github.com/spiffycode23/fuji-env/wiki/ssh-operations) for each host

- Edited sudoers via # visudo and setting tester = root line   

- created a basic playbook to install a package using apt on ubuntu hosts

```
---

- hosts: ubuntu16servers
  tasks:
  - name: Install aptitude
    apt: name=aptitude state=present
    sudo: yes
```

- Ran the playbook

```
sudo ansible-playbook apt.yml -u tester -c paramiko
```

```
sudo ansible-playbook apt.yml --user tester
```

- Just ping

```
sudo ansible allhosts -m ping -u tester -c paramiko
```
