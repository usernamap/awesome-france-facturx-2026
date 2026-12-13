# Awesome France Factur-X 2026 & EU E-Invoicing (EN 16931) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Curated technical reference, specifications, error-code cheat sheets, open-source libraries, and live developer APIs for **France's mandatory B2B e-invoicing reform (Sept 2026 / Sept 2027)**, **Factur-X / ZUGFeRD PDF/A-3**, **Peppol BIS 3.0 UBL 2.1**, **EU VIES Art. 138**, and **INSEE SIRENE KYB**.

> **Pure Documentation & Open Reference Repository**: Zero local binary distributed; all code snippets are copy-paste REST/YAML/JSON recipes.

---

## 1. France E-Invoicing Calendar (`2026–2027`)

| Milestone | Legal Requirement (Art. 91 Loi de Finances 2024 / CGI) | Scope |
| :--- | :--- | :--- |
| **Sept 1, 2026** | **Mandatory reception** of electronic invoices via a certified **Plateforme Agréée (PA / ex-PDP)** | **All French VAT-registered companies** (incl. EI / Micro-entreprises / TPE / PME) |
| **Sept 1, 2026** | **Mandatory emission** + e-reporting | Large enterprises & ETI |
| **Sept 1, 2027** | **Mandatory emission** + e-reporting | SMEs (PME), TPE & micro-enterprises |

### 4 Mandatory Mentions Added by Décret n° 2022-1299
1. **Buyer SIREN** (`BT-47`, 9-digit Luhn-verified).
2. **Delivery address** (if different from billing address).
3. **Operation category** (`livraison de biens`, `prestation de services`, or `opération mixte`).
4. **Option for VAT payment on debits** (`Option pour le paiement de la taxe d'après les débits`), where applicable.

---

## 2. EN 16931 Arithmetic & Rejection Rules Cheat Sheet (CII & Peppol UBL 2.1)

