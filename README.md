Network Devices Verification with Ansible
 Overview

This project is an Ansible-based automation playbook designed to perform network device verification across multiple environments (SVDC, UNDC, and Arista networks).

It collects important operational data from network devices, generates structured reports, and sends results via email to network engineers.

 Features
 Automated execution of network show commands
🖧 Supports multiple device types:
Cisco Nexus (9K / 7K)
Arista switches
 Automatically organizes output files by:
Date
Site (SVDC / UNDC / Arista)
 Collects key network information:
VLANs
VRFs
Interface status & descriptions
MAC address tables
ARP tables
Routing tables
Running configuration
Hardware inventory
 Sends generated reports via email automatically
 Project Structure

network-device-audit-automation/
│
├── playbook.yml
├── inventory/
│   └── hosts.ini
├── results/
├── group_vars/
├── README.md
 How It Works
Connects to network devices using Ansible network modules
Runs predefined diagnostic commands based on device type

Saves outputs into structured files:

results/<date>/<site>/<hostname>-<date>.txt
Collects all generated files
Sends them via email to network operations team
 How to Run

Run the playbook using:

ansible-playbook playbook.yml
 Requirements
Ansible 2.9+ or newer
SSH access to network devices
Proper credentials defined in inventory or vault
SMTP server access for email delivery
 Email Notification

The playbook automatically sends reports to network engineers with:

SVDC results
UNDC results
Arista results

Each email includes detailed command outputs as attachments.

 Key Idea

This project demonstrates:

Network automation with Ansible
Multi-vendor support
Report generation
Operational monitoring automation
Basic DevOps workflow for network engineering
 Notes
Output files are generated dynamically per run date
results/ folder is excluded from Git tracking via .gitignore
Sensitive credentials should be stored securely (Ansible Vault recommended)
 Author

Ahmed (Network / DevOps Engineer in transition)
Focus: Network Automation & DevOps Engineering

 Future Improvements
Convert outputs to JSON/HTML reports
Add Slack/Teams notifications
Use Ansible roles for better structure
Integrate with CI/CD pipeline (GitHub Actions)
