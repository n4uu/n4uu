# n4uu

I write up what I find, ship detections for it and report the
indicators.

Blog: https://n4uu.github.io

## Writing

**[The ClickFix panel a DPRK team rents is run from the seller's own wallet](https://n4uu.github.io/2026/errtraffic-panel-seller-wallet/)** (Dec 2026)
The Polygon contract behind team1's ErrTraffic overlay answers `admin()` with
the wallet Ctrl-Alt-Intel tied to the kit's seller, which rotates it in the
same minutes as other customers' panels. Plus every contract of that template
on Polygon since December 2025, found with a new `prowl topics` scan.

**[OtterCandy's wallet module learned to change who you are paying](https://n4uu.github.io/2026/ottercandy-wallet-module-swaps-recipients/)** (Dec 2026)
The December build served by team1's panel can rewrite the recipient of EVM,
Solana and TRON transactions inside six wallet extensions before they ask for
approval. Also the collector's new name, and the WordPress plugins and Polygon
contract behind the rented ClickFix overlay: 92 panel hosts since June.

**[One wallet, six contracts: the Polygon address book behind a DPRK fake-interview RAT](https://n4uu.github.io/2026/ottercandy-polygon-address-book/)** (Dec 2026)
The six Polygon contracts the OtterCandy loaders and collector read their C2
from, first found by Newton Paul, followed into November and watched live;
the module that patches MetaMask, Rabby, Trust, Phantom and TronLink inside
Chrome's service worker cache; the native collector; and what changed in the
RAT since August.

**[PolinRider after TRON: the builds nobody read and where the index went](https://n4uu.github.io/2026/polinrider-tron-to-nullreceiver/)** (Nov 2026)
JS-Confuser layered on javascript-obfuscator, decoded and dated build by build
from the chain; the October loaders that point to BSC stages from Ethereum by
block and position; and the wallet that pays the C2 bot's gas. The dead drops
are read [live](https://n4uu.github.io/deaddrops/) every six hours.

**[A DPRK RAT's changelog, read off the blockchain](https://n4uu.github.io/2026/polinrider-rat-changelog-on-chain/)** (Nov 2026)
190 payloads PolinRider's loaders fetched from TRON and BSC, decrypted into a
dated changelog of the DEV#POPPER RAT, a Python port and the operator's tests.

**[Settle a payment: thirteen fake coding tests and one git hook](https://n4uu.github.io/2026/settle-a-payment-git-hook/)** (Nov 2026)
Fake take-home tests, one per language, with a post-checkout hook that fires on
the git command the README asks for, and the OtterCookie loader behind it,
resolved without running any of its code.

**[A raw TCP backdoor behind the cleverstack git hook lure](https://n4uu.github.io/2026/raw-tcp-backdoor-cleverstack/)** (Nov 2026)
Two files tagged BeaverTail turned out to be a Node.js backdoor that talks
newline-delimited JSON over plain TCP. Delivery chain, protocol, and the three
ways the samples broke my own tooling.

**[What the npm registry remembers](https://n4uu.github.io/2026/what-the-npm-registry-remembers/)** (Nov 2026)
Rebuilding the axios, easy-day-js and qix compromises from registry metadata
alone, with the `curl` and `jq` to check every timestamp.

## Detections and indicators upstream

- [SigmaHQ/sigma#6568](https://github.com/SigmaHQ/sigma/pull/6568): Sigma rules for the raw TCP backdoor (lock file, detached `ss_exec` tasking).
- [Neo23x0/signature-base#434](https://github.com/Neo23x0/signature-base/pull/434): YARA that matches the obfuscated backdoor as distributed.
- [Neo23x0/signature-base#437](https://github.com/Neo23x0/signature-base/pull/437): YARA for the "Settle a payment" git hook lure and its OtterCookie loader.
- [Neo23x0/signature-base#439](https://github.com/Neo23x0/signature-base/pull/439): YARA for the PolinRider loader, strain A10.
- [SigmaHQ/sigma#6721](https://github.com/SigmaHQ/sigma/pull/6721): Sigma rules for the OtterCandy wallet module (backups in the browser profile, the macOS headless bridge, the browser relaunch).
- [Neo23x0/signature-base#445](https://github.com/Neo23x0/signature-base/pull/445): YARA for wallet extensions the OtterCandy module has already patched in the service worker cache.
- Indicators reported to ThreatFox and URLhaus as n4uu.

## Vulnerability reports

- [espnet GHSA-jcfw-5whq-98j4](https://github.com/espnet/espnet/security/advisories/GHSA-jcfw-5whq-98j4): `pack_funcs.unpack` extracted model archives with a bare `tarfile.extract`, so a crafted archive could write files outside the target directory. 8.8 High, fixed in 202609.post1.
- [apache/superset#43504](https://github.com/apache/superset/pull/43504): a theme's loading spinner SVG was rendered inline after regex sanitization; it now loads through an `<img>` data URI. Merged September 2026.

## Tools

For the DPRK work, one per stage:

- **[graft](https://github.com/n4uu/graft)** finds compromised releases in npm dependency trees from the registry paper trail (provenance dropped, new publisher, a day-old dependency with an install script). No false positive at medium or above on real trees of 384 and 3,146 packages.
- **[crumble](https://github.com/n4uu/crumble)** pulls config and C2 out of OtterCookie, OtterCandy and PolinRider loaders (javascript-obfuscator, ES module configs, base91 string blobs), decodes their socket.io traffic from pcap and ships the YARA, Sigma and Suricata rules I use.
- **[prowl](https://github.com/n4uu/prowl)** pivots from ThreatFox seeds through URLhaus, certificate transparency, DNS and ASN data, scores what it finds and exports MISP and STIX, and reads the blockchain dead drops the loaders resolve (PolinRider on Ethereum, TRON and BSC; OtterCandy and ErrTraffic on Polygon) for the [live page](https://n4uu.github.io/deaddrops/).

Other things I built:
[wraith](https://github.com/n4uu/wraith) (eBPF sensor for fileless execution and injection on Linux),
[husk](https://github.com/n4uu/husk) (Cobalt Strike Beacon config extractor),
[snitch](https://github.com/n4uu/snitch) and [wireguardian](https://github.com/n4uu/wireguardian) (recon and opsec helpers for authorized work).

## Contact

n47_03@pm.me
