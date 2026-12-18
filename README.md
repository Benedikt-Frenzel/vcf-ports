# VCF 9.1 Communication Matrix

An English-language, static communication explorer using [Clarity Design](https://clarity.design/) (`@clr/ui` 17.9.0). Ready for GitHub Pages, including repository subpaths. No backend, runtime CDN, analytics, npm dependencies, or build bundler.

Design alignment: all colors, radii, shadows, and typography derive from the vendored Clarity/CDS design tokens (`--cds-*`/`--clr-*`); Clarity components (header, cards, buttons, form fields, tables, alerts) are used with their native styling. Custom components without a CSS-only Clarity equivalent (the segmented header tabs, filter chips, domain badges, and the topology diagram) follow the same token palette.

**Independent private project. Not affiliated with, endorsed by, or supported by Broadcom Inc. or any of its subsidiaries. Provided as-is, without warranty.** Product names and trademarks belong to their respective owners.

## Development with mise

Install [mise](https://mise.jdx.dev/), then:

```sh
mise trust
mise install
mise run dev
```

Open **http://localhost:8080**. Use HTTP rather than opening `index.html` as a file, because the app uses JavaScript modules and fetches a local JSON snapshot.

The project pins Node and Python in `mise.toml`; GitHub Actions uses the same configuration. No `npm install` is required.

```sh
mise run test          # Data integrity, filters, matrix counts, CSV safety
mise run test-data     # Python normaliser + bundled-snapshot checks
mise run check         # JavaScript and Python syntax checks
mise run build         # Checks + tests + static artifact in dist/
mise run refresh-data  # Explicit upstream refresh; review changes before committing
mise run normalize-snapshot  # Apply the data normaliser without re-fetching
```

## GitHub Pages

1. Push the repository to GitHub on branch `main`.
2. In **Settings → Pages → Build and deployment**, select **GitHub Actions**.
3. The included `.github/workflows/pages.yml` validates and publishes `dist/`.

Pull requests run validation without deployment. All asset paths are relative, so both `https://user.github.io/repository/` and a custom domain work. Hosting is not provisioned until the repository is pushed and Pages is enabled.

A separate `.github/workflows/data-refresh.yml` runs every Monday at 06:00 UTC: it refreshes `data/vcf-9.1.json` from the Broadcom Ports API and `data/kb327186-urls.json` from the public KB article, runs the full build and test suite (`mise run build`), and then opens or updates a single pull request on the fixed branch `data/weekly-refresh`. Auto-merging is intentionally disabled so you always see what changed. `workflow_dispatch` lets you trigger the same flow on demand. If a scheduled refresh fails, the workflow opens an issue "Weekly data refresh failed" (or comments on the open one) with a link to the run.

Pull requests created with the default `GITHUB_TOKEN` do not trigger other workflows, so the refresh PR then shows no checks (the tests already ran in the refresh job). To get regular PR checks, use one of these tokens; the workflow picks the first available:

1. **GitHub App (recommended):** create an app with *Contents: read and write* and *Pull requests: read and write*, install it on this repository only, store its client ID as the repository variable `REFRESH_APP_CLIENT_ID` and its private key as the secret `REFRESH_APP_PRIVATE_KEY`.
2. **Fine-grained personal access token:** limited to this repository with *Contents: read and write* and *Pull requests: read and write*, stored as the secret `PR_TOKEN`.
3. **Fallback:** `GITHUB_TOKEN`, which requires **Settings → Actions → General → "Allow GitHub Actions to create and approve pull requests"**.

Third-party actions are pinned to commit SHAs.

## Features

- Search across ports, endpoints, service descriptions, products, and releases; multiple search words use AND semantics.
- Product, exact mapped release, protocol, classification, source, and destination filters. Dropdowns show snapshot record counts, releases are grouped by product, and endpoints are grouped by their diagram component; active filters appear as removable chips.
- Prominent, sticky segmented view tabs (path diagram, connection list, endpoint matrix) with result count and CSV export always in view.
- Interactive infrastructure diagram inspired by the official VCF 9.1 Fleet Latency diagram, with nested Fleet Services (including VCF Operations HCX), Management Domain (VCF Management Services, VCF Installer, SDDC Manager, vCenter, Software Depot, Identity Broker, License Server), Workload Infrastructure, Advanced Services (including vDefend License Hub), and External Systems boxes. Documentation paths are drawn with a dashed overlay. Select a component to draw its direct paths; select a connected box or path to isolate it and label its ports/protocols directly on the link.
- Compact, expandable port groups by direction and protocol, with exact label counts and an expand/collapse-all control.
- Path derivation for every selected component or path: each source label pair shows the alias rule that placed it, including internet-domain, combined VCSA/ESXi, vDefend service-pool, and Automation VMSP boundary cases. The same explanation is included in the SVG and PNG export.
- Self-contained SVG and browser-rendered PNG export of the currently selected component paths, including active filters, mapped environment labels, visual selection state, and the complete port list grouped by direction.
- Sortable connection list with separate endpoint columns, 20/40/80 rows per page, and expandable original service descriptions and source metadata.
- Source × destination matrix with independently paginated axes, count shading, and activity/alphabetical ordering; select a populated cell to inspect its connections.
- Filtered CSV export with quoting, UTF-8 BOM, and spreadsheet formula mitigation.
- Environment mapping: paste an officially documented [VCF 9.x installer JSON](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/deployment/deploying-a-new-vmware-cloud-foundation-or-vmware-vsphere-foundation-private-cloud-/use-a-json-specification-to-deploy-vmware-cloud-foundation-or-vmware-vsphere-foundation.html) (the [vcf-91-in-box](https://github.com/lamw/vcf-91-in-box) config format is supported) or fill addresses manually; hostnames, IP pools, and subnets map to diagram components, while DNS and NTP remain separate external service objects. DHCP, directory, syslog, mail, SNMP, storage/backup, and uncategorised infrastructure can be mapped independently. Values stay in the browser (localStorage) — credentials in the pasted JSON are never read or stored.
- Firewall request templates (CSV and Markdown) generated from the current filters: one rule row per component direction, port, and protocol, with concrete source/destination objects from the mapping, bidirectional flags from source classifications, and `<Component> IPs / FQDNs` placeholders for gaps.
- External internet destinations: internet domains named by the filtered records, grouped as Broadcom, VMware, and third-party, with connecting products, ports, and record counts; endpoint labels that are explicit domains carry a badge in the connection list. VCF 9.1 public URLs from the planning guide are included as cited documentation rows. A vendored copy of Broadcom KB 327186 remains as the legacy list for earlier VCF versions.
- Shareable URL query parameters for filters and selected view.
- Visible source timestamp, product/release coverage, snapshot download, and independence disclaimer.
- Keyboard-operable controls, labelled tables and inputs, live result counts, responsive layout, error and empty states.

## Data provenance and interpretation

`data/vcf-9.1.json` is a checked-in snapshot of the public API used by **https://ports.broadcom.com/**. Its `retrievedAt` field is the retrieval time, not a claim of product release date or completeness.

`scripts/update_data.py` reads:

1. `manage/view/v1/vcfversions` to identify the active VCF 9.1 version.
2. `manage/view/v1/vcfproductreleasemappings` to select that version's explicit product/release mappings.
3. `manage/view/v1/vmwareproducts/{productId}/listings1` for each mapped product.

API origin: `https://ports.esp.spespg1.vmw.saas.broadcom.com/`.

Only **published, active** entries with at least one explicitly mapped release ID are retained. Release memberships are intersected with the mapping; unrelated releases on shared records are excluded. The initial snapshot contains **1,209 entries across 20 products**. Mapping includes patch releases and add-ons with different version numbers (for example, Avi and vDefend). This is not a claim that every mapped product itself has release number 9.1.

Protocol and classification labels are normalised on import (and via `mise run normalize-snapshot`) only where the Ports API uses an obvious synonym: **TCP, UDP, ICMP, HTTPS, TCP/UDP, HTTP, TLS, TLS/TCP, gRPC/TCP, SSL, SOAP, ESP, NFS** stay distinct, and direction words collapse to **Inbound, Outbound, Both, N/A**. Functional scopes such as Management, User Interface, Ingestion, Cluster Internal, and VCenter Internal are kept as published. ICMP ports become `ICMP Type X/Code Y`, and surrounding whitespace on a port is removed. The full mapping lives in `scripts/data_normalize.py`.

Endpoint names, ports, classifications, purpose, and service descriptions are retained as source text. Entries are not split, silently combined, or deduplicated. The path diagram maps those exact endpoint labels to documented local presentation aliases in `topology.js`; unmatched labels remain visible under “Infrastructure & External Services”. This grouping is a navigation aid and does not alter exported records. The selected-path panel and diagram export explain every matching label pair: the matched text, whether an explicit internet domain forced the external box, and the one product-context rule. That rule is intentional: VMSP endpoints included in the `VCF Automation` release are presented at the Automation service boundary, while the same endpoint in `VCF Management Services` remains under Management Services. This exposes the source-backed Automation ↔ vCenter TCP 443 path without rewriting the underlying endpoint names.

The diagram layout is informed by Broadcom's public **VMware Cloud Foundation 9.1 Fleet Latency Logical Diagram v3**, available in the official tool's [VMware Cloud Foundation network diagrams](https://ports.broadcom.com/network-diagrams/VMware-Cloud-Foundation), and cross-checked against the VCF 9.1 documentation: the license server is a management-domain component and does not use the internet, while vDefend License Hub pools stay with vDefend. HCX is part of VCF Operations, identity broker and software depot are VCF management services components, and DSM, Avi, vDefend, and Protection & Recovery are advanced services. Active Directory, LDAP, and customer backup servers stay under external services. A combined `VCSA / ESXi` label is drawn to both vCenter and ESX. vDefend `Service IP Pool` labels stay on vDefend rather than on Supervisor. [VCF deployment documentation](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/deployment/deploying-a-new-vmware-cloud-foundation-or-vmware-vsphere-foundation-private-cloud-.html) identifies VCF Installer as the appliance that deploys or converges platform components, so its source-backed paths are presented under a dedicated node rather than VCF Management Services. SSP endpoints (SSP Installer, SSP Node/Service IP Pools) occur only in the vDefend product data and are therefore presented under vDefend. The project does not copy the diagram image, model latency thresholds, or claim that every port record is represented in the latency diagram. Use the official diagram and product documentation for latency requirements.

Matrix counts represent **source records**, not unique ports or firewall rules. Topology aliases are applied only by the explicit, tested rules in `topology.js`; they are not written back to the source snapshot or CSV export. “Both”, “bi-directional”, and other upstream classifications remain visible; the matrix does not invent reverse records. A blank matrix cell means no matching source record, not that traffic is forbidden or unnecessary.

The refresh command runs only on explicit request, not on page load or deployment. It writes the snapshot atomically after successful retrieval. Unknown upstream classification values are stored as `N/A` with the raw value in `classificationSource` and reported as data-quality warnings (also in the GitHub job summary), so a single upstream data error no longer blocks the refresh. The refresh refuses to replace the snapshot if it would lose more than 10 % of the rows or any product, unless run with `--force`. Review mapping, coverage, and row changes before committing a refresh. Public API schemas may change.

The external-domains view derives its domain list from text in the Ports snapshot and from cited documentation rows. Domains are never guessed. For VCF 9.1, the authoritative public URL list is the TechDocs page [Public URLs Required for Online Functionalities](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/planning-and-preparation/public-urls-required-for-vmware-cloud-foundation.html). That page sends earlier releases to KB 327186, which this project still vendors and labels as a legacy table. `data/vcf-9.1-docs.json` holds the cited requirements (public URLs, license-server boundaries, HCX CEIP, cloud proxy, vSAN KMS, and the 9.1 knowledge base articles that name a source, destination, and port). Each expanded row keeps the protocol and direction the page actually states; a page that only prints “443” is stored as protocol “Not specified”. Grouping treats vmware.com and legacy lastline.com (vDefend ATP cloud) as VMware-operated — VMware is a Broadcom division — while Dell/EMC, NVIDIA, Google, Microsoft, and CNCF domains remain third-party.

The environment mapping is processed entirely in the browser: the installer JSON is parsed once for addressing fields (hostnames, FQDNs, IP pools, subnets, DNS resolvers, and NTP servers) and then discarded; only the environment-object-to-address mapping is kept in localStorage and included in exports. DNS, NTP, DHCP, directory, syslog, mail, SNMP, and external storage endpoints retain separate firewall objects instead of inheriting every address from the broad topology node. Passwords and credentials are never extracted, stored, or exported. Firewall templates aggregate the source entries selected by the current filters. They preserve Ports-tool/documentation provenance and documentation citations, but can contain unspecified fields where a cited page names no protocol or port. They are request templates for network administrators, not validated firewall policies.

**Do not apply this dataset directly as a firewall policy.** Validate against the official tool, current product documentation, deployment topology, and enabled features. The project provides no guarantee of completeness or accuracy.

## Structure

- `index.html`, `styles.css`, `app.js`: single-page interface.
- `logic.js`: independently tested filtering, matrix aggregation, and CSV helpers.
- `topology.js`: tested logical component aliases, path selection, link aggregation, and highlighted port sets.
- `data/vcf-9.1.json`: source snapshot and coverage metadata.
- `data/vcf-9.1-docs.json`: cited VCF 9.1 TechDocs and knowledge base requirements, expanded into explorer rows at load time.
- `data/kb327186-urls.json`: vendored legacy public URL reference from Broadcom KB 327186 (`mise run refresh-kb-urls`).
- `vendor/`: locally hosted CDS design tokens, Clarity CSS, and upstream licenses.
- `scripts/`: snapshot refresh, KB reference refresh, and static build.
- `tests/`: Node unit tests, axe-core a11y shell checks, and an optional Camoufox UI smoke test.
- `mise.toml`: development tools and tasks.

## Third-party notices

Clarity CSS is vendored unmodified from `https://unpkg.com/@clr/ui@17.9.0/clr-ui.min.css` together with its required CDS design tokens from `https://unpkg.com/@cds/core@6.9.2/global.min.css`. Their MIT licenses are included in `vendor/CLARITY-LICENSE` and `vendor/CDS-LICENSE`. The Metropolis typeface (Clarity's brand font) is self-hosted from `@fontsource/metropolis@5.3.0`; its public-domain (Unlicense) notice is in `vendor/fonts/LICENSE`. Port data is attributed to Broadcom's public Ports and Protocols tool; no ownership or independent license over that source data is claimed. Review applicable upstream terms before redistributing it. No Broadcom branding or logo is used as this project's identity.

## Verification

`mise run build` installs Node test deps (`npm ci`), then runs the automated data/logic/a11y tests and syntax checks. For the optional browser smoke test, build first, then run `python tests/ui_smoke.py` using a Python environment with Camoufox and its browser installed. It serves `dist/` on an ephemeral localhost port, checks port-group expansion, list sorting/paging/details, matrix drilldown, URL restoration, empty states, and mobile overflow, and saves screenshots to a temporary directory. It uses a fresh browser context, not a personal profile. Camoufox is not required by the site or the normal build.

`tests/a11y.test.js` covers the static page shell with axe-core (WCAG 2 A/AA; color-contrast disabled under jsdom) plus skip-link, landmark, nav, and theme-switcher checks. Dynamic explorer widgets remain covered by the Camoufox smoke test rather than a full accessibility audit.
