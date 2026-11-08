# Week 10: Suspicious Executable Running on a Server
**Course:** CPSC 4584 | Special Topics in Information Security
**Date:** November 2, 2026
**Analyst:** Matthew Hansen
**Case ID:** EXEC-2026-1030-001

---

## Incident Summary

During routine investigation, the executable mhs_monitor was found running on the Maplewood EHR application server. Our review identified suspicious characteristics, including repeated outbound network communications and embedded network-related artifacts. The destination IP address observed during analysis matched the same external address identified in the Week 7 network anomaly investigation, creating a potential link between the two incidents and warranting escalation for further review.

---

## Static Analysis Findings

| # | Tool | Output Line | Finding | Severity |
|---|------|-------------|---------|----------|
| 1 | strings | 185.220.101.47 | Hardcoded external IP address embedded within the executable. This suggests it may be designed to communicate with a specific external system | High |
| 2 | strings | /tmp/.mhs_session | The executable references a hidden file located in the temporary directory. This could store session data, logs, or other information while remaining less noticeable to users and administrators. | High |
| 3 | strings | Mozilla/5.0 (compatible; MHSMonitor/1.0) | Custom user-agent string was found within the executable. This suggests the program may identify itself when making web requests and provides another indicator to search for in network logs. | Medium |
| 4 | readelf | [NEEDED] libcurl.so.4 | The executable depends on the libcurl library, which is commonly used for HTTP and HTTPS communications. Combined with the other findings, this indicates the program likely has networking capabilities. | High |

---

## Process-Level IOCs

| IOC | Observed Value | Significance |
|-----|----------------|--------------|
| Not in inventory | No package manager entry | The executable is not listed as approved on the system. This makes it more difficult to verify its purpose and increases the need for further investigation. |
| Parent process | init (PID 1) | The process appears to have been started by the system initialization process. This may indicate it was configured to run automatically, but it does not prove malicious activity on its own. |
| Repeated outbound connection | 185.220.101.47 every 4 min | The process repeatedly connects to the same external IP address every four minutes. This behavior is unusual enough to warrant further investigation. |
| Dot-prefixed file | /tmp/.mhs_session | The executable references a hidden file in the temporary directory. Hidden files can store logs, settings, or other data and should be reviewed to determine their purpose. |

---

## Dynamic Analysis Assessment

Running an unknown executable on a system with normal Internet access is not a good idea because the program could communicate with external systems, download additional files, or send data without anyone realizing it. Since our static analysis only shows possible capabilities, there is no way to safely determine its actual behavior on a production server. If a dynamic analysis is needed, perform it within an isolated testing environment using virtual machines, monitoring tools, and restricted network access. This allows analysts to safely observe what the program does, such as creating files, making network connections, or changing system settings, without putting production systems at risk.

---

## Escalation Summary

Several findings support escalating this incident for further investigation. Static analysis identified a hardcoded IP address 185.220.101.47, a hidden file reference /tmp/.mhs_session, a custom user-agent string, and a dependency on the libcurl networking library. The process was also observed making repeated outbound connections to the same IP address every four minutes. One of the biggest concerns is that the IP address found in the executable matches the same destination identified during the Week 7 network anomaly investigation. Since the executable is running on the Maplewood EHR server, any malicious activity could potentially affect critical healthcare systems and data. Before taking any containment actions, preserve key evidence, including process details, active network connections, system logs, memory captures, and a copy of the executable. The incident response team should make decisions about system isolation, malware removal, or sample execution after reviewing the collected evidence.

---
*CPSC 4584 | Governors State University | Fall 2026*
    
