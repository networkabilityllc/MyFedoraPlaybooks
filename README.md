# MyFedoraPlaybooks

This repository contains my highly opinionated and personalized Ansible playbooks for provisioning Fedora virtual machines and containers. They are the Fedora counterparts of [MyUbuntuPlaybooks](https://github.com/networkabilityllc/MyUbuntuPlaybooks).

> **WARNING:** These playbooks are designed for my personal workflows and lab environments. Review every task before running them on any system you care about.

## Playbooks

### update_new.yml

Performs post-provisioning customization and quality-of-life improvements.

Features:

- Ensures cloud-init startup ordering is respected
- Installs commonly used administration tools
- Configures the system locale and journald retention limits
- Deploys customized .screenrc and .inputrc files
- Configures shell aliases, fzf integration, and Fastfetch at login
- Disables cloud-init on non-guest systems

### configure_dns.yml

Configures local DNS resolution using Stubby and DNS-over-TLS.

Features:

- Disables systemd-resolved
- Stops NetworkManager from rewriting /etc/resolv.conf
- Installs and configures Stubby
- Replaces /etc/resolv.conf
- Configures Cloudflare DNS-over-TLS upstream resolvers

### docker_install.yml

Installs and configures Docker from Docker's official Fedora repository.

Features:

- Removes conflicting Fedora Docker and podman-docker packages
- Imports and verifies Docker's GPG key
- Installs Docker Engine, Buildx, and the Compose plugin
- Enables Docker at boot
- Starts Docker services

### set-timezone.yml

Configures the timezone, network time, and 24-hour time.

Features:

- Sets the timezone (default America/Chicago)
- Configures chrony time sources (default pool.ntp.org; set chrony_sources to use others, such as time.nist.gov)
- Sets LANG=en_US.UTF-8 and 24-hour time (LC_TIME=C.UTF-8)

### make_swapfile.yml

Creates and enables a swap file.

Features:

- Creates the swap file correctly on btrfs (Fedora's default) and on other filesystems
- Labels the swap file for SELinux so swapon is allowed
- Enables the swap file and makes it persistent in /etc/fstab
- Defaults to 2G at /swapfile (swap_size, swap_file)

Fedora's default zram swap stays in place and is still used first.

### install_bash_hist.yml

Builds and installs [bash-hist](https://github.com/networkabilityllc/bash-hist), a full-screen, searchable Bash history browser on Ctrl+R backed by a SQLite database.

Features:

- Installs Fedora's Rust toolchain and build dependencies
- Clones or updates the bash-hist repository in /opt/bash-hist/src
- Builds and installs /usr/local/bin/bash-hist, rebuilding only when the source changes
- Adds a managed bash-hist block to .bashrc for users, root, and /etc/skel, which sets HISTTIMEFORMAT and replaces fzf's Ctrl+R with bash-hist
- Imports each user's existing ~/.bash_history once

Run update_new.yml first on new systems, so the bash-hist block comes after the fzf block and its Ctrl+R binding wins.

Variables:

- bash_hist_version: branch or tag to build (default main)
- bash_hist_force_build: rebuild even when the source is unchanged (default false)
- bash_hist_import: import existing history (default true)

## Usage

### Install Ansible
```
sudo dnf install -y ansible git
```

### Clone Repository
```
sudo mkdir -p /ansible_scripts
sudo chown -R $USER:$USER /ansible_scripts
cd /ansible_scripts
git clone https://github.com/networkabilityllc/MyFedoraPlaybooks.git
cd MyFedoraPlaybooks
```

### Install required collections
```
ansible-galaxy collection install -r requirements.yml
```

### Run update_new.yml
```
ansible-playbook -i inventory update_new.yml --become
```

### Run configure_dns.yml
```
ansible-playbook -i inventory configure_dns.yml --become
```

### Run docker_install.yml
```
ansible-playbook -i inventory docker_install.yml --become
```

### Run set-timezone.yml
```
ansible-playbook -i inventory set-timezone.yml --become
```

### Run make_swapfile.yml
```
ansible-playbook -i inventory make_swapfile.yml --become
```

Use a different size:
```
ansible-playbook -i inventory make_swapfile.yml --become -e swap_size=4G
```

### Run install_bash_hist.yml

Builds and installs bash-hist. Open a new shell afterwards.
```
ansible-playbook -i inventory install_bash_hist.yml --become
```

Force a rebuild:
```
ansible-playbook -i inventory install_bash_hist.yml --become -e bash_hist_force_build=true
```

## License

This project is licensed under the MIT License. See the LICENSE file for details.
