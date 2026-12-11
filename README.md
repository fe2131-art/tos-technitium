# technitium for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for technitium 15.6.2,
packaged unmodified from the official upstream Docker image.
Official site: https://technitium.com/dns/
Help / documentation: https://github.com/TechnitiumSoftware/DnsServer
Source repository: https://github.com/fe2131-art/tos-technitium
Publisher: fe2131-art

## Package contents

The submitted package (`technitium-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `technitium-fe2131art.lang`, `technitium-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-technitium#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-technitium (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: to resolve names the server sends DNS queries (the names your clients look up and the NAS source IP) to root, TLD and authoritative DNS servers worldwide, or to forwarders and block-list URLs you configure; login is required (user admin, random password generated on first start into initial-password.txt), DNS is published on host port 18651 UDP+TCP and not on standard port 53, plain HTTP console, trusted LAN only, never expose to the internet. No other third-party API calls, analytics or telemetry. Root-start exemption: the upstream image ships with no User and runs as root, and the DNS service must bind the privileged port 53 inside the container; no privileged mode, host networking or device access is used

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: to resolve names the server sends DNS queries (the names your clients look up and the NAS source IP) to root, TLD and authoritative DNS servers worldwide, or to forwarders and block-list URLs you configure; login is required (user admin, random password generated on first start into initial-password.txt), DNS is published on host port 18651 UDP+TCP and not on standard port 53, plain HTTP console, trusted LAN only, never expose to the internet. No other third-party API calls, analytics or telemetry.
