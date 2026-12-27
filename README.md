# CATBox — Android Automotive OS test automation

![Python](https://img.shields.io/badge/-Python-3b5bdb?style=flat) ![Shell](https://img.shields.io/badge/-Shell-3b5bdb?style=flat) ![Linux](https://img.shields.io/badge/-Linux-3b5bdb?style=flat) ![ADB](https://img.shields.io/badge/-ADB-3b5bdb?style=flat) ![Cuttlefish](https://img.shields.io/badge/-Cuttlefish-3b5bdb?style=flat) ![Android Automotive OS](https://img.shields.io/badge/-Android_Automotive_OS-3b5bdb?style=flat)

🇬🇧 English · [🇫🇷 Version française](#-version-française)

**Context** — Engineering internship, Ampere Software Technology (Renault Group), summer 2025

A Python/Shell framework running reproducible regression campaigns on emulated Android Automotive OS, with interactive reports.

> **Confidentiality note** — this project was carried out for a company. The source code, data and internal screenshots belong to the company and are not published. This repository documents the problem, the architecture, my contribution and the results.

### Problem
Validating Android Automotive OS images on several architectures by hand is slow and hard to reproduce.

### Architecture
![architecture](docs/architecture.svg?v=40a3c39b)

`Campaign configuration` → `Cuttlefish emulator (ARM, x86_64)` → `ADB on Linux` → `CATBox test runs` → `Log parsing & crash detection (Logcat)` → `XML result parsing` → `Interactive HTML report`

### My contribution
- Designed and implemented the CATBox automated test framework (Python/Shell) on the Cuttlefish emulator
- Multi-architecture regression campaigns: functional, performance, robustness and stability tests
- Log parsing (Logcat and test-run logs): errors, stack traces, crash detection, failures grouped by root cause
- XML result parsing and interactive HTML reports (pass rates, links to logs)

### Results
- **Reproducible multi-architecture campaigns (ARM, x86_64)**
- **Automatic interactive HTML reports**

### Tech stack
`Python` · `Shell` · `Linux` · `ADB` · `Cuttlefish` · `Android Automotive OS` · `XML` · `HTML`

---

## 🇫🇷 Version française

### CATBox — automatisation des tests Android Automotive OS

**Contexte** — Stage ingénieur, Ampere Software Technology (Renault Group), été 2025

Un framework Python/Shell qui exécute des campagnes de régression reproductibles sur Android Automotive OS émulé, avec rapports interactifs.

> **Confidentialité** — projet réalisé en entreprise. Le code source, les données et les captures internes appartiennent à l'entreprise et ne sont pas publiés. Ce dépôt présente le problème, l'architecture, ma contribution et les résultats.

### Problème
Valider à la main des images Android Automotive OS sur plusieurs architectures est lent et difficile à reproduire.

### Architecture
![architecture](docs/architecture.svg?v=40a3c39b)

`Campaign configuration` → `Cuttlefish emulator (ARM, x86_64)` → `ADB on Linux` → `CATBox test runs` → `Log parsing & crash detection (Logcat)` → `XML result parsing` → `Interactive HTML report`

### Ma contribution
- Conception et réalisation du framework de tests automatisés CATBox (Python/Shell) sur l'émulateur Cuttlefish
- Campagnes de régression multi-architectures : tests fonctionnels, de performance, de robustesse et de stabilité
- Parsing des logs (Logcat et logs d'exécution) : erreurs, stack traces, détection des crashs, échecs regroupés par cause
- Analyse des résultats XML et rapports HTML interactifs (taux de réussite, liens vers les logs)

### Résultats
- **Campagnes reproductibles multi-architectures (ARM, x86_64)**
- **Rapports HTML interactifs automatiques**

### Technologies
`Python` · `Shell` · `Linux` · `ADB` · `Cuttlefish` · `Android Automotive OS` · `XML` · `HTML`

---

**Manel BEN ABDALLAH** · [LinkedIn](https://www.linkedin.com/in/manel-ben-abdallah) · manelbenabdallah.pro@gmail.com
