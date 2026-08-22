# 🌐 Networking Project – Client-Server Network Infrastructure

## 📌 Project Overview

This project demonstrates the design, configuration, and implementation of a
virtualized client-server network environment using VMware.

The project consists of three virtual machines:

- **Client** – Windows XP Professional
- **Server 1** – Red Hat Enterprise Linux 4
- **Server 2** – Red Hat Enterprise Linux 4

The network was configured to demonstrate practical networking concepts
including DNS, web server, mail server, domain/subdomain configuration,
client-server communication, and network testing.

---

## 🎯 Objectives

The main objectives of this project are:

- To understand client-server networking.
- To create a virtualized networking environment using VMware.
- To configure Linux-based servers.
- To configure a Windows client.
- To configure DNS services.
- To configure domain and subdomains.
- To configure a web server.
- To configure a mail server.
- To perform network testing and troubleshooting.
- To understand practical Linux server administration.

---

## 🏗️ Network Environment

```text
                    ┌──────────────────────┐
                    │       Server 1       │
                    │ Red Hat Enterprise   │
                    │      Linux 4         │
                    │                      │
                    │ DNS / Network        │
                    │ Services             │
                    └──────────┬───────────┘
                               │
                               │
                    ┌──────────┴───────────┐
                    │       Server 2       │
                    │ Red Hat Enterprise   │
                    │      Linux 4         │
                    │                      │
                    │ Web / Mail Services  │
                    └──────────┬───────────┘
                               │
                               │
                    ┌──────────┴───────────┐
                    │        Client        │
                    │      Windows XP      │
                    │                      │
                    │ Network Testing      │
                    └──────────────────────┘

         💻 Virtual Machines
Client

Operating System: Windows XP Professional

The Client machine is used for network testing and accessing services
provided by the servers.

Server 1

Operating System: Red Hat Enterprise Linux 4

Server 1 is used for server-side networking and DNS-related configuration.

Server 2

Operating System: Red Hat Enterprise Linux 4

Server 2 is used for additional network services including web and mail
server configuration.

           🌐 Domain Configuration

The project uses the following domain:

netcamp.in

The project also includes configured subdomains.

Mail server:

mail.netcamp.in
              🔎 DNS

DNS was configured to provide name resolution for the project domain and
its associated subdomains.

DNS configuration was tested from the client machine to verify correct
name resolution.

          🌍 Web Server

A web server was configured as part of the project.

The web server demonstrates how a client can access a website hosted on
the network server using the configured domain.

         📧 Mail Server

A mail server was configured using:

mail.netcamp.in

This demonstrates the basic implementation of mail services within the
network environment.

       🛠️ Technologies and Tools

Technology / Tool	Purpose
VMware	Virtual machine and network environment
Red Hat Enterprise Linux 4	Server operating system
Windows XP Professional	Client operating system
Webmin	Server administration
DNS	Domain name resolution
Web Server	Web hosting
Mail Server	Mail services
Telnet	Network/service testing
Linux Terminal	Server configuration
Windows Command Prompt	Client-side testing

📂 Repository Structure
Networking-Project-GitHub/
│
├── README.md
│
├── Commands/
│
├── Complete-VM/
│
├── Configuration/
│
├── Documentation/
│
├── Network-Diagrams/
│
└── Project-Report/
    └── Networking_Project_Report_Final.pdf

📄 Project Report

The complete project report is available here:

📘 View Project Report

The report contains the complete project documentation, configuration
details, network diagrams, testing information, and project screenshots.

🧪 Network Testing

The network was tested using various networking commands and utilities,
including:

ping
ipconfig
ifconfig
nslookup
telnet

Testing was performed to verify:

Network connectivity
IP configuration
DNS resolution
Client-server communication
Server accessibility
Network services
📦 Complete VMware Environment

The complete project contains the following virtual machines:

Client
Server1
Server2

The VMware files are large and therefore are not stored directly in
this GitHub repository.

The complete VMware environment will be provided through external cloud
storage.

Download instructions and the cloud-storage link will be provided in:

Complete-VM/DOWNLOAD-INSTRUCTIONS.md
🚀 How to Use
Download or clone this GitHub repository.
Read the project report.
Open Complete-VM/DOWNLOAD-INSTRUCTIONS.md.
Download the complete VMware environment.
Open the .vmx files using VMware.
Start the Client, Server 1, and Server 2 machines.
Verify network connectivity.
Test DNS, web, and mail services.
📚 Learning Outcomes

This project provided practical experience in:

Client-server architecture
Computer networking
DNS configuration
Domain and subdomain configuration
Linux server administration
Web server configuration
Mail server configuration
VMware virtualization
Network testing
Network troubleshooting

👨‍💻 Project Team

Project Members: Ashutosh Saxena

🏫 Training

This project was developed as part of practical networking training with:

Netcamp Solutions Private Limited

📌 Project Status

Status: Completed ✅

The project includes a virtualized client-server network environment,
network services, documentation, testing, screenshots, and a complete
project report.

⭐ Note

The complete VMware virtual machines are large in size and are therefore
provided separately from GitHub.

This repository is intended to provide the project documentation,
report, diagrams, configurations, commands, and instructions required
to understand and demonstrate the networking project.