# Complete Guide to Using the Nmap Tool on Kali Linux

## 1. Introduction and Overview

Nmap (Network Mapper) is an open-source network scanning and discovery tool used to examine networks, identify active devices, discover open ports, detect running services, and gather operating system information.

Cybersecurity professionals, penetration testers, and network administrators widely use it to understand what is connected to a network and which services are accessible.

Nmap helps answer important security questions:

- Which devices are active on the network?
- Which ports are open on a particular system?
- What services are running on those ports?
- Which operating system might a device be using?
- Are there services exposed that should not be publicly accessible?

Nmap is primarily a network discovery and auditing tool. It does not automatically prove that a system is vulnerable or exploit vulnerabilities.

**Main objective:** To provide visibility into network devices, ports, and services so that security weaknesses can be identified and investigated.

**Official Website:** https://nmap.org/

**Official Documentation:** https://nmap.org/book/man.html

## 2. Purpose, Features, and Importance in Cybersecurity

### 2.1 Purpose of Nmap

Nmap is designed to help users discover and understand devices and services across a network.

Its main purposes include:

- Network discovery: Identify active devices on a network.
- Port scanning: Discover open, closed, and filtered ports.
- Service detection: Identify services running on open ports.
- Version detection: Estimate the versions of running services.
- OS detection: Identify the likely operating system of a target.
- Security auditing: Find exposed services that may require investigation.
- Network inventory: Build an overview of connected systems.

### 2.2 Key Features

| Feature | Description |
|---|---|
| Host Discovery | Finds active devices on a network. |
| Port Scanning | Identifies open, closed, and filtered ports. |
| Service Detection | Identifies services such as HTTP, SSH, and FTP. |
| Version Detection | Attempts to identify service software versions. |
| OS Detection | Estimates the target operating system. |
| Network Scanning | Scans individual hosts or authorized network ranges. |
| NSE Scripts | Performs additional checks using the Nmap Scripting Engine. |
| Output Formats | Saves scan results in formats such as normal text, XML, and grepable output. |

### 2.3 Importance in Cybersecurity

Nmap is important because an organization cannot properly secure its network without understanding what is connected to it and what services are exposed.

For example, a company may discover an unnecessary remote-access service running on a computer. The security team can investigate whether that service is required and restrict access if necessary.

Nmap supports:

- Network security assessments.
- Penetration testing and reconnaissance.
- Attack surface discovery.
- Firewall and network configuration verification.
- Security monitoring and asset inventory.
- Preparation for vulnerability assessments using tools such as Nessus.

**Important:** An open port does not automatically mean a vulnerability exists. It identifies an accessible service that may need further investigation.



## 3. Nmap Installation

Nmap is pre-installed on all core versions of Kali Linux. You can immediately verify its installation status and version profile using the command line.
**1\. Open your terminal window.**
**2\. Check the active version profile**

                                                            nmap --version

<p align="center">
  <img src="screenshots/nver.png">
</p>

**3\. Open the general help directory to view foundational scan flags**

                                                              nmap --help

<p align="center">
  <img src="screenshots/nhelp.png">
</p>

## 4. Foundational Scan Syntax
The primary command structure for running an infrastructure mapping job is:

                                       sudo nmap [Scan Type Flags] [Options] [Target IP/Domain]

**Note:** It is highly recommended to run Nmap scans with sudo privileges to allow the tool to generate and read raw network sockets.

## 5. Run a Real-Life Network Scan

To safely demonstrate scanning capabilities without risking unauthorized probing, security researchers utilize a public sandbox engine 
legally provided by the developer: scanme.nmap.org.
1. Execute a basic stealth scan against the live test bed domain

                                                         sudo nmap -sS scanme.nmap.org

<p align="center">
  <img src="screenshots/nmap_org_scan.png">
</p>

Analyzing the Output
The terminal will display an organized textual output detailing the status of the remote machine:
* **Host is up:** Confirms the target server is powered on and responding to ping queries.
* **PORT / STATE / SERVICE:** Displays a structured table outlining discovery results:
  * **22/tcp open ssh** -> Indicates an active SSH management interface.
	* **80/tcp open http** -> Indicates an active unencrypted web server instance.
	* **9929/tcp open nping-echo** -> An Nmap echo testing interface.



## 6.  Scans & Vulnerability Analysis
Nmap can be customized to perform deeply technical probes using combination argument switches.

**1\. The Aggressive System Scan (-A)**

This flag combines operating system detection (-O), version detection (-sV), script scanning (-sC), and traceroute tracking inside a single 
automated run

                                                       sudo nmap -A scanme.nmap.org
<p align="center">
  <img src="screenshots/-A.png">
</p>


