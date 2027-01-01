# 1 - Build: Ansible Control Node (kali-soc-phoenix)

On this page, we will build the build/configuration engine of this environment:  the Ansible Control Node (ACN), named kali-soc-phoenix.  When complete, this node will contain the logic that will deploy the rest of the SOC environment.

**NOTE:  Any passwords identified in these instructions are suggestions for a lab environment.  Choose passwords that conform to your own security requirements.**

<details>
<summary><h2>Proxmox Ansible User Setup</h2></summary>

1. **In the Proxmox web interface, under datacenter, select Users, and click Add.**

![](kali-soc-phoenix/_images/proxmox-ansible-user-setup/1-new-user.png)

2. **For User name, enter 'ansible'.  Add "Kali SOC Ansible Account" in the Comment field, then click Add.**

![](kali-soc-phoenix/_images/proxmox-ansible-user-setup/2-ansible-user.png)

3. **Above "Users", click "Permissions", then click Add --> User permission.**

![](kali-soc-phoenix/_images/proxmox-ansible-user-setup/3-adding-user-permissions.png)

**(a)  For Path, select the root folder ("/")**

**(b)  For User, select the Ansible user created in step 2 (ansible@pam).**

**(c)  For Role, select Administrator, then click Add.**

![](kali-soc-phoenix/_images/proxmox-ansible-user-setup/3c-user-permissions.png)

4. **Below "Users", select "API Tokens", and click Add.**

![](kali-soc-phoenix/_images/proxmox-ansible-user-setup/4-adding-an-api-token.png)

**(a)  For User, the Ansible user (ansible@pam).**

**(b)  For Token ID, enter "ansible-token".**

**(c)  Ensure "Privilege Separation" is unchecked.**

**(d)  For this lab environment, you can leave "Expire" blank.**

**(e)  Enter "Kali SOC Ansible Account API Token" in the Comment field, then click Add.**

![](kali-soc-phoenix/_images/proxmox-ansible-user-setup/4e-api-token.png)

**Take note of the information presented, specifically the token secret.  You will need this later, and it WILL NOT be available after this screen.**

![](kali-soc-phoenix/_images/proxmox-ansible-user-setup/4e-ansible-user-token.png)

</details>
<details>
<summary><h2>Proxmox Networking</h2></summary>

**Before you start, install Open vSwitch on the Proxmox server.  The bridge below needs it.  Select your node, open "Shell", and enter:**

        apt update; apt install openvswitch-switch -y

1. **In the Proxmox interface, under the Nodes folder, select your node, then select "Network".  Take note of the interface that has an IP address assigned (most likely the Linux bridge vmbr0).  This interface will provide connected virtual machines and containers access to the Internet by default.**

![](kali-soc-phoenix/_images/proxmox-networking/1-default-bridge.png)

2. **Create a new OVS Bridge (e.g. vmbr1).  Give it a comment, such as "Kali SOC Bridge".  Do not configure any IP information here.  Ensure Autostart is selected.  Click "Create".**

![](kali-soc-phoenix/_images/proxmox-networking/2-kali-soc-ovs-bridge.png)

3. **Create a new OVS IntPort named "vlan253".  Ensure the OVS Bridge from step 2 is set in the "OVS Bridge" field.  VLAN tag should be 253.  Enter "SOC Operations Network" in the "Comment" field.  Click "Create."**

![](kali-soc-phoenix/_images/proxmox-networking/3-ovs-lan-soc-operations.png)

4. **Repeat step 3 for the following networks:**

**(a)  SOC Support Network (vlan200)**

**(b)  SOC Development/Testing Network (vlan110)**

**(c)  SOC Analysis Network (vlan10)**

**(d)  SOC DMZ Network (vlan30)**

**(e)  Management (vlan100)**

5. **Review the new network layout and click "Apply Configuration" to create the VLANs.**

![](kali-soc-phoenix/_images/proxmox-networking/5-soc-networks.png)

</details>
<details>
<summary><h2>Ansible Control Node (ACN) Creation</h2></summary>

1. **In the Proxmox web interface, under the Storage folder, select your local ISO storage volume ("local" by default), then select "CT Templates".  Click the "Templates" button in the center of the screen.**

![](kali-soc-phoenix/_images/ansible-control-node-setup/1-ct-templates.png)

