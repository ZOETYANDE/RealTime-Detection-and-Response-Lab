# REAL-TIME THREAT DETECTION & RESPONSE LAB(RTDR-LAB)

## Phase 1: Lab Environment Setup
The Goal is to setup an isolated and functional lab environment simulating a real-world SOC And also simulate Adversary Scans.

### Virtual Machine Setup

| VM                | OS               | Purpose               | Notes                                     |
|-------------------|------------------|------------------------|----------------------------------------  |
| Parrot            | Linux Distribution | Adversary Attacker     | Pentesting Tools                       |
| Windows 10        | Win 10 Pro       | Target Client Endpoint | Enable RDP, Sysmon, Wazuh Agent          |
| Ubuntu 22.04      | Ubuntu Agent     | Target Endpoint        | SSH, NIDS, Wazuh Agent                   |
| Ubuntu 22.04      | Ubuntu Server    | Wazuh SIEM Stack       | Host Wazuh Manager                       |


### Recommanded VM Configurations

| VM             | RAM  | CPU | Disk  | Network            |
|----------------|------|-----|-------|--------------------|
| Parrot         | 2 GB | 2   | 30 GB | Host-only + NAT    |
| Windows 10     | 4 GB | 2   | 50 GB | Host-only + NAT    |
| Ubuntu Agent   | 1 GB | 2   | 20 GB | Host-only + NAT    |
| Ubuntu (Wazuh) | 4 GB | 2   | 40 GB | Host-only + NAT    |


## NETWORK SETUP
Here we want all VMs to be able to talk to each other, to have inernet connectivity for system updates and tools, no exposure to external internet( simulates isolated SOC)

In VM Worstation we are going to create two interfaces. Each VM will use two virtual NIC(Network Interface Card):

  * __NAT__: Allow VMs to access the internet safely
  * __Host-Only__: Vms should see each other not be exposed

  ## __Step 1__: Confuguring VMWare Virtual Networks
  1. Open __VMWare Workstation__
  2. Go to __Edit > Virtual Network Editor__: Look at the bottom and click on __Change Setteings__ after that click on __Add Newtwork__ 

## Adding Vmnet1
![VMNET1]( ./images-vm-setup/VMNET1.png )

## Adding Vmnet8
![VMNET8]( ./images-vm-setup/VMNET8.png )
![VMNET8]( ./images-vm-setup/VMNET8.png )
![VMNET8]( ./images-vm-setup/VMNET8.png )


3. Make sure you have the following configs:

  | Name   | Type      | Subnet           | DHCP    |
  |--------|-----------|------------------|---------|
  | VMnet1 | Host-Only | 192.168.56.0/24  | Enabled |
  | VMnet8 | NAT       | 192.168.67.0/24  | Enabled |

## __Step 2__: Configure each VM's Network Adapters

Click on a particular VM, go to __Edit Virtual Machine Settings__ then on the bottom of the popped up panel click on __add another Network Adapter__:

![Network Adapter config](./images-vm-setup/NTWORK_ADAPTERCONFIG.png)

#### Adapter 1: NAT. Default name: Network Adapter
  * Connected: Yes
  * Network Type: NAT
  * NIC Device: vmnet8(or NAT)

![Adapter 1](./images-vm-setup/ADAPTER1.png)

#### Adapter 2: Host-Only. Default name: Network Adapter 2
 * Connected: Yes
 * Network Type: Host-Only
 * NIC Device: vmnet1

![Adapter 2](./images-vm-setup/ADAPTER2.png)

##### Note: We will repeat this step for the rest of the VM's

## __Step 3__: Assigning Static IPs for Host-Only (vmnet1)

1. __Parrot OS (192.168.56.10)__

    Power up Parrot VM and after that,
      * Open the terminal and then find the interfaces to know which one is linked to which NIC (mainly NAT or Host-Only), for that we are going to use the following command:
      `ip -brief a`
