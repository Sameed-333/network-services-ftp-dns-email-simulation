# 🛠️ FTP, DNS & Email Services – Network Simulation 🚀

This project simulates the configuration of **FTP**, **DNS**, and **Email services** in a dual-subnet network using **Cisco Packet Tracer**. It demonstrates end-to-end service communication such as FTP file transfers, DNS resolution, and sending/receiving emails.

> **Course:** Computer Networks (4th Semester)  
> **Tool Used:** Cisco Packet Tracer  
> **Focus:** Network service configuration (FTP, DNS, Email), IP addressing, inter-subnet communication, and CLI-based testing.

---

## 🔧 Tools & Technologies
- Cisco Packet Tracer
- FTP Protocol (put, get, rename)
- DNS Server
- SMTP/POP Email Server
- IPv4 Addressing & Static Routing
- Ping & FTP Client Commands

---

## 📂 Project Files
- `Network-Services-Simulation.pkt` – Main simulation file to be opened in Cisco Packet Tracer.
- `/assets/screenshots/` – Screenshots of the network, FTP actions, connectivity tests, and email exchange.
- `/report/Network-Services-Report.pdf` – Complete project report with configuration summary.

---

## 🧪 What’s Demonstrated

### ✅ Connectivity Tests
- Verified ping reachability between:
  - PCs and Servers across subnets
  - Email clients and email server
  - FTP client PCs and FTP server

### 📂 FTP Operations
- Downloaded `LAB_EXAM.txt` from FTP server using PC0.
- Renamed to `sameed.txt`.
- Uploaded renamed file back to FTP server.
- Also uploaded file from PC2.

### 📧 Email Delivery
- Created email logins.
- Sent test email from **PC1** to **PC5** using Gmail server (SMTP/POP).

---

## 📘 Key Learning
- Configuration of core services (FTP, DNS, Email) in Cisco Packet Tracer.
- CLI commands for FTP interactions.
- Routing and IP assignment in dual-subnet networks.
- Practical use of protocol verification (ping, ftp, mail client).

---

## 🧠 FTP Command Summary
- `put` – Upload a file to the FTP server
- `get` – Download a file from the FTP server
- `rename` – Rename a file on the FTP server
- `dir` – List contents of the FTP directory

---

## 📸 Screenshots
<p float="left">
  <img src="assets/screenshots/topology.png" width="32%" />
  <img src="assets/screenshots/connectivity-test.png" width="32%" />
  <img src="assets/screenshots/ftp-download-pc0.png" width="32%" />
</p>
<p float="left">
  <img src="assets/screenshots/ftp-upload-pc2.png" width="32%" />
  <img src="assets/screenshots/email-sent-pc1.png" width="32%" />
</p>

---

## 📥 How to Run
1. Download or clone this repository:
   ```bash
   git clone https://github.com/Sameed-333/network-services-ftp-dns-email-simulation.git
2. **Navigate to the project folder:**
    ```bash
    cd network-services-ftp-dns-email-simulation
3. **Open the simulation file:**
    Launch Network-Services-Simulation.pkt using Cisco Packet Tracer.
4. **Explore the simulation:**
    - View the full network topology layout
    - Open CLI of Router0, PC0, PC2, FTP, DNS, and Gmail devices
    - Perform FTP actions:
        - get → Download file from FTP server
        - rename → Rename the downloaded file to sameed.txt
        - put → Upload the file back to the FTP server
    - Use mail client on PC1 to send an email to PC5
    - Run ping between PCs, servers, and router to verify reachability

5.  **Review the Report:**
    - Open the report file at:
      **[Network-Services-Report](/report/Network-Services-Report.pdf)**

---

## ⚠️ Disclaimer
This simulation project was created purely for educational purposes as part of a university Computer Networks lab assessment. All configurations, services, and interactions are intended for simulation and learning only.