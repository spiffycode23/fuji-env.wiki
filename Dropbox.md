## Headless on Ubuntu-16.04

https://www.jamescoyle.net/how-to/1147-setup-headless-dropbox-sync-client

My modifications:

- Create a dropbox user
- Login as dropbox user
- Download the python file 
  
  cd ~
  wget https://www.dropbox.com/download?dl=packages/dropbox.py -O dropbox.py
  chmod +x dropbox.py
  ./dropbox.py start -i
  ps -ef | grep dropbox
  kill <pid of the dropbox process. NOT the user!>
  ./.dropbox-dist/dropboxd
  Copy paste the url in browser and enable access to the server

- Add the /etc/init.d/dropbox script and set permissions (untested but in place)




Once you install you will need to kill the process
ps -ef | grep