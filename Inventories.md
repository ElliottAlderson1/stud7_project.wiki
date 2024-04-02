**Initial Setup Process**
 
  ***Whenever setting up a new instance***
- Install Ansible ``sudo dnf install ansible -y`` 
- View version information ``ansible --version`` 
- Install Paramiko``pip3.11 install paramiko --user`` ***Mandatory Ansible package***
- Install required library ``pip install --user ansible-pylibssh`` 
- To generate an ssh config file, do the following steps:
  1. ``touch config`` in /.ssh directory
  2. ``sudo chmod 644 config`` changes the permissions to standard OpenSSH permission level
  3. Add the following code to the config file:
```
Host * #All Hosts
  StrictHostKeyChecking no
  UserKnownHostsFile=/dev/null
```
- To disable host key checking for Ansible use the following steps:
  1. ``cd ~`` cd to home directory
  2. ``sudo nano /etc/ansible/ansible.cfg`` to access config file
  3. Add the following code:
```
[defaults]
host_key_checking=False
```