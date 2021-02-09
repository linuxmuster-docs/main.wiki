# Description

The way through the installation with the addresses of the link destinations.

documentation page => rst file 
*  Document label -> next target (follow_me2... in guided-inst.subst)

## Part 1 of the installation

![Part 1 of the flowchart](https://docs.linuxmuster.net/de/latest/_images/overview-installation-process_part_01.svg)

**Vorüberlegungen => lmn-doc/source/getting-started/prerequisites.rst**
*  _prerequisites-label -> next

**-> Server-Installation => lmn-doc/source/getting-started/installoptions/index.rst**
* _getting-started-label --> splitting
  * --> {1} follow_me2proxmox
  * --> {2} follow_me2xcp-ng
  * --> {3} follow_me2kvm
  * --> {4} follow_me2scratch

**{1} --> PROXMOX => lmn-doc/source/getting-started/installoptions/install-on-proxmox/index.rst**
* _install-proxmox-label ---> next

**---> Import lmn-Proxmox-VMs => lmn-doc/source/getting-started/installoptions/install-on-proxmox/import-proxmox-vms.rst**
* _import-proxmox-vms-label ----> splitting
  * ----> ({5} follow_me2hd-resize
  * ----> {10a} follow_me2network_a

**{2} --> KVM => lmn-doc/source/getting-started/installoptions/install-on-kvm/index.rst**
* _install-kvm-label ---> next

**---> Import der lmn-KVM-VMs => lmn-doc/source/getting-started/installoptions/install-on-kvm/import-kvm-vms.rst**
>* _import-lmn-vm-in-kvm-label ----> splitting
>  * ----> {5} follow_me2hd-resize
>  * ----> {10a} follow_me2network_a

**{3} --> XCP-ng => lmn-doc/source/getting-started/installoptions/install-on-xcp-ng/index.rst**
* _install-xcp-ng-label ---> next

**---> Import lmn-XCP-ng-VMs => lmn-doc/source/getting-started/import-xcp-ng-vms.rst**
>* _import-xcp-ng-vms-label ----> splitting
>  * ----> {5} follow_me2hd-resize
>  * ----> {10a} follow_me2network_a

**{4} --> Install from scratch => lmn-doc/source/getting-started/installoptions/install-on scratch/index.rst**
> * _install-from-scratch-label -> ???

## Part 2 of the installation

![Part 2 of the flowchart](https://docs.linuxmuster.net/de/latest/_images/overview-installation-process_part_02.svg)

**{5} Option Festplatten-Vergrößerung dem lmn-VMs => lmn-doc/source/getting-started/harddisk/index.rst**
* _harddisk-label --> splitting
  * --> {6} follow_me2proxmox-hd
  * --> {7} follow_me2kvm-hd
  * --> {8} follow_me2xcp-ng-hd

**{6} --> PROXMOX => lmn-doc/source/getting-started/harddisk/hard-drive-size-proxmox.rst**
* _hard-drive-size-proxmox-label -> {9} follow_me2vm-hd

{7} --> KVM => lmn-doc/source/getting-started/harddisk/hard-drive-size-kvm.rst
* _hard-drive-size-kvm-label -> {9} follow_me2vm-hd

{8} --> XCP-ng => lmn-doc/source/getting-started/harddisk/hard-drive-size-xcp-ng.rst
* _hard-drive-size-kvm-label -> {9} follow_me2vm-hd

**{9} -> Übernahme der neuen Größen in den lmn-VMs => lmn-doc/source/getting-started/harddisk/hard-drive-size-vm.rst**
* _hard-drive-size-vm-label -> {10b} follow_me2network_b)

## Part 3 of the installation

![Part 3 of the flowchart](https://docs.linuxmuster.net/de/latest/_images/overview-installation-process_part_03.svg)

**{10[a|b]} Option - Anpassung des Netzwerkbereichs ... => lmn-doc/source/getting-started/network/index.rst**
* _network-label -> splitting 
  * -> {11a} follow_me2proxmox-ui-protection
  * -> {12} follow_me2-migration
  * -> {16} follow_me2network-with-segmentation
  * -> {17} follow_me2network-without-segmentation

**{11[a|b]} -> PROXMOX(-UI) move to the internal/green network area. => lmn-doc/source/getting-started/network/proxmox-ui-protection.rst_new**
* _proxmox-ui-protection-label -> splitting
  * -> {22a} follow_me2network-test_a
  * -> {26b} follow_me2migration_b

**{12} -> ... Für die Migration ... => lmn-doc/source/getting-started/network/migration/index.rst**
* _network4migration-label -> splitting
  * -> {13} follow_me2migration-proxmox
  * -> {14} follow_me2migration-kvm
  * -> {15} follow_me2migration-xcp-ng

**{13} --> PROXMOX => lmn-doc/source/getting-started/network/migration/proxmox.rst**
* _migration-proxmox-label -> {11b} follow_me2proxmox-ui-protection

**{14} --> KVM => lmn-doc/source/getting-started/network/migration/kvm.rst**
* _migration-kvm-label -> {26} follow_me2do-migration

**{15} --> XCP-ng => lmn-doc/source/getting-started/network/migration/xcp-ng.rst**
* _migrate-xcp-ng-label -> {26} follow_me2do-migration

**{16} --> ... mit Segmentierung ... => lmn-doc/source/getting-started/network/segmentation/index.rst**
* _segmentation-label -> splitting
  * -> {18} follow_me2net-config-proxmox
  * -> {19} follow_me2net-config-kvm-xcp-ng

**{17} --> ... ohne Segmentierung ... => lmn-doc/source/getting-started/network/segmentation/without.rst**
* _without-segmentation-label ->  splitting
  * -> {18} follow_me2net-config-proxmox
  * -> {19} follow_me2net-config-kvm-xcp-ng

**{18} ---> ... bei PROXMOX => lmn-doc/source/getting-started/network/segmentation/proxmox.rst**
* _segmentation-proxmox-label -> {11b} follow_me2proxmox-ui-protection

**{19} ---> ... bei KVM oder XCP-ng => lmn-doc/source/getting-started/network/segmentation/kvm_and_xcp-ng.rst**
* _segmentation-other-vms-label -> {22b} follow_me2network-test_b

> {20} Migration with installation from scratch => lmn-doc/source/getting-started/
> * _-label ->  {26} follow_me2do-migration

**{22[a|b]} -> Netzwerktest => lmn-doc/source/getting-started/network/network-test.rst**
* _network-test-label -> next

## Part 4 of the installation

![Part 4 of the flowchart](https://docs.linuxmuster.net/de/latest/_images/overview-installation-process_part_04.svg)

**{23} Erstkonfiguration =>  lmn-doc/source/getting-started/setup/index.rst**
* _setup-label -> splitting
  * -> {24} follow_me2setup-with-web-ui
  * -> {25} follow_me2setup-on-server-konsole

**{24} -> mit WEBUI => lmn-doc/source/getting-started/setup/with-web-ui.rst**
* _setup-with-web-ui-label -> {27} follow_me2user-creation

**{25} an der Konsole => lmn-doc/source/getting-started/setup/at-server-konsole.rst**
* _setup-on-server-konsole-label -> {27} follow_me2user-creation

**{26} Migration => lmn-doc/source/getting-started/migration/index.rst**
* _migration-label -> {31} follow_me2finish-install

**{27} Benutzer anlegen => lmn-doc/source/user-management/add-user-accounts.rst**
> * _-label -> {28} follow_me2add-clients

**{28} Rechner aufnehmen => lmn-doc/source/clients-management/add-computer.rst**
> * _-label -> next {29} follow_me2linux-clients

> Betriebssysteme der Client-Systeme LINBO bereitstellen und verteilen =>
> * _-label ->

**{29} LINUX Clients => lmn-doc/source/clients/linux/linuxlient.rst**
> * _-label -> {31} follow_me2finish-install

**{30} WINDOWS Clients => lmn-doc/source/clients/windows/windows.rst**
> * _-label -> {31} follow_me2finish-install

**{31} Installations Ende => lmn-doc/source/getting-started/finish-install.rst**


