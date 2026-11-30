# Issue 04 Production Tracker — கார்த்திகை 2026 (Dec 2026 release)

Live checklist for building Issue 04. Status: ⬜ not started · 🔄 in progress · ✅ done · ⛔ blocked.
General reference: `PRODUCTION_WORKFLOW.md`. Moves into `issues/released/Issue-04/` when shipped.

## 1. Issue identity

| Field | Value | Status |
|---|---|---|
| Issue number | 4 | ✅ set in `issue_meta.json` |
| Tamil month / year | கார்த்திகை 2026 (Nov–Dec) | ✅ |
| Release date | 1 டிசம்பர் 2026 | ✅ |
| Next issue (closing-page teaser) | தை 2027 — இதழ் 5, வெளியீடு 1 பிப்ரவரி 2027 | ✅ drafted in `11-closing.md`; real reader quotes still open |
| Theme | default (green) | ⬜ confirm |

The next release is 1 பிப்ரவரி 2027. That date falls in தை, so the teaser is தை 2027, not மார்கழி. Issue 03's first scaffold named the following Tamil month (ஐப்பசி) and had to be corrected the same way.

Issue 03's closing page had promised that மனம் தொடர் would next take up மனமும் உள்ளமும் (ம. அபிராமி). The editor has set that contrast aside. The piece in hand is பகுதி 3 of the series. Also promised: a reader-named flower. The flower draft in hand is பெருந்தண் சண்பகம். The 4th ஒழுக்கம் arrived as வெந்நீர் அருந்தல், part 1. சிறுகதை is ஆலமரத்துச் சாமியார் by கி.வா.ஜகந்நாதன்.

## 2. Content tracker (one row per article, plus the cover)

Columns: Draft in · MMD · Lint · Images · Proof · Final. Open topics stay TBD — check the rotation tracker in root `CLAUDE.md` PART 6 before assigning. Standing series authors are named below; they are not a new assignment. The cover is required for this issue and for every later one (`PRODUCTION_WORKFLOW.md` Phase 1).

| # | Section | File | Topic | Author | Draft in | MMD | Lint | Images | Proof | Final |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | தலையங்கம் | `01-thalaiyangam.md` | அன்பெனும் ஆயுதம் | மு. முத்துஜோதி | ✅ | ✅ | ✅ | — | ⬜ | ⬜ |
| 2 | திருக்குறள் ஆய்வு | `02-thirukkural.md` | இயல்வது கரவேல் (குறள் 1035, 228) | வெ. வானதி | ✅ | ✅ | ✅ | — | ⬜ | ⬜ |
| 3 | சிறுகதை | `03-sirukathai.md` | ஆலமரத்துச் சாமியார் (கலைமகள், 1950) | கி.வா.ஜகந்நாதன் | ✅ | ✅ | ✅ | — | ⬜ | ⬜ |
| 4 | சங்க இலக்கியம் | `04-sangailakkiyam.md` | பெருந்தண் சண்பகம் | இரா. கௌரிசங்கர் | ✅ | ✅ | ✅ | ✅ | ⬜ | ⬜ |
| 5 | தமிழகக் கலைகள் | `05-kalai.md` | மரக்கோவிலிலிருந்து கற்றளி வரை | கு. திருமுருகன் | ✅ | ✅ | ✅ | 🔄 | ⬜ | ⬜ |
| 6 | நூல் மதிப்புரை | `06-nool-mathippurai.md` | ரசவாதி | ஆசிரியர் குழு | ✅ | ✅ | ✅ | ✅ | ⬜ | ⬜ |
| 7 | ஓர் ஒழுக்கம் | `07-ozhukkam.md` | வெந்நீர் அருந்தல் — நான்காம் ஒழுக்கம், முதல் பாகம் | ஏ. ஹரிஹரன் | ✅ | ✅ | ✅ | — | ⬜ | ⬜ |
| 8 | மனம் தொடர் | `08-manam.md` | மனம் என்னும் மந்திரச் சாவி — பகுதி 3, பரோபகாரமும் சத்துவிசாரமும் | ம. அபிராமி | ✅ | ✅ | ✅ | — | ⬜ | ⬜ |
| 9 | இயற்கை தரும் இன்பம் | `09-iyarkai.md` | அதிரப்பள்ளி அருவி | தொகுப்பு: ஆசிரியர் குழு | ✅ | ✅ | ✅ | ✅ | ⬜ | ⬜ |
| 10 | அறநிலையச் செய்திகள் | `10-activities.md` | அறநிலைய நிகழ்வுகள் — அக்டோபர்-நவம்பர் 2026 | க. குமாரவேல் | ✅ | ✅ | ✅ | ✅ | ⬜ | ⬜ |
| 11 | அடுத்த இதழில் | `11-closing.md` | தை 2027 — இதழ் 5 | ஆசிரியர் குழு | ✅ | ✅ | ✅ | — | ⬜ | ⬜ |
| — | அட்டைப்படம் | `images/cover-image.jpeg` | mother and child in a flowering field, golden hour | — | ✅ | — | — | ✅ | ⬜ | ⬜ |

