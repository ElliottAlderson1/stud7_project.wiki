**How to steps/Procedure**

- Commands must be exactly the same as in the device's running-config:
```yaml
- name: Configure service
  ios_config:
    lines: <- (input one command here if only using one)
      - no service pad
      - service timestamps debug uptime
      - service timestamps log uptime
      - service password-encryption
```
- To assign configs to an individual interface, use parent:
```yaml
- name: Configure Uplink
  ios_config:
    parents: "interface GigabitEthernet0/1"
    lines: <- (input one command here if only using one)
      - description Uplink
      - ip address 192.168.0.1 255.255.255.0
```
- To input commands in a certain order:
```yaml
- name: ACL - ACL-IN
  parents: ["ip access-list extended ACL-IN"]
  commands:
    - permit tcp any any eq 22
    - permit tcp any any eq www
    - permit udp any any eq snmp
  match: exact
  replace: block
  before:
    - interface GigabitEthernet0/1
    - no ip access-group ACL-IN in
    - no ip access-list extended ACL-IN
  after:
    - interface GigabitEthernet0/1
    - ip access-group ACL-IN in
  notify: save configuration
```