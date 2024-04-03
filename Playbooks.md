**How to/Process steps**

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
![playbook](uploads/a8b2f95869e6b63ff5add718587db737/playbook.png)
- Rules about naming variables inside a playbook:
  - Begins with uppercase or lowercase, cannot start with underscore, space, digit, or special char.
  - Should only contain alphanumeric characters, underscores, and integers
  - Some reserved keywords cannot be used (Python and Ansible keywords)

![variable_names](uploads/cc8a45af164c181b391999717f9cfeb5/variable_names.png)
- Ansible has 3 main scopes:
  - ``Global`` which the value is set for all hosts
  - ``Hosts`` which the value is set for a particular host (or group)
  - ``Play`` which the value is set for all hosts in the context of the current play