Carry-over lessons from Issue 03: cover image must differ from Issue 03's (`md5` check); verify every Kural/verse against a canonical edition; re-check `section:` strings exactly match `issue_meta.json`.

Open before proof: `10-activities` poosam heading says அன்னதானம், but the meal sentence is only under Vallalar day. Ask க. குமாரவேல் whether both poosam days (05.10.2026 and 01.11.2026) had a meal, or only the day that coincided with வருவிக்கவுற்ற தினம். Do not add the sentence until he answers.

`03-sirukathai.md` is the scan of கலைமகள், 1950, cleaned the way Issue 03's reprint was: author's words kept (சுச்ருஷை, ஜுரம், வேஷம், நமஸ்காரம்), broken line-wraps joined (கொண்டு, சொல்லிக்கொண்டு, நோய்வாய்ப்பட்டு, காலத்திலோ, உண்டாகவில்லை, கண்டுவிட்டோம்), quotation marks normalized, and the life-sketch cut to two sentences under `## ஆசிரியர் குறிப்பு`. One sentence is still opaque in the scan and was not rewritten: "அவர் முன் கோபி." Checked again on 2026-11-30. The Word file and the only public transcription (sirukathaigal.com, made from a scan) have the same broken sentence. No second printed source turned up, so the author's words were left as they stand. The wife is later named பங்கஜம். `validate_mmd.py` is clean, about 3.1 pages. Proof-read against the printed page before sign-off.

2026-11-20 intake. Word files staged under `_drafts/`, converted with pandoc, hand-cleaned into MMD. Lint is clean (0 errors). Bylines were not in the files except the editorial, which is signed மு. முத்துஜோதி. The others use the standing series author: வெ. வானதி, இரா. கௌரிசங்கர், கு. திருமுருகன், ஏ. ஹரிஹரன், க. குமாரவேல். The கலை file's Word account name is Elamukhilan, so confirm கு. திருமுருகன்.

