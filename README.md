
<h1 align="center">Gabriel Gherciu</h1>

<p align="center">
  <strong>IT Support · Infrastrutture IT · Integrazione applicativa</strong>
</p>

<p align="center">
  Modena, Italia · <a href="mailto:contact@gabrielgherciu.com">Contattami</a>
</p>

---

## Profilo professionale

La mia esperienza professionale comprende supporto informatico, gestione di sistemi digitali, integrazione applicativa, analisi dei processi aziendali e documentazione tecnica.

Attraverso i miei progetti personali approfondisco l'amministrazione di sistemi Linux, le infrastrutture di rete, la containerizzazione, l'automazione e l'integrazione dei dati.

Dedico particolare attenzione alla sicurezza, al troubleshooting, alla riproducibilità delle configurazioni e all'affidabilità operativa dei sistemi.

## Tecnologie e strumenti

**Infrastrutture e networking**

![Linux](https://img.shields.io/badge/Linux-20232A?style=flat-square&logo=linux&logoColor=FCC624)
![Docker](https://img.shields.io/badge/Docker-20232A?style=flat-square&logo=docker&logoColor=2496ED)
![Tailscale](https://img.shields.io/badge/Tailscale-20232A?style=flat-square&logo=tailscale&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-20232A?style=flat-square&logo=caddy&logoColor=1F88C0)
![DNS](https://img.shields.io/badge/DNS-20232A?style=flat-square)
![SSH](https://img.shields.io/badge/SSH-20232A?style=flat-square)
![systemd](https://img.shields.io/badge/systemd-20232A?style=flat-square)

**Integrazione applicativa e gestione dei dati**

![Python](https://img.shields.io/badge/Python-20232A?style=flat-square&logo=python&logoColor=3776AB)
![FastAPI](https://img.shields.io/badge/FastAPI-20232A?style=flat-square&logo=fastapi&logoColor=009688)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-20232A?style=flat-square&logo=postgresql&logoColor=4169E1)
![REST](https://img.shields.io/badge/REST_API-20232A?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-20232A?style=flat-square)
![S3](https://img.shields.io/badge/S3_Storage-20232A?style=flat-square)
![JSON](https://img.shields.io/badge/JSON-20232A?style=flat-square&logo=json)

**Supporto IT e strumenti operativi**

![Windows](https://img.shields.io/badge/Windows-20232A?style=flat-square)
![Microsoft 365](https://img.shields.io/badge/Microsoft_365-20232A?style=flat-square)
![Git](https://img.shields.io/badge/Git-20232A?style=flat-square&logo=git&logoColor=F05032)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-20232A?style=flat-square&logo=githubactions&logoColor=2088FF)

---

## Portfolio tecnico

### 01 — Homelab Infrastructure

Infrastruttura informatica personale distribuita su due server Linux, dedicata alla gestione di servizi containerizzati, networking privato, monitoraggio, automazione e amministrazione dei sistemi.

Il progetto documenta configurazioni, decisioni architetturali, attività di troubleshooting e procedure di verifica operativa.

[![Repository](https://img.shields.io/badge/Codice_e_documentazione-GitHub-24292F?style=for-the-badge&logo=github)](https://github.com/GabriellusGRG/homelab-infrastructure)
[![Demo](https://img.shields.io/badge/Demo_interattiva-Esplora-238636?style=for-the-badge)](https://gabriellusgrg.github.io/homelab-infrastructure/demo/)

[![Homelab Control Center](https://raw.githubusercontent.com/GabriellusGRG/homelab-infrastructure/main/docs/screenshots/overview.png)](https://gabriellusgrg.github.io/homelab-infrastructure/demo/)

| Server Linux | Container monitorati | Healthcheck superati | Integrazioni API autenticate |
| :---: | :---: | :---: | :---: |
| 2 | 39 | 28 | 12 |

*Risultati della validazione operativa di novembre 2026. La demo pubblica utilizza esclusivamente dati sintetici.*

#### Aree tecniche

- Amministrazione Linux e gestione dei servizi.
- Docker e Docker Compose.
- Networking, DNS, reverse proxy, TLS e accessi remoti.
- Monitoraggio centralizzato di più host.
- Automazione e gestione delle credenziali.
- Analisi degli incidenti e ripristino dei servizi.

#### Case study documentati

- [Troubleshooting e risoluzione di un incidente operativo](https://github.com/GabriellusGRG/homelab-infrastructure/blob/main/docs/case-studies/port-sync.md)
- [Monitoraggio sicuro di più server](https://github.com/GabriellusGRG/homelab-infrastructure/blob/main/docs/case-studies/multi-host-monitoring.md)
- [Gestione delle credenziali e degradazione controllata](https://github.com/GabriellusGRG/homelab-infrastructure/blob/main/docs/case-studies/credential-management.md)
- [Homelab Control Center](https://github.com/GabriellusGRG/homelab-infrastructure/blob/main/docs/case-studies/control-center.md)

---

### 02 — Enterprise Knowledge Platform

Prototipo applicativo indipendente per l'integrazione di sistemi informativi legacy, l'acquisizione documentale e la consultazione centralizzata delle informazioni.

Il laboratorio simula quattro sistemi sorgente di un'azienda di manutenzione e integra API REST, database relazionale, object storage, ricerca full-text e strumenti MCP in sola lettura.

[![Repository](https://img.shields.io/badge/Codice_e_documentazione-GitHub-24292F?style=for-the-badge&logo=github)](https://github.com/GabriellusGRG/enterprise-knowledge-platform)
[![Demo](https://img.shields.io/badge/Demo_interattiva-Esplora-238636?style=for-the-badge)](https://gabriellusgrg.github.io/enterprise-knowledge-platform/)

[![Enterprise Knowledge Platform](https://raw.githubusercontent.com/GabriellusGRG/enterprise-knowledge-platform/main/docs/screenshots/01-overview.png)](https://gabriellusgrg.github.io/enterprise-knowledge-platform/)

| Test automatici superati | Tabelle PostgreSQL | Record verificati nel ripristino | Oggetti verificati |
| :---: | :---: | :---: | :---: |
| 24 | 14 | 566 | 75 |

*Risultati verificati nel laboratorio Linux e mediante GitHub Actions.*

#### Aree tecniche

- Integrazione di sistemi tramite API REST.
- Modellazione relazionale e database PostgreSQL.
- Acquisizione, validazione e deduplicazione documentale.
- Tracciabilità delle informazioni e versionamento.
- Ricerca full-text e accesso ai dati tramite MCP.
- Autorizzazioni applicative e isolamento dei servizi.
- Backup, ripristino e verifica dell'integrità dei dati.
- Test automatici e pipeline CI.

#### Case study documentati

- [Integrazione di sistemi legacy](https://github.com/GabriellusGRG/enterprise-knowledge-platform/blob/main/docs/case-studies.md#legacy-system-integration)
- [Acquisizione documentale e provenienza dei dati](https://github.com/GabriellusGRG/enterprise-knowledge-platform/blob/main/docs/case-studies.md#document-ingestion-and-data-provenance)
- [Knowledge retrieval e protocollo MCP](https://github.com/GabriellusGRG/enterprise-knowledge-platform/blob/main/docs/case-studies.md#knowledge-retrieval-and-mcp)
- [Qualità dei dati, gestione degli errori e ripristino](https://github.com/GabriellusGRG/enterprise-knowledge-platform/blob/main/docs/case-studies.md#data-quality-failure-handling-and-recovery)
- [Sicurezza e controllo degli accessi](https://github.com/GabriellusGRG/enterprise-knowledge-platform/blob/main/docs/case-studies.md#security-and-access-control)

> Progetto indipendente realizzato con sistemi sorgente simulati e dati sintetici. Non costituisce un deployment aziendale di produzione. L'inferenza tramite modelli AI non rientra nelle funzionalità validate.

---

## Aree di competenza

| Area | Competenze e strumenti |
| --- | --- |
| **Supporto informatico** | Windows, assistenza utenti, configurazione delle postazioni, troubleshooting |
| **Infrastrutture** | Linux, Docker Compose, systemd, gestione dei servizi |
| **Networking** | DNS, reverse proxy, VPN, SSH, TLS |
| **Integrazione applicativa** | API REST, JSON, PostgreSQL, MCP |
| **IT Operations** | Monitoraggio, backup, ripristino, automazione |
| **Sicurezza informatica** | Controllo degli accessi, gestione delle credenziali, isolamento dei servizi |
| **Documentazione** | Analisi dei processi, documentazione tecnica, procedure operative |

## Interessi professionali

- IT Support e Help Desk
- IT Technician
- Application Support
- IT Infrastructure & Operations
- Sistemista junior

---

<p align="center">
  <strong>Contatti</strong>
  <br><br>
  <a href="mailto:contact@gabrielgherciu.com">contact@gabrielgherciu.com</a>
  <br>
  Modena, Italia
</p>
