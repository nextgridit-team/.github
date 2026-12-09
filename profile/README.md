<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nextgridit-team/.github/main/assets/nextgridit-dark.png">
  <img alt="NextGridIT" src="https://raw.githubusercontent.com/nextgridit-team/.github/main/assets/nextgridit-light.png" width="290">
</picture>

NextGridIT is an independent cybersecurity and AI consultancy based in Seneca, South Carolina. We help businesses choose and run hosted, local, and hybrid AI systems, including deployments with Claude, OpenAI, and Grok.

## Where Aegis fits

Aegis gives operators control over what reaches an application, which domains a network can resolve, and what an AI agent is allowed to do. You can deploy each tool on its own. Start with the one that controls the part of your system you want to protect.

| What you want to do | Start here |
| --- | --- |
| Protect a website or API | **[Aegis WAF](https://github.com/nextgridit-team/Aegis-WAF)** is a self-hosted reverse proxy with OWASP CRS, automatic TLS, and per-application policies. `v0.1.0-rc1` |
| Change DNS policy during an incident | **[Aegis DNS](https://github.com/nextgridit-team/Aegis-DNS)** is a DNS firewall in development. Its quick start shows how to apply a scoped block, check the DNS answer, and reverse the change. |
| Add blocking to a resolver you already run | **[DNS Blocking](https://github.com/nextgridit-team/DNS_Blocking)** publishes hosts and RPZ feeds. Pick the format your resolver supports and subscribe to a stable URL. |
| Give an agent access to an internal API | **[Aegis API-MCP](https://github.com/nextgridit-team/Aegis-API-MCP)** exposes selected HTTP endpoints as Model Context Protocol tools and keeps upstream credentials on the gateway. `1.0` |
| Give an agent limited SSH access | **[Aegis SSH-MCP](https://github.com/nextgridit-team/Aegis-SSH-MCP)** checks requested commands against rules for each host and logs the commands it runs. `1.00` |

Every repository here is MIT licensed and free to self-host; there is no paid tier and no support plan. Walkthroughs and current availability: [product directory](https://www.nextgridit.com/products/).

## Detection research and development previews

For detection engineers, the **[Exploit Detections repository](https://github.com/nextgridit-team/exploit-detections)** documents detection logic, coverage gaps, and mitigations.

Two projects in development have public product pages. **[Aegis AI DLP](https://www.nextgridit.com/products/aegis-ai-dlp/)** checks text against a self-hosted policy service before a supported browser submits it to an AI site. **[Exposure Intelligence](https://www.nextgridit.com/products/exposure-intelligence/)** is a planned hosted service for investigating external exposure.

Use the [product directory](https://www.nextgridit.com/products/) for walkthroughs and current availability. For help choosing or deploying a tool in your environment, [contact NextGridIT](https://www.nextgridit.com/contact/).
