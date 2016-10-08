# O god kill me now!

# I installed ansible, configured the hosts (had ipa in place so I used fqhn)

```
[ubuntu16servers]
spaceman.example.com
docs.example.com
postman.example.com
#mormont.example.com
```

# performed [ssh operations](https://github.com/spiffycode23/fuji-env/wiki/ssh-operations) for each host
#   

```
sudo ansible-playbook apt.yml -u tester -c paramiko
```

