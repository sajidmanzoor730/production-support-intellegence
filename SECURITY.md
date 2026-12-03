# Security and deployment boundaries

This is a personal engineering demonstration using synthetic data. The included credentials are development fixtures, not production secrets. All published Compose ports bind to loopback. Do not expose these services to public networks. Rotate any accidentally exposed real credentials immediately; deleting a file does not remove it from history.

The API uses demo HTTP Basic authentication; use TLS and external identity, authorization, CSRF review and secure secret storage for deployment. Health, API documentation and metrics are publicly reachable within the local environment.

Report suspected vulnerabilities privately to the repository owner. Avoid sharing customer logs, secrets or proprietary data in public issues.
