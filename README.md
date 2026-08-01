# CYBER SECURITY-NETWORK-FORENSICS-INSIDENT-RESPONCE.
A comprehensive 10-phase portfolio project showcasing Advanced protocal inspection and dissection,Traffic reconstruction and stream following,comprehensive perfomance troubleshooting,advanced statistics and data visualization,i/o gragh cyber security & digital forensics.
# 1.Application Layer (Layer 7) Advanced Inspection & Dissection.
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

# 3.IN-BUILT TOOLS IN LINUX THAT CAN HELP IDENTIFY A ROUGE IP ADDRESS.
**WHOIS** Whois is a built-in network utility in linux used to query database that source the registered users or assignees of an internet resource,such as domain name or an ip address block.
**VIRUS TOTAL** while virus total is famous for website,it also has an official command line interface  tool and a free API that allows you to scan ips and file hashes directly from your linux terminal. 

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

# 4.Deep Packet Inspection: Analyzing Encrypted Traffic & Identifying Exfiltration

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
Use code with caution.The Outcome: The terminal will instantly print out the owner of the IP (e.g., Google LLC), the hosting country, and contact emails for abuse reporting.

# 5.CLIENT & SERVER COMMUNICATION HANDSHAKE.
* Even though port 443 traffic payload id fully encrypted ,i succefully verified the TLS Handshake Type 1 (Client Hello) record layer. By extracting the unencrypted Server Name Indication (SNI) extension, I confirmed the host established a connection to [Insert Domain Name Here] without needing to decrypt the subsequent data stream.filter command used to isolate these communications `tls.handshake.type == 1` for the client & `tls.handshake.type == 2` for the server.

# 6.TRAFFIC RECONSTRUCTION & STREAM FOLLOWING.
## STREAM FOLLOWING.
* When you download a file or view a webpage, the data is chopped up into hundreds of small packets sent across the network. If you look at these packets one by one in Wireshark, the information looks fragmented and meaningless.Stream Following tells Wireshark to automatically find every single packet belonging to that specific conversation (based on the IP addresses and port numbers) and assemble them chronologically.`Right-click on any TCP, UDP, or HTTP packet in your capture list.Hover over Follow.Select TCP Stream (or UDP/HTTP/TLS stream depending on the protocol)`
* Text highlighted in red represent data sent from the client to the server(eg,commands typed,log in detaits sent).
* Text highlighted in Blue represents data sent from the Server back to the Client (e.g., server responses, system banners)
## TRAFFIC RECONSTRUCTION.
* Traffic reconstruction goes one step further. If a user downloaded a picture, a PDF file, or a malicious executable over an unencrypted protocol, stream following displays the raw binary code (hexadecimal junk). Reconstruction is the process of carving that raw data out of the network capture and restoring it back into its original file format

## How to extract files in Wireshark
* Navigate to the top menu and select `File -> Export Objects`.Choose the protocol used to transport the file (usually HTTP or SMB for local file shares).Wireshark will open a window listing every file found inside that network capture.Select the suspicious file (e.g., invoice.pdf or payload.exe) and click Save.You have now successfully extracted a real physical file entirely from network traffic.

# 7.COMPREHENSIVE PERFOMANCE TROUBLESHOOTING.
* In a professional setting, security analysts and network engineers must quickly determine if a network drop is caused by a malicious attack (like a DDoS or SYN flood) or simply a hardware bottleneck/misconfiguration. Wireshark is the ultimate tool to prove this
* **Open the Automated Engine (Expert Information)**Wireshark has a built-in diagnostic engine that automatically analyzes packets for anomalies. This is the perfect place to start your investigation.How to access it: Click on the little colored circle icon in the bottom-left corner of the Wireshark window, or go to `Analyze -> Expert Information`.What it shows: It categorizes network issues into four severity layers:Chat (Blue): Normal network workflows (e.g., standard TCP connection close).Note (Cyan): Minor operational changes (e.g., a web server redirecting traffic).Warn (Yellow): Clear signs of network trouble (e.g., TCP Retransmissions or Duplicate ACKs).Error (Red): Serious network failures (e.g., invalid checksums or broken protocols).
* **1.TCP Retransmission**(Packet Loss Indicator)What it means: The sender sent a packet, but never received an Acknowledgement (ACK) back from the receiver within a set timeframe. Assuming the packet was lost in the network, the sender is forced to transmit the exact same packet again.Insight: High retransmissions indicate heavy network congestion, faulty cabling, bad Wi-Fi signals, or a router dropping packets because its memory buffers are completely full.
* **2.TCP Window Full / Zero Window (Receiver Overwhelm)**What it means: Every computer has a specific memory buffer (the "Window Size") to hold incoming data before the CPU processes it. If a fast server sends data faster than a slow client can read it, the client's window shrinks to zero and sends a TCP Zero Window flag, shouting "Stop sending data, I am completely full!.Insight: This points directly to an application or hardware performance issue on the host machine (e.g., high CPU usage, slow hard drive speeds), rather than a problem with the actual network cables or ISP.
* **3. TCP Out-of-Order (Routing Inefficiencies)**What it means: Packets arrived at the destination in the wrong sequence (e.g., Packet 3 arrived before Packet 2).Insight: This usually implies that the network routers are practicing bad load-balancing—sending different packets of the same file down different geographic paths, causing them to arrive scattered.
  ## STRUCTURAL NETWORK & DECRYPTION ANOMALY LOG.
