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
3. Accept the default keymap, choose an installation type (UFS or ZFS) and select the 64 GB disk.
4. Accept the default 8 GB swap partition.  Confirm the installation on the chosen 64 GB disk.
5. Set the root password when asked.  Use the value of `vault_opnsense_root_password` from your vault:  Part 2 sets the same one.
6. Complete the installation and **power the VM off**.  If the installer only offers a reboot, use **Shutdown** or **Stop** in Proxmox once the restart begins.
7. Return to the playbook and press ENTER.

The playbook removes the ISO and starts byzantium from its disk.

## Part 2: Configure OPNsense

1. In the byzantium console, log in as `root`.
2. Choose **Assign interfaces**.  Configure no LAGGs or VLANs.  Set WAN to `vtnet1` and LAN to `vtnet0`.
3. Choose **Set interface IP address** for LAN.  Enter `10.10.10.1` with a subnet of `24`, no upstream gateway, no IPv6 and **no DHCP server**.  Keep HTTPS for the web GUI.
4. Open the firewall's web page with **one** of these options:

    **Option A:  kali-operator-1 (default)**

    - In Proxmox, open the console of **kali-operator-1** and log in as `kali` with `vault_setup_password`.
    - Double-click **PROTECT-Setup** on the desktop.  The settings file `byzantium-settings.xml` is on the desktop too.

    **Option B:  your own computer (if you left out kali-operator-1)**

    - Replace ACN_IP with the address of kali-soc-phoenix.  This copies the settings file, then opens the tunnel.  Leave the second command running:

            scp ansible@ACN_IP:Ansible/kali_soc_in_a_box/generated_config/byzantium-settings.xml .
            ssh -L 8443:10.10.10.1:443 -L 9443:10.10.10.1:8443 ansible@ACN_IP

    - Open <https://localhost:8443>.  After the restore in step 7, the firewall moves to <https://localhost:9443>.

5. Accept the certificate warning and log in as `root`.  On **System > Firmware > Status**, check for updates and install them.  Repeat until none are left.  The firewall may reboot.
6. On **System > Firmware > Plugins**, install these plugins.  You may need to show community plugins:
    - `os-squid`
    - `os-qemu-guest-agent`
    - `os-firewall-legacy` (OPNsense 26.7 needs it to show and edit the supplied firewall rules)
7. On **System > Configuration > Backups**, use **Restore** to load `byzantium-settings.xml`.  Restore all areas.
8. The firewall reboots.  It creates a new web certificate, so expect another certificate warning.
9. Return to the playbook and press ENTER.  It checks that the firewall answers at `https://10.10.10.1:8443`, then deletes the settings file from kali-soc-phoenix and kali-operator-1.
10. If you used option B, delete `byzantium-settings.xml` from your own computer.  It contains the hash of your root password.

From kali-operator-1, the firewall is now at <https://byzantium.purple.soc:8443>.

## About the supplied settings

- They were exported from OPNsense 25.1.  OPNsense converts them during the restore, so review **Firewall > Rules** afterwards.
- SSH to the firewall is off.  You can turn it on under **System > Settings > Administration**.
- They contain no certificates, keys or passwords.  Ansible adds your root password hash when it prepares the file.

---

[Back to the README](README.md)