- `02-thirukkural`: doc title "இயல்வது கரவவல்" corrected to the ஆத்திசூடி line இயல்வது கரவேல். About 1.3 pages; the section budget is 4–5, so this draft is short.
- `04-sangailakkiyam` intake is done. Source is `_drafts/04-sangailakkiyam/source.docx`. The promoted article is `articles/04-sangailakkiyam.md`, with the five pictures in `images/04-senbagam-*.jpg`. Section string matches `issue_meta.json`. Lint is clean, about 3.8 pages. Final copy is in. On the editor's pass, பரிபாடல் 11 keeps மா as the home-garden mango (மனை மாமரம்), not தேற்றா; the gloss now names புன்னாகம், சுரபுன்னை, சண்பகம், மா, வாள்வீரம், வேங்கை, செவ்வலரி (கணவிரி), காந்தள், and தோன்றி. திருமுருகாற்றுப்படை 26–27 now reads துகள் அரும்முச்சி. கலித்தொகை 150:20–21 reads அரும்பெறல்; the பொய்யார் line stays because the section depends on it. பெரியாழ்வார் திருமொழி 2.7.10 adds இன்று இவை சூட்டவா என்று. On 2026-11-30 the editor added one sentence to the opening: கபிலரின் குறிஞ்சிப்பாட்டில், கடந்த இதழின் காந்தள் தொடங்கும் மலர்ப் பட்டியலில், எழுபத்தைந்தாம் அடியில் சண்பகம் வருகிறது. That sentence is not in source.docx; keep it if the Word file is converted again. Page proof is still open.
- `05-kalai` describes நாகரம். On 2026-11-30 the editor confirmed that திராவிடம் and வேசரம் are left for the next issue. The closing line follows `07-ozhukkam`: this issue looked at நாகரப் பாணி; the other two will be seen next issue. That sentence is not in the Word file. On 2026-11-30 the three temple photos were replaced from `x-தமிழர் சிற்பக்கலையின் valarchi 11NOV26.docx`. `05-jagannath.jpeg` is 480×640. `05-lingaraja.jpeg` is 1280×720, the Clear IAS mark is gone, and it is `banner-full`. `05-somnath.jpeg` is 3840×3023 and `banner-full`. `05-nagara-diagram.jpeg` is still the English-labelled diagram. About 1.7 pages of text, plus the larger photographs.
- `07-ozhukkam` is part 1. It names the rule (boil until two of three parts remain, add a pinch of cleaned சுக்கு) and defers why, how to clean சுக்கு, and the science to the next issue. About 1.6 pages.
- `10-activities` subtitle no longer says வரைவு. Proof is still open. On 2026-11-30 the prose was tightened, then five repeated angles were dropped from the article the way Issue 03 dropped near-duplicates. Files remain in `images/`. Kept: homoeopathy consultation (`03`) and medicines (`01`); Vallalar flag (`01`), women's worship (`05`), student hall (`06`), serving (`03`), vehicle (`07`), and pots (`08`); health-check `02`. Dropped from the page: `10-homoeopathy-02`, `10-vallalar-day-02`, `10-vallalar-day-04`, `10-health-check-01`, `10-nmms-01` (same computer room as `10-computer-01`). The school visit keeps five pictures. `10-exhibition-03.jpeg` (adults at the display) was dropped from the page on the editor's pass; the file remains in `images/`. Map sticker cropped from both health-check files. "zoom தளம்" was written as மெய்நிகர் தளம். Subtitle is அக்டோபர்-நவம்பர் 2026. The poosam heading still says அன்னதானம்; the meal sentence is only under Vallalar day, waiting on குமாரவேல்.
- `11-closing` intake is done. There is no author Word file. The page was written in the Issue 03 shape and saved as `articles/11-closing.md`. Title is தை 2027 — இதழ் 5. The contact line is தை 2027 — பிப்ரவரி 2027. Byline is ஆசிரியர் குழு. Section string matches `issue_meta.json`. வாசகர் குரல் invites comments and does not invent quotes. Lint is clean, about 0.6 pages. Page proof is still open. Real reader quotes can replace the invitation before sign-off.
- `09-iyarkai` (2026-11-30). Photo page, same shape as Issue 03: one picture and a short note. Place facts are the lines supplied with the photo. "83.7 ft" written as 83.7 அடி. No author was named, so the byline is தொகுப்பு: ஆசிரியர் குழு. Image is `09-athirappilly.jpeg`, type `banner-full`, because the frame is 3:2 and a 75mm banner crop would cut the cliff. The attached file is 1900×1267; the original was 6000×4000 and was downscaled on receipt. About 0.5 pages.
- `08-manam` (2026-11-29). Same series. The editor set this as பகுதி 3 (Issue 02 was பகுதி 1, Issue 03 was பகுதி 2). The மனம் / உள்ளம் contrast is set aside. The subtitle is பகுதி 3 — பரோபகாரமும் சத்துவிசாரமும். The body line now says மூன்றாம் பகுதி. The three bullets (பகுத்தறிவு, பேயும் ஏணியும், ராமானுஜம்) are marked as புரட்டாசி இதழின் பகுதி 2. The new material is பரோபகாரம் and சத்துவிசாரம். Unsigned; byline is the series author ம. அபிராமி. "மண் — மனம் — மனிதன்" restored to மன், as Issue 02 corrected it. இதாழ் → இதழ், அதுத்த → அடுத்த, வள்ளலா → வள்ளலார். Verse lines not checked against an edition. About 2.9 pages; the section budget is 2. Subtitle names the new subject and does not say பகுதி 2 or பகுதி 3.
- `06-nool-mathippurai` intake is done (2026-11-30). There is no author Word file. The source is the editor's Markdown, staged at `_drafts/06-nool-mathippurai/source.md`. An earlier untracked draft of the same review was already in `articles/` (it named the English title as the source and printed a sales figure); it was set aside at `_drafts/06-nool-mathippurai/earlier-untracked-draft.md`. Title is ரசவாதி. Byline is ஆசிரியர் குழு. The cover of the copy in hand spells the author பாலோ கொயலோ, so that spelling is used in the subtitle, the author line, and the body. The English glosses the editor kept stay: (Paulo Coelho), (Manjul Publishing House), (Personal Legend). The quoted line "நீ ஒன்றை உண்மையாக விரும்பினால், அது நிறைவேற உலகமே துணை நிற்கும்" was not checked against நாகலட்சுமி சண்முகம்'s pages. The spoon-parable walks match the book. The source line is போர்த்துகீசியம், 1988. Page count and price are omitted. The cover photo is `images/06-nool-mathippurai-frontpage.jpeg`, 650×1000, white margin cropped, type `half`. குறள் 596 (ஊக்கமுடைமை) is the printed text. Lint is clean, about 2.8 pages. Proof and Final stay open.