![Parrot IP assignement](./images-vm-setup/parrootIp1.png)

      * Once we know the interfaces we are going to use, make sure that the NAT interface is activated automatically and it uses dhcp and form  the other hand the second interface uses static IP instead of DHCP: 
      Command: `sudo nano /etc/network/interfaces` then add the following script/or Config

        <pre> auto ens33
         iface ens33 inet dhcp
         auto ens36
         iface ens36 inet static
           address 192.168.56.10
           netmask 255.255.255.0</pre>
      
      * Restart the network service/process:
      command: `sudo systemctl restart networking`

2. __Ubuntu Server(wazuh)(192.168.56.11)__
   Power up Ubuntu VM here we are going to use Netplan
      * Open the terminal and find the interfaces to know which interface is linked to NAT or Host-Only use the following command: `ip –brief a` => list all network interfaces
      ![Ubuntu Server IP assignement](./images-vm-setup/UbuntuIP.png)
      
      * To configure the server, we are going to navigate to `/etc/netplan/` folder and then we are going to see the content and then select the network config file that we will see.
      ![ubunt Server Ip](./images-vm-setup/netplanconf.png)

      * Now use `sudo nano 50-cloud-init.yaml` to edit the network configurations. The following script will be added to the above the above conf folder and make sure to use the correct interface name mine is _ens33=>NAT and ens37=>Host-Only_.
         <pre>
        network:
        version: 2
        ethernets:
          ens33:
            dhcp4: true
            dhcp6: false
            nameservers:
              addresses:
                - 8.8.8.8
                - 1.1.1.1
          ens37: #Host-only
            addresses:
              - 192.168.56.12/24
            dhcp4: false
            dhcp6: false
            routes: [] #disable routing</pre>

      * Finaly use the following command to apply tthe changes: `sudo netplan apply` to apply all the changes.

3. __Windows 10(192.168.56.11)__:
   Power up windows 10 VM
     * Go to __Control Pannel -> Network and Internet__
     Scroll down and then select __Network and Sharing Center__
    ![Windows Network and sharing center](./images-vm-setup/WinIpConf.png)

     or you can also use `wind + R` and the type `ncpa.cpl`

      * Identify the Host-Only NIC(maybe Ethernet 1 or Ethernet 2)

      ![Windows Network and Network Connections](./images-vm-setup/WinIpConf1.png)

  * After all identifying double click or open _Ethernet 1_ or _Ethernet 2_ depending of your network configuration. once again click on __Properties__
    ![statically configurung the static IP address](./images-vm-setup/WinIpConf3.png)

  * And under Networking look for __Internet Protocol Version 4__ and click on it


    ![Accessing the IP Conf Pannel](./images-vm-setup/WinIpConf2.png)


  * Now select Use the following IP address and enter the ip information as long as for the DNS information.


    ![Accessing the IP Conf Pannel](./images-vm-setup/WinIpConf4.png)



4. __Ubuntu Server(Agent)(192.168.56.13)__
   Power up Ubuntu VM here we are going to use Netplan
   * Open the terminal and find the interfaces to know which interface is linked to NAT or Host-Only use the following command: `ip –brief a` => list all network interfaces


     ![Ubuntu Server IP assignement](./images-vm-setup/UbuntuIP.png)
      
   * To configure the server, we are going to navigate to `/etc/netplan/` folder and then we are going to see the content and then select the network config file that we will see.

     ![ubunt Server Ip](./images-vm-setup/netplanconf.png)


   * Now use `sudo nano 50-cloud-init.yaml` to edit the network configurations. The following script will be added to the above the above conf folder and make sure to use the correct interface name mine is _ens33=>NAT and ens36=>Host-Only_.
        <pre>
        network:
        version: 2
        ethernets:
          ens33:
            dhcp4: true
            dhcp6: false
            nameservers:
              addresses:
                - 8.8.8.8
                - 1.1.1.1
          ens36: #Host-only
            addresses:
              - 192.168.56.13/24
            dhcp4: false
            dhcp6: false
            routes: [] #disable routing</pre>

    * Finaly use the following command to apply tthe changes: `sudo netplan apply` to apply all the changes.

## __Step 4__: Testing connectivity

From kali ping the other two network and do the same for the remaining three network

    ping 192.168.56.11
    ping 192.168.56.12
    ping 192.168.56.13

Do the same from window to the others machine namely parrot VM and Ubuntu (Wazuh)