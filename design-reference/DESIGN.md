# AgriProcure UI redesign

Visual reference: `screens/*.html` (open in a browser) and `screenshots/*.png`.

## Rules for implementation
- Restyle only. Keep existing routes, API calls, data binding, form names and validation.
- Data in these files is sample data. Never hard-code it.
- Keep the app's current framework. Do not copy inline styles; turn them into reusable CSS or components.

## Tokens
| Token | Value |
| --- | --- |
| Font | Instrument Sans, system-ui |
| Page background | #F6F7F4 |
| Surface | #FFFFFF |
| Text / muted | #17221C / #5B675F |
| Border / row divider | #E5E8E3 / #EDEFEB |
| Primary green / soft | #1F5C3A / #EDF3EE |
| Warning text / bar | #9A4A12 / #B4651D |
| Radius | cards 14px, controls 8px, badges pill |
| Spacing | page padding 28px 32px, section gap 16-20px |

Status badges (background / text): Completed, Open, Settled #E8F2EA / #1F5C3A; Pending #FBF0DC / #7A4D0B; Scheduled #E9EEF8 / #2E4A86; In progress #E3F0F2 / #155A66.

## Components to build first
Sidebar, page header, card, button (primary, secondary, icon), form field, table, status badge, progress bar.

## Behaviour (not wired in the static HTML)
- Assaying: net = gross - tare; payout = net x MSP; warn when moisture exceeds the crop limit or gross is not above tare.
- Ledger: "Release DBT" opens a confirmation showing farmer, amount and account, with Cancel and Confirm release.
- Booking: each token has one primary action; Cancel sits in the "..." menu. Show "N days overdue" for active tokens past their slot date.
- Farmers: quota bar turns amber at 85% used.
