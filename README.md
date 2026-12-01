# Awesome Offensive-OSINT-Tools with stars

This repository contains tools and links that can be used during OSINT in Pentest or Red Team. Currently, there are numerous awesome lists with tons of tools, but Offensive Security specialists often don't need such an extensive selection. This motivated the creation of this list. These tools cover almost all the needs of Offensive Security specialists and will help you get the job done efficiently.

If the tool performs multiple functions, for example collecting subdomains **and** URLs, it will be listed in two places.

## 📖 Table of Contents

* [Search Engines](#-search-engines)
* [Email addresses](#-email-addresses)
* [Source code](#-source-code)
* [SubDomain's](#-subdomains)
* [URLs](#-urls)
* [Dark Web](#-dark-web)
* [Intelligence](#-intelligence)
* [Network Info](#-network-info)
* [DnsHistory](#-dnshistory)
* [Certifications](#-certifications)
* [FTP servers](#-ftp-servers)
* [Passive Infrastructure scanner](#-passive-infrastructure-scanner)
* [Microsoft Exchange](#-microsoft-exchange)
* [Telegram](#-telegram)
* [Google Dorks](#-google-dorks)
* [Nickname search](#-nickname-search)
* [Phone number](#-phone-number)
* [Wifi](#-wifi)
* [Cloud](#-cloud)
* [Information gathering tools](#-information-gathering-tools)
* [Useful links](#-useful-links)

## [↑](#-table-of-contents) Contributing

**Welcome!** If you find that any of your favourite offensive tools is not on the list, you can suggest adding it.

***

## [↑](#-table-of-contents) Search Engines

Search Engines for Investigation Domains/IP Addresses.

* [Censys](https://censys.io/)
* [Shodan](https://www.shodan.io/)
* [Greynoise.io](https://viz.greynoise.io/)
* [ZoomEye](https://www.zoomeye.org/)
* [Onyphe](https://www.onyphe.io/)
* [Fofa](https://fofa.info/)
* [Binaryedge](https://app.binaryedge.io/)
* [FullHunt](https://fullhunt.io/)
* [Netlas](https://app.netlas.io/)
* [Quake360](https://quake.360.net/quake/#/index)
* [Criminalip](https://www.criminalip.io/)
* [Synapsint](https://synapsint.com/)
* [Natlas](https://natlas.io/)
* [Leakix](https://leakix.net/)
* [Dorki.io](https://dorki.io/)
* [Whatoblock](https://whatoblock.com/) - Honeypot data on scanners, botnet C2 servers, proxies and Tor exit nodes, with the captured payloads.

## [↑](#-table-of-contents) Email addresses

Tools that help you collect email addresses. Usually the search requires the domain of the company.

* [theHarvester](https://github.com/laramies/theHarvester) ⭐ 18,509 | 🐛 16 | 🌐 Python | 📅 2026-12-01
* [h8mail](https://github.com/khast3x/h8mail) ⭐ 5,401 | 🐛 40 | 🌐 Python | 📅 2023-08-15 - Email OSINT & Password breach hunting tool
* [Poastal](https://github.com/jakecreps/poastal) ⭐ 600 | 🐛 11 | 🌐 Python | 📅 2024-04-08 - Tool that provides valuable information on any email address
* [Eyes](https://github.com/N0rz3/Eyes) ⚠️ Archived - Email osint tool
* [EmailFinder](https://github.com/Josue87/EmailFinder) ⚠️ Archived - Search emails from a domain through search engines
* [ronin-recon](https://github.com/ronin-rb/ronin-recon) ⭐ 42 | 🐛 39 | 🌐 Ruby | 📅 2026-01-15 - Recursive recon engine and framework that can enumerate subdomains, DNS records, port scan, grab TLS certs, spider websites, and collect email addresses.
* [Prospeo.io](https://app.prospeo.io/domain-search)
* [Hunter.io](https://hunter.io/)
* [Snov.io](https://snov.io/)
* [Phonebook](https://phonebook.cz/)
* [Skymem](https://www.skymem.info/)
* [Signalhire](https://www.signalhire.com/)
* [Rocketreach](https://rocketreach.co/)
* [Infoga](https://github.com/m4ll0k/Infoga)
* [Email-format](https://www.email-format.com/) - Analyses the company's mail format.
* [Anymailfinder](https://anymailfinder.com/) - Find Verified Emails
* [tomba.io](https://tomba.io/) - email finder
* [contactout.com](https://contactout.com/) - person finder
* [Emailosint](https://emailosint.org/) - EmailOSINT turns a single email into a full digital profile
* [Fingerprint-to](https://fingerprint.to/) -  Search Public Profiles Across many Platforms
* [Opsis](https://useopsis.com/) - Search an email address or username across 1,000+ sites and see which accounts exist

## [↑](#-table-of-contents) SubDomain's

Tools for automatic search of subdomains. Most of them require API keys to work correctly.

### Tools

* [Spiderfoot](https://github.com/smicallef/spiderfoot) ⭐ 25,164 | 🐛 425 | 🌐 Python | 📅 2026-04-13
* [theHarvester](https://github.com/laramies/theHarvester) ⭐ 18,509 | 🐛 16 | 🌐 Python | 📅 2026-12-01
* [Amass](https://github.com/OWASP/Amass) ⭐ 15,583 | 🐛 265 | 🌐 Go | 📅 2026-12-01
* [Photon](https://github.com/s0md3v/Photon) ⭐ 13,446 | 🐛 63 | 🌐 Python | 📅 2026-10-17 - Incredibly fast crawler designed for OSINT.
* [Bbot](https://github.com/blacklanternsecurity/bbot) ⭐ 11,397 | 🐛 37 | 🌐 Python | 📅 2026-12-01
* [Sudomy](https://github.com/screetsec/Sudomy) ⭐ 2,449 | 🐛 42 | 🌐 Shell | 📅 2024-06-27
* [GooFuzz](https://github.com/m3n0sd0n4ld/GooFuzz) ⭐ 1,599 | 🐛 0 | 🌐 Shell | 📅 2025-12-21 - Enumerate directories, files, subdomains or parameters without leaving evidence on the target's serve
* [alterx](https://github.com/projectdiscovery/alterx) ⭐ 1,032 | 🐛 29 | 🌐 Go | 📅 2026-12-01 - Fast and customizable subdomain wordlist generator using DSL.
* [Subdominator](https://github.com/RevoltSecurities/Subdominator) ⭐ 815 | 🐛 4 | 🌐 Python | 📅 2026-10-07
* [SubGPT](https://github.com/s0md3v/SubGPT) ⚠️ Archived - SubGPT looks at subdomains you have already discovered for a domain and uses BingGPT to find more.
* [sub.Monitor](https://github.com/e1abrador/sub.Monitor) ⭐ 171 | 🐛 2 | 🌐 Python | 📅 2024-01-30 - Passive subdomain continous monitoring tool
* [ronin-recon](https://github.com/ronin-rb/ronin-recon#readme) ⭐ 42 | 🐛 39 | 🌐 Ruby | 📅 2026-01-15 - Recursive recon engine and framework that can enumerate subdomains, DNS records, port scan, grab TLS certs, spider websites, and collect email addresses.
* [subdomain-enum](https://github.com/chaitanyakrishna/subdomain-enum) ⭐ 28 | 🐛 1 | 🌐 Python | 📅 2023-03-18 - securitytrails api
* [subchase](https://github.com/tokiakasu/subchase) ⭐ 16 | 🐛 0 | 🌐 Go | 📅 2023-09-29 - Chase subdomains by parsing the results of Google and Yandex search results

*Only sites/tools whose search is not automated by the tools above are listed here.*

* [TI.defender.microsoft](https://ti.defender.microsoft.com/)
* [dash.pugrecon.celes.in](https://dash.pugrecon.celes.in/)
* [Securitytrails](https://securitytrails.com/)
* [Shrewdeye](https://shrewdeye.app/)
* [Phonebook](https://phonebook.cz/)
* [Nmmapper](https://nmmapper.com/)
* [subdomainfinder.c99.](https://subdomainfinder.c99.nl/) - A subdomain finder is a tool used to find the subdomains of a given domain.
* [SubDomainRadar.io](https://subdomainradar.io) - Discover hidden subdomains with unparalleled accuracy and speed

## [↑](#-table-of-contents) URLs

Tools for passive collection and analysis URLs

* [Spiderfoot](https://github.com/smicallef/spiderfoot) ⭐ 25,164 | 🐛 425 | 🌐 Python | 📅 2026-04-13
* [theHarvester](https://github.com/laramies/theHarvester) ⭐ 18,509 | 🐛 16 | 🌐 Python | 📅 2026-12-01
* [Gau](https://github.com/lc/gau) ⭐ 5,195 | 🐛 32 | 🌐 Go | 📅 2026-10-12
* [Waymore](https://github.com/xnl-h4ck3r/waymore) ⭐ 2,807 | 🐛 4 | 🌐 Python | 📅 2026-06-11
* [urlhunter](https://github.com/utkusen/urlhunter) ⭐ 1,704 | 🐛 0 | 🌐 Go | 📅 2025-01-23 - a recon tool that allows searching on URLs that are exposed via shortener services
* [GooFuzz](https://github.com/m3n0sd0n4ld/GooFuzz) ⭐ 1,599 | 🐛 0 | 🌐 Shell | 📅 2025-12-21 - Enumerate directories, files, subdomains or parameters without leaving evidence on the target's serve
* [Urlfinder](https://github.com/projectdiscovery/urlfinder) ⭐ 927 | 🐛 11 | 🌐 Go | 📅 2026-12-01
* [Uscrapper](https://github.com/z0m31en7/Uscrapper) ⭐ 801 | 🐛 4 | 🌐 Python | 📅 2024-11-24 - Tool that allows users to extract various personal information from a website.
* [Xurlfind3r](https://github.com/hueristiq/xurlfind3r) ⭐ 737 | 🐛 0 | 🌐 Go | 📅 2026-11-07
* [Ominis-Osint](https://github.com/AnonCatalyst/Ominis-Osint) ⭐ 661 | 🐛 1 | 🌐 Python | 📅 2026-11-30 - The tool extracts relevant information such as titles, URLs, and potential mentions of the query in the results.
* [ronin-recon](https://github.com/ronin-rb/ronin-recon#readme) ⭐ 42 | 🐛 39 | 🌐 Ruby | 📅 2026-01-15 - Recursive recon engine and framework that can enumerate subdomains, DNS records, port scan, grab TLS certs, spider websites, and collect email addresses.
* [Unja](https://github.com/ninjhacks/unja) ⭐ 16 | 🐛 0 | 🌐 Python | 📅 2022-08-03
* [Rextracter.streamlit](https://rextracter.streamlit.app/) - Gathers links and analyses content

## [↑](#-table-of-contents) Source code

Tools for finding mentions in code. Useful to search for company/company mentions to find passwords/secrets/confidential information.

* [Publicwww](https://publicwww.com/)
* [Nerdydata](https://www.nerdydata.com/)
* [Searchcode](https://searchcode.com/)
* [Grep.app](https://grep.app/)

## [↑](#-table-of-contents) Dark web

An undiscovered area, the author is too dumb for that. Will gradually expand.

* [Ahmia](https://ahmia.fi/)

## [↑](#-table-of-contents) Intelligence

Threat Intelligence tools containing extensive company information, subdomains, DNS information, URLs and much more.

* [TI.defender.microsoft](https://ti.defender.microsoft.com/)
* [Securitytrails](https://securitytrails.com/)
* [Pulsedive](https://pulsedive.com/)
* [ThreatBook](https://threatbook.io/)
* [Alienvault](https://otx.alienvault.com/)
* [DomScan](https://domscan.net/tools/security) - Domain intelligence for DNS, WHOIS/RDAP, TLS, subdomains, reputation, redirects, and typosquatting.
* [Hudson Rock - Cybercrime Intelligence Tools](https://www.hudsonrock.com/threat-intelligence-cybercrime-tools)
* [LeakRadar](https://leakradar.io)
* [Have I Been Ransomed?](https://haveibeenransom.com/) - Checks whether an email, phone number or company appears in ransomware leaks, stealer logs or traditional breaches. Free web search; the API is paid.
* [Breach House](https://breach.house/) - Free, open search over ransomware leaks, stealer logs, traditional breaches and leads, by company, domain or email.

## [↑](#-table-of-contents) Network Info

IP/Domain network analysis tools.

* [IpInfo](https://ipinfo.io/) | [Cmd version](https://github.com/ipinfo/cli) ⭐ 2,240 | 🐛 3 | 🌐 Go | 📅 2026-10-29
* [Bgp.he](https://bgp.he.net/)
* [whoistory](http://whoistory.com/)
* [Asnlookup](https://asnlookup.com/)
* [centralops](http://centralops.net/)
* [Bgp.tools](https://bgp.tools/)
* [Myip](https://myip.ms/)
* [Whoisxmlapi](https://main.whoisxmlapi.com/)
* [CC.LA](https://cc.la) - WHOIS/RDAP lookup, DNS records, name server history, IP WHOIS, SSL certificate search, and network diagnostics.
* [PendingDelete.net](https://pendingdelete.net) - Free daily lists of domains in redemption and pending delete with registry-confirmed drop times, plus WHOIS/RDAP lookups.

## [↑](#-table-of-contents) DnsHistory

Tools for viewing the DNS history of a domain.

* [Bigdomaindata](https://bigdomaindata.com)
* [Dnshistory](https://dnshistory.org/)
* [Viewdns](https://viewdns.info/)
* [TI.defender.microsoft](https://ti.defender.microsoft.com/)
* [Securitytrails](https://securitytrails.com/)

## [](#-table-of-contents) Certifications

* [Web-check](https://github.com/Lissy93/web-check) ⭐ 35,699 | 🐛 5 | 🌐 TypeScript | 📅 2026-12-01 + [Web version](https://web-check.as93.net/)
* [Crt.sh](https://crt.sh/)
* [Crt.name](https://crt.name)

## [↑](#-table-of-contents) FTP servers

Tools allowing you to search for and download files located on public FTP servers.

* [Searchftps](https://www.searchftps.net/)

## [↑](#-table-of-contents) Passive Infrastructure scanner

Tools for automated passive IP address/subnet scanning.

* [Smap](https://github.com/s0md3v/Smap) ⭐ 3,320 | 🐛 1 | 🌐 Go | 📅 2026-08-15
* [Nmap-censys](https://github.com/censys/nmap-censys) ⭐ 59 | 🐛 0 | 🌐 Lua | 📅 2021-12-03
* [BrandShield](https://brand-checker.appwrite.network/) - Free passive 78-TLD RDAP domain registration, 28-variant DNSTwist lookalike/typosquatting DNS & MX scanner, and developer namespace checker ([open-source CLI](https://github.com/zColdWater/brandshield-cli) ⭐ 0 | 🐛 0 | 🌐 JavaScript | 📅 2026-11-27)

## [↑](#-table-of-contents) Microsoft Exchange

Tools that help in passive/semi-passive analysis of Microsoft Exchange.

* [ExchangeFinder](https://github.com/mhaskar/ExchangeFinder) ⭐ 189 | 🐛 9 | 🌐 Python | 📅 2023-01-30 | #SemiOSINT

## [↑](#-table-of-contents) Telegram

Tools for investigating Telegram chats.

* [Telepathy](https://github.com/jordanwildon/Telepathy) ⭐ 1,272 | 🐛 49 | 🌐 Python | 📅 2026-08-13

## [↑](#-table-of-contents) Google Dorks

Tools for Google Dorks.

* [Pagodo](https://github.com/opsdisk/pagodo) ⚠️ Archived
* [Search](https://github.com/pbkompasz/search) ⚠️ Archived - Custom queries in Google
* [Google hacking database](https://www.exploit-db.com/google-hacking-database)
* [Recruitin](https://recruitin.net/) - Compiles Google dorks to search on LinkedIn, Dribbble, GitHub, Xing, StackOverflow, Twitter

## [↑](#-table-of-contents) Nickname search

Nickname search tools.

* [Sherlock](https://github.com/sherlock-project/sherlock) ⭐ 120,024 | 🐛 455 | 🌐 Python | 📅 2026-12-01
* [maigret](https://github.com/soxoj/maigret) ⭐ 41,495 | 🐛 75 | 🌐 Python | 📅 2026-12-01
* [Social analyzer](https://github.com/qeeqbox/social-analyzer) ⭐ 24,650 | 🐛 27 | 🌐 JavaScript | 📅 2026-11-08
* [recon-ng](https://github.com/lanmaster53/recon-ng/) ⭐ 6,077 | 🐛 40 | 🌐 Python | 📅 2026-10-05
* [snoop](https://github.com/snooppr/snoop) ⭐ 4,079 | 🐛 1 | 🌐 Python | 📅 2026-11-22
* [whatsmyname](https://github.com/webbreacher/whatsmyname) ⚠️ Archived
* [nexfil](https://github.com/thewhiteh4t/nexfil) ⭐ 2,653 | 🐛 9 | 🌐 Python | 📅 2023-09-30
* [socialscan](https://github.com/iojw/socialscan) ⭐ 1,875 | 🐛 15 | 🌐 Python | 📅 2026-10-28
* [userrecon](https://github.com/wishihab/userrecon) ⚠️ Archived
* [Search4](https://github.com/0xknown/Search4) ⭐ 206 | 🐛 1 | 🌐 Python | 📅 2022-07-17
* [SocialPath](https://github.com/woj-ciech/SocialPath) ⭐ 172 | 🐛 3 | 🌐 CSS | 📅 2021-01-26
* [gideon](https://github.com/YouVBeenHacked/gideon) ⭐ 141 | 🐛 3 | 🌐 Python | 📅 2023-12-11
* [Sherlock](https://github.com/mesuutt/sherlock) ⭐ 79 | 🐛 1 | 🌐 Go | 📅 2022-05-14
* [netizenship](https://github.com/rahulrajpl/netizenship) ⭐ 48 | 🐛 2 | 🌐 Python | 📅 2022-12-08
* [NicknameFinder](https://github.com/restanse/NicknameFinder) ⭐ 36 | 🐛 4 | 🌐 Python | 📅 2021-04-27
* [Arina-OSINT](https://github.com/AlexC-ux/Arina-OSINT) ⭐ 22 | 🐛 0 | 🌐 TypeScript | 📅 2026-08-11
* [Castrick](https://castrickclues.com/)
* [TraceFind](https://tracefind.info/)

## [↑](#-table-of-contents) Phone number

Sometimes situations happen that require analysing an employee's phone number to get more information.

* [GhostTrack](https://github.com/HunxByts/GhostTrack) ⭐ 21,015 | 🐛 150 | 🌐 Python | 📅 2024-01-11
* [PhoneInfoga](https://github.com/sundowndev/PhoneInfoga) ⭐ 18,727 | 🐛 174 | 🌐 Go | 📅 2026-08-25 + [Web Demo](https://demo.phoneinfoga.crvx.fr/)
* [BuscaPaginasBlancas](https://github.com/GeiserX/BuscaPaginasBlancas) ⚠️ Archived - Python tool for automated lookups on Spanish white pages (PaginasBlancas.es) to find phone numbers and addresses
* [Osint.industries](https://osint.industries/)
* [Emobiletracker](https://www.emobiletracker.com/)
* [Castrick](https://castrickclues.com/)
* [Predicta Search](https://www.predictasearch.com/)

## [↑](#-table-of-contents) Wifi

* [3Wifi](https://3wifi.stascorp.com/) - free base of access points

## [↑](#-table-of-contents) Cloud

Tools for searching, gathering information from cloud.

* [Cloud\_sherlock](https://github.com/Group-IB/cloud_sherlock) ⭐ 34 | 🐛 0 | 🌐 Python | 📅 2023-05-18

## [↑](#-table-of-contents) Information gathering tools

* [Th3inspector](https://github.com/Moham3dRiahi/Th3inspector) ⭐ 2,686 | 🐛 13 | 🌐 Perl | 📅 2025-04-21
* [Gasmask](https://github.com/twelvesec/gasmask) ⭐ 1,526 | 🐛 7 | 🌐 Python | 📅 2021-06-11
* [Cylect.io](https://cylect.io/)

## [↑](-table-of-contents) Useful links

Links to guide, methodologies and any information that would be useful.

* [Cloud OSINT](https://github.com/7WaySecurity/cloud_osint) ⭐ 148 | 🐛 0 | 📅 2026-11-05 - Repository with information related to Cloud Osint
* [WhereToGo](https://github.com/valeriyshevchenko90/WhereToGo) ⭐ 127 | 🐛 0 | 📅 2022-07-07 - list of popular services that might be used in organizations. By having an account of the user - you can try to find entry points to the organization data. #semiosint
* [Information Disclosure Write-Ups And PoCs](https://github.com/soxoj/information-disclosure-writeups-and-pocs) ⭐ 32 | 🐛 0 | 🌐 PHP | 📅 2025-03-13

## Todo

* Add mobile number analysis tools (put into a category)
* Make a mindmap

## Warning

Some of the sites included might require registration or offer more data for $$$, but you should be able to get at least a portion of the available information for no cost.

***

*Inspired by <https://github.com/jivoi/awesome-osint> ⭐ 31,502 | 🐛 3 | 📅 2026-11-29*

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-01._
