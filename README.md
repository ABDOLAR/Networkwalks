# Penetration Testing Report — Footprinting & Network Scanning Phases

**W2-PM-FINAL | CYBERSECURITY | NETWORKWALKS**

| | |
|---|---|
| **Pentester Name (Cybersecurity Professional)** | Yakubu Abdullahi |
| **Program/Batch** | B084-Networkwalks |
| **Date** | 12 December, 2026 |
| **Modules completed** | W2-PM1 (Multiple Kali Tools) · W2-PM2 (Footprinting with GHDB) · W2-PM4 (Footprinting with theHarvester) · W2-PM5 (Zenmap Scanning) |
| **Client/Target** | 1. Networkwalks (secured written permission already)<br>2. My own local LAN network |
| **Permission secured from client?** | Yes |
| **Phases covered** | **Phase 1:** Reconnaissance & Footprinting<br>**Phase 2:** Scanning & Network Discovery<br>**Phase 3–5:** In Progress |

---

## 1. Liability Disclaimer

I have performed these activities only on the systems and devices where I had secured written permission, or on devices/systems that I own myself. All of these materials are for education and research purposes only. I did not use anything from here to break the law. The instructor, the authors and Networkwalks are not responsible for what you do with this knowledge. Every action you take is your own responsibility. Misuse can lead to criminal charges, heavy fines, loss of your job and a permanent record. In most countries unauthorised access is a crime even when nothing is damaged.

---

## 2. Introduction

This report covers footprinting the `networkwalks.com` domain using multiple Kali Linux tools (W2-PM1), theHarvester (W2-PM2), the Google Hacking Database (W2-PM4) and scanning my own local network with Zenmap (W2-PM5). The modules cover the footprinting phase and the scanning phase, so together they show how an attacker moves from gathering public information to mapping live hosts on a network. It is the Week 2 part of my ongoing internship programme at Networkwalks.

All commands were run in Kali Linux (footprinting), while the Google Hacking Database (footprinting) and Zenmap (scanning) were run on a Windows PC with the necessary applications installed. Every step below includes the exact command used, the result I observed, a screenshot as evidence, and a short note on why the finding matters from an attacker's point of view.

---

## 3. Tools Used

| Tool | Purpose |
|------|---------|
| Kali Linux & Windows | Operating systems used for reconnaissance activities |
| WHOIS | Find domain registration details (owner, dates, name servers) |
| whatweb | Fingerprint web technologies (server, CMS, plugins, IP) |
| nslookup | Resolve the domain name to its IP address using DNS |
| curl -I | Read the HTTP response headers of the website |
| wafw00f | Detect whether a Web Application Firewall protects the site |
| dnsrecon | Enumerate all DNS records (NS, MX, SPF, TXT, SRV) |
| Zenmap (Nmap GUI) | Scan the local subnet to find live hosts, IPs and MAC addresses |
| Windows CMD | Local IP and MAC address identification |
| Google Hacking Database (GHDB) | Look up dorks to identify exposed-device and eBook listings |
| Google search engine | Run the dorks to review indexed results |
| theHarvester | OSINT tool to gather emails and hosts for a domain |
| `-d` | Specify the target site to check its email list and hosts |
| `-l 1000` | Limit the output to 1000 results in the terminal |
| `-b baidu` | Indicate the source to pull the information from |

---

## 4. Activities Performed

### 4.1 Footprinting & Reconnaissance

I performed reconnaissance against the `networkwalks.com` domain using six Kali Linux tools: **WHOIS, WhatWeb, Nslookup, Curl, Wafw00f and DNSRecon**. Each tool was used to collect a different type of information about the target.

First, I used **WHOIS** to obtain publicly available domain registration information and identify the domain's name servers. The results provided information about the domain registration and hosting infrastructure.

![WHOIS result](images/image1.png)

I then used **WhatWeb** to identify technologies used by the website. The results identified **WordPress 7.0.4** and **WP Download Manager 3.3.58**, along with other information exposed by the website.

![WhatWeb result](images/image2.png)
![WhatWeb result](images/image3.png)

