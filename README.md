<div align="center">

# BoostonCP

**Lightweight Go-Core Linux Hosting Control Panel & cPanel Alternative**

~360–380 MB idle RAM · Kernel `cgroups v2` isolation · 1-second Nginx / Apache / OpenLiteSpeed switching · Multi-tenant Reseller (`:2085`) · End-User Panel (`:2083`) · Admin Console (`:2087`)

[![Website](https://img.shields.io/badge/Website-boostoncp.com-0284C7?style=flat-square)](https://boostoncp.com)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Try%20Sandbox-EA580C?style=flat-square)](https://boostoncp.com/demo/)
[![Docs](https://img.shields.io/badge/Docs-Read%20Guides-0F172A?style=flat-square)](https://boostoncp.com/docs)
[![YouTube](https://img.shields.io/badge/YouTube-%40BoostonCP-DC2626?style=flat-square)](https://www.youtube.com/@BoostonCP)

</div>

---

## Why We Built BoostonCP

Running a production VPS shouldn't require stacking cPanel Premier + CloudLinux + Imunify360 + JetBackup just to isolate tenants and keep memory under control. BoostonCP compiles core server orchestration into a single Go binary (`/usr/bin/booston-core`), keeping idle RAM around **360–380 MB** on Ubuntu 22.04/24.04 LTS and Debian 12—tested with **35 websites / 25 users / 20 mailboxes on a 1 vCPU / 2 GB RAM node**.

### Key Capabilities

- **Multi-Webserver Hot-Swap (~1s, Zero Downtime):** Run Host Nginx (TLS 1.3 edge), Apache (`.htaccess`), and OpenLiteSpeed (`LSCache` / HTTP/3) on the same server and switch per domain.
- **Kernel `cgroups v2` Isolation ($0 CloudLinux Alternative):** Hard per-tenant CPU, RAM, IOPS, and process caps plus a live MySQL Query Governor.
- **Multi-Runtime App Engine & Docker:** Per-domain PHP `5.6–8.5`, Node.js, Next.js SSR, Python (Django/Flask/FastAPI), Ruby, Go, PM2, and per-user Docker containers.
- **Developer Workflow:** Git push-to-deploy webhooks, browser Monaco IDE, JailShell (`bwrap`) web terminal, 1-click staging & cloning.
- **Security & Email Stack:** Sentinel malware scanner, dual UFW/CSF firewall, per-domain Under Attack rate-limiting, ModSecurity WAF, Postfix/Dovecot + BoostonMail webmail/apps with automated SPF, 2048-bit OpenDKIM, DMARC, and BIMI.
- **Offsite Incremental Backups & Migration:** S3 / Cloudflare R2 / Google Drive / SFTP delta backups and automated cPanel/WHM/aaPanel imports.

---

## Official Public Repositories

| Repository | Description |
| --- | --- |
| [`boostoncp-whmcs-server-module`](https://github.com/boostoncp/boostoncp-whmcs-server-module) | Official WHMCS hosting account provisioning module (create, suspend, terminate, SSO). |
| [`boostoncp-whmcs-license-module`](https://github.com/boostoncp/boostoncp-whmcs-license-module) | Official WHMCS license reseller & manager module (provisioning + addon). |

---

## Quick Install (Ubuntu 22.04 / 24.04 LTS & Debian 12)

```bash
curl -sSL https://boostoncp.com/cpanel_install.sh | sudo bash
```

> Start free on personal VPS nodes (no credit card required), or inspect flat-rate multi-node licenses at [boostoncp.com/pricing](https://boostoncp.com/pricing).

---

## Compare & Explore

- [BoostonCP vs cPanel, Plesk & CyberPanel](https://boostoncp.com/compare)
- [6 Best cPanel Alternatives for VPS (2026)](https://boostoncp.com/blog/best-cpanel-alternatives-vps-2026)
- [Best Lightweight Control Panel for 1 GB VPS](https://boostoncp.com/blog/lightweight-control-panel-for-1gb-vps)
- [Nginx vs OpenLiteSpeed vs Apache Benchmark](https://boostoncp.com/blog/nginx-vs-openlitespeed-vs-apache-2026)
- [Zero-Downtime cPanel Migration Guide](https://boostoncp.com/blog/cpanel-to-boostoncp-zero-downtime-migration-guide)
- [REST API Docs](https://boostoncp.com/api_docs) · [AI Agent `SKILL.md`](https://boostoncp.com/skill.md) · [Community Forum](https://boostoncp.com/community)
