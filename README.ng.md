# LADS — Lightweight Attack Defense System

> **Wetin e be:** Lightweight Attack Defense System (LADS), a free open-source protection system for small and medium Linux servers. E dey help block DDoS/CC traffic, bad scans, password-guessing attempts, and plenty automated requests.

## Language versions
- [简体中文（主文档）](README.md) · [English](README.en.md) · [Nigerian Pidgin](README.ng.md)

## 1. Wetin be LADS?

LADS na protection layer wey dey run on **OpenResty (Nginx + Lua)**. E no depend on any cloud security company or paid SaaS service. If your Linux server fit run OpenResty, you fit put LADS in front of your website or application.

E dey help with three common problems:

| Threat | Wetin e mean |
|---|---|
| DDoS / CC traffic | Plenty automated requests fit overload website make people no fit open am. |
| Bad scanning / brute force | Scripts dey test ports, login pages, or passwords again and again to find way enter server. |
| Crawlers / bot traffic | Automated programs dey request pages too much and chop bandwidth plus CPU. |

LADS dey check incoming traffic for the application entrance before e forward allowed requests go your backend. Normal browser fit complete JavaScript challenge and collect signed cookie.

## 2. The kind attacks wey e dey help handle

| Threat | Wetin attackers dey do | How LADS dey respond |
|---|---|---|
| SYN Flood | Plenty unfinished TCP handshakes dey use up connection resources. | Kernel tuning and firewall limits for half-open connections. Check `conf/nginx.conf.tpl`. |
| UDP / ICMP flood | Plenty unwanted packets dey target server ports. | Firewall filtering and L4 connection controls. |
| HTTP flood / application DDoS | Too many requests dey use up CPU or application capacity. | Global circuit breaker; when limit pass, unsigned requests dey rejected for 30 seconds. |
| Slow attacks, like Slowloris | Slow request headers dey hold connections for long time. | Connection timeouts and connection limits. |
| One-IP abuse / brute force | One IP dey send too many requests or dey guess passwords. | Per-IP rate limit and temporary blocking. |
| Bots / headless traffic | Automated clients no get normal browser behavior or valid cookie. | JavaScript Proof-of-Work challenge, then signed cookie. |
| Too many requests to one URL / CC | One URL dey receive too much traffic. | URL-level counting and circuit breaker. |

**Important limitation:** LADS focus mainly on network, transport, and application traffic attacks like DDoS, CC, brute force, and automated crawling. One server no fit absorb very huge bandwidth attack, like tens of Gbps. For that kind attack, use upstream DDoS protection or CDN. SQL injection, XSS, and other bugs inside application code need secure coding and proper WAF too. Traffic protection alone no go repair bad application code.

## 3. How e dey work

Every request wey enter server go pass these checks:

```text
Incoming request
  |
  +-- 1. Check blacklist
  |       If IP dey list -> Reject (YISIDDOS response)
  |
  +-- 2. Valid signed cookie dey?
  |       Yes -> Allow
  |
  +-- 3. Check rate limit for the IP
  |       If e pass limit -> Reject and block am for some time
  |
  +-- 4. Check total traffic for the server
  |       If circuit breaker start -> Reject unsigned requests for 30 seconds
  |
  +-- 5. Browser never verify before
          Show JavaScript challenge
          Browser solve am -> get signed cookie -> later requests fit pass
```

The main ideas:

1. **HMAC signed cookie:** Server use private secret key sign a verification cookie for browser. If the signature correct, browser fit pass the verification stage. If no valid cookie dey, LADS go check am.
2. **Global circuit breaker:** LADS dey watch request rate with five limits: 150 requests in 0.5 second, 200 in 1 second, 250 in 1.5 seconds, 300 in 2 seconds, or 1,000 in 3 seconds. If any limit pass, unsigned requests dey rejected for 30 seconds.
3. **Stateless verification:** LADS no dey keep user account database or server-side session for this verification. E dey use the cookie signature to check browser, so e need less state and session no dey disappear because server restart.
4. **JavaScript Proof-of-Work:** Browser go do small calculation before e collect signed cookie. Normal browser fit do am, but simple scripts go get extra work.

The protection logic dey written in Lua inside OpenResty. E dey sit in front of your application, so your main website code no need change.

## 4. Install method A: From source code

Use this method if you wan clone the GitHub repository and follow updates.

### Wetin you need

- Linux server (CentOS, Ubuntu, Debian, TencentOS, or compatible system).
- Root or `sudo` permission.
- Internet connection to install dependencies.
- Git installed. If Git never dey, install with `yum install -y git` or `apt install -y git`.

### Step 1 — Clone the project

```bash
git clone https://github.com/liuzhiyo950/ddos-guard.git
cd ddos-guard
```

### Step 2 — Run deployment

