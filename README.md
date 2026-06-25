Rafint 🔍


fast OSINT + IP reconnaissance automation — search 200+ sites, find IPs, get full intel



Show Image
Show Image

what is this

Rafint automates OSINT reconnaissance. throw an email/phone/name at it, and it:


searches 200+ public sites simultaneously
finds all mentions (social media, breaches, code repos, etc)
extracts public IPs from results
enriches IPs with geolocation + ISP data
scans for open ports (via Nmap)
exports clean JSON/CSV/HTML reports


instead of running 50 manual searches, one command does it all.

features

featurewhat it does🔍 Multi-site searchParallel searches across 200+ sites (Twitter, GitHub, LinkedIn, breach databases, etc)⚡ Fast as hellAsync/concurrent requests — finds results way faster than manual🌐 IP enrichmentAuto-pulls geolocation, ISP, ASN, company data for each IP found🔎 Port scanningNmap integration finds open ports and running services📊 Multiple exportsJSON (for parsing), CSV (for Excel), HTML (for reports)🎯 Smart CLIColor output, progress bars, clean UX🛡️ Open sourceGPL v3 — community-driven, no corporate bullshit

sites searched

social media: Twitter, LinkedIn, Instagram, TikTok, Reddit, Facebook, Threads, Bluesky

code repos: GitHub, GitLab, Bitbucket, Codepen, Replit

professional: Medium, Dev.to, Stack Overflow, Behance, Dribbble, AngelList

email/phone: Hunter.io, RocketReach, Truecaller, WhitePages, FastPeopleSearch

breaches: Have I Been Pwned, LeakCheck, Dehashed, BreachDatabase, Snusbase

misc: Shodan, Censys, Pastebin, Archive.org, DNS records, Whois

more sites added regularly — contribute via PR

requirements


Python 3.8+ (3.10+ recommended)
Nmap (optional, for port scanning)
MaxMind GeoLite2 database (free, unlimited local lookups)


legal 🛡️

use responsibly.

✅ legal:


pentesting with written client approval
bug bounty programs (HackerOne, Bugcrowd, etc)
your own infrastructure
authorized security research


❌ illegal:


unauthorized hacking
data exfiltration
violating local laws


if unsure, don't do it.

contributing

bugs? new sites? PRs welcome.

bashgit checkout -b feature/your-feature
# make changes
git push origin feature/your-feature

license

GPL v3 — LICENSE
