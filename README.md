# proxmox-mini-pc-homelab

I'm building a compact 10-inch mini PC homelab from scratch to learn Linux server administration, virtualization, and networking—and to host my own Minecraft and Jellyfin servers without paying for cloud hosting.

Instead of cramming everything onto one box, I split the jobs across dedicated mini PCs mounted inside a **TecMojo 6U 10-inch server rack**, with my Dell OptiPlex 3050 Micro acting as the central "Brain" running Proxmox VE.

![TecMojo 10-Inch Mini PC Homelab Rack](images/homelab-rack.jpg)

## Why I Built This
I wanted real hands-on practice with the Linux systems used in IT careers (Ubuntu Server and Rocky Linux) while building something actually useful at home. Running a multi-node Proxmox cluster also keeps heavy game traffic on my Minecraft server from making movies buffer on Jellyfin.

## Rack Layout & Wiring (Top to Bottom)
My TecMojo 6U rack follows a standard **Patch Panel -> Switch -> Compute -> Storage** order so short 6-inch patch cables can drop straight down from the patch panel into the switch without blocking the servers below:

```text
[Router / WAN]
      │
[1U: 10-Inch Patch Panel]
      │ (6-inch slim patch cables)
[2U: TP-Link TL-SG1005P 5-Port Gigabit PoE+ Switch]
      ├── [3U] Dell OptiPlex 3050 Micro ("brain")         ──► Proxmox cluster control, Pi-hole, Tailscale, Uptime Kuma
      ├── [4U] Lenovo ThinkCentre Tiny #1 ("node2")       ──► Dedicated Minecraft Server
      ├── [5U] Lenovo ThinkCentre Tiny #2 ("node3" - Planned) ──► Dedicated Jellyfin Media Server
      └── [6U] Storage Bay / Shelf                        ──► Movies, shows, and automated VM backups
```

## The Hardware
* **Rack Enclosure:** TecMojo 6U 10-inch Desktop Server Rack
* **Networking:** 1U 10-inch Patch Panel + **TP-Link TL-SG1005P** (5-port Gigabit unmanaged switch with 4× PoE+ ports, 65W budget)
* **The "Brain" (`brain`):** Dell OptiPlex 3050 Micro running Proxmox VE 9.3
* **Compute Node (`node2`):** Lenovo ThinkCentre Tiny #1 joined to the cluster (dedicated Minecraft host)
* **Planned Node (`node3`):** Lenovo ThinkCentre Tiny #2 (upcoming node for Jellyfin media streaming)
* **Custom Rack Hardware:** 3D-printed 10-inch 1U rack mounts sliced in Creality Print and printed on a Creality Ender-3 V3

## Network Architecture & Static IP Map
All Proxmox nodes and persistent services use static IP addresses on a private `10.10.10.0/24` subnet so cluster communication (`corosync`) and local routing never break after a reboot.

| Hostname | Role | Hardware | Static IP | Port / UI | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `brain` | Proxmox VE Control Node | Dell OptiPlex 3050 Micro | `10.10.10.X` | `:8006` | Active |
| `node2` | Proxmox VE Cluster Node (Minecraft Host) | Lenovo ThinkCentre Tiny #1 | `10.10.10.X` | `:8006` | Active |
| `node3` | Proxmox VE Cluster Node (Jellyfin Host) | Lenovo ThinkCentre Tiny #2 | `10.10.10.X` | `:8006` | Planned |
| `mc-server` | Minecraft Server (VM/LXC) | Hosted on `node2` | `10.10.10.X` | `:25565` | Next Up |
| `jellyfin` | Jellyfin Media Server (LXC) | Hosted on `node3` | `10.10.10.X` | `:8096` | Planned |

## What I've Done So Far
* **Built & Reorganized the 10-Inch Rack:** Mounted the patch panel at 1U and the TP-Link TL-SG1005P switch at 2U inside the TecMojo 6U rack, cleanly shutting down `brain` (`shutdown -h now`) to reroute cables and organize the mini PCs below.
* **Configured Time & NTP Synchronization:** Updated the Proxmox system time zone to `America/New_York` and enabled automatic NTP syncing (`timedatectl set-ntp true`) so cluster logs and tasks stay accurate.
* **Built a 2-Node Proxmox VE 9.3 Cluster (`brain` + `node2`):**
  * Flashed Proxmox VE 9.3 onto `node2` (resolving front-panel USB 3.0 enumeration issues by booting from a rear USB 2.0 port) and assigned it a static IP.
  * Created the Proxmox cluster on `brain` (Dell OptiPlex 3050 Micro) and joined `node2` (Lenovo ThinkCentre Tiny #1) so both machines are managed from one web dashboard.
* **Set Up Linux Practice Environments:** Switched Proxmox over to the free update repo and started spinning up **Ubuntu Server** and **Rocky Linux** VMs to get comfortable with both `apt` and `dnf` workflows.
* **3D Printing Custom Mounts (In Progress):** Slicing and printing custom 10-inch 1U rack brackets on my Creality Ender-3 V3 for the TP-Link TL-SG1005P switch, Dell OptiPlex 3050 Micro, and Lenovo ThinkCentre Tiny units.

## Troubleshooting Lessons Learned
* **USB Enumeration on Lenovo Tiny:** Front blue USB 3.0 ports can trigger `unable to enumerate USB device` during early Linux kernel boot—switching to a rear black USB 2.0 port fixes it immediately.
* **2-Node Cluster Quorum:** While operating with 2 nodes (`brain` and `node2`), `pvecm expected 1` restores management access if one node goes offline for maintenance until `node3` is added for 3-node quorum.

## Next Steps
- [x] Mount the patch panel, switch, Dell "Brain," and Lenovo ThinkCentre Tiny #1 in the TecMojo 6U rack
- [x] Install Proxmox VE 9.3 on `brain` (Dell OptiPlex 3050 Micro) and `node2` (Lenovo Tiny #1) with static IPs
- [x] Create the Proxmox cluster and join `node2` to `brain`
- [ ] Spin up the new Minecraft server on `node2`
- [ ] Print the remaining 10-inch 1U mounts for the TP-Link TL-SG1005P and Dell OptiPlex 3050 Micro on the Ender-3 V3
- [ ] Install Proxmox VE on `node3` (Lenovo ThinkCentre Tiny #2) and join it to the cluster
- [ ] Set up Jellyfin + media storage on `node3`
- [ ] Add Tailscale for remote access and automate nightly backups
