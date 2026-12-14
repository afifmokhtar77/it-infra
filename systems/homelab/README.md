# Homelab: As-Built

| Field | Detail |
|---|---|
| Last updated | 2026-12-15 |
| Owner | Afif |
| Status | In service |

## Overview
Simulates a small company IT environment for hands-on practice: a virtualisation
host running Linux and Windows servers, with firewall and network labs planned.

## Diagram
![Homelab Network Topology](Homelab-Network-Topology.png)

## Hardware
| Device | Model | CPU | RAM | Storage | Role | OS |
|---|---|---|---|---|---|---|
| PC1 | Main laptop | Intel i5-1135G7 | 16 GB | WD PC SN730 512 GB NVMe SSD | Admin workstation (SSH, web management, RDP) | Windows |
| PC2 | MSI GT60 | Intel i5-3230M | 8 GB | Hitachi HTS727575 750 GB HDD (Proxmox) + second HDD | Hypervisor host, runs 24/7 | Proxmox VE (Debian 13 "trixie") |
| PC3 | Desktop | AMD Ryzen 5 1600 | 16 GB | Kingston NV3 1 TB NVMe SSD | Network lab (GNS3/EVE-NG, planned) | Windows |

## Network
Network: `192.168.0.0/24`, gateway `192.168.0.1`

### IP Address Plan
| Range | Use |
|---|---|
| .1 | Router / gateway |
| .2 – .9 | Reserved for network devices (switch, AP, firewall) |
| .10 – .99 | Static: servers and VMs |
| .100 – .254 | DHCP pool |

### Assigned Addresses
| Device | IP Address | Method |
|---|---|---|
| Router | 192.168.0.1 | — |
| ubuntu-srv01 (VM 100) | 192.168.0.20 | Static |
| PC2: Proxmox host (pve.homelab.lan) | 192.168.0.99 | Static |
| PC3: Desktop | 192.168.0.100 | DHCP reservation |
| PC1: Main laptop | DHCP | Dynamic |

## Proxmox Host Configuration (PC2)
| Item | Setting |
|---|---|
| Hostname | pve.homelab.lan |
| Management IP | 192.168.0.99/24 |
| Management interface | nic0 (wired, alx driver) via bridge vmbr0 |
| Web UI | https://192.168.0.99:8006 |
| Repositories | pve-enterprise and Ceph enterprise disabled; pve-no-subscription enabled |
| Updates | Fully upgraded and rebooted into new kernel on 2026-12-14 |
| Lid close action | Ignore (`/etc/systemd/logind.conf`: `HandleLidSwitch*=ignore`) |
| Remote access | SSH key authentication from PC1 (ed25519) |

### Storage
| Storage | Type | Holds |
|---|---|---|
| local | Directory (`/var/lib/vz`) | ISO images, templates, backups |
| local-lvm | LVM-thin | VM disks (thin provisioned) |

## Services / VMs
| VM ID | Name | OS | vCPU | RAM | Disk | Network | IP |
|---|---|---|---|---|---|---|---|
| 100 | ubuntu-srv01 | Ubuntu Server LTS | 2 (type host) | 2048 MB (ballooning on) | 32 GB, local-lvm, Discard on | vmbr0, VirtIO, untagged | 192.168.0.20 (static) |

Other VM settings: QEMU Guest Agent option enabled, VirtIO SCSI single controller,
OpenSSH server installed.

## Access & Management
| From | To | Method |
|---|---|---|
| PC1 | Proxmox | Web UI https://192.168.0.99:8006; SSH key authentication (admin account) |
| PC1 | ubuntu-srv01 | SSH `[admin-user]@192.168.0.20` |

No passwords are stored in this document.

## Backup & Recovery
| Item | Detail |
|---|---|
| Pre-install image | Rescuezilla image of original Windows disk saved to the second internal HDD (449 GB partition) |
| VM backups | Not yet scheduled |

## Known Issues / Limitations
- OS partition (C:, sda4) failed to image during the pre-install backup; user files were copied separately.
- PC2 has 8 GB RAM, which limits how many VMs can run at once.
- No scheduled Proxmox VM backups yet.

## Change Log
| Date | Change | Reason |
|---|---|---|
| 2026-12-14 | Installed Proxmox VE on PC2; configured repositories, updates, lid action, SSH keys | Build hypervisor host |
| 2026-12-14 | Created VM 100 ubuntu-srv01 (192.168.0.20) | First server VM |
| 2026-12-15 | Added network topology diagram v1 | Document current design |

## Planned Next
- Install qemu-guest-agent in ubuntu-srv01
- SSH key login to ubuntu-srv01
- Windows Server VM (AD DS, DNS) at 192.168.0.10
- pfSense/OPNsense firewall VM and VLAN lab
- Proxmox VM backup schedule
