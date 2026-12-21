# Nicholas Toledo

Founder, [Toledo Technologies LLC](https://toledotechnologies.com) — a one-person
software studio in Fairfield County, CT. When a platform or a regulator sets the
date, I ship the fix.

## Current work

### EU CRA & Product Liability

**CRA Article 14 reporting has applied since September 11, 2026. The revised EU Product Liability Directive (2024/2853) applies to products placed on the EU market after 8 December 2026 (Corrigendum 2026/90364).**

- [**cra-watch (`v1.1.0`)**](https://github.com/ntoledo319/cra-watch) ([GitHub Marketplace Action](https://github.com/marketplace/actions/cra-watch)) & [**free browser check**](https://cra.toledotechnologies.com/check/)
  — MIT CLI, GitHub Action, and client-side check intersecting lockfiles or
  CycloneDX/SPDX SBOMs with OSV.dev and CISA KEV for Article 14 active-exploitation triage.
- [**pld-watch (`v1.0.1`)**](https://github.com/ntoledo319/pld-watch) ([GitHub Marketplace Action](https://github.com/marketplace/actions/pld-watch)) — MIT CLI & GitHub Action checking
  declared runtimes and frameworks against `endoflife.date` for upstream
  end-of-life exposure.
- **Self-serve process packs (instant download)** ([free synthetic evidence-log sample](https://cra.toledotechnologies.com/samples/cra-evidence-sample.html)):
  [**Vulnerability Handling Starter Pack ($29)**](https://cra.toledotechnologies.com/#buy-sp) ·
  [**CRA 24-Hour Reporting Kit ($149)**](https://cra.toledotechnologies.com/#buy-cra) ·
  [**EU PLD Software Kit ($149)**](https://cra.toledotechnologies.com/pld/#buy-pld).
  Engineering and process tooling, not legal advice.
- **EUR-Lex cited guides (English & Deutsch):**
  [CRA Article 14 reports](https://cra.toledotechnologies.com/article-14/) ·
  [Which CSIRT to notify (EU & non-EU)](https://cra.toledotechnologies.com/which-csirt-to-notify/) ·
  [CRA penalties & small-firm relief](https://cra.toledotechnologies.com/cra-penalties/) ·
  [Open-source scope](https://cra.toledotechnologies.com/open-source-cra/) ·
  [EU PLD missing updates](https://cra.toledotechnologies.com/pld-software-updates/) ·
  [EU PLD evidence & burden of proof](https://cra.toledotechnologies.com/pld-burden-of-proof/) ·
  [Alle 11 Leitfäden auf Deutsch](https://cra.toledotechnologies.com/de/)

### Tessera

[Tessera](https://qi.toledotechnologies.com/pci-4-compliance-scanner) turns a
bounded payment-page or email-authentication check into inspectable evidence.
The free check needs no account, and representative deliverables are public
before checkout.

- [**PCI Payment Page Script Check**](https://github.com/ntoledo319/pci-payment-page-check)
  — free MIT GitHub Action that inventories script elements in served HTML and
  can fail CI when an observed host is outside your authorization list.
- [Install it from GitHub Marketplace](https://github.com/marketplace/actions/pci-payment-page-script-check).
- [Build the reviewer-owned 6.4.3 inventory](https://qi.toledotechnologies.com/pci/pci-dss-6-4-3-script-inventory-template).

The check does not execute JavaScript, see runtime-injected scripts, decide
whether a script is authorized, or certify PCI DSS compliance. It produces
bounded software evidence for qualified human review.

### EOLkits

**Amazon Linux 2 reached end of support on June 30, 2026.**

- [**EOLkits**](https://github.com/ntoledo319/EOLkits) — free, MIT-licensed CLIs
  for AWS runtime deprecations: scan, codemod, IaC patching, staged canary
  deploys, and rollback.
- [Instant AL2 compatibility checker](https://ntoledo319.github.io/amazon-linux-2-eol/)
  — paste a Dockerfile or `/etc/os-release` in your browser. Nothing leaves
  your machine.
- [eolkits.com](https://eolkits.com) — deadline status, an AWS deprecation
  calendar feed, and a migration-audit path.

## Free checks

No account needed.

- [EOLkits scanner](https://eolkits.com/scan/) — drop a SAM, CDK, Terraform or
  Serverless file to find dead Lambda runtimes. Nothing is uploaded.
- [CRA lockfile check](https://cra.toledotechnologies.com/check/) — paste a
  lockfile or SBOM to check it against known-exploited vulnerabilities, in the
  browser.
- [podfreeze](https://ntoledo319.github.io/podfreeze/) — what the 2 Dec 2026
  CocoaPods trunk freeze means for your Podfile.lock.
- [Cash runway & scope-creep calculators](https://shop.toledotechnologies.com/calculator.html?src=gh-profile) — in-browser and [free Excel cash runway model](https://toledotechnologies.gumroad.com/l/wdllnkk?utm_source=github&utm_medium=profile&utm_campaign=founder_tools) plus a [change-order fee calculator](https://shop.toledotechnologies.com/scope-creep-calculator.html?src=gh-profile) for one-person studios. Nothing leaves your machine.
- [solo-automation-toolkit](https://github.com/ntoledo319/solo-automation-toolkit) — MIT stdlib-only Python CLIs for SHA-256 backups and CSV summary reports ([full 5-tool edition & Founder's Bundle on Gumroad](https://toledotechnologies.gumroad.com/l/gbnvqd?utm_source=github&utm_medium=profile&utm_campaign=founder_tools)).

More products I built and still run: [toledotechnologies.com/work](https://toledotechnologies.com/work/).

## Services

Fixed-scope projects from $5,000, for work with a date on it:

- [End-of-Life Migration Sprint](https://toledotechnologies.com/end-of-life-migration/)
  — Lambda runtimes, Amazon Linux 2, CocoaPods.
- [CRA Readiness Build](https://toledotechnologies.com/cra-readiness/) — SBOM,
  known-exploited watch and a 24-hour runbook in your CI.
- [Prototype to Product](https://toledotechnologies.com/prototype-to-product/)
  — rebuild a prototype into a tested product you own.

[Kits and reports](https://toledotechnologies.com/kits-and-reports/) you run
yourself. Prices and terms: [toledotechnologies.com/pricing](https://toledotechnologies.com/pricing/).

## Contact

`hello@toledotechnologies.com`
