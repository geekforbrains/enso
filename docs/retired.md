# Retired services

Enso is self-hosted. Two hosted services built around it were retired on December 4, 2026.
This page keeps a short record of them so the history survives their private repositories.

## Enso Cloud

Enso Cloud was an invite-only control panel at `cloud.ensobot.ai`, launched in September
2026. Each account could launch a dedicated Ubuntu machine on DigitalOcean that installed a
published Enso release with the managed installer and exposed its desktop, Chrome, and web
viewer through a per-instance HTTPS origin under `instances.ensobot.ai`.

The owner retired it with no active users. Its control plane, guest machines, toolchain
images, and DNS records were deleted. The source, operating runbooks, dated validation, and
the full decommission record are in the private, archived `geekforbrains/enso-cloud`
repository; start with its `docs/decommission.md`.

Two traces remain here:

- The installer's `--viewer-service NAME` option, added so Cloud could supervise a
  differently named viewer unit, remains supported. [Installation](install.md) owns it.
- The [upgrade smoke test](upgrade-testing.md) still uses `enso-cloud-viewer.service` as its
  custom viewer-unit fixture name.

## ensobot.ai site

`ensobot.ai` served the marketing site and a readable docs site at `/docs/`, including a
public security guide and the Enso Cloud customer guides. Its DNS records were removed, so
the domain no longer serves anything. The source remains in the private
`geekforbrains/enso-site` repository. The pages in this repository's `docs/` folder are now
Enso's only documentation.
