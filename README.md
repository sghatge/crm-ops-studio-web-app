# CRM Ops Studio (North America)

A single-page web app for checking CRM campaigns before they go out. Everything runs in the browser: there is no backend, it works offline once loaded, and history is saved in the browser's `localStorage`.

Open `index.html` in a browser to use it.

## 1. Campaign QA Checker

Paste a campaign (email HTML or proof, push, SMS or WhatsApp) and get a score out of 100 with a Red / Amber / Green badge (Green 85+, Amber 60–84, Red below 60).

Deductions, each applied once:

| Rule | Points |
| --- | --- |
| Missing unsubscribe, preference center, postal address or required legal disclaimer | −30 |
| Link missing `utm_source`, `utm_medium` or `utm_campaign` | −20 |
| Personalization token without a fallback | −15 |
| Subject empty or over 60 characters (push title: over 50) | −10 |
| Preheader empty or the same as the subject | −5 |
| Image without alt text, or with placeholder alt text | −5 |
| `http://` link, placeholder link (`[LINK]`, `example.com`, `#`) or missing push deep link | −10 |

It also checks:

- **Market:** US (CAN-SPAM) or Canada (CASL contact method, French reminder for Quebec).
- **Legal and offer terms:** FDA nicotine warning and 21+, alcohol 21+ wording, footnote markers (`*`, `**`) with matching disclaimers, expired offer dates, copyright year.
- **Adobe Campaign proofs:** mirror links, tracked redirects (`/r/?id=`) and tracking pixels are recognised and not scored for UTM; app links (OneLink) are treated as app links.
- **Channels:** push title and body length and deep link; SMS STOP, HELP, "Msg & data rates may apply" and segments; WhatsApp body length and template variables.

Results include a fix list, a live preview, a copyable report and a history that can be copied as CSV.

## 2. UTM + Naming Builder

Builds campaign names (date, market, brand, channel, type, name, segment, version), cleans UTM values, tags single URLs or a list of URLs, and keeps a history. "Send to QA checker" copies the name and URL into tab 1.

## Sample content

**Larkspoke Market is an invented retail brand.** Its name, logo, colours, offers, segment codes and links are sample data, and the links use the reserved `.example` domain so they never open a real site. To use your own brand name, change `BRAND` near the top of the script in `index.html`.

The built-in samples are illustrative. The email sample is an original proof-style email written to show typical findings; it is not a real send, and its tracking IDs are zeros.
