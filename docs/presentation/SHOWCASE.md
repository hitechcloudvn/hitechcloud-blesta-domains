<p align="center"><img src="images/banner-en.png" alt="HiTechCloud Domain Registrar for Blesta"></p>

# HiTechCloud Domain Registrar for Blesta: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Blesta registrar module for .vn and international domains.

Download: [PowerPoint](hitechcloud-blesta-domains-en.pptx) · [PDF](hitechcloud-blesta-domains-en.pdf)

## Domain sales without leaving Blesta

| Before | With this project |
| --- | --- |
| Domains are registered by hand after Blesta takes the payment | addService registers or transfers the name and pays it |
| Customers write to support to change nameservers | The domain tab lets them change nameservers and the lock |
| Unsupported actions look successful in the panel | They fail with a clear error instead |

## What the registrar module does

<img src="images/features-en.png" alt="Availability; Register or transfer; Renewal; Domain tab; Contacts; Cancel">

## What addService does for a domain

<img src="images/flow-en.png" alt="Contact → Lookup → Order → Payment">

## Inside hitechcloud_domains

| Part | What it does |
| --- | --- |
| hitechcloud_domains.php | Registrar class, built on BaseRegistrar of the core |
| config.json | Module name and version for Blesta |
| views/default/ | Account form, manage page and domain tab |
| vendor/ (release zip) | hitechcloud-blesta-core and the HiTechCloud PHP SDK |

## Install on Blesta

1. Extract the release zip into components/modules/
2. Install the module and add an account with OTE sandbox
3. Create a domain package or use the Domains plugin
4. Set your TLD prices

```bash
cd /path/to/blesta
unzip hitechcloud-blesta-domains-vX.Y.Z.zip \
  -d components/modules/

# Settings > Company > Modules > Available
#   install HiTechCloud Domains
# add account: OTE sandbox, token hbuat_...
```

## Status and limits

- **Not run in a real Blesta yet.** No licence was available. API calls ran on OTE, the Blesta side has unit tests with stubs. Try staging first
- **Not in the User API.** Suspending a domain and changing the EPP code return an error
- **Requirements.** Blesta 5.x or 6.x, PHP 8.2+, personal access token and account credit

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-blesta-domains-en.pdf)
