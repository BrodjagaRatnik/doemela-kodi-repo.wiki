This wiki provides detailed instructions and troubleshooting for the **Doemela** Kodi repository and its add-ons.
# 📚 Documentation Sections
## Clock Overlay
- [[Installation Guide]] - Step-by-step repo and add-on setup.
- [[Usage & Shortcuts]] - How to use the Clock Overlay.
- [[Settings Explained]] - Detailed look at Duration and Opacity.
- [[Troubleshooting]] - Common fixes for "Cannot Connect" or "Structure Error".
## WireGuard VPN Manager (LibreELEC)
🔗 [**WireGuard VPN Manager** (LibreELEC) wiki](https://github.com/BrodjagaRatnik/service.wireguard.manager/wiki) 
A lightweight, high-performance Kodi service addon for **LibreELEC 11, 12, and 13+**. 
Built entirely in pure Python with a memory-isolated, lazy-loaded architecture, 
this tool manages WireGuard connections natively via `connmanctl`. It features a zero-leak, 
kernel-level firewall **killswitch** with automatic LAN whitelisting to guarantee complete 
data privacy if the tunnel drops. Fully architecture-independent, 
it provides a rock-solid experience that runs flawlessly on everything from legacy 
**Raspberry Pi 2 / 3b** hardware to modern **Raspberry Pi 4 / 5** and **x86 HTPC** systems.
## WireGuard VPN Manager (Linux Desktop)
🔗 [**WireGuard VPN Manager** (Linux Desktop) wiki](https://github.com/BrodjagaRatnik/service.wireguard.manager.linux/wiki)
A lightweight, high-performance Kodi service addon for standalone Linux distributions
(Debian, Raspberry Pi OS, Mint, Ubuntu, LMDE, ...). Built entirely in pure Python with 
a memory-isolated, lazy-loaded architecture, this tool manages WireGuard connections 
natively via NetworkManager (`nmcli`). It features a zero-leak, post-connect firewall 
killswitch with automatic local subnet routing to guarantee complete data privacy 
without blocking cryptographic handshake authentication tokens. 
Fully architecture-independent, it delivers a rock-solid experience that runs flawlessly 
on x86_64 HTPCs, Raspberry Pi 5, and standalone Debian installations. 
Includes an automated desktop emergency recovery tool to instantly
purge stuck kernel routing states.
> [!NOTE]
> ### ⚠️ — DISTRO TESTERS WANTED!
> The NetworkManager (`nmcli`) core loop is fully validated on Raspberry Pi OS, Debian,
Ubuntu Desktop, LMDE, EndeavourOS ARM, Fedora 44 (KDE) and Mint systems. 
We are actively **seeking testers for other Linux distributions** to ensure 
compatibility with varying kernel routing structures and firewall frameworks.