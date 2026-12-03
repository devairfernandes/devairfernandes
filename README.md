<div align="center">

<a href="https://sentineldns.net">
  <img src="./assets/hero-noc.svg" alt="Devair Fernandes — Sentinel DNS" width="100%" />
</a>

<br/>

[![Site Oficial](https://img.shields.io/badge/Site%20Oficial-sentineldns.net-38bdf8?style=for-the-badge&logo=globe&logoColor=white)](https://sentineldns.net)
[![Download ISO](https://img.shields.io/badge/Download%20ISO-Rocky%209.7%20%7C%2010.2-10b981?style=for-the-badge&logo=rockylinux&logoColor=white)](https://sentineldns.net/download)
[![Mapa Anycast](https://img.shields.io/badge/Mapa%20Live-18%20PoPs%20Anycast-6366f1?style=for-the-badge&logo=cloudflare&logoColor=white)](https://sentineldns.net/rede)
[![Telegram](https://img.shields.io/badge/Telegram-Comunidade%20ISP-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://telegram.me/sentineldns)

</div>

---

## 🛰️ Ecossistema em Produção

<p align="center">
  <a href="https://sentineldns.net"><img src="./assets/card-sentinel.svg" width="49%" alt="Sentinel DNS Appliance" /></a>
  <a href="https://github.com/devairfernandes/ping_master"><img src="./assets/card-pingmaster.svg" width="49%" alt="Ping Master Telemetry" /></a>
</p>

---

## ⚡ Performance Carrier-Grade Comprovada

<div align="center">
  <a href="https://sentineldns.net/benchmarks">
    <img src="./assets/benchmark-qps.svg" alt="Benchmark 50.200 QPS Sentinel DNS" width="100%" />
  </a>
</div>

---

## 🧠 Arquitetura de Referência — Sentinel DNS

```mermaid
flowchart LR
    ISP["🌐 Assinantes ISP / ASN"] --> RRL["🛡️ Firewall & RRL Anti-Amplificação"]
    RRL --> ENGINE["⚡ Motor Unbound + Valkey L1/L2"]
    ENGINE --> RPZ["🔒 RPZ Threat Intel & AnaBlock ANATEL"]
    RPZ --> ROOT["🌍 Hyperlocal Root RFC 7706 / Anycast BGP"]
    ENGINE -. Telemetria Live .-> NOC["🎛️ Dashboard NOC 3D & OTA"]
```

---

## 🛠️ Stack & Engenharia

<div align="center">

![Rocky Linux](https://img.shields.io/badge/Rocky%20Linux-10B981?style=for-the-badge&logo=rockylinux&logoColor=white)
![Linux Kernel](https://img.shields.io/badge/Kernel%20Tuning-0F172A?style=for-the-badge&logo=linux&logoColor=white)
![Unbound](https://img.shields.io/badge/Unbound%20DNS-38BDF8?style=for-the-badge&logo=cloudflare&logoColor=white)
![Anycast BGP](https://img.shields.io/badge/Anycast%20BGP%20%2F%20IX.br-6366F1?style=for-the-badge)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter%20%2F%20Dart-0175C2?style=for-the-badge&logo=flutter&logoColor=white)

</div>

<div align="center">
<br/>
<sub>📫 Contato Comercial &amp; Parcerias ISP: <b>dnssentinel@sentineldns.net</b> • <a href="https://sentineldns.net">sentineldns.net</a></sub>
</div>
