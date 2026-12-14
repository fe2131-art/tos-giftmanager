# giftmanager for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for giftmanager 2.10.1,
packaged unmodified from the official upstream Docker image.
Official site: https://gift.icbest.ca/
Help / documentation: https://github.com/icbestCA/giftmanager
Source repository: https://github.com/fe2131-art/tos-giftmanager
Publisher: fe2131-art

## Package contents

The submitted package (`giftmanager-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `giftmanager-fe2131art.lang`, `giftmanager-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-giftmanager#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-giftmanager (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no update checks. Email notifications are off by default: no Mailjet or SMTP credentials are configured in this package, so the server sends no mail unless the administrator configures a provider in Settings. Gift-link preview images are off by default (IMGENABLED=false, set in the package), so the interface does not fetch page content from gift links. Note the upstream /fetch_og_image endpoint itself stays reachable without login and fetches the og:image of any URL it is given (server-side request, TLS unverified, no allow-list), so anyone who can reach port 19202 can ask this server to fetch an arbitrary URL. Keep port 19202 on a trusted LAN only and never expose it directly to the internet. OIDC login is not configured in this package. Apart from that endpoint, the server makes no outgoing requests and sends user data nowhere. The connection is plain HTTP. First start generates a random Flask secret key into data/.secrets/secret-key.txt in the app data folder (mode 600, never printed to the log); there is no default key. This package is not affiliated with or endorsed by the GiftManager project (icbestCA).

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no update checks. Email notifications are off by default: no Mailjet or SMTP credentials are configured in this package, so the server sends no mail unless the administrator configures a provider in Settings. Gift-link preview images are off by default (IMGENABLED=false, set in the package), so the interface does not fetch page content from gift links. Note the upstream /fetch_og_image endpoint itself stays reachable without login and fetches the og:image of any URL it is given (server-side request, TLS unverified, no allow-list), so anyone who can reach port 19202 can ask this server to fetch an arbitrary URL. Keep port 19202 on a trusted LAN only and never expose it directly to the internet. OIDC login is not configured in this package. Apart from that endpoint, the server makes no outgoing requests and sends user data nowhere. The connection is plain HTTP. First start generates a random Flask secret key into data/.secrets/secret-key.txt in the app data folder (mode 600, never printed to the log); there is no default key. This package is not affiliated with or endorsed by the GiftManager project (icbestCA).
