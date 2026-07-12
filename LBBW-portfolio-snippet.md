# Adding Homely Bowl to LBBW's Portfolio

Your LBBW site already features Stitches & Smiles as a live case study. This is a matching card for Homely Bowl as your second — I don't have your actual LBBW `index.html` in this session, so I can't insert it directly yet. Upload that file in a new message and I'll drop this in at the right spot with matching styling.

For now, here's a portfolio-card snippet in plain HTML that should sit comfortably next to a Stitches & Smiles card of similar structure. Adjust class names to match whatever your existing portfolio cards use.

```html
<div class="portfolio-card">
  <h3>Homely Bowl</h3>
  <p class="tag">Live Event Commerce Platform · Automated payments & feedback</p>
  <p>
    A pop-up commerce platform (Halwa & Lemon Rice, ₹31 each) built to prove
    the same stack works for a live, in-person event — not just an
    online shop. Live sales tally, Razorpay auto-matching, and a
    self-serve customer feedback + photo wall, all running on the same
    Apps Script + Sheets backend used for Stitches & Smiles.
  </p>
  <ul class="case-study-points">
    <li>Live "sold today" counter per item, no manual tallying</li>
    <li>QR-code entry points for payment, website, and feedback</li>
    <li>Customer photos auto-compressed and published with one tap of consent</li>
  </ul>
  <a href="https://homelybowl.netlify.app" target="_blank" rel="noopener" class="btn">
    See the live site
  </a>
</div>
```

**What this case study demonstrates for future clients:** the same core system (order logging → payment webhook → automatic matching) scales from an ongoing online shop down to a single-day, high-traffic, in-person event — which is a useful proof point for prospective clients running pop-ups, markets, or short-term sales.

Once you share the LBBW file, I'll match fonts, colors, and card layout exactly instead of using placeholder classes.
