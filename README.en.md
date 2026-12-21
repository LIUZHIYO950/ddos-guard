# LADS — Lightweight Attack Defense System

> **Chinese name:** 简洁化中小型服务器攻击防御系统  
> **Abbreviation:** LADS  
> **Purpose:** A free, open-source attack-defense system for small and medium-sized Linux servers. It helps block DDoS/CC traffic, malicious scans, brute-force attempts, and automated abuse.

## Language versions
- [简体中文（主文档）](README.md) · [English](README.en.md) · [Nigerian Pidgin](README.ng.md)

## 1. What is LADS?

LADS is a protection layer built on **OpenResty (Nginx + Lua)**. It does not depend on a cloud security vendor or a paid SaaS service. If your Linux server can run OpenResty, you can deploy LADS in front of your existing website or application.

It is designed to help with three common problems:

| Threat | What it means |
|---|---|
| DDoS / CC traffic | Large volumes of automated requests can overwhelm a website and make it unavailable. |
| Malicious scanning / brute force | Scripts repeatedly probe ports, login pages, or passwords in an attempt to gain access. |
| Crawlers / automated traffic | Bots repeatedly request pages and consume bandwidth and CPU resources. |

LADS checks incoming traffic at the application entry point before forwarding permitted requests to your backend. Legitimate browser users can complete a JavaScript challenge and receive a signed cookie.

## 2. Supported threat categories

| Threat | Typical behavior | LADS mitigation |
|---|---|---|
| SYN Flood | Large numbers of incomplete TCP handshakes consume connection resources. | Kernel tuning and firewall limits on half-open connections. See `conf/nginx.conf.tpl`. |
| UDP / ICMP floods | Large volumes of unwanted packets target server ports. | Firewall filtering and L4 connection controls. |
| HTTP floods / application-layer DDoS | High request rates exhaust CPU or application capacity. | Global circuit breaker; when a threshold is exceeded, unsigned requests are rejected for 30 seconds. |
| Slow attacks (e.g. Slowloris) | Slow request headers keep connections occupied. | Transport timeouts and connection limits. |
| Single-IP abuse / brute force | One IP sends excessive requests or repeatedly tries credentials. | Per-IP rate limiting and temporary blocking. |
| Automated crawlers / headless traffic | Automated clients lack normal browser behavior or a valid cookie. | JavaScript Proof-of-Work challenge followed by a signed cookie. |
| High-rate URL probing / CC | A specific URL receives concentrated traffic. | URL-level counting and circuit breaking. |

**Limitations:** LADS focuses on network-, transport-, and application-layer traffic attacks such as DDoS, CC, brute force, and automated crawling. A single server cannot absorb a very large bandwidth-saturating attack (for example, tens of Gbps). Use an upstream DDoS protection service or CDN for that scenario. SQL injection, XSS, and other application-code vulnerabilities require secure development practices and an appropriate WAF; traffic controls alone do not fix vulnerable application code.

## 3. How it works

Every incoming request passes through the LADS checks in this order:

```text
Incoming request
  |
  +-- 1. Check the blacklist
  |       Listed? -> Reject (YISIDDOS response)
  |
  +-- 2. Is there a valid signed cookie?
  |       Yes -> Allow
  |
  +-- 3. Check the per-IP rate limit
  |       Over limit -> Reject and temporarily block
  |
  +-- 4. Check global traffic thresholds
  |       Circuit breaker triggered -> Reject unsigned requests for 30 seconds
  |
  +-- 5. No verification yet
          Return a JavaScript challenge
          Browser solves it -> receives signed cookie -> later requests can pass
```

Key mechanisms:

1. **HMAC-signed cookie:** The server uses a private secret to sign a browser's verification cookie. Requests with a valid signature can pass the challenge stage; clients without one must be checked.
2. **Global circuit breaker:** LADS monitors request rates using five windows: 150 requests in 0.5 seconds, 200 in 1 second, 250 in 1.5 seconds, 300 in 2 seconds, or 1,000 in 3 seconds. Crossing any threshold triggers a 30-second circuit-breaker period for unsigned requests.
3. **Stateless verification:** LADS does not maintain a user account database or server-side session for this verification. The cookie signature is used to validate the browser, reducing state and avoiding session loss on restart.
4. **JavaScript Proof-of-Work challenge:** A browser performs a small computation before receiving its signed cookie. This adds friction for simple scripts while allowing ordinary browsers to complete the check.

The protection logic is implemented in Lua within OpenResty and is designed to sit in front of your application without requiring changes to the application's business code.

## 4. Deployment method A: Install from source

Use this method if you want to clone the repository and update from GitHub.

### Requirements

- A Linux server (CentOS, Ubuntu, Debian, TencentOS, and compatible distributions).
- Root or `sudo` privileges.
- Internet access to install dependencies.
- Git installed. If needed, install it with `yum install -y git` or `apt install -y git`.

### Step 1 — Clone the repository

```bash
git clone https://github.com/liuzhiyo950/ddos-guard.git
cd ddos-guard
```

### Step 2 — Run the installer

```bash
sudo bash deploy.sh <backend-host> <backend-port>
```

The backend host and port identify the website or application that LADS will protect and forward permitted traffic to. For a backend listening on port 8080 on the same server:

```bash
sudo bash deploy.sh 127.0.0.1 8080
```

