**Update (11/17): Completed.**

Docker networks are now segmented. The ADK agent is on an internal network with no internet access and cannot reach Open WebUI. Only Open WebUI is published on 127.0.0.1:3000.

A network test checks 3 allowed and 7 blocked connections. Before the change, 3 blocked connections got through. After the change, all 10 checks passed. CI now fails any pull request that breaks these rules.

Evidence: [PR #46](https://github.com/sophilyn/csec2300_G--ForceX/pull/46), `docs/network-firewall.md`, screenshot below.