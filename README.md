# Ansible Nginx Automation

## Project Overview
Automated Nginx installation and website deployment on multiple Ubuntu servers using Ansible.

## Infrastructure
- Ansible Controller: 192.168.56.10
- Web Server 01: 192.168.56.11
- Web Server 02: 192.168.56.12
- Virtualization: Oracle VirtualBox
- VM Management: Vagrant

## Technologies Used
- Ansible
- Nginx
- Ubuntu Linux
- Vagrant
- VirtualBox
- YAML
- Jinja2

## Features
- Automated Nginx installation using the geerlingguy.nginx Ansible role.
- SSH-based management of multiple web servers.
- Host-specific configuration using Ansible host variables.
- Automated website deployment using Jinja2 templates.
- Nginx virtual host configuration.
- Service and configuration verification.

## Project Execution
Run the deployment from the Ansible Controller:

```bash
ansible-playbook playbooks/site.yml
```

Verify connectivity:

```bash
ansible webservers -m ping
```

Verify Nginx:

```bash
ansible webservers -b -m command -a "systemctl is-active nginx"
```

## Local Website Access
- http://server1.local
- http://server2.local

## Learning Outcomes
- Ansible inventory and configuration management.
- SSH authentication and remote server administration.
- Ansible roles, playbooks, and host variables.
- Jinja2 templating.
- Infrastructure automation and idempotency.
