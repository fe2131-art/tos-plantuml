# plantuml for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for plantuml jetty-v1.2026.10,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/plantuml/plantuml-server
Help / documentation: https://github.com/plantuml/plantuml-server
Publisher: fe2131-art

## Package contents

The submitted package (`plantuml-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `plantuml-fe2131art.lang`, `plantuml-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: with the upstream default PLANTUML_SECURITY_PROFILE=INTERNET, diagram sources can make PlantUML Server fetch remote http/https resources, for example !include and !includeurl directives, remotely hosted standard library includes and the proxy endpoint fetching a user-supplied public URL; private and loopback addresses are refused by default and local files are not readable. Nothing is sent for a diagram without such references. No analytics or telemetry. There is no authentication and no default account; plain HTTP, trusted LAN only, never expose it to the internet. The server is stateless: diagrams are rendered on request and not stored.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: with the upstream default PLANTUML_SECURITY_PROFILE=INTERNET, diagram sources can make PlantUML Server fetch remote http/https resources, for example !include and !includeurl directives, remotely hosted standard library includes and the proxy endpoint fetching a user-supplied public URL; private and loopback addresses are refused by default and local files are not readable. Nothing is sent for a diagram without such references. No analytics or telemetry. There is no authentication and no default account; plain HTTP, trusted LAN only, never expose it to the internet. The server is stateless: diagrams are rendered on request and not stored.
