Project: Private AI Document Assistant
Security Control: Incident Response
Team: Karlie and Sophia

1. Possible Security Incidents

Our G FORCE X AI system could experience exposed passwords, unauthorized document access, malware, software vulnerabilities, prompt injection, lost data, or application failures.

2. Who to Notify

If a security incident occurs, Karlie and Sophia will notify each other immediately. We will inform Dr. Parra about significant incidents. Affected users and university IT/security personnel will also be notified when appropriate.

3. Investigating the Problem

Our team will identify what happened and when it occurred. We will review Docker logs, user permissions, application activity, and security scan reports. We will preserve relevant evidence and document our findings without exposing private information.

4. Containing the Incident

We will temporarily restrict unauthorized access, isolate affected services when necessary, revoke exposed credentials, and prevent the incident from spreading. We will document all actions taken.

5. Fixing and Recovering the System

We will correct the security problem, update vulnerable software, replace compromised credentials, and restore data from verified backups if necessary. Before restarting affected services, we will test Docker, Ollama, and Open WebUI to confirm they work properly and the identified problem has been addressed.

6. Testing Our Incident Response Plan

Fictional Scenario: A secret API key is accidentally uploaded to GitHub.

Response: Our team would notify the appropriate people, revoke the exposed key, investigate possible access, update the application with a replacement credential, and monitor for suspicious activity.

Result: The exercise demonstrated the importance of responding quickly, even when the AI appears to be operating normally. No real credentials were exposed during this practice.

7. Prevention and Future Improvements

Our team will regularly scan software for vulnerabilities, limit access to sensitive information, keep secrets out of GitHub, maintain secure backups, and review our incident response plan after any significant security problem.

Goal: Protect private documents and user information while restoring the G FORCE X AI system safely after a security incident.