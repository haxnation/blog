---
slug: htb-mumbai-meetup-21-summary
title: "Summary of HTB Mumbai Meetup #21 held on 12th December 2026"
authors: [param-jasani]

tags:
  - API-Security
  - Zombie-APIs
  - Shadow-APIs
  - OWASP-API9
  - OWASP-API-Top-10
  - AppSec
  - Bug-Bounty
  - Reconnaissance
  - Microsoft-Entra-ID
  - SSO
  - OAuth
  - AiTM
  - FOCI
  - Device-Code-Phishing
  - ConsentFix
  - PRT
  - Conditional-Access
  - CAE
  - Identity-Security
  - HTB-Mumbai-Meetup-Summary

date: 2026-12-12T15:00:00.000Z

description: >
  A structured, first-principles summary of Hack The Box Mumbai Meetup #21 held on 12th December 2026, covering Session 1 on Zombie APIs and Session 2 on advanced authentication abuse and defense in Microsoft Entra ID.
---

This post summarizes both sessions presented at **Hack The Box Meetup Mumbai #21** held on **12th December 2026**, covering Zombie API discovery and governance in Session 1 and advanced authentication abuse in Microsoft Entra ID in Session 2.

<!-- truncate -->

<style>
.diagram-container { margin: 1.8rem auto; max-width: 820px; text-align: center; }
.diagram-caption { font-size: 0.92rem; color: #4a5568; margin-top: 0.6rem; font-weight: 500; }
.diagram-img { width: 100%; max-width: 780px; border-radius: 8px; box-shadow: 0 12px 28px rgba(0,0,0,0.06); display: inline-block; }
.diagram-svg { width: 100%; max-width: 780px; height: auto; display: inline-block; transition: transform 0.25s ease; filter: drop-shadow(0 4px 12px rgba(0,0,0,0.04)); }
.diagram-svg:hover { transform: scale(1.008); }
.diagram-text { font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; fill: #2d3748; font-size: 12px; }
.diagram-text-muted { font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; fill: #4a5568; font-size: 11px; }
.diagram-title { font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; fill: #1a202c; font-size: 13px; font-weight: 700; }
.term-tip { position: relative; border-bottom: 1.5px dotted #2b6cb0; cursor: help; font-weight: 600; }
[data-theme='dark'] .term-tip { border-bottom-color: #5ce1e6; }
.term-tip::after { content: attr(data-tip); position: absolute; left: 50%; bottom: calc(100% + 8px); transform: translateX(-50%); width: max-content; max-width: 280px; padding: 8px 10px; border-radius: 6px; background: #111827; color: #f9fafb; border: 1px solid #5ce1e6; font-family: ui-sans-serif, system-ui, -apple-system, sans-serif; font-size: 0.8rem; font-weight: 400; line-height: 1.4; text-align: left; white-space: normal; box-shadow: 0 8px 20px rgba(0, 0, 0, 0.28); opacity: 0; visibility: hidden; pointer-events: none; z-index: 50; transition: opacity 0.15s ease; }
.term-tip:hover::after, .term-tip:focus::after { opacity: 1; visibility: visible; }
@media (max-width: 640px) { .term-tip::after { left: 0; transform: none; max-width: 240px; } }
</style>

### Meetup Agenda

1. **Session 1:** *"Zombie API: The Endpoint That Refused to Die"* by **Salil Mhatre**
2. **Session 2:** *"Identity Under Attack - Advanced Authentication Abuse in Microsoft Entra ID"* by **Akhshay T P**

---

## Session 1: "Zombie API: The Endpoint That Refused to Die" by Salil Mhatre

This session examined why retired, forgotten, and unmonitored API endpoints remain one of the highest-impact blind spots in modern web and mobile infrastructure. In industry standards, this failure is mapped directly to <span class="term-tip" tabindex="0" data-tip="The ninth category in the OWASP API Security Top 10 (2023), covering security risks caused by outdated API documentation, unretired versions, and missing asset tracking.">**OWASP API9:2023 (Improper Inventory Management)**</span>.

---

### Part 1: First Principles: Understanding APIs and Zombie APIs

To understand why a Zombie API exists and why it is dangerous, break the concept down to how web backends actually operate step by step:

#### 1. How an API Endpoint Works at the Infrastructure Level
- **What an API is:** An **Application Programming Interface (API)** is a structured network interface that lets software clients (such as a web browser, mobile app, or partner server) exchange structured data (typically JSON over HTTP, or XML in older SOAP services) with a backend server.
- **What an endpoint is:** An endpoint is a specific URL address (for example, `https://api.company.com/v1/users/profile`) that triggers a backend function.
- **How a request reaches an endpoint:** Before your request reaches backend code, it passes through four distinct layers:
  1. **DNS (Domain Name System):** Translates a readable hostname like `api.company.com` into a server IP address.
  2. **Load Balancer:** Distributes incoming network traffic across backend servers.
  3. **API Gateway / <span class="term-tip" tabindex="0" data-tip="Web Application Firewall: a security filter inspecting incoming HTTP requests to block common web attacks and enforce rate limits before traffic reaches application code.">WAF</span>:** Acts as the central checkpoint that enforces authentication rules, rate limits, and logging.
  4. **Application Router:** Maps the URL path (`/v1/users/profile`) to the specific code function that queries the database.
- **Core operational truth:** <mark>Deploying a new API version (`/v2/`) does not automatically remove the old version (`/v1/`).</mark> Unless an engineer explicitly deletes the route, shuts down the old server or container, and updates DNS or gateway routing rules, the old code stays reachable on the internet and keeps whatever database permissions it originally held.

```text
# Current managed endpoint (enforces auth, rate limits, and filtered fields)
GET /api/v2/users/1042 HTTP/1.1
-> 401 Unauthorized (missing bearer token, X-RateLimit-Remaining: 59)

# Forgotten legacy endpoint (still wired to backend DB without modern checks)
GET /api/v1/users/1042 HTTP/1.1
-> 200 OK {"id":1042,"email":"user@example.com","phone":"+91...","dob":"..."}
```

#### 2. What Are Zombie APIs?
- <mark>A **Zombie API** is an outdated, deprecated, or replaced API endpoint that teams assume is retired, yet remains deployed, reachable over the network, and connected to live backend systems or databases.</mark>
- Every Zombie API shares four core characteristics:
  - **Originally legitimate:** It was built intentionally for an older app release, a beta test, a partner integration, or QA testing.
  - **Currently unmaintained:** No engineering team actively patches, reviews, or updates its code.
  - **Absent from inventory:** It no longer appears in current <span class="term-tip" tabindex="0" data-tip="OpenAPI (formerly Swagger) is a standardized specification format (JSON or YAML) used by engineering teams to document every valid API route, parameter, and response.">OpenAPI/Swagger</span> documentation, security testing scopes, or active monitoring dashboards.
  - **Still functionally wired:** It continues to process requests and query production or sensitive databases.

#### 3. Zombie API vs. Shadow API
Both categories fall under **OWASP API9:2023 (Improper Inventory Management)** because the organization lacks an accurate record of what is running. However, they differ in how they start and why security teams miss them:

- **Shadow API:** <mark>An API endpoint created and exposed **without official knowledge, documentation, or security approval**.</mark> For example, a developer deploys a quick debug service or bypasses the central API gateway to ship an urgent feature. It was *never* recorded in the official inventory from day one.
- **Zombie API:** <mark>An API endpoint that **was once known, approved, or intentionally deployed**, became outdated or replaced, and **was never properly decommissioned**.</mark> It fell off the active radar over time rather than starting out hidden.

| Dimension | Active (Managed) API | Shadow API | Zombie API |
|---|---|---|---|
| **Origin** | Built and released through the standard <span class="term-tip" tabindex="0" data-tip="Software Development Life Cycle: the structured engineering process covering planning, development, testing, deployment, and retirement.">SDLC</span> | Deployed outside governance or without approval | Previously legitimate (old version, test, or legacy feature) |
| **Documentation Status** | Current in OpenAPI, Swagger, or internal API catalog | Never documented | Outdated docs exist in old repositories or archives, or nowhere |
| **Security and Gateway Coverage** | Behind API gateway, WAF, auth, and rate limits | Often bypasses API gateway and security reviews | Often bypasses newer gateway policies or runs outdated auth logic |
| **Why It Is Missed** | Actively tracked | Lack of deployment gates and automated discovery | Lack of ownership, sunset dates, and automated teardown |
| **Primary Risk** | Standard application bugs patched in routine cycles | Unreviewed code exposed directly to the internet | Unpatched legacy flaws and weak auth wired to live databases |

---

### Part 2: How Do APIs Become Zombies?

APIs do not become zombies at random. They remain alive because of specific engineering, operational, and organizational gaps:

<div class="diagram-container">
<figure>
<svg class="diagram-svg" viewBox="0 0 780 200" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="zArrow" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1.5 L 8 5 L 0 8.5 z" fill="#4a5568" />
    </marker>
  </defs>

  <rect x="15" y="25" width="165" height="145" rx="8" fill="#ebf8ff" stroke="#3182ce" stroke-width="1.6" />
  <text x="97" y="52" text-anchor="middle" class="diagram-title">1. Creation</text>
  <text x="97" y="78" text-anchor="middle" class="diagram-text-muted">Built for /v1, QA,</text>
  <text x="97" y="96" text-anchor="middle" class="diagram-text-muted">beta, or old mobile app</text>
  <text x="97" y="122" text-anchor="middle" class="diagram-text-muted">Connected to live</text>
  <text x="97" y="138" text-anchor="middle" class="diagram-text-muted">backend &amp; database</text>

  <line x1="180" y1="97" x2="205" y2="97" stroke="#4a5568" stroke-width="1.6" marker-end="url(#zArrow)" />

  <rect x="210" y="25" width="165" height="145" rx="8" fill="#feebc8" stroke="#dd6b20" stroke-width="1.6" />
  <text x="292" y="52" text-anchor="middle" class="diagram-title">2. Replacement</text>
  <text x="292" y="78" text-anchor="middle" class="diagram-text-muted">/v2 launches with</text>
  <text x="292" y="96" text-anchor="middle" class="diagram-text-muted">modern auth &amp; WAF</text>
  <text x="292" y="122" text-anchor="middle" class="diagram-text-muted">Docs updated for /v2;</text>
  <text x="292" y="138" text-anchor="middle" class="diagram-text-muted">/v1 never turned off</text>

  <line x1="375" y1="97" x2="400" y2="97" stroke="#4a5568" stroke-width="1.6" marker-end="url(#zArrow)" />

  <rect x="405" y="25" width="165" height="145" rx="8" fill="#edf2f7" stroke="#718096" stroke-width="1.6" />
  <text x="487" y="52" text-anchor="middle" class="diagram-title">3. Drift &amp; Neglect</text>
  <text x="487" y="78" text-anchor="middle" class="diagram-text-muted">Owners leave; QA</text>
  <text x="487" y="96" text-anchor="middle" class="diagram-text-muted">only tests new code</text>
  <text x="487" y="122" text-anchor="middle" class="diagram-text-muted">No patches, no logs,</text>
  <text x="487" y="138" text-anchor="middle" class="diagram-text-muted">dropped from inventory</text>

  <line x1="570" y1="97" x2="595" y2="97" stroke="#4a5568" stroke-width="1.6" marker-end="url(#zArrow)" />

  <rect x="600" y="25" width="165" height="145" rx="8" fill="#fff5f5" stroke="#e53e3e" stroke-width="1.6" />
  <text x="682" y="52" text-anchor="middle" class="diagram-title" fill="#c53030">4. Exploitation</text>
  <text x="682" y="78" text-anchor="middle" class="diagram-text-muted">Found via recon or</text>
  <text x="682" y="96" text-anchor="middle" class="diagram-text-muted">old app/JS bundles</text>
  <text x="682" y="122" text-anchor="middle" class="diagram-text-muted">Bypasses /v2 controls;</text>
  <text x="682" y="138" text-anchor="middle" class="diagram-text-muted">direct data exposure</text>
</svg>
<figcaption class="diagram-caption"><strong>Fig 1.1:</strong> Lifecycle of a Zombie API from initial legitimate deployment to unmonitored exploitation.</figcaption>
</figure>
</div>

1. **Forgotten Versions:**
   - **What happens:** Engineering ships `/api/v2/` or `/api/v3/` with stricter authentication, input validation, and rate limits, while keeping `/api/v1/` deployed temporarily during migration.
   - **Why it becomes a zombie:** No shutdown date is enforced. Over months, `/v1/` drops out of active documentation while its route remains active on the server.
2. **Developer Exits:**
   - **What happens:** The engineer or contractor who built a microservice, internal tool, or integration leaves the organization.
   - **Why it becomes a zombie:** Without documented architecture or ownership transfer, remaining engineers avoid shutting down unfamiliar services in production out of fear of breaking unknown dependencies.
3. **Test APIs Left Behind:**
   - **What happens:** Developers spin up temporary staging, QA, or debugging endpoints (for example, `test-api.company.com` or services on non-standard ports) to test features quickly.
   - **Why it becomes a zombie:** Testing finishes, the team moves to the next sprint, and the endpoint stays exposed, often with disabled authentication and direct access to production or production-cloned databases.
4. **QA Looked the Other Way:**
   - **What happens:** Release testing verifies that *new* endpoints function properly and pass current security checks.
   - **Why it becomes a zombie:** QA checklists rarely verify whether *superseded* endpoints were disabled, blocked at the gateway, or removed from deployment configs.
5. **Old Apps Still Using It:**
   - **What happens:** Older mobile app releases (Android and iOS) or hardware/IoT clients contain hardcoded legacy API URLs.
   - **Why it becomes a zombie:** Because some users never upgrade their mobile app, product teams keep legacy endpoints running for backward compatibility, yet stop applying new security controls to those older endpoints.
6. **Abandoned Projects:**
   - **What happens:** Promotional microsites, experimental features, pilot products, or discontinued integrations lose business sponsorship.
   - **Why it becomes a zombie:** Development stops, while cloud servers, load balancer rules, and DNS records stay active indefinitely.
7. **Company Takeovers (Mergers and Acquisitions):**
   - **What happens:** An organization acquires another company and inherits its domains, subsidiaries, cloud accounts, and legacy software.
   - **Why it becomes a zombie:** Inherited infrastructure frequently sits outside the parent company's central API gateway, WAF, and <span class="term-tip" tabindex="0" data-tip="Configuration Management Database: a central inventory tracking an organization's hardware, software, domains, and service ownership.">asset inventory</span>.

---

### Part 3: What Happens Inside a Firm When a Zombie API Is Exploited?

When an attacker exploits a Zombie API, the technical incident quickly reveals an internal accountability gap across teams:

1. **Attacker Finds the API:** Reconnaissance uncovers an unmonitored subdomain, legacy route, or old client endpoint, and the attacker begins extracting data or running payloads.
2. **SOC Receives an Alert:** The <span class="term-tip" tabindex="0" data-tip="Security Operations Center: the team responsible for monitoring alerts, triaging threats, and coordinating incident response.">SOC</span> sees an indirect symptom, such as abnormal outbound database traffic, unusual query load, or an external breach notification, rather than a clear API gateway alert.
3. **Security Engineer Discovers an "Invisible" API:** While tracing the source of the anomaly, incident responders find traffic hitting an endpoint absent from the official asset inventory, Swagger portal, and penetration testing scope.
4. **Developers Are Confused About What Happened:** Developers inspect the active codebase (`/v2/`), see proper authentication and validation in place, and insist the vulnerability cannot exist in their code.
5. **DevOps Discovers the Zombie Is Still Deployed:** Infrastructure investigation reveals an old container, virtual machine, ingress rule, or DNS mapping still routing live traffic to an unmaintained service.
6. **QA Realizes Another Surface Was Missed:** Quality assurance identifies that testing covered current release paths only and never verified route retirement or legacy environment isolation.
7. **Manager Calls an Emergency Meeting:** Leadership convenes engineering, DevOps, QA, and security to assess the blast radius, exposed customer records, and legal reporting obligations.
8. **Cross-Team Blame ("Not My Fault"):** Without pre-assigned endpoint ownership, developers blame DevOps for leaving old infrastructure running, DevOps blames developers for never filing a teardown ticket, and security points to undocumented releases.

:::note
A Zombie API breach is rarely caused by an unknown software flaw. It is caused by **missing ownership, missing sunset dates, and unverified decommissioning**.
:::

---

### Part 4: What Can an Attacker Do With a Zombie API Endpoint?

Once an attacker finds a live Zombie API, they target the protections that modern endpoints enforce but legacy endpoints lack:

- **Bypass Authentication and Authorization Controls:**
  - Abuse endpoints left completely unauthenticated (common in test or staging services).
  - Exploit weaker legacy authentication mechanisms, such as static API keys, deprecated token formats, or missing account-status checks.
  - Exploit <span class="term-tip" tabindex="0" data-tip="Broken Object Level Authorization (also known as IDOR): a vulnerability where an API does not verify whether the logged-in user actually owns the requested record ID.">**Broken Object Level Authorization (BOLA / IDOR)**</span>, where an endpoint accepts a record ID (such as `order_id=5021`) without checking whether the caller owns that record.
- **Perform Automated Mass Data Scraping:**
  - Because zombie endpoints often sit outside centralized API gateways and rate limiters, attackers loop through sequential numeric IDs (`user_id=1`, `2`, `3`, and so on) at high speed without getting blocked.
- **Extract Excessive Data (Object Property Overexposure):**
  - Older endpoints frequently serialize raw database rows directly into JSON or XML responses, leaking sensitive fields (emails, phone numbers, internal IDs, credentials, or personal data) that newer UIs and `/v2/` APIs filter out.
- **Exploit Unpatched Code Vulnerabilities:**
  - Unmaintained legacy services remain vulnerable to classic injection and execution flaws, including **SQL Injection** (manipulating database queries), **<span class="term-tip" tabindex="0" data-tip="Cross-Site Scripting: injecting malicious JavaScript into a web response so it executes in another user's browser.">XSS</span>**, **<span class="term-tip" tabindex="0" data-tip="Server-Side Request Forgery: tricking a backend server into sending network requests to internal resources it trusts.">SSRF</span>**, and **<span class="term-tip" tabindex="0" data-tip="Remote Code Execution: running arbitrary system commands on the remote server.">RCE</span>**, even after the primary application stack has been hardened.
- **Operate With Minimal Detection:**
  - Requests sent to endpoints omitted from WAF and <span class="term-tip" tabindex="0" data-tip="Security Information and Event Management: a platform that collects logs from servers, firewalls, and apps to trigger security alerts.">SIEM</span> logging often generate zero alerts until stolen data appears externally.
- **Pivot Into Internal Networks or Databases:**
  - Exposed test or staging endpoints connected to shared backend networks or over-privileged database accounts give attackers a direct path into internal systems.

---

### Part 5: Real-World Scenarios

The following real-world incidents show how forgotten, unauthenticated, or poorly managed endpoints cause large-scale breaches and regulatory penalties:

#### 1. Optus (Australia, 2022)
- **What happened:** An unauthenticated, internet-accessible API endpoint exposed customer identity data without requiring valid access tokens or authorization checks.
- **How it was abused:** Predictable sequential identifiers allowed automated scraping across customer records without effective rate limiting or anomaly detection.
- **Impact:** Personal data of roughly **10 million** current and former customers (including names, dates of birth, addresses, passport numbers, and driver's license details) was compromised, prompting major regulatory and court proceedings such as ACMA Federal Court actions.
- **Key lesson:** Leaving an unauthenticated endpoint connected to live customer databases turns simple ID enumeration into a massive data breach.

#### 2. Angel One (India, 2023)
- **What happened:** In April 2023, customer profile and financial details (reported across millions of client records in public breach disclosures) were exposed, followed by heightened regulatory enforcement over brokerage API governance, IP traceability controls, and monitoring of external partner ecosystems (including NSE compliance proceedings).
- **Impact:** Although Angel One stated core trading credentials and client funds were unaffected, leaked customer personal data and regulatory scrutiny demonstrated the business and compliance cost of weak visibility across external data interfaces.
- **Key lesson:** Regulated financial entities must maintain strict visibility and access verification across every API, partner integration, and legacy data store.

#### 3. JustDial (India, 2019 and 2021)
- **What happened:** In 2019, researchers uncovered an unprotected legacy API flaw exposing profile data for up to 156 million users. JustDial patched the issue, yet in 2020-2021 an older, unmaintained legacy endpoint was accidentally reintroduced into production and remained exposed for months until the same researcher (Rajshekhar Rajaharia) reported the regression.
- **Impact:** Names, email addresses, mobile numbers, physical addresses, dates of birth, occupations, and photos were exposed directly from backend databases.
- **Key lesson:** Patching an active endpoint does not prevent recurrence if legacy code paths survive in deployments or return through code regressions.

#### 4. Tech in Asia (Singapore, 2024)
- **What happened:** A legacy, public-facing API endpoint belonging to Tech in Asia's Indonesian subsidiary lacked proper authorization logic to verify token permissions, allowing threat actors to incrementally scrape user IDs and email addresses.
- **Impact:** Personal data of approximately **220,000 users** was exfiltrated and offered for sale online. Singapore's **PDPC** (Personal Data Protection Commission) accepted a Voluntary Undertaking in August 2024 requiring Tech in Asia to deploy a centralized API gateway, rate limiting, alerting, and stricter code and QA controls, and later highlighted the case in the joint PDPC and CSA *Advisory on Data Protection Risks Arising from Insecure APIs*.
- **Key lesson:** Legacy endpoints outside a centralized API gateway bypass uniform token validation and traffic monitoring.

#### 5. Starbucks (2019: Test SOAP Service SQLi to RCE)
- **What happened:** In HackerOne Report `#592400`, a researcher found an unauthenticated **test <span class="term-tip" tabindex="0" data-tip="Simple Object Access Protocol: an older XML-based web service protocol commonly paired with a WSDL descriptor file.">SOAP</span> web service** with an exposed <span class="term-tip" tabindex="0" data-tip="Web Services Description Language: an XML file that publicly lists every callable function and input parameter of a SOAP service.">WSDL</span> file on a non-standard port under `starbucks.com.cn`.
- **How it was abused:** Unsanitized XML parameters allowed **Blind SQL Injection** (injecting database commands without seeing direct database output), which escalated to **Remote Code Execution (RCE)** because the backend database ran with excessive system privileges, including `xp_cmdshell` (a Microsoft SQL Server feature that runs OS shell commands).
- **Impact:** Classified as **Critical** severity ($4,000 bounty) despite being labeled a "test" service.
- **Key lesson:** A "test" label does not reduce risk when the endpoint is publicly reachable and backed by privileged infrastructure.

#### 6. PINC Interactive (Singapore, 2019-2020)
- **What happened:** A testing and staging database containing a mix of real customer personal data and dummy records lacked proper access controls, authentication hygiene, and device storage restrictions.
- **Impact:** Following public disclosure of leaked user records, Singapore's PDPC ruled that PINC Interactive breached the **Protection Obligation** and **Accountability Obligation** (`[2022] SGPDPC 1`), issuing a **SGD 12,500** financial penalty and binding remediation directions.
- **Key lesson:** Staging and testing systems containing real user data must enforce production-grade authentication and lifecycle cleanup.

---

### Part 6: Disclosed HackerOne Reports: Zombie and Legacy API Examples

Bug bounty disclosures consistently show how deprecated, beta, and legacy endpoints bypass modern security assumptions:

| Target and Year | Report | What Failed | Security Impact |
|---|---|---|---|
| **Bykea (2025)** | [#3085742](https://hackerone.com/reports/3085742) | Hardcoded legacy endpoint discovered in the Android app lacked ownership checks (IDOR) | Unauthorized access to other users' driver and trip details |
| **Vimeo (2016)** | [#111386](https://hackerone.com/reports/111386) | Legacy `oembed.json` API ignored modern video privacy restrictions ("Only me") | Enumeration of sequential video IDs exposed private video titles |
| **Khan Academy (2024-2025)** | [#2846011](https://hackerone.com/reports/2846011) | Legacy `Graphie-to-PNG` rendering service remained reachable with unsafe input handling | Cross-Site Scripting (XSS) through legacy service endpoint |
| **Shopify (2015)** | [#98499](https://hackerone.com/reports/98499) | Restricted `/admin/channels` beta API lacked proper app-level allowlist enforcement | Unauthorized third-party apps could invoke restricted beta endpoints |
| **HackerOne** | [#1577940](https://hackerone.com/reports/1577940) | Web login blocked banned/deleted users, while the API key auth path skipped account status checks | Banned user retained API access to their deleted account via existing API key |
| **HackerOne** | [#3000510](https://hackerone.com/reports/3000510) | Framework upgrade (Rails 6.1 to 7.1) changed JSON serialization behavior on `/reports/:id.json` | Endpoint disclosed sensitive user attributes when a reporter summary existed |

---

### Part 7: 6 Steps to Differentiate Zombie APIs From Normal Ones

Both defenders auditing their own attack surface and authorized penetration testers follow a systematic six-step workflow to separate forgotten zombie endpoints from actively managed APIs:

<div class="diagram-container">
<figure>
<svg class="diagram-svg" viewBox="0 0 780 230" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="reconArrow" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1.5 L 8 5 L 0 8.5 z" fill="#3182ce" />
    </marker>
  </defs>

  <!-- Row 1 -->
  <rect x="20" y="20" width="220" height="82" rx="8" fill="#ebf8ff" stroke="#3182ce" stroke-width="1.6" />
  <text x="130" y="45" text-anchor="middle" class="diagram-title">1. Map the Graveyard</text>
  <text x="130" y="65" text-anchor="middle" class="diagram-text-muted">Subdomains, env splits, old hosts</text>
  <text x="130" y="83" text-anchor="middle" class="diagram-text-muted">subfinder • amass • httpx • crt.sh</text>

  <line x1="240" y1="61" x2="272" y2="61" stroke="#3182ce" stroke-width="1.6" marker-end="url(#reconArrow)" />

  <rect x="280" y="20" width="220" height="82" rx="8" fill="#ebf8ff" stroke="#3182ce" stroke-width="1.6" />
  <text x="390" y="45" text-anchor="middle" class="diagram-title">2. Dig Up Old Docs</text>
  <text x="390" y="65" text-anchor="middle" class="diagram-text-muted">Old OpenAPI, Postman, Git</text>
  <text x="390" y="83" text-anchor="middle" class="diagram-text-muted">Swagger • GitHub • gau • Wayback</text>

  <line x1="500" y1="61" x2="532" y2="61" stroke="#3182ce" stroke-width="1.6" marker-end="url(#reconArrow)" />

  <rect x="540" y="20" width="220" height="82" rx="8" fill="#ebf8ff" stroke="#3182ce" stroke-width="1.6" />
  <text x="650" y="45" text-anchor="middle" class="diagram-title">3. Follow Client Trail</text>
  <text x="650" y="65" text-anchor="middle" class="diagram-text-muted">Browser traffic &amp; JS bundles</text>
  <text x="650" y="83" text-anchor="middle" class="diagram-text-muted">DevTools • Burp • APK/JS grep</text>

  <!-- Loop arrow -->
  <path d="M 650 102 L 650 118 L 130 118 L 130 128" fill="none" stroke="#3182ce" stroke-width="1.6" marker-end="url(#reconArrow)" />

  <!-- Row 2 -->
  <rect x="20" y="135" width="220" height="82" rx="8" fill="#feebc8" stroke="#dd6b20" stroke-width="1.6" />
  <text x="130" y="160" text-anchor="middle" class="diagram-title">4. Hunt Hidden Routes</text>
  <text x="130" y="180" text-anchor="middle" class="diagram-text-muted">Version fuzzing &amp; HTTP verbs</text>
  <text x="130" y="198" text-anchor="middle" class="diagram-text-muted">/v1 /beta • ffuf • Kiterunner</text>

  <line x1="240" y1="176" x2="272" y2="176" stroke="#3182ce" stroke-width="1.6" marker-end="url(#reconArrow)" />

  <rect x="280" y="135" width="220" height="82" rx="8" fill="#feebc8" stroke="#dd6b20" stroke-width="1.6" />
  <text x="390" y="160" text-anchor="middle" class="diagram-title">5. Living vs. Listed</text>
  <text x="390" y="180" text-anchor="middle" class="diagram-text-muted">Diff live surface vs. official docs</text>
  <text x="390" y="198" text-anchor="middle" class="diagram-text-muted">Observed Routes - Documented</text>

  <line x1="500" y1="176" x2="532" y2="176" stroke="#3182ce" stroke-width="1.6" marker-end="url(#reconArrow)" />

  <rect x="540" y="135" width="220" height="82" rx="8" fill="#fff5f5" stroke="#e53e3e" stroke-width="1.6" />
  <text x="650" y="160" text-anchor="middle" class="diagram-title" fill="#c53030">6. Confirm the Zombie</text>
  <text x="650" y="180" text-anchor="middle" class="diagram-text-muted">Verify live state &amp; control drift</text>
  <text x="650" y="198" text-anchor="middle" class="diagram-text-muted">Auth gaps • missing WAF/headers</text>
</svg>
<figcaption class="diagram-caption"><strong>Fig 1.2:</strong> Six-step methodology to discover, compare, and confirm Zombie API endpoints.</figcaption>
</figure>
</div>

#### Step 1: Map the Graveyard (Host and Environment Enumeration)
- **Discover subdomains and API hosts:** Enumerate every hostname tied to the organization rather than stopping at the primary `api.target.com` host.
- **Identify environments separately:** Separate findings into `production`, `staging`, `testing/QA`, `dev`, and `legacy` hosts (such as `staging-api.*`, `uat.*`, `old-api.*`, `v1-api.*`).
- **Look for old API-specific domains and non-standard ports:** Check retired brand domains, acquired subsidiaries, and direct IP or port exposures that bypass the main CDN or WAF.
- **Tools:** `subfinder` and `amass` (passive subdomain discovery), `httpx` (probing which hosts still respond over HTTP/HTTPS), and <span class="term-tip" tabindex="0" data-tip="Certificate Transparency logs record every public SSL/TLS certificate issued for a domain, revealing internal, staging, and legacy subdomains.">`crt.sh`</span> (Certificate Transparency logs).

#### Step 2: Dig Up the Old Docs (Artifact and History Discovery)
- **Search for Swagger and OpenAPI specs:** Check common specification paths (`/swagger.json`, `/swagger-ui.html`, `/v2/api-docs`, `/openapi.yaml`) across all discovered hosts.
- **Inspect old Postman collections and Git repositories:** Public repositories, commit histories, Gists, and archived workspace exports often preserve deprecated routes and sample payloads long after they leave production portals.
- **Compare deprecated versions against current docs:** Diff `/v1/` or `/v2/` schemas against current `/v3/` documentation to list endpoints removed from docs without being removed from servers.
- **Tools:** Swagger/OpenAPI viewers, Postman, GitHub code and commit search, `gau` (GetAllUrls), and the Wayback Machine (`waybackurls`), which store historical snapshots of URLs previously crawled on the internet.

#### Step 3: Follow the Client Trail (Runtime and Bundle Analysis)
- **Inspect browser network requests:** Monitor HTTP requests generated by older web UI workflows, admin tabs, and fallback pages via browser DevTools or an intercepting proxy (such as Burp Suite).
- **Search JavaScript bundles for API routes:** Parse `.js` bundles and exposed `.js.map` source maps (debug files that reconstruct original readable code) for hardcoded paths such as `/api/`, `/v1/`, `/internal/`, or `/legacy/`.
- **Check older mobile or client binaries:** Unpack Android `.apk` or iOS `.ipa` files, or compare older app versions, to spot hardcoded legacy endpoints that modern clients no longer call.

#### Step 4: Hunt Hidden Endpoints (Active Route and Method Probing)
- **Version and prefix fuzzing:** Probe unreferenced version paths (`/api/v1/`, `/api/v2/`, `/api/beta/`, `/test/`, `/soap/`) using API-aware wordlists with automated fuzzing tools (`ffuf`, `Kiterunner`) that send candidate paths in bulk and observe which ones respond.
- **Test alternate HTTP methods and formats:** An endpoint documented only for `GET` may still accept `POST`, `PUT`, or `DELETE`, or respond to `.json`, `.xml`, or `?wsdl` suffixes.
- **Check historical parameters:** Test legacy parameters removed from frontend forms that remain bound in backend controllers.

#### Step 5: Compare the Living and the Listed (Inventory Diffing)
- Build two lists and compute their difference:
  - **The Listed (Official Inventory):** Endpoints present in current OpenAPI specs, API Gateway route tables, and active security testing scopes.
  - **The Living (Observed Surface):** Endpoints returning active responses from Steps 1 through 4 plus runtime server and load-balancer access logs.
- Any endpoint present in **The Living** but absent from **The Listed** is a candidate **Zombie** or **Shadow** API. If it reflects an older version, deprecated feature, or retired environment, classify it as a **Zombie API**.

#### Step 6: Confirm the Zombie (Behavioral Verification)
Verify that the discovered endpoint is genuinely an unmaintained live endpoint rather than a generic fallback page or retired stub:
- **Live response check:** Confirm it returns real application responses (`200 OK`, structured validation errors, or database-backed JSON/XML) instead of `404 Not Found` (does not exist) or `410 Gone` (explicitly marked permanently retired).
- **Control drift check:** Compare its HTTP headers and behavior against a known active `/v2/` endpoint:
  - Are modern security headers, WAF signatures, or `X-RateLimit-*` rate-limiting headers missing?
  - Does it run an older web server or framework fingerprint?
  - Does it omit authorization, token scope checks, or field filtering enforced on active endpoints?
- **Safe verification rule:** In authorized audits or bug bounty engagements, stop once impact is safely proven and never bulk-scrape personal data or run destructive payloads.

---

### Part 8: The Defense Side: Governing the Full API Lifecycle

The core defensive rule presented in the session is straightforward:

> <mark>**Every endpoint needs an owner, an expiry date, and a retirement plan.**</mark>

<div class="diagram-container">
<figure>
<svg class="diagram-svg" viewBox="0 0 780 180" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="defArrow" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1.5 L 8 5 L 0 8.5 z" fill="#2b6cb0" />
    </marker>
  </defs>

  <rect x="15" y="25" width="135" height="125" rx="8" fill="#ebf8ff" stroke="#3182ce" stroke-width="1.6" />
  <text x="82" y="52" text-anchor="middle" class="diagram-title">1. Register</text>
  <text x="82" y="76" text-anchor="middle" class="diagram-text-muted">Add to API inventory</text>
  <text x="82" y="94" text-anchor="middle" class="diagram-text-muted">&amp; assign owner</text>
  <text x="82" y="118" text-anchor="middle" class="diagram-text-muted">Route via Gateway</text>

  <line x1="150" y1="87" x2="168" y2="87" stroke="#2b6cb0" stroke-width="1.6" marker-end="url(#defArrow)" />

  <rect x="172" y="25" width="135" height="125" rx="8" fill="#ebf8ff" stroke="#3182ce" stroke-width="1.6" />
  <text x="239" y="52" text-anchor="middle" class="diagram-title">2. Monitor</text>
  <text x="239" y="76" text-anchor="middle" class="diagram-text-muted">Track traffic volume,</text>
  <text x="239" y="94" text-anchor="middle" class="diagram-text-muted">clients &amp; auth errors</text>
  <text x="239" y="118" text-anchor="middle" class="diagram-text-muted">Uniform env controls</text>

  <line x1="307" y1="87" x2="325" y2="87" stroke="#2b6cb0" stroke-width="1.6" marker-end="url(#defArrow)" />

  <rect x="329" y="25" width="135" height="125" rx="8" fill="#feebc8" stroke="#dd6b20" stroke-width="1.6" />
  <text x="396" y="52" text-anchor="middle" class="diagram-title">3. Sunset</text>
  <text x="396" y="76" text-anchor="middle" class="diagram-text-muted">Set expiry date &amp;</text>
  <text x="396" y="94" text-anchor="middle" class="diagram-text-muted">RFC 8594 headers</text>
  <text x="396" y="118" text-anchor="middle" class="diagram-text-muted">Migrate old clients</text>

  <line x1="464" y1="87" x2="482" y2="87" stroke="#2b6cb0" stroke-width="1.6" marker-end="url(#defArrow)" />

  <rect x="486" y="25" width="135" height="125" rx="8" fill="#fff5f5" stroke="#e53e3e" stroke-width="1.6" />
  <text x="553" y="52" text-anchor="middle" class="diagram-title" fill="#c53030">4. Retire</text>
  <text x="553" y="76" text-anchor="middle" class="diagram-text-muted">Remove DNS, route,</text>
  <text x="553" y="94" text-anchor="middle" class="diagram-text-muted">container &amp; keys</text>
  <text x="553" y="118" text-anchor="middle" class="diagram-text-muted">Return 410 Gone</text>

  <line x1="621" y1="87" x2="639" y2="87" stroke="#2b6cb0" stroke-width="1.6" marker-end="url(#defArrow)" />

  <rect x="643" y="25" width="122" height="125" rx="8" fill="#edf2f7" stroke="#4a5568" stroke-width="1.6" />
  <text x="704" y="52" text-anchor="middle" class="diagram-title">5. Audit</text>
  <text x="704" y="76" text-anchor="middle" class="diagram-text-muted">Continuous discovery</text>
  <text x="704" y="94" text-anchor="middle" class="diagram-text-muted">&amp; inventory diff</text>
  <text x="704" y="118" text-anchor="middle" class="diagram-text-muted">Verify zero zombies</text>
</svg>
<figcaption class="diagram-caption"><strong>Fig 1.3:</strong> End-to-end API lifecycle governance preventing deprecated endpoints from becoming zombies.</figcaption>
</figure>
</div>

1. **Maintain an API Inventory:**
   - Maintain a living catalog combining CI/CD OpenAPI specs with runtime traffic discovery at the API gateway so no undocumented host, version, or route escapes tracking.
2. **Assign an Owner:**
   - Require explicit owner metadata (engineering team, repository, and on-call contact) for every endpoint before deployment. If nobody owns an endpoint, nobody is accountable for shutting it down.
3. **Set a Sunset Date:**
   - Define a mandatory retirement timeline whenever a replacement version launches. Emit standard `Deprecation` and `Sunset` HTTP headers (<span class="term-tip" tabindex="0" data-tip="RFC 8594 defines standard HTTP response headers (Sunset and Deprecation) so servers can announce the exact date an API endpoint will stop working.">RFC 8594</span>) and notify consumers ahead of the cutoff.
4. **Monitor API Usage:**
   - Track request counts, client versions, and source IPs hitting deprecated versions. Identify which legacy mobile apps or partners still rely on an old route, migrate them, and wait for traffic to reach zero before cutoff while alerting immediately on sudden spikes to dormant routes.
5. **Automate Retirement:**
   - Automate decommissioning in infrastructure-as-code and API gateways: return `410 Gone` (an HTTP status code signaling permanent removal) at the gateway, delete DNS records, tear down containers/VMs, and revoke legacy API keys and database credentials.
6. **Secure Every Environment:**
   - Apply authentication, authorization, and network restrictions (VPN, IP allowlists, and <span class="term-tip" tabindex="0" data-tip="Mutual TLS: encrypted connections where both the client service and the server verify cryptographic certificates before exchanging data.">mutual TLS / mTLS</span>) across staging, QA, and test environments. Never expose test endpoints publicly without controls, never seed non-production databases with live customer personal data, and restrict production database access exclusively to verified active services.
7. **Audit Continuously:**
   - Run scheduled external attack-surface discovery (`subfinder`, `httpx`, and certificate transparency checks) and automated regression security tests so retired endpoints remain permanently disabled and previously patched vulnerabilities cannot reappear.

:::tip
**Quick Defensive Rule:** If a service is no longer owned, documented, or patched, **block its gateway route and sever its database credentials first** instead of waiting for a complete code rewrite before removing exposure.
:::

---

## Session 2: "Identity Under Attack - Advanced Authentication Abuse in Microsoft Entra ID" by Akhshay T P

The second session examined how attackers have shifted away from fragile reverse-proxy cookie phishing toward abusing legitimate OAuth 2.0 grants, token scopes, first-party client families, and device-bound Primary Refresh Tokens (PRTs) inside **Microsoft Entra ID**, and how defenders enforce layered policy and token revocation controls to stop them.

---

### Part 1: First Principles: Microsoft SSO and Why Identity Is the Perimeter

#### 1. What an Identity Provider (IdP) and Single Sign-On (SSO) Do
- **Before SSO:** If an organization ran 20 separate web tools (email, file storage, chat, cloud console, HR portal), every tool had to store and verify its own username and password database.
- **With Single Sign-On (SSO):** All 20 applications outsource login verification to one central authority called an **Identity Provider (IdP)**.
- **Microsoft Entra ID** (formerly known as Azure Active Directory) is Microsoft's cloud IdP. When a user signs into Microsoft 365 or a connected corporate app, their login is processed by Microsoft's <span class="term-tip" tabindex="0" data-tip="Microsoft's Security Token Service (ESTS) at login.microsoftonline.com is the backend authentication engine that verifies user credentials, MFA, and device checks, then issues the session cookies and signed OAuth tokens trusted across Microsoft 365 and enterprise apps.">**Security Token Service (`ESTS`)**</span> at `login.microsoftonline.com`.
- **How connected apps trust ESTS:** Applications such as Exchange Online (email), SharePoint and OneDrive (files), Microsoft Teams (chat), Azure Resource Manager (cloud infrastructure), Intune (device management), and third-party SaaS apps connected through <span class="term-tip" tabindex="0" data-tip="OpenID Connect (OIDC) and Security Assertion Markup Language (SAML) are standard authentication protocols that let external applications trust signed login proofs issued by a central Identity Provider.">**OIDC or SAML**</span> never see the user's password. They simply trust the signed tokens and session proofs issued by `ESTS`.

#### 2. "Phish the IdP, Own the Network"
- <mark>Because every cloud workload and connected SaaS application delegates trust to the Identity Provider, compromising a single Entra ID session bypasses traditional network boundaries entirely.</mark>
- An attacker who captures valid Entra ID authentication proofs does not need VPN access or firewall exploits to move laterally. Directly from the public internet, they gain access to mail, internal files, Teams chats, cloud infrastructure, and federated enterprise apps within the permissions of that compromised identity.

---

### Part 2: Why Cookie Phishing (AiTM / Evilginx) Hit Hard Limits

#### 1. How Adversary-in-the-Middle (AiTM) Cookie Phishing Works
- **Mechanism:** Frameworks such as **Evilginx** run a reverse proxy on an attacker-owned lookalike domain (for example, `login.attacker-domain.com`) that sits between the victim's browser and `login.microsoftonline.com`.
- **How phishlets work:** A **phishlet** is the configuration template telling Evilginx which URLs, HTML elements, and HTTP headers to rewrite in real time as traffic passes through.
- **What it steals:** As the victim types their password and approves basic MFA (such as an SMS code or push notification) on the fake domain, Evilginx forwards everything to Microsoft, captures the resulting session cookies (<span class="term-tip" tabindex="0" data-tip="Entra Security Token Service browser cookies: ESTSAUTH maintains an active browser sign-in session, while ESTSAUTHPERSISTENT persists the session across browser restarts.">`ESTSAUTH` and `ESTSAUTHPERSISTENT`</span>), and replays those cookies inside the attacker's browser.

#### 2. Why Cookie Phishing Is Failing Against Hardened Tenants
Cookie phishing had a strong run, yet three technical barriers have turned it into a fragile and noisy attack path:

1. **Heavy, fragile infrastructure:**
   - Attackers must maintain proxy servers, DNS records, SSL/TLS certificates, domain reputation, and custom phishlets.
   - Whenever Microsoft updates frontend JavaScript, form fields, or authentication routes, phishlets break mid-campaign.
2. **Origin binding is the kill shot (multiple cryptographic layers):**
   - **FIDO2 / WebAuthn / Passkeys:** Modern hardware security keys and platform passkeys verify the browser's genuine domain (<span class="term-tip" tabindex="0" data-tip="Relying Party ID: the exact domain name (such as login.microsoftonline.com) checked by the browser and FIDO2 authenticator before signing an authentication challenge.">`RP ID = login.microsoftonline.com`</span>) inside the hardware and browser stack. When the victim lands on `login.attacker-domain.com`, the domain mismatch causes the authenticator to refuse signing a valid proof for Microsoft.
   - **Certificate-Based Authentication (CBA) and Device/Token Binding:** Client certificates over mutual TLS and hardware-bound <span class="term-tip" tabindex="0" data-tip="Proof-of-Possession requires the sender of a request to prove it controls a private cryptographic key bound to the session, rather than relying only on a copyable bearer cookie.">proof-of-possession</span> checks tie authentication to the genuine TLS channel and legitimate device rather than portable bearer cookies.
3. **The proxy itself gives it away:**
   - Microsoft's sign-in pages run client-side detection scripts and check <span class="term-tip" tabindex="0" data-tip="TLS/JA3 fingerprinting inspects the cryptographic parameters of a client's TLS handshake to distinguish genuine browsers from reverse proxies or automation scripts.">TLS fingerprints</span>, proxy IP reputation, HTTP header rewrites, and host mismatches. Reverse-proxy traffic frequently reveals itself before usable cookies are ever issued.

<div class="diagram-container">
<figure>
<svg class="diagram-svg" viewBox="0 0 780 220" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="eArrow" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1.5 L 8 5 L 0 8.5 z" fill="#4a5568" />
    </marker>
    <marker id="eArrowRed" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1.5 L 8 5 L 0 8.5 z" fill="#e53e3e" />
    </marker>
  </defs>

  <!-- Top Flow: AiTM Cookie Phishing -->
  <rect x="15" y="15" width="750" height="88" rx="8" fill="#fff5f5" stroke="#feb2b2" stroke-width="1.5" />
  <text x="30" y="36" class="diagram-title" fill="#c53030">Legacy Path: AiTM Reverse Proxy (Cookie Phishing)</text>

  <rect x="30" y="48" width="170" height="42" rx="6" fill="#ffffff" stroke="#e2e8f0" />
  <text x="115" y="67" text-anchor="middle" class="diagram-text">Victim Browser</text>
  <text x="115" y="82" text-anchor="middle" class="diagram-text-muted">Visits evil-login.com</text>

  <line x1="200" y1="69" x2="232" y2="69" stroke="#e53e3e" stroke-width="1.6" marker-end="url(#eArrowRed)" />

  <rect x="240" y="48" width="180" height="42" rx="6" fill="#ffffff" stroke="#feb2b2" />
  <text x="330" y="67" text-anchor="middle" class="diagram-text">Evilginx Reverse Proxy</text>
  <text x="330" y="82" text-anchor="middle" class="diagram-text-muted">Domain / TLS mismatch</text>

  <line x1="420" y1="69" x2="452" y2="69" stroke="#e53e3e" stroke-width="1.6" marker-end="url(#eArrowRed)" />

  <rect x="460" y="48" width="290" height="42" rx="6" fill="#fed7d7" stroke="#e53e3e" />
  <text x="605" y="67" text-anchor="middle" font-family="sans-serif" font-size="11" font-weight="bold" fill="#9b2c2c">BLOCKED BY ORIGIN BINDING</text>
  <text x="605" y="82" text-anchor="middle" class="diagram-text-muted">FIDO2 / CBA fails + Proxy telemetry flagged</text>

  <!-- Bottom Flow: Token-Based Phishing -->
  <rect x="15" y="118" width="750" height="88" rx="8" fill="#ebf8ff" stroke="#bee3f8" stroke-width="1.5" />
  <text x="30" y="139" class="diagram-title" fill="#2b6cb0">Modern Shift: Token-Based Phishing (Device Code / ConsentFix)</text>

  <rect x="30" y="151" width="170" height="42" rx="6" fill="#ffffff" stroke="#bee3f8" />
  <text x="115" y="170" text-anchor="middle" class="diagram-text">Victim Browser</text>
  <text x="115" y="185" text-anchor="middle" class="diagram-text-muted">Real microsoft.com URL</text>

  <line x1="200" y1="172" x2="232" y2="172" stroke="#4a5568" stroke-width="1.6" marker-end="url(#eArrow)" />

  <rect x="240" y="151" width="220" height="42" rx="6" fill="#ffffff" stroke="#3182ce" />
  <text x="350" y="170" text-anchor="middle" class="diagram-text">Genuine Entra ID (ESTS)</text>
  <text x="350" y="185" text-anchor="middle" class="diagram-text-muted">FIDO2 / Passkey succeeds natively</text>

  <line x1="460" y1="172" x2="492" y2="172" stroke="#4a5568" stroke-width="1.6" marker-end="url(#eArrow)" />

  <rect x="500" y="151" width="250" height="42" rx="6" fill="#feebc8" stroke="#dd6b20" />
  <text x="625" y="170" text-anchor="middle" font-family="sans-serif" font-size="11" font-weight="bold" fill="#9c4221">OAuth Tokens Captured</text>
  <text x="625" y="185" text-anchor="middle" class="diagram-text-muted">Access + Refresh Token (No proxy needed)</text>
</svg>
<figcaption class="diagram-caption"><strong>Fig 2.1:</strong> Why AiTM reverse-proxy cookie phishing fails under origin binding, driving attackers toward native OAuth token-based flows.</figcaption>
</figure>
</div>

---

### Part 3: Skipping Cookies: Moving to Token-Based Authentication

To bypass proxy detection and origin binding, attackers skip capturing browser cookies (`ESTSAUTH`) during initial access and target **OAuth 2.0 tokens** minted directly on Microsoft's real sign-in domain.

#### 1. The Four Core OAuth Primitives
Before looking at token attacks, understand the four pieces inside every OAuth 2.0 flow:

1. **Access Token (<span class="term-tip" tabindex="0" data-tip="JSON Web Token: a digitally signed, compact text token carrying JSON key-value statements (called claims) about the user, target API, and permitted actions.">JWT</span>):**
   - A short-lived signed token (typically valid for 60 to 90 minutes unless revoked earlier) sent inside HTTP `Authorization: Bearer <token>` headers to read or write data through an API.
2. **Refresh Token:**
   - A longer-lived secret issued alongside an Access Token (when the `offline_access` scope is requested) so a client can quietly ask Entra ID for fresh Access Tokens after the current one expires, without asking the user to sign in again.
3. **Resource (`aud` or Audience):**
   - <mark>**Resource defines the boundary.**</mark> Every Access Token states which exact backend API is allowed to accept it, stored inside the `aud` (Audience) claim. For example, a token issued for Microsoft Graph (`https://graph.microsoft.com`, Microsoft's unified API for reading mail, files, Teams, and directory users) cannot be replayed directly against Azure Resource Manager (`https://management.azure.com`).
4. **Scope (`scp`):**
   - <mark>**Scope defines what you can do inside that boundary.**</mark> Inside the selected Resource, scopes specify exact permitted actions, such as `User.Read` (read user profile), `Mail.ReadWrite` (read and modify emails), `Files.Read.All` (read files), or `Directory.Read.All` (read directory structure).

#### 2. Entra Scopes vs. App Scopes
Microsoft Entra ID separates platform-wide resource scopes from application-specific scopes and app roles:

| Category | What It Governs | Token Claim and Example | Control Boundary |
|---|---|---|---|
| **Entra / Microsoft Resource Scopes** | Delegated permissions inside Microsoft's own directory, Graph, and M365 APIs | `scp` claim (for example, `User.Read`, `Mail.Read`, `Directory.Read.All`) | Bounded by **both** the consented scope and what the signed-in user is allowed to access |
| **App Scopes (Custom Delegated Scopes)** | Fine-grained permissions exposed by a specific enterprise or custom application | `scp` claim on a custom app URI (for example, `api://<app-id>/Records.Read`) | Bounded strictly inside that specific application's API endpoints |
| **Application Permissions (App Roles)** | Non-interactive daemon or background service permissions with no human user signed in | `roles` claim issued via client credentials (`Mail.Read` app-only) | Tenant-wide or resource-wide access across all users, always requiring Admin consent |

---

### Part 4: FOCI (Family of Client IDs)

Every registered application in Entra ID has a unique identifier called a **Client ID**. Microsoft divides applications into **first-party** apps (built and trusted by Microsoft itself, such as Microsoft Office, Teams, Edge, and Azure CLI) and **third-party** apps (external vendor or custom apps). When an attacker obtains a Refresh Token for a single Microsoft app, **FOCI** lets them pivot across other Microsoft services:

- **What FOCI is:** <mark>**Family of Client IDs (FOCI)** is a Microsoft Entra ID trust grouping in which multiple first-party Microsoft client applications share the same Refresh Token family (`FamilyId`).</mark>
- **Why Microsoft built it:** So a user who signs into one Microsoft app (such as Outlook or Word) does not have to repeat interactive sign-in and MFA prompts inside other Microsoft first-party apps (such as Teams or OneDrive).
- **How attackers abuse it step by step:**
  1. The attacker obtains a Refresh Token issued for one FOCI-member client ID (such as `Microsoft Office` or `Azure CLI`), even if the initial Access Token only covered a narrow Resource.
  2. The attacker sends that exact Refresh Token back to Entra ID's `/oauth2/v2.0/token` endpoint while specifying a **different FOCI-member `client_id`** and requesting a **different `scope` or `resource`** (such as Exchange mail, Teams messages, SharePoint files, or Microsoft Graph directory data).
  3. Because both apps belong to the same family, Entra ID issues new Access Tokens for those additional Microsoft services in the background without prompting the user or triggering a new interactive MFA check.

---

### Part 5: Device Code Phishing, GraphSpy, and the 15-Minute Clock Problem

#### 1. Device Code Phishing (Abusing Input-Constrained Flows)
- **Why the Device Authorization Grant (<span class="term-tip" tabindex="0" data-tip="RFC 8628 is the OAuth 2.0 Device Authorization Grant standard designed so devices without keyboards or browsers can ask users to sign in from another device.">RFC 8628</span>) exists:**
  - Some devices have **input constraints**, such as Smart TVs, conference room hardware, printers, and command-line tools that lack a keyboard or full web browser.
  - To sign in on a Smart TV, the TV requests two codes from Entra ID (`/oauth2/v2.0/devicecode`): a secret `device_code` (kept by the TV) and a short `user_code` (displayed on the TV screen). The user opens `https://microsoft.com/devicelogin` on a phone or laptop, types the `user_code`, signs in, and finishes MFA. Meanwhile, the TV polls Entra ID's `/oauth2/v2.0/token` endpoint until login succeeds and tokens arrive.
- **Why attackers abuse it to defeat FIDO2:**
  - The victim enters the code and signs in directly on Microsoft's real origin (`microsoft.com/devicelogin` and `login.microsoftonline.com`).
  - Because there is no fake reverse-proxy domain, **FIDO2 passkeys and hardware security keys pass cleanly**. Once the victim enters the attacker's `user_code` and finishes MFA, Entra ID sends valid Access and Refresh Tokens directly to the attacker's polling script.

#### 2. GraphSpy
- **What GraphSpy is:** An open-source post-exploitation and token-operations tool (`RedByte1337/GraphSpy`) built for Microsoft Entra ID and Microsoft Graph assessments.
- **What it automates:**
  - Generates and polls Device Code requests for selected first-party Microsoft client IDs.
  - Stores captured Access and Refresh Tokens and executes **FOCI token refreshes** to pivot across Microsoft services (Exchange, OneDrive/SharePoint, Teams, and Entra Directory).
  - Provides a clean web dashboard to browse emails, files, and directory details using the captured tokens.

#### 3. Dynamic Device Code Phishing: Solving the 15-Minute Clock Problem
- **The 15-minute clock problem:**
  - When Entra ID issues a `user_code` through `/devicecode`, it expires after **15 minutes** (`expires_in: 900` seconds).
  - In traditional static phishing campaigns where an attacker pre-generates codes and emails them to employees, any target who opens the email 20 minutes later gets an expired code.
- **How Dynamic Device Code Phishing solves it:**
  - Instead of pre-generating the code when sending the email, the phishing message links to an attacker landing page.
  - Only **at the exact moment the victim clicks the link and opens the page**, the backend calls `/oauth2/v2.0/devicecode` on demand, shows the brand-new `user_code` to the victim (often alongside a copy button and link to `https://microsoft.com/devicelogin`), and begins polling `/token` live.
  - The 15-minute timer begins only while the target is actively looking at the prompt, removing the expiry bottleneck.

---

### Part 6: ConsentFix: AuthCode Phishing via BitB-Style Deception

Even when an organization disables Device Code Flow, attackers target the standard **OAuth 2.0 Authorization Code Flow** (the normal browser login handshake where Entra ID sends back a short-lived `code` in the redirect URL) using **ConsentFix**, disclosed by Push Security in December 2025 and often paired with **Browser-in-the-Browser (BitB)** or ClickFix-style verification deception:

#### 1. Core Mechanism (Stealing the Authorization Code)
- Traditional **BitB** draws a fake browser popup window inside a web page to trick users into typing passwords, which FIDO2 origin binding still blocks.
- **ConsentFix** avoids stealing passwords or cookies. Instead, it presents a deceptive verification modal (such as a fake security check or BitB-framed login prompt) that sends the victim into a **100% genuine Entra ID OAuth Authorization Code request** for a trusted first-party Microsoft client ID (commonly the **Azure CLI**) configured with a **`http://localhost`** redirect URI.

#### 2. Step-by-Step Execution Flow
1. **Deceptive verification lure:** The user lands on a malicious or compromised site showing a fake verification prompt asking them to confirm their corporate identity.
2. **Real Microsoft login on real origin:** Clicking the prompt opens `login.microsoftonline.com`. Because a trusted first-party Microsoft client ID is requested, no suspicious third-party app consent warning appears, and the victim completes MFA or passkey checks normally.
3. **Redirect to `localhost`:** Once login succeeds, Entra ID redirects the browser to `http://localhost:<port>/?code=<authorization_code>&session_state=...`.
4. **Local connection error exposes the code in the URL bar:** Because no local web server is running on that port on the victim's machine, the browser displays a connection-refused page, while leaving the genuine **OAuth authorization code (`code=`)** sitting in the browser's address bar.
5. **Coerced copy and paste:** The fake verification prompt instructs the user to copy the URL (or drag it) from their address bar and paste it into the verification box on the attacker's page.
6. **Code redemption:** The attacker extracts the `code` value and exchanges it at Entra ID's `/token` endpoint for valid Access and Refresh Tokens, bypassing passwords, MFA, passkeys, and AiTM reverse-proxy checks at the same time.

---

### Part 7: Session Takeover Using a PRT Token Without the ESTS Cookie (`ngcmfa` and Rogue Device Registration)

Once an attacker acquires initial OAuth tokens (for example, through Device Code phishing or ConsentFix), they still do not hold the victim's browser session cookie (`ESTSAUTH` or `ESTSAUTHPERSISTENT`), and they may face Conditional Access rules requiring a registered device or fresh strong MFA. To achieve full session takeover and persistent access **without ever stealing an ESTS cookie**, attackers abuse the **Primary Refresh Token (PRT)** path:

#### 1. What a Primary Refresh Token (PRT) Is
- A **PRT** is a long-lived, device-bound cryptographic token issued by Microsoft Entra ID when a Windows, macOS, iOS, or Android device joins or registers with the tenant.
- Unlike a plain browser cookie (`ESTSAUTH`), a PRT is paired with a cryptographic **PRT session key** tied to a registered device certificate inside Entra ID. Operating system account managers use the PRT and its session key to request new application tokens and browser SSO sessions silently.

#### 2. Why Signing With the PRT Key and `ngcmfa` Matters (Step by Step)
1. **Acquire an initial token capable of device registration:**
   - Using an initial phished token (or a FOCI-exchanged token targeting device registration), the attacker connects to Microsoft Entra ID's <span class="term-tip" tabindex="0" data-tip="Device Registration Service (DRS): the Entra ID service responsible for enrolling devices into an organization's directory and issuing device certificates.">**Device Registration Service (DRS)**</span>.
2. **Register a rogue device on the tenant:**
   - By default, many Entra ID tenants allow regular users to register personal devices.
   - Using tools such as **`roadtx`** (ROADtools Token eXchange), the attacker generates a device key pair and certificate locally and registers a **rogue device** object inside the victim organization's Entra ID directory.
3. **Obtain the PRT and decrypt its session key:**
   - Authenticating with the registered rogue device identity and the user's refresh token causes Entra ID to issue a **PRT** encrypted to the rogue device's key, allowing the attacker to recover the **PRT session key**.
4. **Sign assertions with the PRT key and `ngcmfa`:**
   - The attacker uses the **PRT session key** to cryptographically sign JWT assertions (sent via the `x-ms-RefreshTokenCredential` request flow) to obtain fresh API tokens and interactive browser SSO sessions directly from `login.microsoftonline.com`, **achieving full web and API session takeover without possessing the victim's original `ESTSAUTH` cookie**.
   - Obtaining or enriching the PRT with the <span class="term-tip" tabindex="0" data-tip="Next Generation Credentials MFA: an Authentication Methods Reference (amr) token claim proving strong hardware-backed or Windows Hello for Business MFA was satisfied.">**`ngcmfa`**</span> (*Next Generation Credentials MFA*) claim is critical because it signals strong, modern MFA satisfaction (equivalent to **Windows Hello for Business**, Microsoft's hardware-backed key/biometric login system).
   - With an `ngcmfa`-backed PRT, an attacker can satisfy strict MFA Conditional Access policies and even enroll persistent passwordless credentials (such as a new **Windows Hello for Business** key or **FIDO2** security key) on the compromised account.
5. **Why password resets fail to stop it:**
   - Resetting the user's password does **not** remove the registered rogue device object or immediately break PRT-backed persistence. Responders must explicitly **disable or delete the rogue device in Entra ID**, remove unauthorized MFA or FIDO2 methods, and **revoke all active refresh tokens**.

<div class="diagram-container">
<figure>
<svg class="diagram-svg" viewBox="0 0 780 185" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="prtArrow" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1.5 L 8 5 L 0 8.5 z" fill="#2b6cb0" />
    </marker>
  </defs>

  <rect x="15" y="20" width="165" height="140" rx="8" fill="#ebf8ff" stroke="#3182ce" stroke-width="1.6" />
  <text x="97" y="47" text-anchor="middle" class="diagram-title">1. Phished Token</text>
  <text x="97" y="72" text-anchor="middle" class="diagram-text-muted">Device Code or</text>
  <text x="97" y="88" text-anchor="middle" class="diagram-text-muted">ConsentFix token</text>
  <text x="97" y="114" text-anchor="middle" class="diagram-text-muted">(No ESTS cookie</text>
  <text x="97" y="130" text-anchor="middle" class="diagram-text-muted">required)</text>

  <line x1="180" y1="90" x2="205" y2="90" stroke="#2b6cb0" stroke-width="1.6" marker-end="url(#prtArrow)" />

  <rect x="210" y="20" width="165" height="140" rx="8" fill="#feebc8" stroke="#dd6b20" stroke-width="1.6" />
  <text x="292" y="47" text-anchor="middle" class="diagram-title">2. Rogue Device</text>
  <text x="292" y="72" text-anchor="middle" class="diagram-text-muted">Register new device</text>
  <text x="292" y="88" text-anchor="middle" class="diagram-text-muted">via DRS (roadtx)</text>
  <text x="292" y="114" text-anchor="middle" class="diagram-text-muted">Generates device key</text>
  <text x="292" y="130" text-anchor="middle" class="diagram-text-muted">&amp; tenant device ID</text>

  <line x1="375" y1="90" x2="400" y2="90" stroke="#2b6cb0" stroke-width="1.6" marker-end="url(#prtArrow)" />

  <rect x="405" y="20" width="165" height="140" rx="8" fill="#feebc8" stroke="#dd6b20" stroke-width="1.6" />
  <text x="487" y="47" text-anchor="middle" class="diagram-title">3. PRT + ngcmfa</text>
  <text x="487" y="72" text-anchor="middle" class="diagram-text-muted">Acquire PRT &amp;</text>
  <text x="487" y="88" text-anchor="middle" class="diagram-text-muted">session key</text>
  <text x="487" y="114" text-anchor="middle" class="diagram-text-muted">Sign assertions with</text>
  <text x="487" y="130" text-anchor="middle" class="diagram-text-muted">ngcmfa AMR claim</text>

  <line x1="570" y1="90" x2="595" y2="90" stroke="#2b6cb0" stroke-width="1.6" marker-end="url(#prtArrow)" />

  <rect x="600" y="20" width="165" height="140" rx="8" fill="#fff5f5" stroke="#e53e3e" stroke-width="1.6" />
  <text x="682" y="47" text-anchor="middle" class="diagram-title" fill="#c53030">4. Takeover</text>
  <text x="682" y="72" text-anchor="middle" class="diagram-text-muted">Mint browser SSO</text>
  <text x="682" y="88" text-anchor="middle" class="diagram-text-muted">&amp; app tokens</text>
  <text x="682" y="114" text-anchor="middle" class="diagram-text-muted">Enroll WHfB / FIDO2</text>
  <text x="682" y="130" text-anchor="middle" class="diagram-text-muted">for persistence</text>
</svg>
<figcaption class="diagram-caption"><strong>Fig 2.2:</strong> Achieving full Microsoft Entra ID session takeover and persistence via rogue device registration, signed PRT session keys, and the <code>ngcmfa</code> claim without stealing an ESTS cookie.</figcaption>
</figure>
</div>

---

### Part 8: Defense Side: CAP, CAE, and SIF

Defending Microsoft Entra ID against AiTM proxies, OAuth token phishing, FOCI abuse, and rogue-device PRT persistence requires layering three core controls: **CAP**, **CAE**, and **SIF**.

#### 1. CAP: Conditional Access Policies (Admission Control)
**Conditional Access Policies (CAP)** evaluate identity, device, authentication flow, and risk signals *before* Entra ID issues any token:
- **Block Device Code Flow:** Configure the `Authentication Flows` condition to block **Device code flow** tenant-wide, allowing narrow exceptions only for documented hardware or conference-room devices.
- **Enforce Phishing-Resistant MFA:** Require `Phishing-resistant MFA` authentication strength (FIDO2 keys, Windows Hello for Business, or Certificate-Based Authentication) to stop AiTM reverse proxies.
- **Require Compliant or Hybrid-Joined Devices:** Require managed device compliance for sensitive apps and restrict Entra ID **Device Registration** permissions so regular users cannot register rogue devices from unmanaged machines.
- **Restrict First-Party CLI and Admin Clients:** Limit access for high-risk native clients (such as Azure CLI and PowerShell) by user group, trusted network location, or compliant device state to contain ConsentFix and FOCI pivoting.

#### 2. CAE: Continuous Access Evaluation (Event-Driven Revocation)
- **What problem CAE solves:** Without CAE, a stolen Access Token remains valid until it naturally expires (typically 60 to 90 minutes) even after an administrator disables the account.
- **How CAE works:** <mark>CAE creates a near real-time revocation channel between Entra ID and supported resource providers (Exchange Online, SharePoint Online, Teams, and Microsoft Graph).</mark>
- **Events that trigger instant token rejection:**
  - User account disabled or deleted.
  - Password changed or reset.
  - Refresh tokens explicitly revoked by an administrator.
  - High user risk flagged by Entra ID Protection.
  - **Strict Location Enforcement:** Token usage originating outside approved corporate IP ranges is rejected immediately rather than waiting for token expiry.

#### 3. SIF: Sign-In Frequency (Time-Driven Session Boundary)
- **What SIF does:** **Sign-In Frequency (SIF)** is a Conditional Access session control setting the maximum duration a session or Refresh Token stays valid before forcing fresh interactive re-authentication (for example, every few hours or per session for sensitive apps).
- **Why SIF limits silent FOCI and refresh-token longevity:**
  - Once the SIF timer expires, Entra ID rejects background non-interactive refresh requests across shared **FOCI** refresh tokens (logging error `70043`), forcing a fresh interactive authentication check against active Conditional Access rules.

| Control | Full Name | Enforcement Timing | Primary Threats Mitigated |
|---|---|---|---|
| **CAP** | Conditional Access Policy | **At token issuance** (Sign-in evaluation) | AiTM cookie phishing (via FIDO2), Device Code phishing (block flow), Rogue device bypass (require compliant device) |
| **CAE** | Continuous Access Evaluation | **During active token lifetime** (Event-driven) | Replay of stolen Access Tokens after account disable, password reset, risk spike, or off-network IP movement |
| **SIF** | Sign-In Frequency | **At fixed time intervals** (Time-driven) | Long-lived Refresh Token persistence, silent FOCI token chaining, and indefinite session reuse |

:::tip
**Operational Incident Response Rule:** When responding to a token-based or Device Code compromise in Entra ID, always execute three steps together: **(1)** revoke all user refresh tokens, **(2)** audit and delete any newly registered **rogue devices**, and **(3)** remove unauthorized MFA, Windows Hello, or FIDO2 methods before re-enabling access.
:::

---

## References and Further Reading

### Session 1: Zombie APIs

#### Zombie API Incidents
- **Optus (Australia, 2022):** [Federal Court and ACMA Proceeding Document (VID429/2024)](https://ismg-cdn.nyc3.cdn.digitaloceanspaces.com/asset_files/external/pvid42920242300547.pdf)
- **Angel One (India, 2023):** [NSE Member Committee Order Reference](https://enit.nseindia.com/MemDirWeb/viewPdf?fileName=McOrder_12798_29052026.pdf&financialYear=2026-2027)
- **JustDial (India, 2019 and 2021):** [APISecurity.io Issue 144: JustDial API Vulnerability Re-emerges](https://apisecurity.io/issue-144-justdial-api-vulnerability-re-emerges-api-key-checker-stateoauth/)
- **Tech in Asia (Singapore, 2024):**
  - [Joint Advisory on Data Protection Risks Arising from Insecure APIs (PDPC and CSA)](https://isomer-user-content.by.gov.sg/36/aca65678-035a-4fdc-bab2-384aaa589e2a/Joint%20Advisory%20on%20Data%20Protection%20Risks%20Arising%20from%20Insecure%20APIs%20by%20PDPC%20and%20CSA.pdf)
  - [Kennedys Law: API-Related Data Breaches in the Singapore Data Protection Landscape](https://www.kennedyslaw.com/en/thought-leadership/article/2025/api-related-data-breaches-inthe-singapore-data-protection-landscape-apac/)
- **Starbucks (2019):** [Test SOAP Service Blind SQL Injection to RCE (Report #592400)](https://academy.cyart.io/intel/reports/592400-starbucks-test-soap-service-blind-sql-injection-rce)
- **PINC Interactive (Singapore, 2019-2020):** [PDPC Commission Decision: PINC Interactive Pte. Ltd.](https://www.pdpc.gov.sg/-/media/files/pdpc/pdf-files/commissions-decisions/decision---pincinteractive-pte-ltd---04022022.pdf)

#### Disclosed HackerOne Reports
- **Bykea (2025):** [IDOR on in-app hardcoded zombie endpoint (#3085742)](https://hackerone.com/reports/3085742)
- **Vimeo (2016):** [Legacy API exposes private video titles (#111386)](https://hackerone.com/reports/111386)
- **Khan Academy (2024-2025):** [XSS using the legacy Graphie-to-PNG API (#2846011)](https://hackerone.com/reports/2846011)
- **Shopify (2015):** [Apps can access the 'channels' beta API (#98499)](https://hackerone.com/reports/98499)
- **HackerOne:** [Banned user still has access to their deleted account via HackerOne's API using their API key (#1577940)](https://hackerone.com/reports/1577940)
- **HackerOne:** [The /reports/:id.json endpoint discloses potentially sensitive user attributes when reporter summary is present (#3000510)](https://hackerone.com/reports/3000510)

#### API Security Study Material
- **OWASP API Security Top 10:** [API9:2023 Improper Inventory Management](https://api-security.owasp.org/editions/2023/en/0xa9-improper-inventory-management/)
- **OWASP Web Security Testing Guide:** [WSTG-APIT-01 Testing API Reconnaissance](https://wstg.owasp.org/wstg/latest/4-Web_Application_Security_Testing/16-API_Testing/16.1-API_Reconnaissance.html)
- **Indusface Learning Guide:** [Zombie APIs: Risks, Detection, and Prevention](https://www.indusface.com/learning/zombie-apis-risks-detection-prevention/)

---

### Session 2: Microsoft Entra ID Authentication Abuse

- **Push Security (ConsentFix):** [ConsentFix: Browser-native ClickFix hijacks OAuth grants](https://pushsecurity.com/blog/consentfix-browser-native-clickfix-hijacks-oauth-grants)
- **GraphSpy (GitHub):** [RedByte1337/GraphSpy: OAuth Token and Microsoft Graph Post-Exploitation Tool](https://github.com/RedByte1337/GraphSpy)
- **Dirk-jan Mollema (PRT and ngcmfa Research):**
  - [Phishing for Primary Refresh Tokens and Windows Hello keys](https://dirkjanm.io/phishing-for-primary-refresh-tokens-and-windows-hello-keys/)
  - [ROADtools Token eXchange (roadtx) Wiki](https://github.com/dirkjanm/ROADtools/wiki/ROADtools-Token-eXchange-%28roadtx%29)
- **Microsoft Learn (Defense Controls):**
  - [Authentication flows as a condition in Conditional Access policy](https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-authentication-flows)
  - [Continuous access evaluation in Microsoft Entra](https://learn.microsoft.com/entra/identity/conditional-access/concept-continuous-access-evaluation)
  - [Plan your Microsoft Entra Conditional Access deployment](https://learn.microsoft.com/entra/identity/conditional-access/plan-conditional-access)
