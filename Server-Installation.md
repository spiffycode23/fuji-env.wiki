# New Server Installation

1. Build VM

   a. add tester account
  
   b. additional software:
      
      - centos: yum install -y vim bind-utils net-tools git

      - ubuntu: apt-get install -y aptitude git vim

2. Network Config
   
   a. leave the dynamic address in place and add it ipa - could cause issues later
   
   b. populate a static ip in the ipa server and configure static on client - untested

   c. add to hosts on fuji

3. Add the ipa server 
   
   a. Ubuntu: edit resolv.conf - could be wiped out
   
   b. Ubuntu: Edit /etc/network/interfaces for dns entry [Fuji ubuntu client network config](https://github.com/spiffycode23/fuji-env/wiki/Network-Information)
   
   c. CentOS: nmtui?? - untested

4. NFS
   
   a. Install nfs-client
   
      - redhat: nfs-utils

      - ubuntu: nfs-client

   b. create mount point

   c. follow distribution configuration options

   d. add directory in datastore for backed up data

5. Email

   a. install email redirect if desirable
