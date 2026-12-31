# 2 - Build: PROTECT Node (byzantium)

The playbooks create the byzantium VM, then pause twice while you work through this page.  Do not start here:  begin with the [Ansible Control Node guide](kali-soc-phoenix_installation.md).

| VM interface | OPNsense name | Role |
|---|---|---|
| net0 | vtnet0 | LAN (management, 10.10.10.0/24) and all SOC VLANs |
| net1 | vtnet1 | WAN (Internet access) |

## Part 1: Install OPNsense

The playbook has started byzantium from the installer ISO.

1. In Proxmox, open the console of **byzantium** and wait for the login prompt.
2. Log in as `installer` with the password `opnsense`.
3. Accept the default keymap, choose an installation type (UFS or ZFS) and select the 128 GB disk.
4. Accept the default 8 GB swap partition.  Confirm the installation on the chosen 128 GB disk.
5. Set the root password when asked.  Use the value of `vault_opnsense_root_password` from your vault:  Part 2 sets the same one.
6. Complete the installation and **power the VM off**.  If the installer only offers a reboot, use **Shutdown** or **Stop** in Proxmox once the restart begins.
7. Return to the playbook and press ENTER.

The playbook removes the ISO and starts byzantium from its disk.

## Part 2: Configure OPNsense

1. In the byzantium console, log in as `root`.
2. Choose **Assign interfaces**.  Configure no LAGGs or VLANs.  Set WAN to `vtnet1` and LAN to `vtnet0`.
3. Choose **Set interface IP address** for LAN.  Enter `10.10.10.1` with a subnet of `24`, no upstream gateway, no IPv6 and **no DHCP server**.  Keep HTTPS for the web GUI.
4. In Proxmox, open the console of **kali-setup** and log in as `kali` with `vault_setup_password`.
5. Double-click **PROTECT-Setup** on the desktop and accept the certificate warning.  Log in as `root`.
6. On **System > Firmware > Status**, check for updates and install them.  Repeat until none are left.  The firewall may reboot.
7. On **System > Firmware > Plugins**, install these plugins.  You may need to show community plugins:
    - `os-squid`
    - `os-qemu-guest-agent`
    - `os-firewall-legacy` (OPNsense 26.7 needs it to show and edit the supplied firewall rules)
8. On **System > Configuration > Backups**, use **Restore** to load `byzantium-settings.xml` from the desktop.  Restore all areas.
9. The firewall reboots.  It creates a new web certificate, so expect another certificate warning.
10. Return to the playbook and press ENTER.  It checks that the firewall answers at `https://10.10.10.1:8443`.
11. On kali-setup, delete `byzantium-settings.xml`.  It contains the hash of your root password.

The firewall is now at <https://byzantium.kali.purple:8443> from kali-setup.

## About the supplied settings

- They were exported from OPNsense 25.1.  OPNsense converts them during the restore, so review **Firewall > Rules** afterwards.
- SSH to the firewall is off.  You can turn it on under **System > Settings > Administration**.
- They contain no certificates, keys or passwords.  Ansible adds your root password hash when it copies the file to kali-setup.

---

[Back to the README](README.md)