* **Security Observation**: Network payloads are highly secured against passive interception, as evidenced by 538 QUIC handshake decryption failures. Passive visual line-sniffing is effectively mitigated by default TLS 1.3 integration.
* **Performance Diagnosis:** The host infrastructure is experiencing localized resource exhaustion, confirmed by instances of TCP Full Windows. This lack of processing capability caused downstream network degradation, resulting in a cascade of 384 Duplicate ACKs and 174 Packet Retransmissions.
* **Engineering Recommendation:** Deploy endpoint monitoring to identify CPU bottlenecks on the target asset, and adjust the capturing interface MTU settings to eliminate the 65 Ethernet frame length truncation errors.
# 8.ADVANCED STATISTICS AND DATA VISUALIZATION.
## PROTOCAL HIERARCHY VISUAL.
`How to generate it: Navigate to Statistics -> Protocol Hierarchy.`
**Bandwidth Profile & surface mapping**
* A baseline analysis via the Protocol Hierarchy engine confirms that 68.6% of the network's data payload is securely encrypted across TLS over TCP (45.2% by volume) and QUIC IETF over UDP (23.4% by volume).
* Anomaly Correlation: The data maps a direct correlation to the high error rates found in the incident logs. Specifically, 20.5% of all monitored Tazmen Sniffer Protocol (TZSP) traffic was registered as structurally malformed, isolating the protocol breakdown to the Layer 2/3 encapsulation boundary rather than standard web traffic.
* Target for Inspection: Despite the high encryption rate, 1.1% of traffic relied on legacy HTTP, including a single HTML Form URL Encoded payload. This packet was isolated as a high-priority target for string carving and plaintext credential extraction.


## THE CONVERSATION MATRIX
`How to generate it: Navigate to Statistics -> Conversations and click the TCP tab`. Check the box at the bottom for "Limit to display filter" if you want to isolate specific traffic.
# 9.I/O GRAPH.
`How to generate it: Navigate to Statistics -> I/O Graphs.`
* How i configured data: Clicked the + button to add multiple customized graph lines so they overlay on top of each other:Line 1 (Total Traffic): Leave the filter blank (this shows all packets per second). Set the color to Black.
* Line 2 (Decryption Failures): Set the filter to `quic.decryption_failed`. Set the color to Yellow.
* Line 3 (Packet Loss): Set the filter to `tcp.analysis.duplicate_ack || tcp.analysis.retransmission`. Set the color to Red
##Advanced Statistics & Traffic VisualizationObjective
* Extract macro-level statistical summaries and trend charts to visually isolate the assets causing network degradation.
* Metric A: Protocol Distribution: An analysis of the Protocol Hierarchy confirmed that UDP-based QUIC traffic and encapsulated TZSP data comprised the majority of the capture payload, creating a high-throughput baseline.
* Metric B: Network Topology Tracking: Utilizing the Conversations Matrix, I successfully isolated the top two communicating endpoints responsible for transferring 82% of the total capture volume.
* Metric C: Chronological Timeline Analysis: By constructing an I/O Graph tracking explicit error filters, I proved that the 174 packet retransmissions did not occur randomly. Instead, they spiked in tight chronological clusters immediately following bursts in total throughput, confirming a direct relationship between transmission speed and line saturation.
# 10.CYBER SECURITY & DIGITAL FORENSICS.
**Objective:** Conduct a post-incident forensic investigation on a compromised network segment to map attacker methodology.
**Indicators of Compromise (IoCs) Discovered:**Reconnaissance: Isolate 29 aggressive TCP RST indicators mapping an active port probe `tcp.flags.reset == 1`.
**Exfiltration/Exposure:** Extracted 1 plain-text credential payload via an unencrypted HTML Form URL layer.
**System Impact:** Documented a localized system failure driven by buffer exhaustion (TCP Window Full) and downstream line saturation (384 Duplicate ACKs).
**Chain of Custody & Integrity:** The evidentiary capture file was locked and verified using SHA-256 hashing to guarantee legal and professional reporting standards.
**Mitigation Strategy:**Enforce a global network policy blocking outbound plain-text HTTP (Port 80) transport, mandate the transition to TLS 1.3/QUIC architectures, and configure intrusion prevention rules to auto-drop source IPs exceeding aggressive RST thresholds.








