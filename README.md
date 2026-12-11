# ctfd for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for ctfd 3.8.9,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/CTFd/CTFd
Help / documentation: https://github.com/CTFd/CTFd
Publisher: fe2131-art

## Package contents

The submitted package (`ctfd-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `ctfd-fe2131art.lang`, `ctfd-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: with the packaged settings CTFd makes no outbound connections by default; the upstream update check to versioning.ctfd.io, which would send anonymous usage data, is disabled (UPDATE_CHECK=false). Only if the administrator configures them does it contact an SMTP mail server or Mailgun for email, Amazon S3 for uploads, or majorleaguecyber.org for OAuth login. No analytics or telemetry. No fixed default credentials and no preset admin: the first visit setup wizard creates the administrator account, so complete it promptly; a random secret key is generated on first start into data/config/secret-key.txt in the app data folder. Plain HTTP, trusted LAN only, never expose it to the internet.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: with the packaged settings CTFd makes no outbound connections by default; the upstream update check to versioning.ctfd.io, which would send anonymous usage data, is disabled (UPDATE_CHECK=false). Only if the administrator configures them does it contact an SMTP mail server or Mailgun for email, Amazon S3 for uploads, or majorleaguecyber.org for OAuth login. No analytics or telemetry. No fixed default credentials and no preset admin: the first visit setup wizard creates the administrator account, so complete it promptly; a random secret key is generated on first start into data/config/secret-key.txt in the app data folder. Plain HTTP, trusted LAN only, never expose it to the internet.
