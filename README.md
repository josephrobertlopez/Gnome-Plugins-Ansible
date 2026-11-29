# Gnome-Plugins-Ansible

Ansible playbook that installs and turns on or off the GNOME Shell extensions listed in extensions.yml.

> **Status:** Works. Personal setup, not maintained.
>
> **Family:** Hobby

## Run it

List the extensions you want in `extensions.yml` (set `enabled: true` or `false` for each), then:

```bash
ansible-playbook playbook.yml --ask-become-pass
```

Roles are included for Clipboard Indicator, Dash to Dock and Tiling Assistant.