2. **In the "Templates" list, search "Debian", and highlight the "debian-13-standard", then click "Download."  When the output pane shows "TASK OK," close that window.**

![](kali-soc-phoenix/_images/ansible-control-node-setup/2-download.png)
![](kali-soc-phoenix/_images/ansible-control-node-setup/2-task-ok.png)

3. **In the upper-right portion of the screen, select "Create CT."**

![](kali-soc-phoenix/_images/ansible-control-node-setup/3-create-container.png)

4. **In the "Create: LXC Container" dialog window, configure the following:**

**(a)  On the General tab, set CT ID to 1001, Hostname to "kali-soc-phoenix", and Password to "P@ssw0rd".**

![](kali-soc-phoenix/_images/ansible-control-node-setup/4a-lxc-general-tab.png)

**(b)  On the Template tab, set the Template field to the Debian 13 image you downloaded in step 2.**

![](kali-soc-phoenix/_images/ansible-control-node-setup/4b-lxc-template-tab.png)

**(c)  On the Disks tab, accept default settings.**

![](kali-soc-phoenix/_images/ansible-control-node-setup/4c-lxc-disks-tab.png)

**(d)  On the CPU tab, select 2 cores.**

![](kali-soc-phoenix/_images/ansible-control-node-setup/4d-lxc-cpu-tab.png)

**(e)  On the Memory tab, select 1024 MB each for memory and swap.**

![](kali-soc-phoenix/_images/ansible-control-node-setup/4e-lxc-memory-tab.png)

**(f)  On the Network tab, ensure IPv4 is set to "Static" and set an IPv4 address (CIDR notation, e.g. 10.10.100.35/24) and Gateway (IP only).  Ensure that this IP can reach your Proxmox server and the Internet.**

![](kali-soc-phoenix/_images/ansible-control-node-setup/4f-lxc-networktab.png)

**(g)  On the DNS tab, accept the default settings.**

![](kali-soc-phoenix/_images/ansible-control-node-setup/4g-lxc-dns-tab.png)

**(h)  On the Confirm tab, review the settings, ensure that "Start after created" is unchecked, and click "Finish."**

![](kali-soc-phoenix/_images/ansible-control-node-setup/4h-lxc-confirm-tab.png)

5. **In the Task viewer window, when "TASK OK" appears, you can close the window.**

![](kali-soc-phoenix/_images/ansible-control-node-setup/5-lxc-creation.png)

6. **At this point, a new folder appears (if in Folder View) named "LXC Container", with kali-soc-phoenix within.  Select the new container in the left pane, and you can see its resources.**

![](kali-soc-phoenix/_images/ansible-control-node-setup/6-kali-phoenix-lxc-container.png)

7. **In the right pane, select "Network" and click "Add" to add a second network interface.**

![](kali-soc-phoenix/_images/ansible-control-node-setup/7-add-network-interface-to-lxc.png)

8. **Configure the new interface name as "eth1", set the bridge to "vmbr1", and the IP address to "10.10.10.35/24", with no default gateway.  Click "Add" to confirm.**

![](kali-soc-phoenix/_images/ansible-control-node-setup/8-second-network-interface-configuration.png)

9. **In the left pane, right-click "1001 (kali-soc-phoenix)" and select "Start" to power on the container.**

![](kali-soc-phoenix/_images/ansible-control-node-setup/9-power-on-lxc.png)

</details>
<details>
<summary><h2>Setup Script and Playbooks</h2></summary>

1. **Select the console option for kali-soc-phoenix.  In the console, log in as <u>root</u> with the password <u>P@ssw0rd</u>.**

![](kali-soc-phoenix/_images/setup-script-and-playbooks/7-kali-phoenix-login.png)

2. **In the console, enter the following command to create and edit setup.sh:**

        nano /root/setup.sh

