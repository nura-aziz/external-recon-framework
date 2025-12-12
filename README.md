# External Reconnaissance Framework

A simple yet powerful bash script that chains together popular reconnaissance tools to automate the discovery of an organization's external attack surface. The goal is to quickly identify subdomains and scan them for low-hanging vulnerabilities.

## Workflow
1.  *Subdomain Enumeration:* Uses subfinder to discover subdomains.
2.  *HTTP/HTTPS Probing:* Uses httpx to check which subdomains are running web servers.
3.  *Vulnerability Scanning:* Pipes the live hosts into nuclei for automated vulnerability scanning using a curated set of templates.

## Tools
- Subfinder
- Httpx
- Nuclei
