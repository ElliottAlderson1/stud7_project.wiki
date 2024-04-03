**Useful links**

https://strftime.org/ 

**Procedures/Commands**

- While you might run the main ``/usr/bin/ansible`` program for ad-hoc tasks, playbooks are more likely to be kept in source control and used to push out your configuration or assure the configurations of your remote systems are in spec
- Keyword set defaults for objects inside rather than objects themselves:
  - name: ``-name: Disable CDP``
  - hosts: ``hosts: red_devices``
  - connection: ``connection: network_cli``
  - gather_facts: ``True`` or ``False``, gather useful variables about remote hosts that can be used in playbooks
  - handler: defines the next action if there is any change made to the host after completion of any tasks that has a ‘notify’ attribute associated with it
  - become = Boolean that controls if privilege escalation is used or not on Task execution
    - ``become_user`` = User that you "become" after using privilege escalation
    - ``become_method`` = Method of privilege escalation to use (such as sudo or su)
- Anatomy example:
![playbook1](uploads/c912614d4d9623da4988f27504ac5bae/playbook1.png)
- Rules about naming variables inside a playbook:
  - Begins with uppercase or lowercase, cannot start with underscore, space, digit, or special char.
  - Should only contain alphanumeric characters, underscores, and integers
  - Some reserved keywords cannot be used (Python and Ansible keywords)

![variable_names](uploads/e59a5b330d3e8eee2edcb945d0852a10/variable_names.png)
- Ansible has 3 main scopes:
  - ``Global`` which the value is set for all hosts
  - ``Hosts`` which the value is set for a particular host (or group)
  - ``Play`` which the value is set for all hosts in the context of the current play
- ``inventory_hostname`` is built-in and takes the hostname of machine from inventory or config file
- ``ansible_hostname`` is built-in and holds hostname of remote host like ``inventory_hostname``
  - Difference is that ``ansible_hostname`` takes hostname of remote machine from facts collected during ``gather_facts`` section of playbook
- Something to note:
```
hostvars is a dictionary which has an entry for each inventory host. If you want to access host information, 
you need to use the inventory_hostname. If you want to use/print the name of the host as configured on the host, 
you should use ansible_hostname since most likely the IP will be used in the inventory file.
```
- ``inventory_dir`` stores the absolute path for inventory file used by playbook
- ``playbook_dir`` is the path for the directory of current playbook being executed