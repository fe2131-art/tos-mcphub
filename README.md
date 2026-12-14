# mcphub for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for mcphub 1.3.13,
packaged unmodified from the official upstream Docker image.
Official site: https://www.mcphub.app/
Help / documentation: https://docs.mcphub.app/
Source repository: https://github.com/fe2131-art/tos-mcphub
Publisher: fe2131-art

## Package contents

The submitted package (`mcphub-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `mcphub-fe2131art.lang`, `mcphub-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-mcphub#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-mcphub (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no automatic external calls, sends no telemetry and performs no update checks. It only contacts the MCP servers you add: stdio servers run through npx and download from the npm registry (registry.npmjs.org) on demand, and remote SSE/HTTP servers are contacted at the URLs you enter. It only contacts an embeddings API and a PostgreSQL database if you enable smart routing, and only contacts an OAuth/OIDC provider if you enable that login. Sign in as admin with the password generated on first start into data/.secrets/admin-password.txt in the app data folder (mode 600, never printed to the log); there is no default password. The connection is plain HTTP, so keep port 19200 on a trusted LAN only and never expose it directly to the internet. Anyone who can reach the hub can use the tools of the MCP servers you connected, so add servers only from sources you trust. This package is not affiliated with or endorsed by the MCPHub project.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no automatic external calls, sends no telemetry and performs no update checks. It only contacts the MCP servers you add: stdio servers run through npx and download from the npm registry (registry.npmjs.org) on demand, and remote SSE/HTTP servers are contacted at the URLs you enter. It only contacts an embeddings API and a PostgreSQL database if you enable smart routing, and only contacts an OAuth/OIDC provider if you enable that login. Sign in as admin with the password generated on first start into data/.secrets/admin-password.txt in the app data folder (mode 600, never printed to the log); there is no default password. The connection is plain HTTP, so keep port 19200 on a trusted LAN only and never expose it directly to the internet. Anyone who can reach the hub can use the tools of the MCP servers you connected, so add servers only from sources you trust. This package is not affiliated with or endorsed by the MCPHub project.