All eleven pieces are through intake. Proof and Final stay open on every row. Real வாசகர் குரல் quotes are not in yet. The மனம் / உள்ளம் contrast is set aside; this issue's மனம் தொடர் is பகுதி 3. Cover is in: `images/cover-image.jpeg`, 1600×2400, md5-distinct from Issues 02 and 03. Replaced on 2026-11-30 with the golden-hour mother and child in a flowering field. The source was 1024×1536 and was resampled with Lanczos. No corner mark. The sky is open enough for the masthead; the flowers sit in the teaser band.

---

## 3. Steps & checklist

### Phase A — Setup

| # | Step | What to check | Status |
|---|---|---|---|
| A1 | Scaffold issue folder from `_starter-template` | `issues/Issue-04/` exists; sample articles/images removed | ✅ |
| A2 | Set issue identity in `issue_meta.json` | number 4, கார்த்திகை, `year_tamil` ௨௦௨௬, dates, `next_issue` தை 2027 | ✅ |
| A3 | Section list matches the 11-section shape | every `file` + `section_name` present | ✅ |
| A4 | Confirm topics with authors | no `(TBD)` left in `topic_title`; rotation tracker Issue 4 column filled with the real topics | ⬜ |

### Phase B — Content intake (per article)

| # | Step | What to check | Status |
|---|---|---|---|
| B1 | Stage raw submission | saved as `_drafts/NN-slug/source.docx`; a revised draft **replaces** it (no v2/v3 copies) | ⬜ |
| B2 | Convert with pandoc | `converted.md` regenerated after every new `source.docx`; extracted images in `_drafts/.../images/` | ⬜ |
| B3 | Hand-clean into MMD | frontmatter (`section`, `title`, `subtitle`, `author`); subheads `##`; `:::quote` / `:::box` / `:::image` / `:::closing` used per `docs/MMD_Specification.md` | ⬜ |
| B4 | `section:` matches `issue_meta.json` | exact string match, including spacing | ⬜ |
| B5 | Kural / verse citations | every quote has `source="திருக்குறள் NN"` (with number); verse text checked against a canonical edition — சொல் spelling (ன்/ண், ற்/ட்) is easy to get wrong | ⬜ |
| B6 | செந்தமிழ் check | no loan words (e.g. தர்மம் → அறம்); `validate_mmd.py` flags most, but read for the rest | ⬜ |
| B7 | Lint each article as it lands | `python validate_mmd.py issues/Issue-04/articles/NN-*.md --issue issues/Issue-04` → 0 errors | ⬜ |
| B8 | Length vs target | linter's `~pages` close to plan; too short → empty page bottoms | ⬜ |

### Phase C — Images