3. **Paste the following into the console (replace IP_ADDRESS with the IP address(s) of your Proxmox node in the inventory generation section below; duplicate the line for more Proxmox servers):**

        # Create Ansible User

        adduser ansible
        usermod -aG sudo ansible

        # Generate SSH Key Pair

        sed -i 's/#PubkeyAuthentication yes/PubkeyAuthentication yes/g' /etc/ssh/sshd_config
        sed -i 's/#AuthorizedKeysFile/AuthorizedKeysFile/g' /etc/ssh/sshd_config
        systemctl restart sshd

        # Update Operating System

        apt update; apt upgrade -y; apt autoremove -y

        # Install Prerequisite Packages and Ansible

        apt install ansible sshpass git tree -y
        setcap cap_net_raw+p /usr/bin/ping

        # Set up Ansible environment

        mkdir -p /home/ansible/Ansible/files; cd /home/ansible/Ansible
        echo "ansible ALL=(ALL) NOPASSWD: ALL" > /home/ansible/Ansible/files/sudoer_ansible
        # ansible-galaxy collection install community.general --upgrade

        # Route the SOC networks through the byzantium firewall

        printf '%s\n' '[Unit]' 'Description=Routes to the Kali SOC networks' 'Wants=network-online.target' 'After=network-online.target' '' '[Service]' 'Type=oneshot' 'RemainAfterExit=yes' 'ExecStart=ip route replace 192.168.253.0/24 via 10.10.10.1' 'ExecStart=ip route replace 192.168.200.0/24 via 10.10.10.1' 'ExecStart=ip route replace 10.20.30.0/24 via 10.10.10.1' '' '[Install]' 'WantedBy=multi-user.target' > /etc/systemd/system/soc-routes.service
        systemctl daemon-reload
        systemctl enable --now soc-routes.service

        # Generate Ansible Inventory
        
        echo [pve] > /home/ansible/Ansible/inventory.yml
        echo IP_ADDRESS >> /home/ansible/Ansible/inventory.yml

        # Generate Ansible Configuration File

        echo [defaults] >> /home/ansible/Ansible/ansible.cfg
        echo interpreter_python=auto_silent >> /home/ansible/Ansible/ansible.cfg
        echo host_key_checking=False >> /home/ansible/Ansible/ansible.cfg
        
        mv /root/pve_install_proxmoxer.yml /root/proxmox_onboard.yml /home/ansible/Ansible/
        chown -R ansible:ansible /home/ansible/Ansible

4. **Press Ctrl + X, Y, then ENTER to save and exit the Nano editor.**

5. **Change the permission of the setup.sh script using the following command:**

        chmod +x /root/setup.sh

6. **Enter the following command to create and edit the pve_install_proxmoxer.yml file (setup.sh moves it into place in step 12):**

        nano /root/pve_install_proxmoxer.yml

7. **Paste the following into the console:**

       ---
       - name: Install Proxmoxer Python module on Proxmox host(s)
         hosts: pve
         become: true

         tasks:

           - name: Update Repository Cache
             apt:
               name: sudo
               update_cache: yes
               cache_valid_time: 3600

           - name: Install Proxmoxer
             apt:
               name:
               - python3-proxmoxer
               state: latest

8. **Press Ctrl + X, Y, then ENTER to save and exit the Nano editor.**

9. **Enter the following command to create and edit the proxmox_onboard.yml file (setup.sh moves it into place in step 12):**

        nano /root/proxmox_onboard.yml

10. **Paste the following into the console:**

        ---
        - name: Provision Proxmox Node
          hosts: pve
          become: true

          tasks:

          - name: Install sudo package
            apt:
              name: sudo
              update_cache: yes
              cache_valid_time: 3600
              state: latest

          - name: Install Open vSwitch package
            apt:
              name: openvswitch-switch
              update_cache: yes
              cache_valid_time: 3600
              state: latest

          - name: Create Ansible user
            user:
              name: ansible
              create_home: yes
              groups: sudo
              shell: '/bin/bash'
              append: yes

          - name: Add Ansible SSH key
            authorized_key:
              user: ansible
              key: "ANSIBLE_SSH_KEY"

          - name: Add Ansible user to sudoers
            copy:
              src: sudoer_ansible
              dest: /etc/sudoers.d/ansible
              owner: root
              group: root
              mode: 0440

11. **Press Ctrl + X, Y, then ENTER to save and exit the Nano editor.**

12. **Execute the setup script by issuing the command:**

        /root/setup.sh

**(a)  Use '<u>P@ssw0rd</u>' for the '<u>ansible</u>' user account password.**

**(b)  For Full Name, use "Kali SOC Ansible Account".**

**(c)  For other questions, accept default/blank answers.**

**(d)  Press 'Y' to confirm.**

![](kali-soc-phoenix/_images/setup-script-and-playbooks/12-setup.sh.png)

13. **The script will continue, updating the Linux distribution, removing unused packages, and setting up Ansible.  When complete, you can check your Ansible version using the command (optional):**

        ansible --version

