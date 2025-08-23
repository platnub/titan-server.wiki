Create a Podman VM using:
```shell
bash -c "$(curl -fsSL <url>)"
```

* Creates a VM
* Installs Ubuntu
* Set Hostname
* Installs Podman
* Installs Podman-compose
* Make Podman containers rootless
* Creates user Podman with sudo password set during advanced setup (default: changeme)
* Locks default root user
* Installs SSH
* Installs Fail2ban
* Sets SSH port