```bash
sudo bash deploy.sh <backend-host> <backend-port>
```

The backend host and port na the address of the website or app wey LADS go protect and forward allowed traffic to. If your backend dey listen on port 8080 for the same server:

```bash
sudo bash deploy.sh 127.0.0.1 8080
```

### Step 3 — Open the public port

If your public service dey use port 80, one firewalld example be:

```bash
sudo firewall-cmd --permanent --add-port=80/tcp && sudo firewall-cmd --reload
```

If firewalld no dey installed, configure the firewall wey your Linux system dey use, like iptables. The project documentation say port 80 na the default public port if you no specify another one.

### Step 4 — Check say e work

Open `http://<your-server-ip>/` for browser. First-time visitor fit see short security-check page before e go website. Browser wey already get valid signed cookie fit enter directly.

To update source installation:

```bash
git pull
sudo bash deploy.sh <backend-host> <backend-port>
```

## 5. Install method B: From release package

Use this one if you no wan install Git or clone repository.

1. Download `lads-github-publish.tar.gz` from the project release/package source.
2. Upload am go your Linux server.
3. Extract am and enter the project folder:

```bash
tar -xzf lads-github-publish.tar.gz
cd lads-publish
```

4. Run the same deployment command:

```bash
sudo bash deploy.sh <backend-host> <backend-port>
```

5. Open the needed firewall port, then visit `http://<your-server-ip>/`.

The source and release package suppose deploy the same project; na only how you collect the files different. Before production upgrade, read the release notes and make sure say you get backup.

## 6. Checks after installation

| Wetin to check | How to check am | Wetin you expect |
|---|---|---|
| Verification page | Open your site for browser | First-time browser fit see short verification page. |
| Per-IP limit | Send repeated requests inside controlled test | Too many requests fit get rejected or temporary block. |
| Circuit breaker | Run controlled load test for safe environment | Unsigned requests fit get rejected while breaker dey active. |
| OpenResty service | `systemctl status openresty` | Service show `active (running)`. |
| Logs | `sudo tail -f /var/log/openresty/error.log` | Check errors and system events. |

Run tests only for servers wey belong to you or where you get clear permission. No run stress test against another person's service.

## 7. Configuration limits

The project README point to `conf/nginx.conf.tpl` as the file wey hold protection thresholds. The documented default values be:

| Parameter | Documented value | Meaning |
|---|---:|---|
| Per-IP window | 5 seconds | Time window for counting requests. |
| Per-IP request limit | 50 requests | Maximum requests from one IP inside the window. |
| Global threshold 1 | 150 / 0.5 seconds | Circuit-breaker trigger. |
| Global threshold 2 | 200 / 1 second | Circuit-breaker trigger. |
| Global threshold 3 | 250 / 1.5 seconds | Circuit-breaker trigger. |
| Global threshold 4 | 300 / 2 seconds | Circuit-breaker trigger. |
| Global threshold 5 | 1,000 / 3 seconds | Circuit-breaker trigger. |
| Circuit-breaker time | 30 seconds | How long unsigned requests dey rejected. |
| Signed-cookie lifetime | 24 hours | Documented validity time for browser pass. |

Change limits carefully and test am with real traffic. If limits too strict, real visitors fit suffer.

## 8. Questions people dey ask

**I no get domain name. I fit use LADS with IP address?**  
Yes. The project documentation say you fit access am with server IP.

**My website dey use HTTPS port 443. Wetin I go do?**  
The project documentation describe SSL setup for Nginx/OpenResty. Configure certificate inside `conf/nginx.conf.tpl` for your setup, then run deployment script again.

**My website no dey open after deployment.**  
Check backend host and port, confirm public firewall port open, and read OpenResty error log.

**E fit block normal visitors by mistake?**  
Normal browser suppose pass the JavaScript challenge and get signed cookie. If real users dey get blocked, check the thresholds and allowlist settings.

**E go clash with my existing Nginx?**  
LADS dey use OpenResty, wey na Nginx-based server. If another service don occupy public port like 80, settle that port conflict before deployment.

**LADS fit stop every attack?**  
No. No security system fit promise 100 percent protection. Very large bandwidth attacks need upstream DDoS protection or CDN support.

## 9. Project folder structure

```text
lads-publish/
├── deploy.sh                  # Main deployment script
├── conf/
│   ├── nginx.conf.tpl         # OpenResty configuration template
│   └── site.conf.tpl          # Website and backend proxy template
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

- **License:** MIT. Read [LICENSE](LICENSE) for the full terms.
- **Contribution:** Check [CONTRIBUTING.md](CONTRIBUTING.md).
- **Security report:** Follow [SECURITY.md](SECURITY.md). No publish exploitable vulnerability details in public.

MIT © 2026 LADS Contributors

**Contribution credit listed in the Chinese project README:** Project promotion — Lena.
