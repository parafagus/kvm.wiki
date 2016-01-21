Install kvm

sudo apt-get install kvm libvirt-bin

sudo adduser $USER libvirtd

> # The primary network interface
> auto br0
> iface br0 inet static
> address xx.xx.xx.4
> netmask 255.255.255.0
> network xx.xx.xx.0
> broadcast xx.xx.xx.255
>     bridge_ports em1
>     bridge_stp off
>     bridge_maxwait 0
>     bridge_fd 0
> gateway xx.xx.xx.10
> # dns-* options are implemented by the resolvconf package, if installed
> dns-nameservers 8.8.8.8
> dns-search sdm

sudo apt-get install virtinst

sudo apt-get install qemu-kvm

sudo apt-get install virt-viewer