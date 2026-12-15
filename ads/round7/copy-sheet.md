# Round seven ad kit (2026-12-15) · copy sheet

Why: marketing decision D23. Richman, 2026-12-15: "yes to the ad rewording". The wording "structural, MEP and Title 24 included" becomes "structural plans and calculations, MEP and Title 24", because our fee covers the structural plans and calculations we prepare, and a structural engineer's stamp, when the city needs one, is owner-paid (claims register cl-08, cl-09; fact `mk-claim-structural-scope`). The website lists the same scope: "Structural plans, details, and calculations" and "Architect's stamp on every set; structural engineer's stamp when the city requires it."

What carried the old wording on 2026-12-15 (read from Meta and the round-three and round-four builders):
- C3, both ad sets: primary text "with structural, MEP and Title 24 included", and video scene 2 "Architecture, structural, MEP and Title 24. One contract." Its end card also said "Fixed fee, quoted before you pay" and listed remodels, which the claims register retired (cl-13, cl-18); both go in C4.
- H2: video end card "Structural, MEP and Title 24 included." Its primary text was already clean.
- G2: clean in both primary text and video. No change.
- F1 and F2 (paused drafts, LA fire rebuild, round six): F1 primary text and the F2 card. Fixed on the round-six branch; see `ads/round6/copy-sheet.md` there.

Format: unchanged from C3 and H2 (the ad C cadence, muted, `4x5`, `9x16`, `1x1`, placement asset customization, AI disclosure on). Only the words change. Builders C (now writes `C4-house-*`) and H (now writes `H3-family-*`) in `scripts/build-ads.py`. Stills unchanged: `ad-c-house.jpg`, `ad-c-review.jpg`, `ad-c-stamp.jpg`, `ad-h-family.jpg`, `ad-h-basement.jpg` (Gemini `gemini-3-pro-image-preview`, prompts in `docs/homepage-image-prompts.md`).

## C4 · Whole house (video), replaces C3 in both ad sets

- Primary text: Waiting months for permit drawings? Our AI-assisted plans are drawn up to 5x faster, with structural plans and calculations, MEP and Title 24 included, and a licensed California architect checks and stamps every set. ADUs can be ready to submit from 5 business days after we start.
- Headline: Whole-house plans, drawn up to 5x faster
- Description: Stamped sets for ADUs, conversions, large additions and new homes across California. Fees follow local market rates.
- Scenes: "Permit-ready drawings from 5 business days" · "Architecture, structural plans and calculations, MEP and Title 24." · "Stamped by a California licensed architect." · end card "Months to a permit is normal. It should not be." with "ADUs, large additions and new homes across California. Fees follow local market rates." and the button "See if you qualify", `velocitystud.io`.
- Tags: `C4` with `utm_campaign=fasttrack-w1` (broad California ad set) and `utm_campaign=hv-zips` (high-home-value zips ad set).
- Changed from C3: the structural wording; "One contract." dropped from scene 2 (cl-09 has no contract evidence); "new homes from 8" and "Your fee is fixed and confirmed in writing before you pay" dropped from the primary text (no claim row; the fixed-fee line breaks cl-05 and cl-13); "remodels" replaced by "large additions" (cl-06, cl-18); end card fee line now "Fees follow local market rates."

## H3 · Room for family, interior ADU (video), replaces H2

- Primary text (unchanged from H2): Want family close, but not in the guest room? An interior ADU uses space you already have. Our AI-assisted plans are drawn up to 5x faster, and a licensed California architect checks and stamps every set. Plans can be ready to submit from 5 business days after we start.
- Headline: Room for family, inside your walls
- Description: Fees follow local market rates.
- Scenes: "Room for family." · "Inside the walls you already have." · "Permit-ready from 5 business days." · end card "An interior ADU, permit-ready." with "Conversions inside your existing walls across California. Structural plans and calculations, MEP and Title 24 included. Business days count from the day we start. Fees follow local market rates. Your free rundown gives the exact fee for your address." and the button "See if you qualify", `velocitystud.io`.
- Tag: `H3`, `utm_campaign=hv-zips`.
- Changed from H2: the end card's structural line only.

## Review

Fresh-context reviewer per `velocitybot-marketing/review.md` (kind Creative). Verdict file: `skills_assets/velocitybot-marketing/_runs/creative/2026-12-15/round7-copy-sheet.md.check.md` in `velocity-studio-agents`, written on a copy of this sheet.
