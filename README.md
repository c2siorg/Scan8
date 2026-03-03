# Scan8 🔍

> Open for **GSoC** and **Hacktoberfest** contributions!

Scan8 is a distributed scanning system for detecting trojans, viruses, malware, and other malicious threats embedded in files. It allows users to submit a list of URLs or files and receive scan results in return.

---

## 📋 Table of Contents

- [Architecture](#application-architecture)
- [Modules](#modules)
- [Dependencies](#dependencies)
- [Local Setup](#local-setup-guide)
- [Docker Setup](#docker-setup)
- [Usage](#usage)
- [Testing](#testing)
- [Contributing](#contributing)
- [Demo Videos](#demo-videos)

---

## Application Architecture

![Scan8 application architecture](https://user-images.githubusercontent.com/54113320/129327795-bd8da18e-484a-428a-aa90-7cc063e11b7f.png)

---

## Modules

The project is divided into four modules:

| Module | Description |
|--------|-------------|
| **Dashboard** | Responsive web interface for uploading files and tracking scan status |
| **Coordinator Node** | Listens for new scans and adds scan jobs to the Redis Queue |
| **Worker Node** | Listens for new jobs in Redis Queue and executes them |
| **Testing** | Maintains the application and facilitates the CI/CD process |

---

## Dependencies

- **Language:** Python 3.8.10
- **Database:** MongoDB
- **Tools:** `redis-server`, `clamav`, `clamav-daemon`

> Specific dependencies for `Dashboard`, `Coordinator`, and `Worker` can be found in their respective `requirements.txt` files.

---

## Local Setup Guide

### Prerequisites
Make sure the following services are installed and running:
- MongoDB (`mongod`)
- ClamAV (`clamav-daemon`)
- Redis (`redis-server`)

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/c2siorg/Scan8.git
cd Scan8
```

**2. Create required directories**
```bash
mkdir Uploads Results
```

**3. Configure environment**
```bash
# Check the .env file in each module directory
# Set appropriate MongoDB and Redis host/port (defaults are pre-configured)
```

**4. Start the Dashboard**
```bash
cd Dashboard
pip install -r requirements.txt
export FLASK_APP=app.py
flask run
```

**5. Start the Coordinator Node**
```bash
cd Coordinator
pip install -r requirements.txt
python3 app.py
```

**6. Start the Worker Node**
```bash
cd Worker
pip install -r requirements.txt
python3 app.py
```

---

## Docker Setup

You can also run Scan8 using Docker:

```bash
docker-compose up --build
```

> Make sure Docker and Docker Compose are installed on your system.

---

## Usage

1. After following the Local Setup Guide, open your browser and go to:
   ```
   http://127.0.0.1:5000/
   ```
2. Submit a new scan using the **New Scan** button
3. Track scan progress on the dashboard
4. Find results in the `Results/` directory as `<scan_id>_<file_name>.json`

---

## Testing

```bash
# 1. Ensure Results/ and Uploads/ directories are empty
# 2. Ensure MongoDB collections are empty
# 3. Ensure Scan8 is up and running

cd Testing
python3 app.py -v   # Run initial test suite

# Submit a scan via dashboard and wait for completion

python3 app.py -v   # Run test suite again to verify
```

---

## Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature`
3. Make your changes and commit: `git commit -m "feat: your message"`
4. Push to your fork: `git push origin feature/your-feature`
5. Open a Pull Request against the `main` branch

Please read our [Contributing Guidelines](CONTRIBUTING.md) before submitting a PR.

---

## Demo Videos

| Video | Link |
|-------|------|
| 📹 Introduction | [Watch](https://drive.google.com/file/d/16oXRxPhDIK1QnPnjoJig_SXpZj8Lj-mq/view?usp=sharing) |
| 🎬 Application Demo | [Watch](https://drive.google.com/file/d/1TblQdpIAS4VybZzgb2ORfmJiXs_McVrO/view?usp=sharing) |
| 🧪 Testing Demo | [Watch](https://drive.google.com/file/d/1CTvLrD_fSdq6xxXabgkLGOPs3jDLwPrT/view?usp=sharing) |

---

## License

This project is licensed under the [Apache 2.0 License](LICENSE).