<p align="center"><img src="docs/presentation/images/banner-en.png" alt="HiTechCloud Domain Registrar for Blesta: Blesta registrar module for .vn and international domains"></p>

# HiTechCloud Domain Registrar for Blesta

**English** · [Tiếng Việt](README.vi.md)

Blesta registrar module `hitechcloud_domains`. It registers, transfers and renews domains on your [my.hitechcloud.vn](https://my.hitechcloud.vn) reseller account through the public User API, and gives staff and customers a domain tab. The shared code is [hitechcloud-blesta-core](https://github.com/hitechcloudvn/hitechcloud-blesta-core), bundled in the release zip.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hitechcloud-blesta-domains-en.pptx), [PDF](docs/presentation/hitechcloud-blesta-domains-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What the registrar module does: Availability; Register or transfer; Renewal; Domain tab; Contacts; Cancel"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Contact → Lookup → Order → Payment"></p>

## Requirements

Blesta 5.x / 6.x, PHP 8.2+, a my.hitechcloud.vn account with a personal access token (`hbuat_…`) and enough account credit.

## Install

1. Download `hitechcloud-blesta-domains-vX.Y.Z.zip` from [Releases](https://github.com/hitechcloudvn/hitechcloud-blesta-domains/releases) and extract it into `components/modules/` (you get `components/modules/hitechcloud_domains/` with its dependencies in `vendor/`).
2. Settings → Company → Modules → Available → install **HiTechCloud Domains**, then add an account: environment **OTE sandbox** first, token, *pay upstream invoices from account credit*.
3. Create a domain package (or use the Domains plugin) with this module and set your TLD prices.

## Function mapping

| Blesta | HiTechCloud User API |
|---|---|
| `checkAvailability` / `checkTransferAvailability` | `POST /domain/lookup` |
| `addService` → `registerDomain` / `transferDomain` (EPP code given) | Optional registrant contact `POST /contact` (row setting), `POST /domain/lookup` (TLD id), `POST /domain/order`, `POST /invoice/{id}/credit` |
| `renewService` / `renewDomain` | `POST /domain/{id}/renew` (years from the term) + credit payment |
| `getDomainNameServers` / `setDomainNameservers` | `GET` / `PUT /domain/{id}/ns` |
| `getDomainIsLocked` / `lockDomain` / `unlockDomain` | `GET` / `PUT /domain/{id}/reglock` |
| `getDomainContacts` / `setDomainContacts` | `GET` / `PUT /domain/{id}/contact` |
| Domain tab (admin + client) | Nameservers, lock/unlock, show EPP code (`GET /domain/{id}/epp`) |
| `cancelService` | Turns auto-renew off (`PUT /domain/{id}/autorenew`); a domain cannot be deleted through the API |
| `suspendService`, `updateEppCode` | Not in the User API → error |

## Limitations

- Operations the User API does not offer **fail with a clear error** instead of pretending to succeed.
- The upstream service is billed to your HiTechCloud account when it is created.
- On OTE, writes are simulated and some endpoints answer `501 ote_not_simulated`.

## Tested

This module was **not** run inside a real Blesta installation: Blesta is commercial software and no licence was available for testing. What was verified: the HiTechCloud calls it makes, run on OTE (27/12/2026, sandbox account): domain lookup, register .vn with a registrant contact + credit payment, nameservers, lock, ID protection, EPP code, renewal + credit payment; the Blesta glue (module rows, package meta, addService/renew/suspend/cancel/change package, error handling) is covered by unit tests with Blesta stubbed and a mock HTTP handler, in CI. Please try it on a staging Blesta with the OTE environment first and report problems.

## License

MIT

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