| # | Step | What to check | Status |
|---|---|---|---|
| C1 | Cover image | `images/cover-image.jpeg`, portrait, ≥ ~1600×2200 px; **not a copy of a previous issue's cover** (Issue 02's was byte-identical to Issue 01's until caught — compare with `md5`) | ✅ 1600×2400, md5-distinct |
| C2 | Author/subject portraits | use `type="portrait"` (45mm, no border) — never `half` | ⬜ |
| C3 | Artifact/diagram photos | `type="half"` (80mm centered) | ⬜ |
| C4 | Two images in a row | alternate `float` / `float-left`; never two same-side floats back to back | ⬜ |
| C5 | Baked-in white borders | open each image; crop white padding out of the file itself (CSS can't fix it) | ⬜ |
| C6 | Every `src=` exists in `images/` | linter reports missing files | ⬜ |
| C7 | Alt/caption text | Tamil caption on every figure | ⬜ |

### Phase D — Front matter & closing page

| # | Step | What to check | Status |
|---|---|---|---|
| D1 | Masthead names | `magazine_defaults.json` roles + தொகுப்பாசிரியர்கள் still current | ⬜ |
| D2 | `11-closing.md` teaser text | says **தை 2027 — இதழ் 5**, and the contact box says **தை 2027 — பிப்ரவரி 2027** (1 பிப்ரவரி 2027). The printed line names the month, as Issue 03 did. | ✅ |
| D3 | வாசகர் குரல் | real reader quotes gathered, no placeholder text left | ⬜ |
| D4 | Signature block | short label-like lines (not full sentences) so the parser finds the signature | ⬜ |

### Phase E — Build & verify

| # | Step | What to check | Status |
|---|---|---|---|
| E1 | Lint everything | `python validate_mmd.py issues/Issue-04/articles/*.md --issue issues/Issue-04` → 0 errors, 0 warnings | ⬜ |
| E2 | Build | `python make_magazine.py --from-issue issues/Issue-04 output/VAN_Vallaroli_Karthigai2026.pdf` completes | ⬜ |
| E3 | Integrity audit (Step 3 in log) | all ✓: section order, paragraphs preserved, bylines on first pages, image count | ⬜ |
| E4 | Pagination log | `[3/5] Backfilled N element(s)` present; note "Zoomed N pages" count | ⬜ |
| E5 | Page count sane | roughly 32–36 pages; TOC page numbers match | ⬜ |

### Phase F — PDF review (open the PDF, page by page)

| # | Check | Status |
|---|---|---|
| F1 | Cover: image, "இதழ் 4 · கார்த்திகை 2026" pill, teaser list (max 6) | ⬜ |
| F2 | Page 2 imprint: issue 4, திருவள்ளுவர் ஆண்டு **2057**, release month | ⬜ |
| F3 | Page 3 masthead: roles, தொகுப்பாசிரியர்கள், contact | ⬜ |
| F4 | Page 4 TOC: all 11 sections listed, page numbers correct | ⬜ |
| F5 | Every footer: `இதழ் எண்: 4 \| கார்த்திகை 2026`, number centered, footer pinned to bottom | ⬜ |
| F6 | Every section start: big title + author byline | ⬜ |
| F7 | No hanging subhead alone at a page bottom | ⬜ |
| F8 | No large empty gap mid-article (end-of-section gaps are fine) | ⬜ |
| F9 | Quotes: green bar, italic, citation present | ⬜ |
| F10 | Images: correct type/size/alignment, no cropped faces, no squeezed text column | ⬜ |
| F11 | Text is real text: Cmd+F finds a Tamil word; select/copy works | ⬜ |
| F12 | File size 5–20 MB | ⬜ |
| F13 | Full proof-read pass of the built PDF (read it as a reader — Issue 02's last typos were only caught here) | ⬜ |

### Phase G — Revisions & sign-off

| # | Step | What to check | Status |
|---|---|---|---|
| G1 | Fix content in the `.md` only, then rebuild | never hand-edit built HTML; rebuild reproduces the fix | ⬜ |
| G2 | After each fix round | re-run E1–E3; compare page count against previous build | ⬜ |
| G3 | Pipeline bug found? | fix it in the shared script, add a lesson to root `CLAUDE.md` PART 9 | ⬜ |
| G4 | Editor + Gowri final approval | | ⬜ |

### Phase H — Release & wrap-up

| # | Step | What to check | Status |
|---|---|---|---|
| H1 | Final build from the committed source | commit articles/images/meta first, then build the release PDF | ⬜ |
| H2 | Distribute | email list, vallalar.org upload, print copy (A4, 90 GSM, colour, saddle-stitch) | ⬜ |
| H3 | Invitation/welcome message | drafted and sent with the PDF | ⬜ |
| H4 | Promote to released | `git mv issues/Issue-04 issues/released/Issue-04`; add `final/` with shipped HTML + PDF | ⬜ |
| H5 | Update trackers | root `CLAUDE.md` PART 6 rotation tracker (fill the Issue 4 column with the shipped topics); create `issues/Issue-05` from `_starter-template` | ⬜ |
| H6 | Merge `issue-04` → `main`, push | after H4, once the release is confirmed | ⬜ |
| H7 | Clear `Archive/` (local only) | Gowri planned to delete it after Issue 04 — confirm nothing depends on it first | ⬜ |

---

