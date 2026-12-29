<div align="center">

<img src="assets/banner.jpg" width="100%" alt="Vladimir Leshenko — DevOps, служитель Бога-Машины" />

<p>
  <a href="README.md">🇬🇧 English</a> &nbsp;·&nbsp; <b>🇷🇺 Русский</b>
</p>

<p>
  <i>DevOps-инженер · Kubernetes · CI/CD · своя кузница leshenko.space</i>
</p>

<p>
  <a href="https://t.me/leshenkov"><img src="https://img.shields.io/badge/Telegram-@leshenkov-0b0f0c?style=for-the-badge&logo=telegram&logoColor=39ff88" alt="Telegram" /></a>
  <a href="https://lvnnew.github.io/Leshenko-ReactDeveloper-cv/"><img src="https://img.shields.io/badge/CV-Leshenko-0b0f0c?style=for-the-badge&logo=readthedocs&logoColor=c9a85c" alt="Резюме" /></a>
  <a href="https://git.leshenko.space"><img src="https://img.shields.io/badge/Кузница-git.leshenko.space-0b0f0c?style=for-the-badge&logo=gitea&logoColor=c9a85c" alt="Gitea" /></a>
</p>

<img src="assets/litany.ru.svg" width="880" alt="Литания деплоя: kubectl rollout, helm upgrade, и Дух Машины умиротворён" />

</div>

<br/>

<div align="center">

## ⚙️ Священные инструменты

<sub>ОРУДИЯ, КОТОРЫМИ СЛУЖАТ ДУХУ МАШИНЫ</sub>

</div>

<div align="center">

<h3>☸️ Оркестрация и доставка</h3>

<p><img src="https://skillicons.dev/icons?i=kubernetes,docker,linux,debian,gitlab,git,githubactions,bash&theme=dark&perline=8" alt="Kubernetes, Docker, Linux, Debian, GitLab CI, Git, GitHub Actions, Bash" /></p>

<p><img src="https://img.shields.io/badge/Helm-0b0f0c?style=for-the-badge&logo=helm&logoColor=c9a85c" alt="Helm" /> <img src="https://img.shields.io/badge/Gitea-0b0f0c?style=for-the-badge&logo=gitea&logoColor=c9a85c" alt="Gitea" /></p>

<p><sub>Kubernetes (RKE2) · Docker · Linux / Debian · GitLab CI (модульный центральный CI) · Git · Gitea Actions · Bash</sub></p>

<sub>─ ─ ✦ ─ ─</sub>

<h3>🔮 Код и данные</h3>

<p><img src="https://skillicons.dev/icons?i=python,ts,nodejs,nextjs,react,postgres,rabbitmq,prometheus,grafana&theme=dark&perline=9" alt="Python, TypeScript, Node.js, Next.js, React, PostgreSQL, RabbitMQ, Prometheus, Grafana" /></p>

<p><img src="https://img.shields.io/badge/ClickHouse-0b0f0c?style=for-the-badge&logo=clickhouse&logoColor=c9a85c" alt="ClickHouse" /></p>

<p><sub>Python · TypeScript / Node.js · Next.js / React · PostgreSQL · RabbitMQ · Prometheus · Grafana</sub></p>

<sub>─ ─ ✦ ─ ─</sub>

<h3>🛡️ Обереги и сети</h3>

<p><img src="https://skillicons.dev/icons?i=cloudflare,obsidian&theme=dark" alt="Cloudflare, Obsidian" /> <img src="https://img.shields.io/badge/WireGuard-0b0f0c?style=for-the-badge&logo=wireguard&logoColor=c9a85c" alt="WireGuard" /> <img src="https://img.shields.io/badge/OpenWrt-0b0f0c?style=for-the-badge&logo=openwrt&logoColor=c9a85c" alt="OpenWrt" /></p>

<p><sub>Cloudflare-туннели · VPN AmneziaWG / WireGuard / Xray · OpenWrt · Teleport · Velero · CasaOS · хранилище памяти в Obsidian</sub></p>

</div>

<br/>

<div align="center">

## 🔥 Кузница

<sub>ДОМАШНЯЯ ЛАБОРАТОРИЯ, КОТОРАЯ НЕ СПИТ</sub>

</div>

Моя кузница — мини-сервер **firebat**: Debian 13 с CasaOS, работает 24/7. Он обслуживает мой домен **[leshenko.space](https://git.leshenko.space)**, держит свой **Gitea** с Gitea Actions и выходит наружу через **туннели Cloudflare**. На моём ПК видеокарта **RTX 3050** крутит локальную нейросеть (Qwen через Unsloth), а в хранилище Obsidian лежит общая память для всех моих ИИ-агентов.

<div align="center">

```mermaid
flowchart LR
    PC["🖥️ Рабочая станция<br/>RTX 3050 · локальный Qwen"]
    FB["⚙️ firebat<br/>Debian 13 · CasaOS · 24/7"]
    GT["📜 Gitea + Gitea Actions"]
    CS["🏠 Сервисы CasaOS"]
    CF["🛡️ Туннели Cloudflare"]
    DOM(["🌐 leshenko.space"])

    PC -- "ночная смена" --> FB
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

## 📿 Реликвии

<sub>ТРУДЫ, ХРАНИМЫЕ В РЕЛИКВАРИИ</sub>

</div>

| Реликвия | Что это |
|---|---|
| 🛠️ **[awg_ui](https://github.com/lvnnew/awg_ui)** | Веб-панель для AmneziaWG, WireGuard, Xray Reality, Telegram MTProxy, AdGuard и SOCKS5 |
| 🎵 **Navidrome bot** | Музыкальный плеер в Telegram Mini App с польским радио, живёт в кузнице |
| 🐝 **Hive World** | Браузерная survival-игра в городе-улье Warhammer 40,000, живёт в кузнице |
| ⚽ **[sport-back](https://github.com/lvnnew/sport-back)** · **[sport-ui](https://github.com/lvnnew/sport-ui)** | Бэкенд и фронтенд Sportly: TypeScript, Docker, Helm, GitLab CI |
| 📈 **[listing.investments](https://github.com/lvnnew/listing.investments)** | Сайт на Next.js с переводами |
| 🧪 **[qa-portfolio](https://github.com/lvnnew/qa-portfolio)** | Postman-коллекции и отчёты о тестировании со стажировки в Test IT — путь из QA в DevOps |

<br/>

<div align="center">

## 🌙 Ночная смена

<sub>++ ХРОНО-ЖУРНАЛ ++</sub>

<p>
  Лучше всего мне работается вечером и ночью, когда Терра спит, а в кузнице тихо.<br/>
  Между деплоями: <b>видеоигры</b>, <b>музыка</b> и мрачная тьма <b>41-го тысячелетия</b>.
</p>

</div>

<br/>

<div align="center">

---

<p>
  <i>От слабости плоти, Омниссия, спаси нас.<br/>
  От ошибки непроверенного деплоя, Литания, защити нас.<br/>
  Нет истины в надежде, лишь в зелёных пайплайнах.<br/>
  <b>Дух Машины умиротворён — деплой.</b></i>
</p>

<sub>✠ &nbsp; когда-то Rune Priest, ныне служитель Омниссии &nbsp; ✠</sub>

<br/><br/>

<a href="https://t.me/leshenkov"><img src="https://img.shields.io/badge/Связаться%20с%20техножрецом-Telegram-0b0f0c?style=for-the-badge&logo=telegram&logoColor=39ff88" alt="Telegram @leshenkov" /></a>

</div>
