# RUBIKRECON - Bug Bounty and Reconnaissance Tool

RUBIKRECON is an advanced bug bounty and reconnaissance tool designed to aid security researchers and bug bounty hunters in the discovery and enumeration of potential targets. It automates various reconnaissance techniques and integrates multiple popular tools to provide a comprehensive assessment of the target's attack surface.

## Features

- **Subdomain Enumeration**: RUBIKRECON utilizes tools like Amass, Subfinder, and Aquatone to discover subdomains associated with the target domain. It performs DNS resolution and identifies potential subdomain takeovers.

- **DNS Enumeration**: RUBIKRECON performs DNS enumeration to gather information about DNS records, including CNAME, MX, and NS records. It helps in identifying misconfigurations and potential vulnerabilities.

- **IP Reputation Check**: The tool checks the IP reputation of the target domain to identify if it is associated with any malicious activities or blacklisted IP addresses.

- **Technology Stack Identification**: RUBIKRECON utilizes tools like Wappalyzer and WhatWeb to identify the technology stack used by the target website. It provides valuable information about the web server, CMS, frameworks, and other technologies in use.

- **Port Scanning with Service Detection**: RUBIKRECON leverages Nmap to perform port scanning on the target domain and identifies open ports along with the associated services. It helps in identifying potential entry points and exposed services.

- **Firewall Detection**: The tool checks for the presence of a firewall on the target domain and detects if any ports are being blocked or filtered.

- **Robots.txt Analysis**: RUBIKRECON analyzes the target's robots.txt file to identify any hidden or disallowed paths that could reveal sensitive information or potential vulnerabilities.

- **HTTP Security Headers Analysis**: The tool analyzes the HTTP response headers of the target website to assess the security posture. It checks for the presence of security headers like Content-Security-Policy (CSP), Strict-Transport-Security (HSTS), X-XSS-Protection, etc.

- **Whois Information Retrieval**: RUBIKRECON retrieves the Whois information for the target domain, providing details about the domain owner, registrar, creation date, and expiration date.

- **DNS Zone Transfer**: The tool attempts to perform a DNS zone transfer to extract additional DNS records and subdomains from authoritative DNS servers.

- **HTTP Enumeration**: RUBIKRECON utilizes tools like Gau, Waybackurls, and Httprobe to enumerate URLs associated with the target domain. It helps in identifying hidden or forgotten web pages.

- **IP Geolocation**: The tool performs IP geolocation to determine the physical location of the target IP address.

- **HTML Report Generation**: RUBIKRECON generates an attractive HTML report summarizing the findings and results of the reconnaissance process. The report includes detailed information about subdomains, DNS records, technology stack, open ports, security headers, and other relevant details.

## Installation

To install and use RUBIKRECON, follow these steps:

1. Clone the RUBIKRECON repository:
   ```
   git clone https://github.com/rubikproxy/rubikrecon.git
   ```

2. Navigate to the cloned directory:
   ```
   cd rubikrecon
   ```

3. Run the installation script to install the required dependencies:
   ```
   chmod +x install.sh
   ./install.sh
   ```

4. Once the installation is complete, you can run RUBIKRECON using the following command:
   ```
   ./rubikrecon.sh
   ```

5. Follow the on-screen instructions to provide the target domain and select the desired reconnaissance options.

## Usage

Upon running RUBIKRECON, you will be prompted to enter the target domain and select the reconnaissance options. The tool will then perform the selected reconnaissance techniques and generate an HTML report with the findings.

The generated HTML report will provide a comprehensive overview of the target's subdomains, DNS records, technology stack, open ports, security headers, and other relevant information. It will help you in identifying potential vulnerabilities and improving your bug bounty-hunting process.

## Contributions

Contributions to RUBIKRECON are welcome! If you have any suggestions, bug fixes, or new features to add, feel free to open an issue or submit a pull request on the GitHub repository. Let's collaborate and make RUBIKRECON even better!

## License

RUBIKRECON is open-source software licensed under the MIT License. Please see the [LICENSE](https://github.com/rubikproxy/rubikrecon/blob/main/LICENSE) file for more details.

## Disclaimer

Usage of RUBIKRECON for any unauthorized or malicious activities is strictly prohibited. The tool is intended for legal security research and bug bounty hunting purposes only. Use it responsibly and adhere to applicable laws and regulations.

## Acknowledgements

RUBIKRECON makes use of various open-source tools and libraries. We would like to thank the authors and contributors of these tools for their valuable contributions to the security community.

---

Created by [@rubikproxy](https://github.com/rubikproxy)