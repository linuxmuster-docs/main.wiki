# Description

The way through the installation with the addresses of the link destinations.

documentation page => rst file | Document label -> next target

## Part 1 of the installation

![Part 1 of the flowchart](https://docs.linuxmuster.net/de/latest/_images/overview-installation-process_part_01.svg)

**Vorüberlegungen => lmn-doc/source/getting-started/prerequisites.rst | _prerequisites-label -> next**

**Server-Installation --> lmn-doc/source/getting-started/installoptions/index.rst | _getting-started-label -> splitting**

> -> **PROXMOX => lmn-doc/source/getting-started/installoptions/install-on-proxmox/index.rst | _install-on-proxmox-label ->**

> > **Import der lmn-Proxmox-VMs => lmn-doc/source/getting-started/installoptions/install-on-proxmox/index.rst | _-label**

> -> KVM => lmn-doc/source/getting-started/ | _-label ->

> > Import der lmn-KVM-VMs => lmn-doc/source/getting-started/ | _-label ->

> -> XCP-ng => lmn-doc/source/getting-started/ | _-label ->

> > Import der lmn-XCP-ng => lmn-doc/source/getting-started/ | _-label ->

> Install from scratch => lmn-doc/source/getting-started/ | _-label ->

## Part 2 of the installation

![Part 2 of the flowchart](https://docs.linuxmuster.net/de/latest/_images/overview-installation-process_part_02.svg)

**> Option Festplatten-Vergrößerung dem lmn-VMs => lmn-doc/source/getting-started/harddisk/index.rst | _-label ->**

**> > PROXMOX => lmn-doc/source/getting-started/harddisk/hard-drive-size-proxmox.rst | _-label ->**

> > KVM => lmn-doc/source/getting-started/ | _-label ->

> > XCP-ng => lmn-doc/source/getting-started/ | _-label ->

**> Übernahme der neuen Größen in den lmn-VMs => lmn-doc/source/getting-started/harddisk/hard-drive-size-vm.rst | _-label ->**

## Part 3 of the installation

![Part 3 of the flowchart](https://docs.linuxmuster.net/de/latest/_images/overview-installation-process_part_03.svg)

> Option - Anpassung des Netzwerkbereichs ... => lmn-doc/source/getting-started/network/index.rst | _customizing-network-label

> ... Für die Migration ... => lmn-doc/source/getting-started/network/migration/index.rst | _migration-label

> > PROXMOX => lmn-doc/source/getting-started/network/migration/proxmox.rst | _migration-proxmox-label

> > KVM => lmn-doc/source/getting-started/network/migration/kvm.rst | _migration-kvm-label

> > XCP-ng => lmn-doc/source/getting-started/network/migration/xcp-ng.rst | _migrate-xcp-ng-label

> ... ohne Segmentierung ... => lmn-doc/source/getting-started/network/segmentation/without.rst | _without-segmentation-label

> ... mit Segmentierung ... => lmn-doc/source/getting-started/network/segmentation/index.rst | _segmentation-label

> > ... bei PROXMOX => lmn-doc/source/getting-started/network/segmentation/proxmox.rst | _segmentation-proxmox-label

> > ... bei KVM oder XCP-ng => lmn-doc/source/getting-started/network/segmentation/kvm_and_xcp-ng.rst | _segmentation-other-vms-label

> Migration with installation from scatch => lmn-doc/source/getting-started/ | _-label ->

PROXMOX(-UI) move to the internal/green network area. => lmn-doc/source/getting-started/network/proxmox-ui-protection.rst_new | _proxmox-ui-protection-label

## Part 4 of the installation

![Part 4 of the flowchart](https://docs.linuxmuster.net/de/latest/_images/overview-installation-process_part_04.svg)

Erstkonfiguration =>  lmn-doc/source/getting-started/ | _-label ->

mit WEBUI => lmn-doc/source/getting-started/ | _-label ->

> an der Konsole => lmn-doc/source/getting-started/ | _-label ->

> Migration => lmn-doc/source/getting-started/ | _-label ->

Server-Installation-Ende und Überleitung in die Systemadministration

Benutzer anlegen => lmn-doc/source/user-management/ | _-label ->

Rechner aufnehmen => lmn-doc/source/clients/ | _-label ->

Betriebssysteme der Client-Systeme LINBO bereitstellen und verteilen => | _-label ->

LINUX Clients => lmn-doc/source/clients/ | _-label ->

> WINDOWS Clients => lmn-doc/source/clients/ | _-label ->

Installations Ende