Using **Nslookup**, I resolved the domain name to its IP address. The result identified **192.232.216.135**.

![Nslookup result](images/image4.png)

I used **Curl** with the `-I` option to inspect the HTTP response headers. This provided additional information about the web application and exposed the WordPress REST API endpoint `/wp-json/`.

![Curl -I result](images/image5.png)

Next, I used **Wafw00f** to determine whether a Web Application Firewall was protecting the website. The result identified **ModSecurity (SpiderLabs)**.

![Wafw00f result](images/image6.png)

Finally, I used **DNSRecon** to enumerate DNS records. The results provided information relating to name servers, mail servers, SPF/TXT records, service records and DNS software information.

![DNSRecon result](images/image8.png)

### 4.2 Footprinting & Reconnaissance with GHDB

I used the Google Hacking Database (GHDB), a public, community-maintained collection of search queries hosted on Exploit-DB. The GHDB organises "Google dorks," which are advanced search queries that combine operators like **`intitle:`, `inurl:` and `intext:`** to surface information that normal searching would miss.

I navigated to the GHDB and searched the keyword **"cam"** in its filter box. This returned a category of dorks tagged under "Various Online Devices," each one crafted to match the default page titles or URL patterns that particular brands of internet-connected cameras produce when they are left exposed without authentication.

I then took one of the listed dorks and ran it through the Google search engine to see what it indexed. The results were links pointing to the web interfaces of cameras whose owners had connected them to the internet with little or no access control, so search engines had crawled and cached them.

> **Note on the evidence below:** the live camera links discovered in this exercise have been **redacted** in the screenshot. They point to real, internet-exposed devices belonging to third parties, and republishing working links would facilitate unauthorised access. Only the dork used and the device type are shown. The mathematics-eBook results (Task 2) are public educational resources and are shown in full.

![GHDB dork results — camera links redacted](images/image7.png)

### 4.3 Footprinting & Reconnaissance with theHarvester

I used **theHarvester**, an open-source intelligence (OSINT) tool that comes pre-installed on Kali Linux. I located the application through the Kali menu under the information-gathering tools, then ran it from the terminal. My first command was:

```
theHarvester -d microsoft.com -l 1000 -b baidu
```

Here `-d` specifies the target domain (microsoft.com), `-l 1000` limits the search to 1000 results, and `-b baidu` tells the tool to pull its data from the Baidu search engine. This returned a set of email addresses and subdomains (hosts) associated with Microsoft that Baidu had already indexed, demonstrating passive reconnaissance: I gathered information about the target without ever sending a single packet to Microsoft's own servers.

![theHarvester — Baidu source](images/image9.png)

I then broadened the search with:

```
theHarvester -d microsoft.com -l 50 -b all
```

This keeps the same target domain but sets the result limit to 50 and uses `-b all` to query every data source the tool supports at once, rather than just one. Comparing the two runs showed me why analysts never rely on a single source: each search engine and dataset indexes different fragments of a target's footprint, so combining them produces a fuller and more accurate map of the organisation's attack surface. The exercise reinforced that footprinting is about quietly assembling publicly available information, and that the quality of the results depends heavily on which sources are queried and how the output is filtered and verified afterwards.

![theHarvester — all sources](images/image10.png)

### 4.4 Network Scanning with Zenmap

For the second activity, I used **Zenmap** to perform network discovery on my own local network. The practical required me to identify my local IP address and subnet, discover live hosts, identify their IP and MAC addresses, and generate a network topology.

I first used the Windows `ipconfig` command to identify my local IP address and LAN subnet. I then entered the subnet into Zenmap and selected **Ping Scan** to identify active hosts. After completing the scan, I opened the **Topology** section in Zenmap, enabled the legend, and saved the network topology.

![Zenmap / Nmap local network scan](images/image11.png)

---

## 5. Risk Analysis / Impact

Based on the information collected during the footprinting and network scanning activities, I identified the following potential risks.

