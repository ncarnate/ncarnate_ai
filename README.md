# ncarnate.ai

The public site for Ncarnate, served from GitHub Pages (`CNAME` pins
`ncarnate.ai`). Hand-written HTML, no build step. The homepage’s `#direct`
dialog opens visitor-initiated drafts in Text, WhatsApp and Email. It does
not enroll anyone in SMS. Old `#sms` links lead to the opt-in form.

- `index.html` — the home page: markup and styles, edited directly.
- `sms.html` — the standalone SMS Opt-in page served at `/sms`.
- `legal/terms.html`, `legal/privacy.html`, `legal/sms.html` — the Terms of Service,
  Privacy Policy and SMS Terms, served at `/legal/terms`, `/legal/privacy` and
  `/legal/sms`. This HTML is the source: there is no other copy to keep in step.
- `legal/legal.css` — the three documents' shared styles.
- `favicon.svg` — the mark; its ink follows the browser's light or dark theme.
- `fonts/source-serif-4.woff2` — Source Serif 4 (SIL OFL, licence beside it),
  cut down for this page; see below.
- `CNAME`, `.nojekyll` — Pages configuration. Production surface.

Preview the static pages locally:

```sh
python3 -m http.server 8000   # from the repository root → http://localhost:8000
```

`python3 -m http.server` wants the extension, `/legal/terms.html`; Pages answers
`/legal/terms` from the same file.

## Legal pages

The legal documents live here, on the company's own domain, and not in the app.
A reviewer vetting `ncarnate.ai` for a carrier or a marketplace finds them on the
site they are checking, and they stay up when the app is down or mid-deploy. It
is where Stripe (`stripe.com/legal`) and Slack (`slack.com/legal`) keep theirs.

A change to the wording is a commit here, live when Pages publishes it. This
repository is public, so its history is the public record of every version.
When the terms change, change the **Effective** date at the top of the document
in the same commit.

## SMS consent

The homepage footer links to `/sms`. With the optional box unchecked, Submit
resets the form locally. A checked submission waits for the save to succeed
at `https://api.ncarnate.ai/api/v1/sms/opt-in`. Change number retracts only
that request. New consent is required for a replacement. No SMS is sent.

The API accepts the production origin, not localhost. Keep the consent
wording and version in sync with the gateway. The evidence at
`legal/homepage.png` and `legal/sms-opt-in.png` shows the public path
and empty form.

## Typography

Source Serif 4 was chosen over the other open serifs because it has true small
caps (`smcp`, `c2sc`) and old-style figures (`onum`). The page sets acronyms
(AI, CRM, API, am) in small caps through `<abbr>`, and uses old-style figures in
running text.

Both variable axes together came to 145 kB, so the shipped file keeps only the
weight axis (340–600) and pins optical size at 36, the display drawing, which
still holds up at phone sizes: 62 kB. Weight stays live because dark mode
takes 40 units back: light type on a dark ground reads heavier than dark type
on paper.

To regenerate it from the upstream variable font
(`google/fonts` → `ofl/sourceserif4/SourceSerif4[opsz,wght].ttf`):

```sh
fonttools varLib.instancer 'SourceSerif4[opsz,wght].ttf' wght=340:600 opsz=36 -o inst.ttf
pyftsubset inst.ttf \
  --unicodes='U+0020-007E,U+00A0-00FF,U+0131,U+0152-0153,U+02C6,U+02DA,U+02DC,U+2009,U+200A,U+2013-2014,U+2018-201E,U+2022,U+2026,U+202F,U+2032-2033,U+2039-203A,U+2122,U+2190-2193,U+2197-2198' \
  --layout-features='kern,liga,ccmp,locl,mark,mkmk,onum,lnum,pnum,tnum,smcp,c2sc,case' \
  --flavor=woff2 --output-file=fonts/source-serif-4.woff2
```

## History

The previous page, a scroll-driven WebGL emergence of the N mark built with
Vite, lives in git history up to `d8fbb40`.
