# ansible-pro
Ansible Web Role

An Ansible role (web) that installs Apache on Ubuntu and deploys a simple static website.

What it does
Installs the package set in package_name.
Renders index.html from a Jinja2 template with a custom message and the host name.
When the template changes, a handler copies the static files using a loop.
The service is restarted through handlers (handler chaining).
Project structure
.
├── ansible.cfg
├── inventory
├── site.yml
└── roles/web/
    ├── tasks/main.yml
    ├── handlers/main.yml
    ├── vars/main.yml
    ├── templates/index.html.j2
    └── files/          # about.html, contact.html, style.css
Variables (roles/web/vars/main.yml)
Variable	Description
package_name	Web server package and service name (apache2)
template_name	Template file used for the home page
template_message	Message shown on the home page
files_list	Static files to copy to /var/www/html
Requirements
Ubuntu
Ansible
A user with sudo privileges
Usage
bash
git clone https://github.com/shahendaamer/ansible-pro.git
cd ansible-pro
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml -K
curl http://localhost

The default inventory targets the local machine. To deploy to a remote server, edit inventory.

Note

Static files are copied by a handler, so they are only copied when the template task reports a change.
