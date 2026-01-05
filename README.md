<!-- ===================== -->
<!-- Scan8 GitHub README -->
<!-- ===================== -->


<h1 align="center">SCAN8</h1>

<p align="center">
  <strong>Distributed malware scanning infrastructure</strong><br/>
  Detect trojans, viruses, malware, and other threats in files and URLs
</p>

<p align="center">
  <a href="https://github.com/c2siorg/Scan8/issues">
    <img src="https://img.shields.io/github/issues/c2siorg/Scan8?color=blue&style=for-the-badge" />
  </a>
  <a href="#">
    <img src="https://img.shields.io/badge/GSoC-Open-brightgreen?style=for-the-badge" />
  </a>
  <a href="#">
    <img src="https://img.shields.io/badge/Hacktoberfest-Active-orange?style=for-the-badge" />
  </a>
  <a href="#">
    <img src="https://img.shields.io/badge/License-MIT-purple?style=for-the-badge" />
  </a>
</p>

<p align="center">
  <a href="#getting-started">Getting Started</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#contributing">Contributing</a> ·
  <a href="https://github.com/c2siorg/Scan8/issues">Issues</a>
</p>

---

## 🚀 About Scan8

**Scan8** is an open-source, distributed malware scanning platform designed to detect **trojans, viruses, malware, and other malicious threats** embedded in files or URLs.

It provides a scalable, modular architecture with asynchronous job execution, enabling security researchers and developers to efficiently analyze files through a centralized dashboard.

Scan8 is actively open for **Google Summer of Code (GSoC)** and **Hacktoberfest** contributions.

---

## ✨ Key Features

- Distributed and asynchronous scanning architecture  
- Web-based dashboard for scan submission and tracking  
- Queue-driven job orchestration using Redis  
- Modular design supporting horizontal scaling  
- CI/CD-friendly testing infrastructure  

---

## 🏗️ Architecture

Scan8 follows a distributed micro-service-style architecture composed of independent components communicating via a message queue.

<p align="center">
  <img src="https://user-images.githubusercontent.com/54113320/129327795-bd8da18e-484a-428a-aa90-7cc063e11b7f.png" width="85%" />
</p>

### Core Components

| Component | Responsibility |
|---------|----------------|
| **Dashboard** | Web UI for submitting scans and tracking progress |
| **Coordinator Node** | Orchestrates scan jobs and queues tasks |
| **Worker Node** | Executes scan jobs and generates results |
| **Testing Module** | Ensures correctness and CI/CD stability |

---

## 🧰 Technology Stack

| Layer | Technology |
|-----|------------|
| Language | Python 3.8.10 |
| Database | MongoDB |
| Message Queue | Redis |
| Malware Engine | ClamAV |
| Web Framework | Flask |

> Component-specific dependencies are defined in individual `requirements.txt` files.

---

## ⚙️ Getting Started

### Prerequisites

Ensure the following are installed and running:

- Python 3.8.10  
- MongoDB (`mongod`)  
- Redis (`redis-server`)  
- ClamAV (`clamav`, `clamav-daemon`)  

---

### Installation

```bash
git clone https://github.com/c2siorg/Scan8.git
cd Scan8
