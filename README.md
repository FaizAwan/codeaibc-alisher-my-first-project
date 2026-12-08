# DoseLedger: Pharmacy & Medical Store Management (Demo)

DoseLedger is a front-end demo of a back-office system for pharmacies and medical stores. It covers inventory, medicine expiry tracking, point of sale, prescription management, suppliers and purchase orders, and reports.

Tagline: *Every dose, accounted for.*

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Public sign-in and landing page (indexable) |
| `dashboard.html` | KPIs, low-stock alerts, expiry timeline, recent sales |
| `inventory.html` | Stock table with category tabs and batch details |
| `medicine-form.html` | Add or edit a medicine batch with native validation |
| `sales.html` | Point of sale, Rx reference field, confirmation panel, printable receipt |
| `prescriptions.html` | Prescription queue with stage progress |
| `suppliers.html` | Supplier cards and purchase-order status |
| `reports.html` | Weekly sales bar chart, category bars, printable summary |
| `404.html` | Styled not-found page |

Shared styles live in `css/styles.css`, which includes design tokens, responsive layout and a print stylesheet.

## How to open

1. Download or unzip the project folder.
2. Open `index.html` in a modern browser (Chrome, Firefox, Safari or Edge).
3. Navigate with the sidebar, or use the links on each page.

No installation, server or build step is required.

## Demo data and limitations

- All medicines, batches, patients, prescribers, suppliers, sales and figures are fictional.
- The sign-in form does not authenticate. The "Sign in" button simply opens the dashboard.
- Forms do not save data. Save and Complete sale actions show a demo confirmation panel only.
- Because there is no JavaScript, the mobile menu, tabs, expandable details and confirmation panels use checkboxes, radio buttons, `:target` and `<details>`. Clicking a `:target` link updates the page URL hash.
- The currency symbol is defined once in `css/styles.css` as `--currency`.

## SEO

- `index.html` contains a unique title, meta description, canonical link, Open Graph and Twitter tags, and Schema.org `SoftwareApplication` JSON-LD.
- Internal pages use `noindex, nofollow`.
- `robots.txt` allows the public page and disallows internal pages. `sitemap.xml` lists the public page only.
- Replace `https://example.com/doseledger/` in `index.html`, `robots.txt` and `sitemap.xml` with your real domain before publishing.

## Accessibility and QA notes

- Skip links, landmarks, one `h1` per page and labelled forms are included.
- Focus rings are visible, and interactive targets are at least 44 px.
- Tables scroll horizontally inside their container on small screens.
- Reduced motion is respected.
- Test with keyboard-only navigation and at 360, 768, 1024, 1440 and 1920 px before production use. These checks have not been run automatically for this demo, so do not treat any score as verified until you test it.