# Nicolai (nivobi)

Developer in Aarhus, Denmark. I build whatever idea pops into my head, whether it's a fun project, something useful or an experiment. I like learning a technology end to end, from what it does to why and how it works. A lot of it ends up running on my own server at home.

## Projects

- [Buzz Party](https://github.com/nivobi/buzz-party): our Buzz! buzzers broke, so phones are the buzzers now. Game picker on the TV, PCSX2 underneath. macOS and Linux. `TypeScript` `Electron` `WebSockets` `PCSX2`
- [bcm4360-softap](https://github.com/nivobi/bcm4360-softap): Wi-Fi hotspot (AP mode) on a Broadcom BCM4360 under Linux with the closed `wl` driver. Driver patch plus a user-space softap, and a fix for `wl` private ioctls broken since kernel 5.15. `Linux` `Python` `Shell`
- [NivoTask](https://github.com/nivobi/NivoTask): kanban board with time tracking. Runs as one process with a setup wizard, migrates its own database and updates itself on Windows, Linux and macOS. `.NET 10` `Blazor WASM` `EF Core` `MySQL`
- WordPress plugins: [WPBK Backup & Migrate](https://github.com/nivobi/nivobi-backup-releases) backs up, restores and moves sites. [Trustpilot Reviews](https://github.com/nivobi/trustpilot-plugin-releases) syncs reviews over OAuth2, and a failed sync leaves the existing reviews alone. `PHP` `React` `MySQL`
- [Swipe2Job](https://nivobi.com/projects/swipe2job): Tinder for job ads. Ranks ~4,000 listings with local embeddings, and two models compete to predict my latest swipes. `React` `FastAPI` `Ollama` `Docker`
- [Internet Stability Monitor](https://nivobi.com/projects/internet-stability-monitor): logged 4.1 million modem readings over a month so I could show my ISP the line had a fault. `Python` `Flask` `SQLite` `Docker`

More projects and dev logs on [nivobi.com](https://nivobi.com).

## Homelab

My old gaming PC (Ryzen 7 1700X, 32 GB RAM, RTX 2070 Super, 2× 128 GB SSD, 2× 1 TB HDD) now runs Ubuntu. Everything I host is a Docker container on it: bots, dashboards, Pi-hole, Jellyfin and local AI models on the GPU. I reach it through Cloudflare Tunnels and Tailscale. Write-up: [From Gaming Rig to Dev Rig](https://nivobi.com/blog/homelab).

## Contact

[nivobi.com](https://nivobi.com) · [nivobi@icloud.com](mailto:nivobi@icloud.com)

![GitHub Stats](https://github-stats-card-chi.vercel.app/api/card)

<sub>Stats card is my own: [github-stats-card](https://github.com/nivobi/github-stats-card)</sub>