**2\. Service Version Discovery (-sV) and All Ports (-p-)**

By default, Nmap only evaluates the top 1,000 standard ports. To force an evaluation across every possible port (1 through 65535) and pull service 
banners, run

                                                          sudo nmap -p- -sV scanme.nmap.org

                                                  
**3\. Using the Nmap Scripting Engine (NSE)**

Nmap features a powerful built-in scripting sandbox called NSE. You can use it to automatically scan your targets for active vulnerabilities, malware, or open backdoors:

                                                       sudo nmap --script vuln scanme.nmap.org
                                                       
**4\. Exporting Results to Multiple Formats**
To preserve your assessment data for formal compliance reports or importing into platforms like Metasploit, use the -oA flag to export files in normal, XML, and grepable formats simultaneously:

                                             sudo nmap -sS -oA target_assessment_report scanme.nmap.org


## 7. Understanding Port State Results

When analyzing Nmap scan results, it is important to understand the different states assigned to ports. These states describe how Nmap interprets the responses received from the target.

| Port Status | Technical Meaning | Recommended Action |
| :--- | :--- | :--- |
| Open | An application is actively accepting connections on the port. | Identify the running service and version. Investigate its configuration and check for known vulnerabilities. |
| Closed | The port is reachable, but no application is listening on it. | Confirm whether the port is expected to be available and investigate if necessary. |
| Filtered | A firewall or network filter prevents Nmap from determining whether the port is open or closed. | Review firewall rules and network filtering configurations. |
| Unfiltered | The port is accessible, but Nmap cannot determine whether it is open or closed using the current scan method. | Use an appropriate alternative scan, such as a TCP SYN scan, to investigate further. |
| Open\|Filtered | Nmap cannot distinguish whether the port is open or being filtered. | Investigate the service and firewall behavior using suitable authorized scan methods. |
| Closed\|Filtered | Nmap cannot determine whether the port is closed or filtered. | Perform additional authorized testing and review network filtering rules. |

### Important Notes

- An open port does not automatically indicate a vulnerability.
- A closed port indicates that no application is listening, but it does not guarantee that the system is secure.
- A filtered port may indicate firewall protection or another network filtering mechanism.
- Port states can vary depending on the scanning technique and network configuration.

**Security Perspective:** Understanding port states helps cybersecurity professionals identify exposed services, investigate network filtering, and evaluate the attack surface of a system.
				                        	


## 8. Real-World Use Cases and Applications in Cybersecurity

Nmap is used in different areas of cybersecurity because it helps security professionals understand network exposure.

### 8.1 Network Discovery

Organizations use Nmap to identify active devices on their networks.

For example, a network administrator can discover computers, servers, and other devices connected to an internal network.

### 8.2 Penetration Testing

Penetration testers use Nmap during the reconnaissance phase to identify accessible ports and services on authorized targets.

This information helps them understand the target's exposed attack surface.

### 8.3 Security Auditing

Security teams can use Nmap to identify unnecessary or unexpected open ports.

For example, an organization may discover that a server is exposing a service that should not be accessible from the network.

### 8.4 Firewall Verification

Nmap can help verify whether firewall rules are working as expected.

For example, a security administrator can check whether a restricted port is actually blocked from an authorized testing machine.

### 8.5 Vulnerability Assessment Preparation

Nmap can identify services and versions that may require further investigation.

The security team can use this information to select appropriate vulnerability assessment tools, such as Nessus.

### 8.6 Network Inventory

Nmap can help organizations maintain an overview of devices and accessible services across their networks.

### 8.7 SOC and Security Monitoring

Security teams can use authorized Nmap scans to investigate network exposure and validate asset information.

Unexpected open ports or newly discovered services may require further investigation.

**Important:** Nmap is a discovery and auditing tool, not a replacement for a vulnerability scanner, SIEM, or endpoint detection solution.

## 9. Common Issues and Troubleshooting

While using Nmap, users may encounter issues related to installation, permissions, network connectivity, and firewall configurations.

### 9.1 Nmap Command Not Found

**Problem:**

The terminal displays an error such as:

```text
nmap: command not found
```

## 10. Conclusion

Nmap is an important network discovery and security auditing tool used by cybersecurity professionals.

Throughout this project, we explored how Nmap can identify active hosts, discover open ports, detect services, estimate operating systems, run scripts, and save scan results.

The practical demonstrations provided experience with performing network scans and understanding their outputs using a Kali Linux environment.

Nmap is especially useful during the reconnaissance and network assessment stages of cybersecurity. However, its results must be interpreted carefully because discovering an open port or service does not automatically confirm a vulnerability.

Learning Nmap provides a strong foundation for understanding network exposure, performing security assessments, and working with other cybersecurity tools.







