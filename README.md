# Vishal Shukla

I’m an application security researcher. I study how open-source software enforces permissions across accounts, tenants, and services. I also review fixes to see whether related operations enforce the same rules.

[**Research portfolio ↗**](https://therawdev.github.io/security-disclosures/) · [**Search my disclosures ↗**](https://therawdev.github.io/security-disclosures/#archive)

<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/therawdev/therawdev/main/assets/disclosures-2026-mobile.png">
  <img src="https://raw.githubusercontent.com/therawdev/therawdev/main/assets/disclosures-2026.png" alt="103 public disclosures across 25 projects, with 73 distinct CVE IDs through 4 December 2026. By publication month: March 2, April 12, May 29, June 21, July 7, August 12, September 9, November 11.">
</picture>

## Accepted reports without public advisories

Maintainers accepted **48 additional reports** whose GitHub advisories were still private as of the 4 December 2026 public check.

| Last recorded status | Reports |
| --- | ---: |
| Accepted and opened as draft | 8 |
| Closed after acceptance | 40 |

These statuses come from the 28 October 2026 GitHub snapshot.

## Selected critical advisories

Each project below rated its advisory **Critical**. The links lead to the public findings and reporter credits.

| Project | Finding |
| --- | --- |
| **OneUptime** | Concurrent signups could both receive the first administrator role. [Read the advisory](https://github.com/OneUptime/oneuptime/security/advisories/GHSA-3qqq-hprx-g2jw) |
| **Roxy-WI** | A user could change monitoring checks belonging to another tenant. [CVE-2026-45550](https://github.com/roxy-wi/roxy-wi/security/advisories/GHSA-856h-mvm2-2h2x) |
| **TSDProxy** | A credential intended for the management API reached proxied services. [Read the advisory](https://github.com/advisories/GHSA-g936-7jqj-mwv8) |
| **Authorizer** | The signup flow allowed assignment of privileged roles. [Read the advisory](https://github.com/authorizerdev/authorizer/security/advisories/GHSA-845v-5ggv-pwfp) |
| **Tilt** | Deployments that exposed the developer dashboard to the network lacked an authentication check. [CVE-2026-55884](https://github.com/tilt-dev/tilt/security/advisories/GHSA-c73q-8xxr-rgqm) |

## Research credits

I publish as **Vishal Shukla**, **therawdev**, and **shukla304**. The archive includes shared credits. GeoServer, for example, lists **shukla304** as a co-reporter on its map-processing advisory. [GeoServer · CVE-2026-120701](https://github.com/geoserver/geoserver/security/advisories/GHSA-3x82-qq72-g4p3)

Of the 73 distinct CVE IDs in the archive, 65 have published CVE Program records. Eight additional IDs appear in public GitHub advisories. [Full disclosure ledger](https://github.com/therawdev/security-disclosures/blob/main/index.md) · [therawdev credits](https://github.com/advisories?query=credit%3Atherawdev) · [shukla304 credits](https://github.com/advisories?query=credit%3Ashukla304)
