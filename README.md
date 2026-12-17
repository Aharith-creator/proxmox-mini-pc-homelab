# proxmox-mini-pc-homelab

I'm building a compact 10-inch mini PC homelab from scratch to learn Linux server administration, virtualization, and networking—and to host my own Minecraft and Jellyfin servers without paying for cloud hosting.

Instead of cramming everything onto one box, I split the jobs across dedicated mini PCs mounted inside a **TecMojo 6U 10-inch server rack**, with a Dell OptiPlex Micro acting as the central "Brain" running Proxmox VE.

![TecMojo 10-Inch Mini PC Homelab Rack](images/homelab-rack.jpg)

## Why I Built This
I wanted real hands-on practice with the Linux systems used in IT careers (Ubuntu Server and Rocky Linux) while building something actually useful at home. Running a multi-node cluster also keeps heavy game traffic on my Minecraft server from making movies buffer on Jellyfin.

## Rack Layout & Wiring (Top to Bottom)
My TecMojo 6U rack follows a standard **Patch Panel -> Switch -> Compute -> Storage** order so short 6-inch patch cables can drop straight down from the patch panel into the switch without blocking the servers below:

```text
[Router / WAN]
      │
[1U: 10-Inch Patch Panel]
      │ (6-inch slim patch cables)
[2U: Gigabit Switch]
      ├── [3U] Dell OptiPlex Micro ("Brain") ──► Proxmox cluster control, Pi-hole, Tailscale, Uptime Kuma
      ├── [4U] Lenovo ThinkCentre Tiny #1    ──► Dedicated Minecraft Server
      ├── [5U] Lenovo ThinkCentre Tiny #2    ──► Jellyfin Media Server
      └── [6U] Storage Bay / Shelf           ──► Movies, shows, and automated VM backups
```

## The Hardware
* **Rack Enclosure:** TecMojo 6U 10-inch Desktop Server Rack
* **Networking:** 1U 10-inch Patch Panel + Gigabit Ethernet Switch
* **The "Brain" (Control Node):** Dell OptiPlex Micro running Proxmox VE 9.3 (`brain.homelab.local`)
* **Compute Nodes:** Lenovo ThinkCentre Tiny PCs (dedicated Minecraft + Jellyfin nodes)
* **Custom Rack Hardware:** 3D-printed 10-inch rack mounts printed on a Creality Ender-3 V3 using ELEGOO PLA

## What I've Done So Far
* **Built & Organized the 10-Inch Rack:** Mounted the patch panel at 1U, the switch at 2U, and my Dell OptiPlex Micro and first Lenovo ThinkCentre Tiny below inside the TecMojo 6U rack.
* **Wiped Windows & Installed Proxmox VE:** Flashed Proxmox VE 9.3 onto a USB drive (using Rufus in DD mode after running into a few write conflicts), booted the Dell via `F12`, and set up a static IP so I can manage the whole cluster from my browser.
* **Set Up Linux Practice Environments:** Switched Proxmox over to the free update repo and started spinning up **Ubuntu Server** and **Rocky Linux** VMs to get comfortable with both `apt` and `dnf` workflows.
* **3D Printing Custom Mounts (In Progress):** Slicing and printing custom brackets so every mini PC mounts cleanly into the 10-inch rails. *(Had to troubleshoot a mid-print clog caused by a low Z-offset and heat creep—documented the fix in [`docs/troubleshooting-log.md`](docs/troubleshooting-log.md)).*

## Next Steps
- [x] Mount the patch panel, switch, Dell "Brain," and ThinkCentre Tiny in the TecMojo 6U rack
- [x] Install Proxmox VE 9.3 on the Dell "Brain" node
- [ ] Finish printing the remaining 10-inch rackmount brackets on the Ender-3 V3
- [ ] Install Proxmox on the Lenovo ThinkCentre Tiny nodes and join them to the cluster
- [ ] Spin up the Minecraft server on ThinkCentre #1
- [ ] Set up Jellyfin + media storage on ThinkCentre #2
- [ ] Add Tailscale for remote access and automate nightly backups
