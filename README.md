# NETWORK-FORENSICS-INSIDENT-RESPONCE.
A comprehensive 7-phase portfolio project showcasing Advanced protocal inspection and dissection,Traffic reconstruction and stream following,comprehensive perfomance troubleshooting,advanced statistics and data visualization.
### 1.Application Layer (Layer 7) Advanced Inspection & Dissection.
This module demonstrates how legacy, unencrypted protocol structures fail to safeguard sensitive authentication data in transit, exposing enterprise assets to active intercept threats.

*   **The Threat Scenario**: A remote user establishes a connection to a legacy intranet portal using unencrypted **HTTP** transport and attempts an authentication sequence. 
*   **The Display Filter**: 
    ```text
    http.request.method == "POST" || telnet
    ```
*   **The Forensic Artifacts Discovered**: 
    *   Applying the Layer 7 filter isolated a specific outbound `HTTP POST` request containing a plaintext form payload.
    *   By leveraging Wireshark’s **Follow TCP Stream** engine, fragmented Layer 4 TCP segments were sequentially reassembled into a continuous, human-readable dialogue.
    *   The stream reconstruction bypassed standard authentication boundaries, exposing cleartext configuration variables, specifically capturing the fields containing the targeted user strings: `log=` and `pwd=`.

#### Evidence Log: Plaintext Credential Harvest
* I have a folder uploaded separately to prove this scene.

*   **Security Assessment & Risk Impact**: The transmission of cleartext credentials across asymmetric routing environments presents an extreme risk profile. Any threat actor positioning a passive sniffer along the network path (Man-in-the-Middle configuration) can trivially carve out operational access keys without executing complex decryption routines.
*   **Blue Team Engineering Recommendation**: Mandate a global infrastructure decommissioning of legacy HTTP/Telnet endpoints. Enforce **HTTP Strict Transport Security (HSTS)** policies to programmatically upgrade all transit sessions to HTTPS (TLS 1.3), ensuring asymmetric cryptographic encapsulation protects authentication parameters prior to line transmission.

# 2.Transport Layer (Layer 4) Inspection

Focusing on how data is delivered. Security professionals inspect this layer to identify port scanning, unauthorized connections, and firewall evasion.

## The Scenario
An external adversary runs an aggressive Nmap SYN Scan (Stealth Scan) against a host to see which ports are open.

## The Display Filter
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

## The Analytical Outcome

### The Artifact
A rapid succession of TCP connection requests targeting sequential port numbers (e.g., 21, 22, 80, 443) from a single source IP address within milliseconds.

### Portfolio Evidence
A chart mapping packet frequency against destination ports, showing a clear linear scanning pattern.

### Security Recommendation
Advise configuring an Intrusion Detection System (IDS) like [Snort](https://snort.org) or [Suricata](https://suricata.io) to automatically drop traffic from IPs exhibiting rapid scanning behavior.

## Network Analysis & Defensive Evasion: Diagnosing Packet Loss in Active Scanning

###  The Diagnosis
During active network reconnaissance, the presence of **`[TCP Dup ACK]`** flags in traffic logs indicated immediate packet loss. This structural disruption was triggered by two primary factors:
* **Aggressive Transmission Speeds:** The scanning rate exceeded the network's bandwidth capacity, causing buffer overflows.
* **Firewall Intervention:** Security infrastructure detected the high-volume traffic and actively dropped packets to mitigate the perceived threat.

###  The Troubleshooting Fix
To bypass network congestion and defensive blocks, the scanning parameters were optimized to prioritize stealth and reliability over raw speed. The command was modified from a rapid, aggressive profile to a throttled, low-footprint scan:

* **Aggressive Command (Dropped Packets):** `nmap -T4 [target]`
* **Optimized Command (Successful Evasion):** `nmap -T3 --max-rate 10 [target]`

Switching to a ` -T3` timing template and capping the transmission speed with `--max-rate 10` completely eliminated the duplicate ACKs, allowing the scan to complete undetected.

###  The Analytical Value
This case study demonstrates advanced technical capabilities that go beyond simply executing automated security tools:
* **Network Physics:** Deep understanding of traffic flow, window sizes, and congestion control mechanics.
* **Defensive Awareness:** Direct insight into how modern firewall infrastructure responds to aggressive automated probes.
* **Data-Driven Optimization:** The ability to analyze low-level packet data and programmatically adjust attack vectors for successful delivery.

## Deep Packet Inspection: Analyzing Encrypted Traffic & Identifying Exfiltration

###  Conversational Analysis: Unmasking High-Volume Traffic
A massive flood of traffic over **Port 443** provides little security value without identifying the external endpoints. To determine whether this traffic represents routine employee web browsing or active data exfiltration, the following protocol was executed:

* **The Action:** Navigated to `Statistics -> Conversations` in Wireshark, selected the **IPv4 / TCP** tabs, and sorted the columns by total **Packets** and **Bytes**.
* **The Portfolio Value:** This targeted sorting isolates the top bandwidth-consuming external IP addresses. These IPs were cross-referenced against threat intelligence reputation tools like **VirusTotal** and **Whois** lookups to verify ownership (e.g., verifying legitimate infrastructure like AWS/Google versus an unclassified command-and-control server).

---

###  The Analyst's Dilemma: Navigating Encrypted Payloads
Because Port 443 traffic utilizes TLS/SSL encryption, traditional payload inspection methods—such as `Follow TCP Stream`—yield only unreadable, scrambled binary data. 

To extract actionable intelligence from these secure streams without disrupting the encryption, the analysis focused heavily on metadata:

* **The Display Filter:** Used `tcp.port == 443` to isolate the target traffic.
* **The Inspection Focus:** Analyzed the initial, unencrypted **TLS Handshake** phase, specifically focusing on `Client Hello` and `Server Hello` packets.
* **The Portfolio Value:** While the data payload remains secure, the handshake exchange is inherently public. By extracting the **Server Name Indication (SNI)** field from the handshake metadata, the exact destination domain names (e.g., `github.com` vs. a malicious domain) were exposed. This demonstrates the advanced ability to extract clear cryptographic intelligence without breaking the cipher.

---

###  Investigative Finding Write-Up

 ####  Observation
* "During the baseline analysis phase, TCP Port 443 traffic accounted more of the total network capture, representing the primary vector of network activity."

 ####  The Analysis
 *"Because the data payloads were encrypted via TLS, direct content inspection was impossible. However, by isolating the unencrypted TLS handshake metadata and extracting the **Server Name Indication (SNI)**, I successfully mapped the traffic destinations directly to authorized cloud infrastructure. This pivoting methodology effectively ruled out data exfiltration via covert HTTPS tunnels."

 ### WHO IS TOOL.
 * Whois Lookup (Native Linux Tool)Whois is a built-in network utility in Linux used to query databases that store the registered users or assignees of an Internet resource, such as a domain name or an IP address block.How to install it: It is usually pre-installed on Tails and Kali. If not, install it via terminal:bashsudo apt update && sudo apt install whois
Use code with caution.How to use it: Simply type whois followed by the suspicious IP address you found in your Wireshark capture:bashwhois 8.8.8.8
Use code with caution.The Outcome: The terminal will instantly print out the owner of the IP (e.g., Google LLC), the hosting country, and contact emails for abuse reporting







