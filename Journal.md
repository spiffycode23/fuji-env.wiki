


## Saturday, November 19, 2016
- ipa server crashed after power outage. I hid the qcow2 deleted from virt-manager and readded. The error was about permissions with a socket.
- Tried to add checkmk client to spaceman but having issues. Need to document that stuff or move on to another monitor solution.

## Saturday, October 8, 2016

- Moved hosts around

- Created an OMD server

- Created several docs pages

- Got Ansible up and running. 

- Ansible had issues with everything. The playbook I finally got working with the command line and then there was a depriciated setting that I had to change. It took forever to get the sudo stuff setup. I did so much that i'm not 100% sure what worked but I documented it. Now the pressing thing is getting organized. I did the omd server install manually but I have seen how you can use Ansible to copy files and add mounts etc. I don't want to have to go back and do things too messy. It would be nice to have some order to how things get done. I also need to figure out why the resolv.conf gets reset to .225 anyway. I could be a carry over from the cut and past of the network file exampple in the wiki.