14. **When the script is complete, log off the root user.  If you wish, take a snapshot of the container when all installation has completed.  I recommend taking the snapshot in a powered-off state.**

![](kali-soc-phoenix/_images/setup-script-and-playbooks/14-lxc-snapshot.png)

</details>
<details>
<summary><h2>Proxmox Onboarding</h2></summary>

1. **Log into kali-soc-phoenix as Ansible User (ansible).**

2. **Change directory to the ~/Ansible folder.**

3. **Generate SSH key pair:**

        ssh-keygen -t ed25519 -f ~/.ssh/ansible_proxmox -N ""

<!-- Screenshot to be added: kali-soc-phoenix/_images/proxmox-onboarding/3-ssh-key.png -->

4. **Issue the following command to insert the newly generated SSH key into the Proxmox Onboarding playbook:**

        sed -i "s|ANSIBLE_SSH_KEY|$(<~/.ssh/ansible_proxmox.pub)|g" ~/Ansible/proxmox_onboard.yml

5. **Execute proxmox_onboard.yml playbook as the Proxmox root account (enter Proxmox root password when prompted):**

        ansible-playbook proxmox_onboard.yml -i inventory.yml -u root -k

<!-- Screenshot to be added: kali-soc-phoenix/_images/proxmox-onboarding/5-onboard-playbook.png -->

6. **Execute pve_install_proxmoxer.yml playbook as Proxmox ansible user:**

        ansible-playbook pve_install_proxmoxer.yml -i inventory.yml -u ansible --private-key ~/.ssh/ansible_proxmox

<!-- Screenshot to be added: kali-soc-phoenix/_images/proxmox-onboarding/6-proxmoxer-playbook.png -->

</details>
<details>
<summary><h2>Project Setup</h2></summary>

1. **Log into kali-soc-phoenix as the Ansible user (ansible) and clone the project:**

        cd ~/Ansible
        git clone -b 2027 https://github.com/phybroptyx/kali_soc_in_a_box.git
        cd kali_soc_in_a_box

2. **Create your inventory from the template:**

        cp inventory/inventory_template.ini inventory/inventory.ini
        nano inventory/inventory.ini

    **Replace "; NODE1_IP", including the semicolon, with the IP address of your Proxmox server.  The SOC addresses are already filled in.**

3. **Create your lab settings.  Set the Proxmox node name, storage and bridges to match your server.  This file is also where you can leave out the operator console (kali-operator-1) or change VM sizes:**

        cp inventory/group_vars/all/90_local.yml.example inventory/group_vars/all/90_local.yml
        nano inventory/group_vars/all/90_local.yml

4. **Create your secrets file.  Choose the passwords, then encrypt the file.  The API token is not used yet, so you can leave it as it is:**

        cp inventory/group_vars/all/vault.yml.example inventory/group_vars/all/vault.yml
        nano inventory/group_vars/all/vault.yml
        ansible-vault encrypt inventory/group_vars/all/vault.yml

5. **Confirm that your settings load (enter the vault password when prompted).  "pve_host" should show your Proxmox IP address:**

        ansible localhost -i inventory/inventory.ini -m debug -a "var=pve_host" --ask-vault-pass

6. **Check your settings and Proxmox.  This changes nothing:**

        ansible-playbook -i inventory/inventory.ini playbooks/preflight.yml --ask-vault-pass

7. **Build the SOC.  Always run the playbooks from the project folder.  This downloads several gigabytes, and it pauses twice for the [PROTECT node guide](byzantium_installation.md):**

        ansible-playbook -i inventory/inventory.ini playbooks/site.yml --ask-vault-pass

    **If a run stops, fix the reported problem and run the same command again.  Finished VMs are left unchanged.**

8. **To delete the SOC later, including any snapshots, run the following.  It lists what it will delete and asks you to confirm.  The control node is kept:**

        ansible-playbook -i inventory/inventory.ini playbooks/teardown.yml --ask-vault-pass

**NOTE:  This currently creates all the VMs, sets up kali-operator-1 and byzantium, and starts and updates the other nodes.  Their SOC software is not installed yet.**

**NOTE:  kali-soc-phoenix connects your own network to the SOC management network and can log in to every SOC system and to Proxmox.  Back it up, and keep it powered off when you are not using it.**

</details>

---

[Back to the README](README.md)
