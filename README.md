# financeiac

A simple Vagrant-based project that provisions a CentOS Stream 9 VM and deploys a static website using Apache HTTP Server.

## Overview

This project uses `Vagrant` to create a CentOS virtual machine and automates web hosting setup:

- VM base box: `eurolinux-vagrant/centos-stream-9`
- Private network IP: `192.168.56.35`
- Public network enabled
- Installs `httpd`, `wget`, `unzip`, `zip`, and `vim`
- Downloads a sample website template and deploys it to `/var/www/html/`
- Starts Apache and disables `firewalld`

## Requirements

- Vagrant
- VirtualBox (or another Vagrant-compatible provider)
- Internet access from the VM to download the website template

## Usage

From the `financeiac` project folder, run:

```bash
vagrant up
```

To connect to the VM via SSH:

```bash
vagrant ssh
```

To stop and destroy the VM when finished:

```bash
vagrant destroy -f
```

## Website Access

Once the VM is running, open a browser and navigate to:

- `http://192.168.56.35/`

If using the public network, the VM may also be accessible on the host network address assigned by Vagrant.

## Provisioning Details

The Vagrant provisioner performs the following actions:

1. Installs Apache HTTP Server (`httpd`)
2. Installs utilities: `wget`, `unzip`, `zip`, and `vim`
3. Downloads a static website template from `templatemo.com`
4. Extracts the template and copies site files to `/var/www/html/`
5. Restarts Apache
6. Disables and stops `firewalld`

## Notes

- The project currently uses a publicly downloaded template. Customize the website content by replacing files in the `templatemo_520_highway` source or `/var/www/html/` after provisioning.
- If you change network settings or the base box, update `Vagrantfile` accordingly.

