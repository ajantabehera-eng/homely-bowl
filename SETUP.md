# Homely Bowl — Setup Checklist (v2: Halwa & Lemon Rice)

Separate stack from LBBW and Stitches & Smiles — new Sheet, new Apps Script deployment, new Razorpay account section, new Drive folder. Don't mix them.

**Estimated setup time: ~35–40 minutes total**
- Google Sheet — 5 min
- Drive folder — 2 min
- Apps Script paste + deploy — 10 min
- Razorpay Payment Pages + webhook — 10 min
- index.html config edits — 5 min
- End-to-end test order — 5–8 min

## 1. Google Sheet
Create a new Sheet with three tabs:
- **Orders** — Timestamp | Event | OrderID | Name | Email | Phone | Item | Amount | Status | PaymentID | PaidAt
- **Debug** — Timestamp | PaymentID | RawPayload
- **Feedback** — Timestamp | Event | Name | Item | Rating | Comment | Consent | PhotoURL | Published | Phone | ThankYouLink | ThankYouSent

Copy the Sheet ID from its URL (the long string between `/d/` and `/edit`).

## 2. Google Drive folder (for customer photos)
Create a folder, e.g. "Homely Bowl Photos". Copy its folder ID from the URL.

## 3. Apps Script
1. In the Sheet: Extensions > Apps Script.
2. Paste in `Code.gs`.
3. Set `SHEET_ID` and `DRIVE_FOLDER_ID` at the top.
4. Deploy > New deployment > type: Web app > Execute as: Me > Who has access: Anyone.
5. Copy the Web App URL.

## 4. Razorpay
1. Create two Payment Pages: Halwa ₹31 and Lemon Rice ₹31. (Priced at ₹31, not ₹30 — after Razorpay's transaction fee is deducted, you still net roughly ₹30. Double-check the exact fee percentage in your Razorpay dashboard's settlement section, since it varies by payment method.)
2. On each, add custom notes fields:
   - `type` = the item id (`halwa` or `lemon-rice`)
   - `event` = the same EVENT_ID you set in index.html (currently `2026-07-rathyatra-shreeram-whitefield`)
   This is how the webhook routes and tallies correctly, and how future markets stay separate.
3. Settings > Webhooks > Add webhook:
   - URL: the Web App URL from step 3
   - Active events: `payment.captured`
   - Set a secret, paste it into `RAZORPAY_WEBHOOK_SECRET` in Code.gs.
4. Copy each Payment Page link into `ITEMS` in `index.html`.

## 4a. Two layers of "stop accepting orders"
- **Razorpay side:** set a Page Expiry Date on each Payment Page (Page Settings → uncheck "No Expiry" → set `20-07-2026`) so the payment link itself stops working after the event.
- **Site side:** the order form automatically stops accepting new submissions at **20th July 2026, 12:00 AM** (midnight going into the 20th) — set via `EVENT_END` in `index.html`. After that moment, anyone scrolling to the order section sees a friendly "this event has wrapped up" message instead of the form, so nobody fills it out and gets sent to an expired payment link. The feedback form and gallery stay open indefinitely — no reason to cut those off.

## 5. index.html — edit before publishing
- `WEB_APP_URL`, `WEBSITE_URL`, `UPI_ID`
- `EVENT_ID` — unique per market (change this for every future flea market)
- `ITEMS` — names, prices, descriptions, Razorpay links (add more items here for future markets — everything else on the page reads from this list automatically)
- WhatsApp number (currently placeholder `919999999999`)
- Stitches & Smiles and LBBW links in the promo section are already live (`https://stitches-and-smiles.netlify.app` and `https://little-business-big-website.netlify.app`)
- Gallery placeholders → real photos once ready

## 6. Feedback photo — automatic, no review step, auto-compressed
Customers can optionally attach a photo (selfie or upload) with their feedback, gated only by the consent checkbox on the form. Before it's ever sent, the browser resizes it to a max width of 1200px and compresses it to a light JPEG — so Drive storage and page-load stay mobile-friendly with zero cleanup work from you after the market. If they tick consent, the photo goes live on the site's gallery automatically.

If you ever want to pull a specific photo down later, open the Feedback sheet and set that row's `Published` to `FALSE`.

## 7. Saying thank you on WhatsApp
If a customer leaves their WhatsApp number with their feedback, a personalized thank-you message (with links to Stitches & Smiles and LBBW) is ready and waiting for them automatically.

