# BizSheet Quote Calculator Lite 1.0.3 — docs, limitations, support

Download (host this zip): `bizsheet-quote-calculator-lite.zip`
Docs page to publish: https://dac296.github.io/bizsheet-website/quote-calculator-lite.html

## Requirements
WordPress 6.0+, PHP 7.4+ (declared in the plugin header and readme).

## Use
Shortcode `[bsx_quote_calculator]` (attrs currency, tax_rate, base_fee, button_text, button_link).
Settings (Settings > BizSheet Quote Calculator Lite): title, services `Name|price|unit` (first 8 shown), currency symbol or 3-letter code, base fee, tax %, minimum total, button text/link, accent colour.

## Maths — exactly as coded (docs/code contradiction fixed)
- Quantity per service is a whole number only (decimals rounded down, e.g. 1.9 counts as 1), clamped 0–999; unit price clamped 0–1,000,000; base fee/minimum clamped 0–1,000,000; tax rate clamped 0–100%.
- Subtotal = sum(quantity × unit price).
- Base fee added once and tax charged on (subtotal + base fee), **only when at least one service is picked**. Nothing picked ⇒ base fee, tax and total are all 0 (base fee is never charged on an empty estimate).
- After tax, if 0 < total < minimum total, total is raised to the minimum and a "minimum charge applied" note shows. The tax row still shows the pre-minimum tax calculation.
- Money formatted for the site locale (Intl.NumberFormat in JS; server-side NumberFormatter when available, otherwise a symbol map + number_format_i18n), including initial/no-JS amounts, so USD shows $0.00 before and after JS runs — never USD0.00. Currency setting/attribute is normalised: trimmed, max 8 chars, a 3-letter code is upper-cased (usd → USD), empty falls back to $.

## Limitations
Max 8 services. Lite does not collect entries, send email, export CSV, take payments or take bookings. Prices are public in page source. Estimate is not a binding quote. JavaScript required to update totals — without it, prices + contact button show with a note and copy/stepper buttons are hidden. Service lines that do not match `Name | price | unit`, or have a price of zero or less, are skipped on the front end and reported to admins in a dashboard notice with counts and a settings link. No valid services configured ⇒ visitors see a neutral "not available right now" notice (no settings instructions); site admins get a dashboard notice linking to settings. More than 8 valid services listed ⇒ admin notice that only the first 8 show.

## Full version claim — verified scope only
The only claimed difference: the full version removes the 8-service limit (unlimited services). No other feature difference is claimed — in particular no claim that it adds entries, email, CSV, payments or bookings.
Full: https://checkout.freemius.com/mode/dialog/plugin/50266/plan/89063/ — $39/year, 14-day refund, 40% affiliate through Freemius.

## Testing status — real WordPress staging, 2026-12-27
Tested on a real local WordPress 7.2 install (PHP 8.3.6, SQLite via the official SQLite Database Integration plugin): activation seeded default settings; settings saved through wp-admin (options.php) with currency normalisation; admin notice reported 2 malformed lines + 2 zero/negative-price services and disappeared after fixing the list; front-end page with two shortcodes rendered 2 independent calculators (HTTP 200); live totals/stepper/copy-summary verified in a DOM (jsdom) test against the real staging page (subtotal $275.00, total $330.00 with base fee + tax; copy text included lines, base fee, tax and total); uninstall deleted the plugin and removed the settings option. Staging also caught and fixed a real bug: inline-only CSS/JS did not print when the shortcode rendered after wp_head, so 1.0.3 ships real asset files. Not tested on a public production site or every theme — verify on your staging. See TEST-EVIDENCE.md.

## Support / maintenance
Maintained by BizSheet Templates, last updated 2026-12-27.
Docs: https://dac296.github.io/bizsheet-website/quote-calculator-lite.html
Contact: https://dac296.github.io/bizsheet-website/contact.html