### Step 3 — Allow the public port

For a service exposed on port 80, one possible firewalld command is:

```bash
sudo firewall-cmd --permanent --add-port=80/tcp && sudo firewall-cmd --reload
```

If firewalld is not installed, configure the firewall used by your distribution, such as iptables. If no public port is specified, the project documentation states that port 80 is used by default.

### Step 4 — Verify

Open `http://<your-server-ip>/` in a browser. A first-time visitor may briefly see a security-check page before being redirected. A browser that already has a valid signed cookie may go directly to the website.

To update a source installation:

```bash
git pull
sudo bash deploy.sh <backend-host> <backend-port>
```

## 5. Deployment method B: Install from a release package

Use this method if you do not want to install Git or clone the repository.

1. Download `lads-github-publish.tar.gz` from the project's release/package distribution.
2. Upload it to your Linux server.
3. Extract it and enter the project directory:

```bash
tar -xzf lads-github-publish.tar.gz
cd lads-publish
```

4. Run the same installer:

```bash
sudo bash deploy.sh <backend-host> <backend-port>
```

5. Open the required public firewall port and visit `http://<your-server-ip>/`.

The source and release-package methods are intended to deploy the same project; they differ in how the files are obtained. For package-based upgrades, download and extract the newer package, then run the deployment script again. Review release notes before upgrading production systems.

## 6. Post-install checks

| Check | How to check | Expected indication |
|---|---|---|
| Protection page | Visit the site in a browser | A first-time browser may briefly see the verification page. |
| Per-IP rate limit | Send repeated requests in a controlled test | Excessive requests may be rejected or temporarily blocked. |
| Circuit breaker | Run a controlled load test in a safe environment | Requests without a valid signed cookie may be rejected during the breaker period. |
| OpenResty service | `systemctl status openresty` | Service reports `active (running)`. |
| Logs | `sudo tail -f /var/log/openresty/error.log` | Review errors and operational events. |

Only test traffic controls on systems you own or are explicitly authorized to test. Avoid running stress tests against third-party services.

## 7. Configuration parameters

The project README identifies `conf/nginx.conf.tpl` as the location for the protection thresholds. The documented default values are:

| Parameter | Documented value | Meaning |
|---|---:|---|
| Per-IP window | 5 seconds | Rate-counting window. |
| Per-IP request limit | 50 requests | Maximum requests per IP in that window. |
| Global threshold 1 | 150 / 0.5 seconds | Circuit-breaker trigger. |
| Global threshold 2 | 200 / 1 second | Circuit-breaker trigger. |
| Global threshold 3 | 250 / 1.5 seconds | Circuit-breaker trigger. |
| Global threshold 4 | 300 / 2 seconds | Circuit-breaker trigger. |
| Global threshold 5 | 1,000 / 3 seconds | Circuit-breaker trigger. |
| Circuit-breaker duration | 30 seconds | Period during which unsigned requests are rejected. |
| Signed-cookie lifetime | 24 hours | Documented validity period of the browser pass. |

Adjust thresholds carefully and test changes under realistic traffic. Very strict settings can affect legitimate visitors.

## 8. FAQ

**Can I use LADS without a domain name?**  
Yes. The project documentation says it can be accessed by server IP address.

**Can I use HTTPS on port 443?**  
The project documentation describes configuring SSL at the Nginx/OpenResty layer. Configure certificates in `conf/nginx.conf.tpl` according to your deployment, then rerun the deployment script.

**My website stopped opening after deployment. What should I check?**  
Verify the backend host and port, confirm that the public firewall port is open, and inspect the OpenResty error log.

**Could legitimate visitors be blocked?**  
A normal browser should be able to complete the JavaScript challenge and receive a signed cookie. If legitimate users are affected, review the thresholds and allowlist configuration.

**Will LADS conflict with an existing Nginx service?**  
LADS uses OpenResty, an Nginx-based server. If another service already occupies the public port (such as port 80), resolve the port conflict before deployment.

**Can it stop every attack?**  
No security system can guarantee that. Very large bandwidth attacks require upstream DDoS mitigation or CDN support.

## 9. Project structure

```text
lads-publish/
├── deploy.sh                  # Main deployment entry point
├── conf/
│   ├── nginx.conf.tpl         # OpenResty configuration template
│   └── site.conf.tpl          # Site and backend proxy template
├── lua/
│   ├── limit_ip.lua           # Per-IP rate limiting
│   ├── circuit_breaker.lua    # Global circuit breaker
│   ├── challenge.lua          # JavaScript challenge and HMAC cookie
│   └── ...                    # Other protection modules
├── html/
│   └── challenge.html         # Browser verification page
├── README.md                  # Chinese documentation
├── README.en.md               # English documentation
├── README.ng.md               # Nigerian Pidgin documentation
├── PUBLISH_GUIDE.md
├── PUBLISH_GUIDE_DETAILED.md
├── README-deployment.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
└── .github/
```

## 10. License, contribution, and safety

- **License:** MIT. See [LICENSE](LICENSE) for the terms.
- **Contributions:** Read [CONTRIBUTING.md](CONTRIBUTING.md).
- **Security reports:** Follow [SECURITY.md](SECURITY.md). Do not publish exploitable vulnerability details publicly.

MIT © 2026 LADS Contributors

**Contribution credit listed in the Chinese project README:** Project promotion — Lena.
