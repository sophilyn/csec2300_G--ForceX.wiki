**Update (11/17): Completed.**

Docker networks are now segmented. The ADK agent is on an internal network with no internet access and cannot reach Open WebUI. Only Open WebUI is published on 127.0.0.1:3000.

**Update (11/18):** Since the HTTPS change (PR #48), the Caddy HTTPS proxy is the only service with host ports: `https://127.0.0.1:3443`, and port 3000 now only redirects to HTTPS. Open WebUI no longer has a host port. The network test now has 13 checks, and all pass.

A network test checks 3 allowed and 7 blocked connections. Before the change, 3 blocked connections got through. After the change, all 10 checks passed. CI now fails any pull request that breaks these rules.

Evidence: [PR #46](https://github.com/sophilyn/csec2300_G--ForceX/pull/46), `docs/network-firewall.md`, screenshot below.