| # | Risk / Finding | Evidence / Observation | Potential Impact | Risk Level |
|---|----------------|------------------------|------------------|------------|
| 1 | Web technology information exposed | WhatWeb identified WordPress and WP Download Manager | Attackers may use exposed technology/version information to identify software requiring further security review | 🟠 Medium |
| 2 | Email and host on website revealed | theHarvester obtained the mail sample format and host on the website | Provides information on a possible weakest host and mail format that could be used for phishing | 🟠 Medium |
| 3 | HTTP technical information exposed | Curl returned HTTP response headers and exposed `/wp-json/` | May assist technology fingerprinting and further enumeration | 🟢 Low |
| 4 | WAF technology identifiable | Wafw00f identified ModSecurity (SpiderLabs) | Reveals information about the web application's security architecture | 🟢 Low |
| 5 | DNS infrastructure information exposed | DNSRecon identified DNS, mail and service-related records | DNS information can help build a broader infrastructure profile | 🟠 Medium |
| 6 | Multiple live hosts visible on local network | Zenmap identified live hosts in the scanned network | Unknown or unauthorised devices may potentially be present on a network | 🟠 Medium |
| 7 | Internet-exposed cameras discoverable via GHDB | Google dorks surfaced publicly indexed camera interfaces (links redacted) | Misconfigured devices can be reached without restriction, risking privacy and unauthorised access | 🟢 Low |

**Risk level key:** 🔴 Critical · 🟠 Medium · 🟢 Low

The risks above are observations from the footprinting and scanning exercises, not confirmed vulnerabilities. The practical exercises primarily involved information gathering and host discovery. No exploitation or vulnerability validation was performed as part of these two modules. Therefore, the presence of information such as a software version, IP address or DNS record does not by itself mean that the system is vulnerable. Further authorised security testing would be required to confirm any actual vulnerability.

---

## 6. Recommendations

Based on the observations from these activities, I recommend the following security improvements:

1. **Review publicly exposed technology information** — Organisations should regularly review what information about their web technologies, CMS and plugins is publicly visible.
2. **Keep software updated** — CMS platforms, plugins and other web technologies should be regularly updated and reviewed against current security advisories.
3. **Review HTTP headers** — HTTP response headers should be reviewed to determine whether unnecessary technical information is being exposed.
4. **Review DNS records regularly** — DNS records should be checked periodically to ensure that only required information and services are publicly exposed.
5. **Properly configure and monitor the WAF** — Keep the WAF (ModSecurity) enabled and tuned, since it already blocks naive attacks.
6. **Perform regular internal network discovery** — Organisations should periodically scan their own networks to identify active devices.
7. **Investigate unknown devices** — Any unexpected device discovered during network scanning should be investigated and verified.
8. **Maintain network documentation** — Network topology and device information should be documented and updated regularly.
9. **Perform security testing with authorisation** — Reconnaissance and scanning should only be performed against systems and networks where appropriate authorisation has been provided.

---

## 7. Conclusion

During Week 2 of my Cybersecurity & Ethical Hacking internship, I completed practical activities covering footprinting, reconnaissance and network scanning.

In the footprinting activity, I used several Kali Linux tools to collect information about the target domain. I learned how WHOIS can provide domain information, WhatWeb can identify web technologies, Nslookup can resolve domain names, Curl can inspect HTTP headers, Wafw00f can identify a WAF, DNSRecon can provide additional DNS information, and theHarvester can provide emails and hosts for a website.

In the network scanning activity, I used Zenmap to identify my local network configuration and discover active hosts. I also collected IP and MAC address information and created a network topology.

The exercises showed me that information gathering is an important part of cybersecurity. Even before attempting to exploit a system, a security professional can learn a significant amount about an environment by carefully analysing publicly available information and network responses.

I also learned that technical findings should be documented clearly. A good cybersecurity report should explain what was performed, what was discovered, what the observation means, what risk it may create, and what can be done to reduce that risk.

Finally, I learned that reconnaissance and scanning must always be performed within an authorised scope. These activities were completed as part of the assigned educational cybersecurity lab.

---

## 8. Author

**Yakubu Abdullahi**
Cybersecurity Professional — B084

LinkedIn: https://www.linkedin.com/in/abdolar/

**Project Information** — Program: Cybersecurity programme at Networkwalks | Week: 02
