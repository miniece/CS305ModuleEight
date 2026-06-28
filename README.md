# CS305ModuleEight

# Artemis Financial: Secure Software Development Reflection
## Client Summary
Artemis Financial is a financial services company that needed to modernize its software application with a focus on security. 
The primary issues they wanted addressed were identifying existing vulnerabilities in their codebase and implementing secure communication practices. 
Specifically, adding data verification through checksums and enabling HTTPS via SSL/TLS to protect data in transit.
## What I Did Well
The strongest part of my work was the systematic approach to the vulnerability assessment. 
Running the OWASP Dependency-Check Maven plugin and carefully reading through each CVE to determine whether it was actually exploitable given the application's context, rather than flagging everything indiscriminately. 
Secure coding matters because financial applications are high-value targets; a single exploited vulnerability can expose client data, create regulatory liability, and permanently damage user trust. 
Security isn't just a technical checkbox — it directly protects a company's reputation and bottom line.
## Most Challenging or Helpful Part
The dependency-check phase was both the most challenging and the most useful. Interpreting the NVD data and deciding which vulnerabilities were false positives versus genuine risks required real judgment. 
That process of evaluating severity in context, not just raw CVSS scores, is a skill that carries over to any security work.
## How I Increased Security Layers
I implemented SHA-256 hashing for data integrity verification and configured SSL/TLS with a self-signed certificate (PKCS12 keystore, alias tomcat, port 8443) to encrypt communication. 
Going forward, I would continue using OWASP Dependency-Check for third-party library auditing, pair it with static analysis tools, and follow the NIST framework to prioritize mitigation based on exploitability and business impact rather than treating all vulnerabilities equally.
## Ensuring Functionality and Security After Refactoring
After adding the checksum endpoint and SSL configuration, I ran the application and verified that the HTTPS endpoint returned the expected SHA-256 hash output. 
I then re-ran the dependency-check to confirm no new vulnerabilities were introduced by any dependencies added during refactoring. 
Keeping the footprint of changes small, adding only what was necessary, also reduced the risk of introducing new issues.
## Tools and Practices Worth Carrying Forward
OWASP Dependency-Check for automated CVE scanning of third-party libraries
Java MessageDigest for implementing hashing without rolling custom crypto
Spring Boot SSL configuration via application.properties for enabling HTTPS cleanly
Keytool for keystore generation
The habit of re-running security scans after every significant code change
##What I'd Show Future Employers
The Vulnerability Assessment Report demonstrates that I can evaluate a real codebase, identify security weaknesses at both the code and dependency level, communicate risk clearly in writing, and implement mitigations, not just list problems. 
The secure coding implementation (checksum endpoint + HTTPS) shows I can translate security requirements into working code. 
Together, they show I approach software with security as a built-in concern rather than an afterthought.
