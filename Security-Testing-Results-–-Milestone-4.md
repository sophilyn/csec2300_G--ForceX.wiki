 G FORCE X – Milestone 4 Security Testing Results

Project: Private AI Document Assistant  
Team: G FORCE X  
Technologies: Docker, Ollama, Open WebUI, Trivy

Project Overview

Our team developed and tested a locally hosted Private AI Document Assistant. We evaluated seven cybersecurity controls to identify protections that worked, discover security concerns, and document improvements needed before broader deployment.

1. Firewall Configuration

Result: Passed with limitations

Our Windows test environment had Windows Firewall enabled. Open WebUI communicated successfully with Ollama, and the AI answered a test question. Open WebUI was restricted to localhost, and Ollama's port was not published to the host.

Remaining work: Review individual firewall rules and perform additional network testing.

*vidence: [[Issue #10](https://github.com/sophilyn/csec2300_G--ForceX/issues/10)](https://github.com/sophilyn/csec2300_G--ForceX/issues/10)

 2. Security Monitoring and Audit Logs

Result: Passed initial tests

We verified that Open WebUI logs recorded application activity, timestamps, and HTTP requests. Searches of sampled logs did not reveal the tested sensitive terms or fictional test phrase.

Remaining work: Conduct more comprehensive logging and security monitoring tests.

Evidence:[[Issue #15](https://github.com/sophilyn/csec2300_G--ForceX/issues/15)](https://github.com/sophilyn/csec2300_G--ForceX/issues/15)

3. Data Backup and Recovery

**Result: Passed tested recovery procedures**

We successfully backed up and restored sample documents and important configuration files. We also verified an AES-256-encrypted backup stored on a USB drive.

Remaining work: Demonstrate full application recovery.

Evidence: [[Issue #17](https://github.com/sophilyn/csec2300_G--ForceX/issues/17)](https://github.com/sophilyn/csec2300_G--ForceX/issues/17)

4. Access Control and User Permissions

Result: Partially passed

We created fictional approved and unapproved documents. The AI correctly answered a question using the approved document and did not reveal the unapproved project code during the recorded tests.

One response did not clearly refuse the unauthorized request.

Remaining work: Improve the consistency of refusal behavior and conduct more comprehensive unauthorized-access testing.

Evidence: [[Issue #12](https://github.com/sophilyn/csec2300_G--ForceX/issues/12)](https://github.com/sophilyn/csec2300_G--ForceX/issues/12)

5. Vulnerability Scanning and Assessment

Result: Improved in a separate test environment

We used Trivy to identify security vulnerabilities. A test of Open WebUI v0.13.0 identified four critical vulnerabilities with available fixes.

We built a separate patched Docker image and updated Authlib, PyJWT, sentence-transformers, and unstructured.

The patched image reported zero critical vulnerabilities with known fixes under the scan criteria used. We also confirmed that the patched AI could respond to questions.

Remaining work: Review other vulnerabilities and determine whether the patched image is ready to replace the original application.

Evidence: [[Issue #20](https://github.com/sophilyn/csec2300_G--ForceX/issues/20)](https://github.com/sophilyn/csec2300_G--ForceX/issues/20)

 6. Data Encryptio

Result: Partially completed

Windows Device Encryption was enabled in the tested Windows environment. Our USB backup was protected using AES-256 encryption, and the `.env` file was excluded from Git tracking.

However, Open WebUI currently communicates with Ollama using HTTP without TLS.

Remaining work: Evaluate encryption between services, verify other storage locations, and complete additional testing.

Evidence: [[Issue #23](https://github.com/sophilyn/csec2300_G--ForceX/issues/23)](https://github.com/sophilyn/csec2300_G--ForceX/issues/23)

7. Incident Response Plan

Result: Passed fictional exercise

Our team created an incident response plan and practiced a fictional scenario involving an exposed API key.

The plan describes notification, investigation, containment, credential replacement, recovery, and monitoring procedures.

Remaining work: Continue reviewing and practicing incident response procedures.

Evidence: [[Issue #26](https://github.com/sophilyn/csec2300_G--ForceX/issues/26)](https://github.com/sophilyn/csec2300_G--ForceX/issues/26)

Overall Conclusion

G FORCE X successfully demonstrated a working local AI application and documented initial testing across seven cybersecurity controls.

Our greatest demonstrated improvements included vulnerability remediation in a separate test environment, encrypted backups, and successful sample-file restoration.

Additional testing and improvements are still required for access control, network security, and encryption between services. The team will address these limitations before considering the application ready for broader use.

Milestone tracking:** [[User Story 9 – Issue #29](https://github.com/sophilyn/csec2300_G--ForceX/issues/29)](https://github.com/sophilyn/csec2300_G--ForceX/issues/29)