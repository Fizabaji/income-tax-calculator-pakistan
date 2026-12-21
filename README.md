# Income Tax Calculator Pakistan

A free browser-based salaried income tax estimator by [Earn Guide PK](https://earnguide4pk.blogspot.com/).

**Demo URL after successful deployment:** [Income Tax Calculator Pakistan](https://fizabaji.github.io/income-tax-calculator-pakistan/).

## Features

- Tax year 2027 (2026–27) and tax year 2026 (2025–26).
- Monthly and annual taxable salary input with an optional taxable annual bonus.
- Estimated annual tax, average monthly tax, annual and average monthly after-tax income, marginal rate and effective rate.
- Progressive salary tax slabs with a highlighted bracket and surcharge breakdown.
- Orange and white theme, Poppins typography, light/dark toggle and result circle.
- Calculate button, reset, copy results and responsive layout.
- All calculations run in the browser; no account, backend or API key is required. Poppins is loaded from Google Fonts, with fallback fonts if unavailable.

## Run locally

Open `index.html` in a modern browser. No build step is needed.

## Deploy with GitHub Pages

Create the public repository `income-tax-calculator-pakistan` and upload `index.html` and `README.md` to its root. In Settings → Pages select **Deploy from a branch**, choose **main** and **/ (root)**, and save.

## Example checks (salary only)

| Monthly taxable salary | Tax year | Estimated average monthly tax |
| --- | --- | --- |
| PKR 50,000 | 2027 | PKR 0 |
| PKR 150,000 | 2027 | PKR 6,000 |
| PKR 150,000 | 2026 | PKR 6,000 |

## Sources and limitations

- [FBR withholding tax rate cards](https://www.fbr.gov.pk/withholding-taxes-rate-card/174298/174301)
- [Income Tax Ordinance amended through 30 June 2026](https://download1.fbr.gov.pk/Docs/2026724177725705IncomeTaxOrdinanace2001.pdf)
- [Finance Act 2025](https://download1.fbr.gov.pk/Docs/2025629106147620FInanceAct2025.pdf)

Independent estimation tool for salary-only taxable income up to PKR 100 million annually; not affiliated with FBR. Excludes super tax, tax credits, exemptions, other income and payroll deductions, and withholding adjustments. Monthly figures are annual averages. This is not a tax filing service. Consult FBR or a qualified tax professional for individual filing circumstances.

Created for [Earn Guide PK](https://earnguide4pk.blogspot.com/).
