Security engineer based in Madrid. I work on application, cloud and AI security.

### Vulnerabilities I have reported

Fixed, with public credit:

- [Pydantic AI](https://github.com/pydantic/pydantic-ai/security/advisories/GHSA-985j-fggj-xw7r), [CVE-2026-149781](https://www.cve.org/CVERecord?id=CVE-2026-149781), medium severity: data returned by a tool was rebuilt as a file, so it could make the application download a URL on its internal network. I found it and reported it on my own, and I am the only one credited. Fixed in pydantic-ai 2.80.0 and pydantic-ai-harness 0.80.0. [Write-up](https://cv-guillermo-prieto-rodriguez.vercel.app/blog/redirect-and-dict-two-bugs-in-pydantic-ai/).
- [Pydantic AI](https://github.com/pydantic/pydantic-ai/security/advisories/GHSA-7rc6-jpf2-2wcw), [CVE-2026-148141](https://www.cve.org/CVERecord?id=CVE-2026-148141), high severity: SSRF in the browser it gives to agents. The egress policy did not check where a redirect went, so a web page could make the agent read internal services. I am credited as finder. Fixed in pydantic-ai-harness 0.80.0. Covered in the same write-up.
- [CLI for Microsoft 365 MCP Server](https://github.com/pnp/cli-microsoft365-mcp-server/security/advisories/GHSA-4x82-gj43-chjg) (PnP community): path traversal in the documentation tool, which could read any file on the host. Fixed in 0.1.27. [Write-up](https://cv-guillermo-prieto-rodriguez.vercel.app/blog/path-traversal-cli-microsoft-365-mcp-server/).
- [AnythingMCP](https://github.com/HelpCode-ai/anythingmcp/releases/tag/v0.55.16): a user in one workspace could use the connectors of another. Fixed in 0.55.16.

More about me: [CV and portfolio](https://cv-guillermo-prieto-rodriguez.vercel.app/english) · [LinkedIn](https://www.linkedin.com/in/guillermo-prieto-rodriguez-8640b9291/)
