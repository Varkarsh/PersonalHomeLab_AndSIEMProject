This will contain my OPNSense journey

I created the VM with these allocation of resources:
2 vCPUS
4GB of vRAM
30GB of virtual storage
connected to vmbr0 on PROXMOX as the WAN port, vmbr1 for the LAN; Isolating the network - current IP is local at 192.168.1.1

vmbr1 is VLAN tagged, will configure the VLANs as time goes on.

12-20-2026: Current problems:
Could not boot OPNSense, it could not detect the drive, started checking to ensure the virtual drive was configured correctly, only to realise the EFI disk had secure boot enabled. OPNSense does not
support secure boot, so I disabled it, and got the installer working. Installed the OS.

Set up the firewall to block any traffic coming from my home network. Configured the LAN to have a DHCP pool of 10.10.10.100 to 10.10.10.200 and the gateway is 10.10.10.1/24
