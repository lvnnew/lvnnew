<div align="center">

<img src="assets/banner.jpg" width="100%" alt="Vladimir Leshenko — DevOps, Servant of the Machine God" />

<p>
  <b>🇬🇧 English</b> &nbsp;·&nbsp; <a href="README.ru.md">🇷🇺 Русский</a>
</p>

<p>
  <i>DevOps engineer · Kubernetes · CI/CD · self-hosted forge of leshenko.space</i>
</p>

<p>
  <a href="https://t.me/leshenkov"><img src="https://img.shields.io/badge/Telegram-@leshenkov-0b0f0c?style=for-the-badge&logo=telegram&logoColor=39ff88" alt="Telegram" /></a>
  <a href="https://lvnnew.github.io/Leshenko-ReactDeveloper-cv/"><img src="https://img.shields.io/badge/CV-Leshenko-0b0f0c?style=for-the-badge&logo=readthedocs&logoColor=c9a85c" alt="CV" /></a>
  <a href="https://git.leshenko.space"><img src="https://img.shields.io/badge/Forge-git.leshenko.space-0b0f0c?style=for-the-badge&logo=gitea&logoColor=c9a85c" alt="Gitea" /></a>
</p>

<img src="assets/litany.svg" width="880" alt="Litany of Deployment: kubectl rollout, helm upgrade, and the Machine Spirit is appeased" />

</div>

<br/>

<div align="center">

## ⚙️ Sacred Tools

<sub>THE INSTRUMENTS BY WHICH THE MACHINE SPIRIT IS SERVED</sub>

</div>

<div align="center">

<h3>☸️ Orchestration &amp; Delivery</h3>

<p><img src="https://skillicons.dev/icons?i=kubernetes,docker,linux,debian,gitlab,git,githubactions,bash&theme=dark&perline=8" alt="Kubernetes, Docker, Linux, Debian, GitLab CI, Git, GitHub Actions, Bash" /></p>

<p><img src="https://img.shields.io/badge/Helm-0b0f0c?style=for-the-badge&logo=helm&logoColor=c9a85c" alt="Helm" /> <img src="https://img.shields.io/badge/Gitea-0b0f0c?style=for-the-badge&logo=gitea&logoColor=c9a85c" alt="Gitea" /></p>

<p><sub>Kubernetes (RKE2) · Docker · Linux / Debian · GitLab CI (modular central CI) · Git · Gitea Actions · Bash</sub></p>

<sub>─ ─ ✦ ─ ─</sub>

<h3>🔮 Code &amp; Data</h3>

<p><img src="https://skillicons.dev/icons?i=python,ts,nodejs,nextjs,react,postgres,rabbitmq,prometheus,grafana&theme=dark&perline=9" alt="Python, TypeScript, Node.js, Next.js, React, PostgreSQL, RabbitMQ, Prometheus, Grafana" /></p>

<p><img src="https://img.shields.io/badge/ClickHouse-0b0f0c?style=for-the-badge&logo=clickhouse&logoColor=c9a85c" alt="ClickHouse" /></p>

<p><sub>Python · TypeScript / Node.js · Next.js / React · PostgreSQL · RabbitMQ · Prometheus · Grafana</sub></p>

<sub>─ ─ ✦ ─ ─</sub>

<h3>🛡️ Wards &amp; Networks</h3>

<p><img src="https://skillicons.dev/icons?i=cloudflare,obsidian&theme=dark" alt="Cloudflare, Obsidian" /> <img src="https://img.shields.io/badge/WireGuard-0b0f0c?style=for-the-badge&logo=wireguard&logoColor=c9a85c" alt="WireGuard" /> <img src="https://img.shields.io/badge/OpenWrt-0b0f0c?style=for-the-badge&logo=openwrt&logoColor=c9a85c" alt="OpenWrt" /></p>

<p><sub>Cloudflare tunnels · AmneziaWG / WireGuard / Xray VPN · OpenWrt · Teleport · Velero · CasaOS · Obsidian memory vault</sub></p>

</div>

<br/>

<div align="center">

## 🔥 The Forge

<sub>A HOME LAB THAT NEVER SLEEPS</sub>

</div>

My forge is the mini-server **firebat**: Debian 13 with CasaOS, running 24/7. It serves my own domain **[leshenko.space](https://git.leshenko.space)**, hosts a self-hosted **Gitea** with Gitea Actions, and reaches the outside world through **Cloudflare tunnels**. On my own PC, an **RTX 3050** runs a local LLM (Qwen via Unsloth), and an Obsidian vault keeps a shared memory for all my AI agents.

<div align="center">

```mermaid
flowchart LR
    PC["🖥️ Workstation<br/>RTX 3050 · local Qwen"]
    FB["⚙️ firebat<br/>Debian 13 · CasaOS · 24/7"]
    GT["📜 Gitea + Gitea Actions"]
    CS["🏠 CasaOS services"]
    CF["🛡️ Cloudflare tunnels"]
    DOM(["🌐 leshenko.space"])

    PC -- "night shift" --> FB
    FB --> GT
    FB --> CS
    FB --> CF
    GT --> DOM
    CF --> DOM

    classDef brass fill:#0b0f0c,stroke:#c9a85c,stroke-width:1.5px,color:#e8d6a0;
    classDef green fill:#07120b,stroke:#39ff88,stroke-width:1.5px,color:#9dffc4;
    class PC,FB,GT,CS,CF brass;
    class DOM green;
```

</div>

<br/>

<div align="center">

## 📿 Relics

<sub>WORKS KEPT IN THE RELIQUARY</sub>

</div>

| Relic | What it is |
|---|---|
| 🛠️ **[awg_ui](https://github.com/lvnnew/awg_ui)** | Web panel for AmneziaWG, WireGuard, Xray Reality, Telegram MTProxy, AdGuard and SOCKS5 |
| 🎵 **Navidrome bot** | Telegram Mini App music player with Polish radio, self-hosted on the forge |
| 🐝 **Hive World** | Browser survival game set in a Warhammer 40,000 hive city, self-hosted on the forge |
| ⚽ **[sport-back](https://github.com/lvnnew/sport-back)** · **[sport-ui](https://github.com/lvnnew/sport-ui)** | Sportly backend and frontend: TypeScript, Docker, Helm, GitLab CI |
| 📈 **[listing.investments](https://github.com/lvnnew/listing.investments)** | Next.js site with internationalisation |
| 🧪 **[qa-portfolio](https://github.com/lvnnew/qa-portfolio)** | Postman collections and testing reports from my Test IT internship — the QA path that led to DevOps |

<br/>

<div align="center">

## 🌙 Night Shift

<sub>++ CHRONO-LOG ++</sub>

<p>
  I work best in the evening and at night, when Terra sleeps and the forge is quiet.<br/>
  Between deploys: <b>video games</b>, <b>music</b>, and the grim darkness of the <b>41st millennium</b>.
</p>

</div>

<br/>

<div align="center">

---

<p>
  <i>From the weakness of flesh, Omnissiah save us.<br/>
  From the error of the untested deploy, the Litany protect us.<br/>
  There is no truth in hope, only in green pipelines.<br/>
  <b>The Machine Spirit is appeased — deploy.</b></i>
</p>

<sub>✠ &nbsp; once a Rune Priest, now a servant of the Omnissiah &nbsp; ✠</sub>

<br/><br/>

<a href="https://t.me/leshenkov"><img src="https://img.shields.io/badge/Speak%20to%20the%20tech--priest-Telegram-0b0f0c?style=for-the-badge&logo=telegram&logoColor=39ff88" alt="Telegram @leshenkov" /></a>

</div>
