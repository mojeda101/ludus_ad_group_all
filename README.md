# Ansible Role: ludus_ad_group_all ([Ludus](https://ludus.cloud))

A Ludus-ready role that wraps **microsoft.ad.group** and exposes every capability through `ludus_ad_groups`.

> [!Warning]
> Run this role on your **primary domain controller** host in Ludus.
> AI helped with that role so no I did not test every bit of it. It did solved what I wanted to do.

## Requirements

- Windows Server with the **ActiveDirectory** PowerShell module (true for DCs)
- Ansible collection: `microsoft.ad`

## Role Variables

Available variables are listed below, along with default values (see `defaults/main.yml`):

Check the ansible module [microsoft.ad.group](https://docs.ansible.com/ansible/latest/collections/microsoft/ad/group_module.html) for more infos.

Define a list of group specs under `ludus_ad_groups`. Any key omitted will be omitted from the module call.


~~~yaml
ludus_ad_groups:
    - name: "IT"
      scope: global
      path: "OU=Groups,DC=range,DC=corp"
      category: security
      description: "IT Department"
      display_name: "IT"
      sam_account_name: "IT"
      homepage: "https://intranet/range/it"
      managed_by: "CN=Domain Admins,CN=Users,DC=range,DC=corp"
      protect_from_deletion: true
      attributes:
       set:
        info: "Created by Ludus"
      members:
       add:
        - "Domain Admins"
        - name: "UserInOtherDomain"
          server: "OtherDomain"
      lookup_failure_action: warn
      state: present

    - identity: "S-1-5-21-...-1104"
      name: "OldProject" # if identity resolves and name differs, this renames it
      state: absent # delete (even if protected)

    - name: "Ops"
      scope: global
      members:
      set: [] # remove **all** members
~~~

## Dependencies


- Windows Server with the **ActiveDirectory** PowerShell module (true for DCs)
- Ansible collection: `microsoft.ad`


## Example Ludus Range Config

The OU Groups where present before.

~~~yaml
ludus:
  - vm_name: "{{ range_id }}-ad-dc-win2022-server-x64"
    hostname: "{{ range_id }}-DC01-2022"
    template: win2022-server-x64-template
    vlan: 10
    ip_last_octet: 11
    ram_gb: 8
    cpus: 4
    windows:
      sysprep: false
    domain:
      fqdn: ludus.domain
      role: primary-dc
    roles:
      - ludus_ad_group_all
    role_vars:
      ludus_ad_groups:
        - name: "IT"
          scope: global
          path: "OU=Groups,DC=ludus,DC=domain"
          description: "IT Department"
          display_name: "IT"
          sam_account_name: "IT"
          protect_from_deletion: true
          attributes:
            set:
              info: "Created by Ludus"
          members:
            add:
              - "Domain Admins"
          lookup_failure_action: warn
          state: present
network:
  inter_vlan_default: ACCEPT
  rules:
    - name: Only allow windows to kali on 443
      vlan_src: 10
      vlan_dst: 99
      protocol: tcp
      ports: 443
      action: ACCEPT
    - name: Only allow windows to kali on 80
      vlan_src: 10
      vlan_dst: 99
      protocol: tcp
      ports: 80
      action: ACCEPT
    - name: Only allow windows to kali on 8080
      vlan_src: 10
      vlan_dst: 99
      protocol: tcp
      ports: 8080
      action: ACCEPT
    - name: Allow kali to all windows
      vlan_src: 99
      vlan_dst: 10
      protocol: all
      ports: all
      action: ACCEPT
~~~

## License

GPLv3

## Author Information

This role was created by [mojeda101](https://github.com/mojeda101), for [Ludus](https://ludus.cloud/).
