# SSH Operations

## SSH Trust

- Given two machines local client: 192.168.0.10, remote server: 192.168.0.20
```
client~$ ssh-keygen -t rsa
```

- Ensure that the remote server has an .ssh directory

- Add the local client key to the remote server
```
client~$ ssh-copy-id -n -i .ssh/id_rsa.pub tester@remoteserver  # this is a dry run
ex: ssh-copy-id -i .ssh/id_rsa.pub tester@ipa.example.com
```

- Note: The hosts file was populated with ipa.example.com to point to the ip of the remote server prior to executing these commmands.

- The command should execute successfully and prompt you to enter your password on the remote server. Once entered you should be able to ssh into the machine without a password.
 