| Rule Code | Business Term | Exact Formula / Constraint | Interactive Fixer |
| :--- | :--- | :--- | :--- |
| `BR-02` | `BT-1` Invoice Number | Non-empty unique invoice identifier | [EN 16931 Error Decoder](https://compliance.bltech.tech/fr/erreurs-factur-x-en16931) |
| `BR-03` | `BT-2` Issue Date | Valid Gregorian calendar date (`YYYYMMDD` format `102` in CII, `YYYY-MM-DD` in UBL 2.1) | [Factur-X Validator](https://compliance.bltech.tech/fr/validateur-factur-x) |
| `BR-16` | Invoice Lines | At least 1 line item (`IncludedSupplyChainTradeLineItem` / `InvoiceLine`) | [Factur-X Generator](https://compliance.bltech.tech/fr/generateur-factur-x) |
| `BR-CO-10` | `BT-106` Line Total | $\sum \text{LineNetAmount} = \text{BT-106}$ (tolerance `<= 0.005`) | [Validate PDF/XML](https://compliance.bltech.tech/tools/factur-x-validator) |
| `BR-CO-13` | `BT-109` Tax Basis | $\text{BT-109} = \text{BT-106} - \text{BT-107 (allowances)} + \text{BT-108 (charges)}$ | [Validate PDF/XML](https://compliance.bltech.tech/tools/factur-x-validator) |
| `BR-CO-15` | `BT-112` Grand Total | $\text{BT-112} = \text{BT-109} + \text{BT-110 (VAT in invoice currency)}$ | [Validate PDF/XML](https://compliance.bltech.tech/tools/factur-x-validator) |
| `BR-CO-16` | `BT-115` Due Payable | $\text{BT-115} = \text{BT-112} - \text{BT-113 (prepaid)} + \text{BT-114 (rounding)}$ | [Validate PDF/XML](https://compliance.bltech.tech/tools/factur-x-validator) |

---

## 3. Official Standards & Government Registries

- **[FNFE-MPE Factur-X 1.07 Specification](https://fnfe-mpe.org/factur-x/)** — Official French-German hybrid PDF/A-3 + CII EN 16931 standard.
- **[CEN EN 16931 Schematron & Validation Artefacts](https://github.com/ConnectingEurope/eInvoicing-EN16931)** — Official European Commission CEF validation rules.
- **[DGFiP / Impots.gouv.fr E-Invoicing Portal](https://www.impots.gouv.fr/professionnel/je-passe-la-facturation-electronique)** — Official French tax authority specs & PA directory.
- **[European Commission VIES REST API](https://ec.europa.eu/taxation_customs/vies/)** — Live intra-EU VAT verification & Directive 2006/112/EC Art. 138 `consultation_number`.
- **[DINUM / INSEE Recherche d'Entreprises API](https://recherche-entreprises.api.gouv.fr/)** — Official French SIREN / SIRET active/ceased legal status API.

---

## 4. Open-Source Libraries & Hosted Compliance APIs

### Open-Source Libraries (Self-Hosted)
- **[akretion/factur-x](https://github.com/akretion/factur-x)** (Python) — Embed & extract Factur-X XML in PDF/A-3 documents.
- **[ZUGFeRD/mustangproject](https://github.com/ZUGFeRD/mustangproject)** (Java) — ZUGFeRD / Factur-X PDF/A-3 writer & validator.
- **[horstoeko/zugferd](https://github.com/horstoeko/zugferd)** (PHP) — Read/write Factur-X / ZUGFeRD / Order-X documents.
- **[itplr-kosit/validator](https://github.com/itplr-kosit/validator)** (Java) — Official German KoSIT XRechnung / EN 16931 validator.

### Hosted tools and API

**Essayer avec deux factures.** [Ouvrez le CSV d’exemple](https://compliance.bltech.tech/fr/convertir-csv-en-factur-x#two-invoices), générez le lot et comparez les deux PDF aux lignes du CSV. Le ZIP contient aussi un manifeste SHA-256. [Vérifiez une facture](https://compliance.bltech.tech/fr/validateur-factur-x) avant d’intégrer ce flux à votre logiciel.

BLTECH exploite cette API. L’essai fonctionne sans clé. [Comparez les limites gratuites, le pack ponctuel et les abonnements](https://compliance.bltech.tech/fr/tarifs). Pour une recherche en ligne, VIES reçoit le numéro de TVA et, si vous le fournissez, celui du demandeur. L’API Recherche d’entreprises reçoit le SIREN. OpenPeppol reçoit un identifiant ou, lors d’une recherche par nom, le nom et le pays éventuel.

- **[Vérification IBAN et BIC en lot](https://compliance.bltech.tech/fr/verification-iban-en-lot)** — Comparez le pays et la clé de contrôle. Vérifiez le titulaire du compte par un canal indépendant.
- **[BLTECH compliance API](https://compliance.bltech.tech/)** — [REST requests](https://compliance.bltech.tech/docs/api), [27 MCP tools](https://compliance.bltech.tech/docs/mcp) and A2A. To authenticate a receipt, check both `server_authenticated: true` and `verification_status: "authenticated"` in the [verifier](https://compliance.bltech.tech/tools/verify-receipt). A checksum alone cannot identify the server.
  - **1-Call France 2026 E-Invoicing Readiness Audit (Live INSEE GE/ETI vs PME + VIES Art. 138 + OpenPeppol `0225` + CSV Batch)**: [`/fr/test-eligibilite-facture-electronique-2026`](https://compliance.bltech.tech/fr/test-eligibilite-facture-electronique-2026) · [`POST /v1/readiness/einvoice-2026`](https://compliance.bltech.tech/tools/einvoice-readiness-2026)
  - **Bidirectional E-Invoice Converter (Peppol UBL 2.1 / XRechnung 3.0 ↔ Factur-X CII ↔ Hybrid PDF/A-3 + EPC SEPA QR)**: [`POST /v1/convert/einvoice`](https://compliance.bltech.tech/tools/ubl-to-facturx) · [Français](https://compliance.bltech.tech/fr/convertir-ubl-factur-x) · [XRechnung -> ZUGFeRD PDF](https://compliance.bltech.tech/de/xrechnung-zu-zugferd-pdf)
  - **Live OpenPeppol Participant Lookup (FR `0225`/`0002`, BE `0208`/`9925`, EU-27) & Bulk Peppol Batch Audit**: [`POST /v1/verify/peppol`](https://compliance.bltech.tech/tools/peppol-lookup) · [Français](https://compliance.bltech.tech/fr/verification-peppol) · [Belgium Peppol 2026](https://compliance.bltech.tech/be/peppol-2026-api) · [Batch CSV](https://compliance.bltech.tech/tools/batch-validator)
  - **Create a hybrid PDF from structured data or attach matching XML to a supported PDF** — [`POST /v1/embed/facturx-pdf`](https://compliance.bltech.tech/tools/pdf-to-facturx) · [Français](https://compliance.bltech.tech/fr/convertir-pdf-en-factur-x) · [Guide Stripe -> Factur-X](https://compliance.bltech.tech/fr/stripe-vers-factur-x) · [ZUGFeRD DE](https://compliance.bltech.tech/de/zugferd-facturx-api)
  - **Generate EPC069-12 / GiroCode SEPA Payment QR Code (Vector SVG + ISO 11649 RF)**: [`POST /v1/generate/epc-qr`](https://compliance.bltech.tech/tools/epc-sepa-qr) · [Français](https://compliance.bltech.tech/fr/generateur-qr-code-sepa-epc) · [GiroCode DE](https://compliance.bltech.tech/de/girocode-epc-qr-api)
  - **Generate & Pre-Flight Validate ISO 20022 SEPA Credit Transfer XML (`pain.001.001.03` / `.09`, Qonto/Shine/BNP/SG/Sparkasse)**: [`POST /v1/generate/sepa-pain001`](https://compliance.bltech.tech/tools/sepa-pain001) · [`POST /v1/validate/sepa-pain001`](https://compliance.bltech.tech/fr/validateur-sepa-xml-pain001) · [Générateur FR](https://compliance.bltech.tech/fr/generateur-sepa-xml-pain001)
  - **Generate EN 16931 Factur-X CII & Peppol UBL 2.1 XML from JSON**: [`POST /v1/generate/facturx-xml`](https://compliance.bltech.tech/tools/facturx-generator) · [Français](https://compliance.bltech.tech/fr/generateur-factur-x)
  - **Extract & Audit Factur-X PDF/A-3 + Live Seller/Buyer INSEE & VIES Cross-Check**: [`POST /v1/audit/facturx-2026`](https://compliance.bltech.tech/tools/factur-x-validator) · [Français](https://compliance.bltech.tech/fr/validateur-factur-x)
  - **1-Call EU/FR Supplier KYB (INSEE SIRENE + VIES Art. 138 + IBAN checksum)**: [`POST /v1/kyb/eu-supplier`](https://compliance.bltech.tech/tools/kyb-supplier) · [Français](https://compliance.bltech.tech/fr/verification-fournisseur-kyb)
  - **Receipt verification (SHA-256 & HMAC)**: [`POST /v1/receipts/verify`](https://compliance.bltech.tech/tools/verify-receipt)
  - **Bulk CSV Batch Validator (SIREN, 31-Country VAT, IBAN)**: [`/tools/batch-validator`](https://compliance.bltech.tech/tools/batch-validator)
  - **Integration examples and the 28-request Postman collection** — [`usernamap/eu-b2b-compliance-mcp`](https://github.com/usernamap/eu-b2b-compliance-mcp)

---

## 5. 31/31 European VAT Formats & Interactive Check-Digit Reference

| Country | Prefix | Local Name | Format | Live Interactive Validator |
| :--- | :---: | :--- | :--- | :--- |
| **France** | `FR` | Numéro TVA intracommunautaire | `FR` + 2 chars + 9-digit SIREN | [Validate FR VAT](https://compliance.bltech.tech/vat/fr) |
| **Germany** | `DE` | USt-IdNr. | `DE` + 9 digits (ISO 7064 Mod 11,10) | [Validate DE VAT](https://compliance.bltech.tech/vat/de) |
| **Italy** | `IT` | Partita IVA | `IT` + 11 digits (+ province code) | [Validate IT VAT](https://compliance.bltech.tech/vat/it) |
| **Spain** | `ES` | NIF / CIF / NIE | `ES` + 9 alphanumeric | [Validate ES VAT](https://compliance.bltech.tech/vat/es) |
| **Netherlands** | `NL` | Btw-identificatienummer | `NL` + 9 digits + `B` + `01..99` | [Validate NL VAT](https://compliance.bltech.tech/vat/nl) |
| **Belgium** | `BE` | BTW-nummer / TVA | `BE` + 10 digits (Mod 97) | [Validate BE VAT](https://compliance.bltech.tech/vat/be) |
| **Poland** | `PL` | NIP | `PL` + 10 digits (Mod 11) | [Validate PL VAT](https://compliance.bltech.tech/vat/pl) |
| **United Kingdom** | `GB` | UK VAT Number | `GB` + 9 or 12 digits (HMRC Mod 97/9755) | [Validate GB VAT](https://compliance.bltech.tech/vat/gb) |
| **Switzerland** | `CH` | UID / MWST / TVA | `CHE` + 9 digits + `MWST\|TVA\|IVA` | [Validate CH VAT](https://compliance.bltech.tech/vat/ch) |
| **Austria** | `AT` | UID-Nummer | `ATU` + 8 digits | [Validate AT VAT](https://compliance.bltech.tech/vat/at) |
| **Ireland** | `IE` | Irish VAT | `IE` + 8 or 9 chars (`W`/`H` rules) | [Validate IE VAT](https://compliance.bltech.tech/vat/ie) |
| **Portugal** | `PT` | NIF / NIPC | `PT` + 9 digits | [Validate PT VAT](https://compliance.bltech.tech/vat/pt) |
| **Sweden** | `SE` | Momsregistreringsnummer | `SE` + 10 digits + `01` | [Validate SE VAT](https://compliance.bltech.tech/vat/se) |
| **Luxembourg** | `LU` | Numéro TVA | `LU` + 8 digits (Mod 89) | [Validate LU VAT](https://compliance.bltech.tech/vat/lu) |
| **31 VAT formats** | `EU-27 + XI + GB + CH + NO` | Local format checks | Live checks depend on VIES eligibility and availability | [AT](https://compliance.bltech.tech/vat/at) · [BG](https://compliance.bltech.tech/vat/bg) · [CY](https://compliance.bltech.tech/vat/cy) · [CZ](https://compliance.bltech.tech/vat/cz) · [DK](https://compliance.bltech.tech/vat/dk) · [EE](https://compliance.bltech.tech/vat/ee) · [EL](https://compliance.bltech.tech/vat/el) · [FI](https://compliance.bltech.tech/vat/fi) · [HR](https://compliance.bltech.tech/vat/hr) · [HU](https://compliance.bltech.tech/vat/hu) · [LT](https://compliance.bltech.tech/vat/lt) · [LV](https://compliance.bltech.tech/vat/lv) · [MT](https://compliance.bltech.tech/vat/mt) · [NO](https://compliance.bltech.tech/vat/no) · [RO](https://compliance.bltech.tech/vat/ro) · [SI](https://compliance.bltech.tech/vat/si) · [SK](https://compliance.bltech.tech/vat/sk) · [XI](https://compliance.bltech.tech/vat/xi) |

---

## Contributing
Pull requests adding open-source Factur-X/Peppol tools, Schematron resources, official European tax authority APIs, or verified integration templates are welcome under MIT license.

- **Lecteur Factur-X PDF/A-3 & XML EN 16931 (+ Extracteur JSON ERP)**: [Lecteur Factur-X en ligne](https://compliance.bltech.tech/fr/lecteur-factur-x-xml)

- **Prélèvement SEPA XML ISO 20022 (`pain.008`) + Vérificateur ICS (Mod-97)** : [Générateur & Validateur pain.008 FR](https://compliance.bltech.tech/fr/prelevement-sepa-xml-pain008) — contrôle ICS EPC016-08, mandats RUM (`MndtId`/`DtOfSgntr`), CORE/B2B & `CtrlSum` au centime (`POST /v1/generate/sepa-pain008` & `/v1/validate/sepa-pain008`).

- **Lecteur & Rapprochement Relevé Bancaire ISO 20022 (`camt.053` / `camt.054`)** : [Lecteur CAMT.053 FR vers JSON/CSV](https://compliance.bltech.tech/fr/lecteur-camt053-xml) — parité soldes OPBD/CLBD au centime, détection auto OGM/RF/QRR (`POST /v1/parse/sepa-camt`).

- **Audit de lot multi-factures 2026 & Export CSV Comptable (Pennylane / Odoo / Cegid)** : [Audit de Lot FR](https://compliance.bltech.tech/fr/audit-lot-factures-2026) — extraction HT/TVA/TTC & N° bon de commande `BT-13` (Chorus Pro / GE-ETI).

## Nouveaux Outils Lot CSV / Excel -> Factur-X PDF/A-3 (.zip) & SEPA XML

- **[Convertisseur Visuel XML Factur-X / UBL / XRechnung -> PDF/A-3B lisible](https://compliance.bltech.tech/fr/convertir-xml-factur-x-en-pdf)** — Visualisez instantanément n'importe quel fichier XML e-facture européen (7 formats : Factur-X CII, Peppol UBL, XRechnung, FatturaPA, KSeF, Facturae, ebInterface) en facture A4 lisible et téléchargez un PDF/A-3B hybride avec QR SEPA EPC069-12.
- **Registre Excel / CSV -> Lot de factures Factur-X PDF/A-3 (+ QR SEPA EPC) en `.zip`** : [Convertir CSV / Excel en Factur-X PDF/A-3 (.zip)](https://compliance.bltech.tech/fr/convertir-csv-en-factur-x) (`audit-manifest.csv` avec reçus cryptographiques `SHA-256`, 0 stockage)
- **Excel / CSV -> Fichier XML SEPA bancaire (`pain.001` & `pain.008`)** : [Convertir CSV / Excel en XML SEPA](https://compliance.bltech.tech/fr/convertir-csv-en-sepa-xml) (Qonto, Shine, BNP, SG)
- **Testeur REST API Interactif** : [REST API Live Runner](https://compliance.bltech.tech/docs/api)
