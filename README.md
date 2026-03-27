# REAPER
### Recon Engine for Automated Passive Enumeration & Reporting

> *UI is the wrapper. Recon is the product. Never let the wrapper kill the product.*

REAPER is a fully automated web reconnaissance framework built in Rust. What 10+ tools do manually — REAPER does in one command.

---

## The Problem

A bounty hunter's recon workflow looks like this:

```bash
subfinder -d target.com | httpx | dnsx | nmap | ffuf | whatweb | ...
```

15 tools. 15 different syntaxes. Manual piping. Scattered output. You are the glue holding it all together.

REAPER removes you from the middle.

---

## What REAPER Does

```
$ reaper -d target.com
```

That's it. Everything else is automatic.

### Phase 0 — Seed & Scope
- WHOIS lookup
- ASN & IP range discovery
- Org name extraction

### Phase 1 — Passive Discovery
- Certificate transparency log scraping
- Historical DNS records
- Wayback Machine & GAU URL harvesting
- GitHub dorking for exposed secrets & endpoints
- Shodan/Censys ASN queries
- Public Postman collection search

### Phase 2 — Subdomain Enumeration
- Brute force enumeration
- DNS permutation & alteration
- Recursive subdomain enumeration
- Zone transfer attempts (AXFR)
- CT log scraping

### Phase 3 — DNS Deep Dive
- Full record extraction (A, AAAA, MX, TXT, SRV, SOA, PTR)
- SPF, DKIM, DMARC misconfiguration detection
- IPv6 AAAA enumeration
- Reverse DNS on all discovered IPs

### Phase 4 — Live Host Validation
- HTTP/HTTPS probing
- VHost fuzzing
- CDN detection & origin IP discovery
- WAF fingerprinting

### Phase 5 — Fingerprinting
- Technology stack detection
- Header analysis & leak detection
- Favicon hash fingerprinting
- Error page analysis
- Passive CORS misconfiguration check

### Phase 6 — Port Scanning
- Full TCP port range
- Targeted UDP scanning
- Banner grabbing & service version detection

### Phase 7 — Cloud Assets
- S3, Azure Blob, GCP, Firebase enumeration
- Subdomain takeover detection
- Dangling CNAME fingerprinting

### Phase 8 — Content Discovery
- Directory & path fuzzing
- Parameter discovery from archived URLs
- API spec hunting (Swagger, OpenAPI, GraphQL)
- JavaScript endpoint extraction

### Phase 9 — Secret Extraction
- JS file secret scanning
- Source map discovery & extraction
- Wayback sensitive file detection (.env, .git, backups)

### Phase 10 — Report Generation
- Deduplicated, phase-organized Markdown report
- Timestamped findings
- Severity hints per finding category

---

## Why Rust

- Single binary — no dependency hell
- Async concurrent scanning via Tokio — all phases run in parallel
- Memory safe — no crashes on large scope targets
- Zero interpreter overhead — raw speed

---

## Terminal UI

REAPER adapts to your terminal size:

| Terminal Size | Mode |
|--------------|------|
| ≥ 120×40 | Full UI — all panels, live updates, phase progress |
| ≥ 80×24 | Minimal UI — single panel, essential info only |
| < 80×24 | Headless — pure text output, full recon still runs |

Works identically on local machine or over SSH. No display server required.

---

## Output

```
reaper_report_target.com_2024-01-01.md
```

One file. Everything inside. Ready to reference while writing findings.

---

## Status

> 🚧 Active development — framework design phase

---

## Sister Tool

**RIFT** — Fuzzing tool with guided TUI. No more 80-character ffuf commands.
See [RIFT](../rift/README.md)
