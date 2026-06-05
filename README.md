# Portfolio-project-of-Linux
Production-ready, cloud-hosted responsive engineering portfolio dashboard deployed on an AWS EC2 Ubuntu instance. Features high-contrast dark/light mode toggling, dynamic tab-based navigation, and an interactive client-side profile picture engine driven by the FileReader API and localStorage state caching for persistence.
# Cloud-Hosted Interactive Engineering Portfolio Dashboard

A production-grade, highly secure, and responsive technical engineering portfolio dashboard deployed on an **AWS EC2 Cloud Compute layer** running a hardened **Ubuntu Server 24.04 LTS Unix Kernel**. 

This system moves away from completely static representations by integrating a client-side state-caching matrix, real-time layout inversions, and local data virtualization—fully optimized and secured using standard Linux enterprise tools.

---

## 🚀 Key Features

*   **Dynamic UI Architecture:** Smooth multi-tab navigation to toggle between professional metrics, project maps, and detailed academic baseline history without reloading pages.
*   **Asynchronous Layout Engine:** Built-in Light/Dark mode toggling driven by CSS variables and local JavaScript runtime parameters.
*   **Interactive Profile Manager:** Leverages the native browser `FileReader` API to read local image binary buffers as base64 data URLs, with `localStorage` state caching to persist preferences across page refreshes. Includes a high-contrast typographical fallback ("AA") on asset purge to eliminate broken image links.
*   **Hardened Perimeter Security:** Server access points isolated via the Linux Uncomplicated Firewall (UFW) to enforce strict port restriction rules.

---

## 🛠️ Infrastructure & Tech Stack

*   **Hosting Engine:** Amazon Web Services (AWS) EC2
*   **Operating System:** Ubuntu Server 24.04 LTS (HVM) Unix Kernel
*   **Web Server Daemon:** Apache2 HTTP Daemon
*   **Security Configuration:** UFW (Uncomplicated Firewall)
*   **Frontend Technologies:** HTML5, CSS3 (Flexbox/Grid, CSS Custom Variables), Vanilla JavaScript (ES6+, LocalStorage, FileReader API)

---

## 📐 System Architecture

[ Client Browser Access ]
               │
               ▼ (Port 80 HTTP traffic restricted by UFW)
┌────────────────────────────────────────────────────────┐
│                 AWS EC2 CLOUD ENGINE                   │
│                                                        │
│   ┌────────────────────────────────────────────────┐   │
│   │           Ubuntu Linux Server Space            │   │
│   │                                                │   │
│   │  [UFW Firewall Layer] ──► Block All Except:    │   │
│   │                           • TCP/22 (SSH Remote)│   │
│   │                           • TCP/80 (Web App)   │   │
│   │                                                │   │
│   │  [Apache2 Daemon] ──► Serves Target Context    │   │
│   │                        from /var/www/portfolio │   │
│   │                                                │   │
│   │  [App Logic]      ──► UI Transitions & Tab     │   │
│   │                        Matrices via Local JS   │   │
│   └────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────┘
## 💻 Server Deployment Strategy

### 1. Provisioning & Directory Setup
Connect to the server via SSH using your cryptographic keypair, initialize isolated directories, and grant precise octal access controls to lock down inheritance properties:
```bash
sudo mkdir -p /var/www/portfolio
sudo chmod -R 775 /var/www/portfolio
2. Environment Dependencies & Deployment
Synchronize target package mirrors, install the Apache HTTP server daemon, route the configuration to the custom storage root directory, and deploy the source file:
sudo apt update && sudo apt install apache2 -y
# Deploy your index.html into the /var/www/portfolio root space
3. Server Hardening via UFW
Lock down arbitrary transport ports at the boundary, allowing explicitly required TCP pathways to cross the system interface:
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw --force enable
📄 Validation Commands
Verify your background service state and active firewall tracking matrix using standard console diagnostics:

# Audit Apache daemon status
sudo systemctl status apache2

# Audit perimeter rules matrix
sudo ufw status verbose

👤 Author
Ahmad Ali – Undergraduate Student in Robotics and Artificial Intelligence (BSRAI) at The University of Lahore.

GitHub: @ahmad-is94

LinkedIn: Ahmad Ali