WhatsApp doesn't offer a free way to send messages with zero manual step — that requires their paid, approval-gated Business API. This is the fastest realistic version instead:

1. Open your Feedback Google Sheet.
2. Menu bar: **Homely Bowl > Send Thank-You Messages**.
3. A sidebar lists everyone who left a number and hasn't been thanked yet.
4. Tap **Send on WhatsApp** next to a name — WhatsApp opens with the message already typed. Hit send in WhatsApp. That row is automatically marked as done.

No copying, no typing, just tap through the list — realistic to do in a few minutes even after a busy day.

## 8. Today's live tally
The "Today at the stall" counter reads directly from the Orders sheet, counting Paid rows per item for the current EVENT_ID, plus a distinct-customer "People served" count. Refreshes every 15 seconds. There's no public list of who's ordered — instead, each customer sees their own order number privately, right when they submit the order form (e.g. "You're our 12th customer today!"), before being redirected to pay.

## 8a. Owner dashboard (for you, not the public)
In the Sheet menu: **Homely Bowl > View Today's Dashboard**. Pick an event from the dropdown and see total revenue, orders, people served, best-selling item, average rating, and feedback count — all computed live from the same sheet, nothing to calculate by hand.

## 9. Scaling to future flea markets
For each new market:
1. Pick a new `EVENT_ID` (e.g. `2026-09-diwali-mela`).
2. Create fresh Razorpay Payment Pages if prices/items change, with `event` notes set to the new ID.
3. Update `ITEMS` in index.html if the menu changes.
Everything else — Sheet, Apps Script, Drive folder, webhook — stays the same and just keeps accumulating history, cleanly separated by event.

## 10. Test before the market
Run one real ₹31 test order end-to-end: submit the order form, pay via the Razorpay link with the same email, confirm the Orders row flips from Pending to Paid, and the tally updates.

## 11. Print
- UPI QR and Feedback QR (both in the QR section on the page). UPI QR comes first — that's the primary one, print it largest — since people naturally scan to pay before they've tasted anything to give feedback on. Feedback QR is the secondary one, for after they've eaten; it opens the full site (nav bar included), starting scrolled to the review form with the camera-ready selfie option.

**Worth remembering:** the UPI QR is a direct payment, completely separate from the order form and Razorpay. It's kept as a no-friction option for people who don't want to fill anything in — but sales through it won't appear in the live tally or the Orders sheet automatically. If someone pays that way, you'll want to jot it down yourself (a quick tally mark on paper works fine) so your end-of-day numbers stay accurate.

## 12. Accounting note — Razorpay account sharing (for tax/audit records)

**Status as of 19 July 2026:** Homely Bowl's Payment Pages are running under the existing "Little Business, Big Website" Razorpay account (MID `TAV3cTw2cezwMJ`), not a separate one. A dedicated Homely Bowl merchant account could not be created through Razorpay's self-serve "Create A New Account" flow after multiple attempts — this can be revisited with Razorpay support later if a fully separate account becomes necessary.

**What this means in practice:**
- Homely Bowl and LBBW income are **not mixed in your own records** — the Google Sheet (Orders tab) is the authoritative, clean source of Homely Bowl income, filtered by `Event = 2026-07-rathyatra-shreeram-whitefield`. Nothing from LBBW ever enters this sheet.
- Homely Bowl income **is mixed in Razorpay's own settlement/transaction reports**, since both businesses' payments settle to the same bank account under the same MID.

**To reconcile for tax filing or an audit, pull a clean Homely Bowl-only export from Razorpay:**
1. Razorpay Dashboard → **Transactions** (or **Reports**) → export as CSV/Excel for the relevant date range.
2. Each transaction carries the `type` and `event` notes attached at Payment Page creation — these show as columns in the export, or when you open an individual transaction.
3. Filter/sort rows where `event = 2026-07-rathyatra-shreeram-whitefield` to isolate Homely Bowl's transactions from LBBW's.
4. Cross-check the total against the Owner Dashboard's "Total revenue" figure (Homely Bowl menu → View Today's Dashboard) — they should match.

**One-line explanation to keep on hand** (for a CA, auditor, or future you): *"Homely Bowl operated under the LBBW Razorpay account starting 19 July 2026 due to account-creation issues on Razorpay's end; transactions are identifiable via the Payment Page name and the `event` note attached to each transaction."*
