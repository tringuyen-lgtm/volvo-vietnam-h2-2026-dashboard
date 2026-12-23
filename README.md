# Volvo Car Vietnam · H2 2026 Interactive Intelligence Dashboard (v8.0)

Interactive Scandinavian-luxury executive dashboard analyzing **23,549 clean social listening discussions** (27,292 ultra-symmetric mentions, including **+648 new Volvo YouTube Geely & TikTok comments**) across 6 luxury automotive brands in Vietnam (H2 2026) with **Per-Tag ABSA**, **8 Pillars**, **6 Origin Groups**, **5 Safety Doubt Streams**, and **22 Media Events**.

## Highlights (v8.0)
- **Executive Conclusions & Strategic Action Brief**: Synthesized 4-pillar summary covering Volvo's v8.0 standing (3,048 buzz, 11.2% SOV, +0.58 Sentiment #2/6), product strengths (P1–P6), origin & safety barriers (P8 -14.2%, O1 TQ/Geely -30.4%, 5 Safety Doubt Streams), and campaign counter-plays.
- **Official Volvo Cars Brand System**: Pure White (`#FFFFFF`), Cool Grey 11 C (`#53565A`), Heritage Navy (`#003057`), Digital Blue (`#1C6BBA`), and 2026 paint palette (`Sand Dune #D4CBC0`, `Aurora Silver #A9ACB6`, `Denim Blue #4A6070`, `Forest Lake #31423E`) with Nordic Light / Scandinavian Night themes.
- **2026 Flagship Transparent Assets**: Background-removed RGBA studio cutouts of **Volvo EX90**, **Volvo ES90**, **Volvo XC90 Ultra T8**, and **Volvo XC60 Ultra PHEV** (`assets/`).
- **Interactive Features**: 2026 Hero Flagship Showroom with live model-level buzz & ABSA sentiment, 8-Pillar Heatmap, Origin Matrix, 22 Media Events Timeline, Safety Deep-Dive, Head-to-Head Radar, Full Verbatim Explorer (23,549 records), Client-Side Excel upload, and Brand Kit Modal.

## Updating the Dashboard
Run `scripts/build_dashboard.ps1 -SrcHtml "<path-to-updated-html>"` to inject a new `DATA` payload into `scripts/template.html` and regenerate both `index.html` and the portable single-file HTML, then push with `scripts/push_to_github.ps1` to trigger Vercel deployment.
