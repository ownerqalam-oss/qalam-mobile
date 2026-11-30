# Product

<!-- impeccable:product-schema 1 -->

## Platform

adaptive

## Users

Muslims who both read others' work and write their own. Neither job takes priority.

- **As readers,** they find and read poetry, reflections, articles and short stories. Published pieces can be read without an account.
- **As writers,** they draft pieces, submit them for review, respond to feedback and follow each piece's status. Writing requires an account.

Admins review submissions on the website. They aren't a primary audience for the app.

## Product Purpose

Qalam is a home for Muslim readers and writers, sharing work written with sincerity. The mobile app brings Qalam to iOS and Android, sharing accounts, pieces and activity with https://qalam.ie/ through the same Supabase project.

Success means serving reading and writing equally well. No numerical targets have been set.

## Positioning

The owner confirmed four things that set Qalam apart:

- **Faith-rooted purpose:** "A place to write, rooted in Allah", with sincerity at its centre.
- **Review before publishing:** Writers submit pieces. The Qalam team publishes them or returns them with feedback.
- **Anonymous publishing:** Writers can publish without showing their name. This is a product commitment, but **the current system doesn't fully protect their identity**. See Open Decisions before making any claims about it.
- **Literary forms together:** Poetry, reflections, articles and short stories share one journal.

## Operating Context

- **Shared data:** The app and website use the same Supabase accounts, database and image storage. Pieces stay in `drafts` even after publication. Row Level Security (RLS) must control access. Hiding something in the app doesn't protect it.
- **Publishing:** `draft` → `submitted` → `published` or `rejected`. Writers can edit and resubmit rejected pieces. Only admins publish, and the app must never set a piece to `published`.
- **Submitting:** Create the piece first, then change its status to `submitted`, so admin emails and submission limits work.
- **Website jobs:** The guide recommends keeping admin reviews on the website for now. It also recommends leaving competition entry out of the app, and opening the website for password resets in the first version. These don't settle the release scope.
- **Sharing:** Links use `https://qalam.ie/journal/<id>`. Universal links and Android app links still need to be set up.

The full technical guide is [docs/how-qalam-works.md](docs/how-qalam-works.md). It describes the website at commit `b57a69a` (28 November 2026). The live database wasn't checked, so confirm anything marked **Check** before relying on it. Its links to code and migrations refer to the website repo, not this one.

## Capabilities and Constraints

### Current state

This repo is an Expo SDK 58 starter using React Native and Expo Router. It has no Qalam screens, Supabase connection or sign-in yet. Existing website features listed here haven't been built in the app.

### Existing website and backend features

- A journal, writer profiles, collections and Editor's Picks.
- Likes, saves, follows, comments with one level of replies, and in-app notifications. Push notifications don't exist.
- Writing, autosave, submission, review feedback and cover images.

### Rules for the app

- **Public pieces:** Always filter by `status = 'published'` and choose fields by name. Never use `select("*")`.
- **Private data:** Never display or link to the writer of an anonymous piece, including through search, Following or public profiles. Signed-in writers may see their own anonymous pieces. Never include secret server keys in the app.
- **Anonymous covers:** Don't offer cover uploads for anonymous pieces until image URLs stop revealing account IDs. If a writer makes a piece anonymous, remove its cover before submitting. This alone doesn't delete the old file.
- **Anonymous writers' comments:** Comments show the person's profile name. Warn writers before they comment on their own anonymous piece.
- **Editing:** Submitted pieces are read-only. Published pieces are read-only in the app's first version. Rejected pieces show their feedback and can be edited and resubmitted.
- **Saving:** Run one save at a time, show failures and keep a separate on-device copy for each account until saving succeeds. Retrying mustn't create duplicate pieces. The website and app don't currently detect conflicting edits.
- **Formatting:** Piece content is Tiptap HTML. Clean it before display and preserve formatting, stanzas and deliberate blank lines. Don't open formatted pieces in a plain text editor that would erase their formatting.
- **Limits:** Submission and comment limits can return database errors. Show people the reason. Change Within is closed, so pieces with that tag can't be submitted or resubmitted.

### Terms

- **Piece:** a work at any stage, including after publication.
- **Types:** `article`, `reflection`, `poetry` and `story`. Show `story` as "Short Story".
- **Statuses:** Show `submitted` as "Pending Review". The database uses `rejected` for returned pieces, and the matching notification type is `returned`.
- **Names:** Show "Qalam Writer" for anonymous pieces and writers without a display name. Use "The Qalam team" in review notifications.

### Open decisions

- **First release scope:** Not decided. The guide suggests building reading, accounts, activity and writing in that order, after checking the live database and fixing anonymity and any way to skip review. This is a build order, not an agreed release scope.
- **Anonymity at launch:** Not decided. Public data and cover image URLs can reveal who wrote an anonymous piece. Website search can reveal it too. App changes alone can't fix this. The options discussed were fixing it before public launch, or launching without offering anonymous publishing in the app. The second option would still leave existing anonymous pieces exposed. **Don't promise anonymity in the app, store listing or marketing until the fix has been tested.**
- **Review enforcement:** Edits to published pieces on the website currently skip review. Database rules may also let writers publish their own pieces. **Check** the live rules before claiming every published change is reviewed.
- **Store requirements:** Plans are needed for account deletion, reporting and blocking. The guide says Qalam handles deletion by email and has no reporting or blocking tools. Check current Apple and Google rules before release.

### Scope of docs/DESIGN.md

The owner's decision to build an adaptive iOS and Android app replaces the "Mobile web only" scope in [docs/DESIGN.md](docs/DESIGN.md), including its "not a separate native app" statement. DESIGN.md hasn't been changed. Its web-specific instructions need to be reconciled before use, and its provisional choices aren't product commitments.

DESIGN.md also records two owner requirements: replace category buttons with horizontally scrolling previews of real pieces, and agree the design before implementation. Its requirement to leave desktop unchanged still applies to the website.

## Brand Commitments

- Keep the **Qalam** name and original quill logo. Don't recolour the logo without approval.
- Keep approved website wording, including:
  - "A place to write, rooted in Allah"
  - "A home for Muslim writers and readers, sharing poetry, reflections, articles and short stories written with sincerity."
- Don't replace it with DESIGN.md's proposed "Words with purpose. Read deeply. Write sincerely."
- Use real content only. Never invent pieces, authors, verses or publication data. Don't use random images in place of missing covers.

## Evidence on Hand

- **Website:** https://qalam.ie/ and a desktop homepage screenshot at [docs/qalam.png](docs/qalam.png). The screenshot shows the logo, approved wording, Qur'an 68:1–2 in Arabic, part of an English translation and a writing prompt. Get the full verse text and translation from an approved source. Don't reconstruct them from the screenshot.
- **Product and design documents:** [docs/how-qalam-works.md](docs/how-qalam-works.md) and [docs/DESIGN.md](docs/DESIGN.md).
- **Other apps:** `docs/` contains screenshots labelled Substack, Instagram and Dimensional. They aren't Qalam assets, and their purpose as references hasn't been confirmed.
- **Missing assets:** There is no standalone Qalam logo. The images in `assets/` come from the Expo starter and aren't Qalam branding. There is no export of published pieces.
- **Missing proof:** No testimonials, press, user numbers or performance results have been provided. Don't invent them.

## Product Principles

1. **Give reading and writing equal weight.** Don't make either feel like an add-on.
2. **Never promise more privacy than the system provides.** Protection must work in the data and image URLs, not just on screen.
3. **Respect review.** Make each piece's status and feedback clear, and never bypass the Qalam team's decision.
4. **Protect writers' work.** Preserve their words and formatting, and make failed saves clear and recoverable.
5. **Let real work represent Qalam.** Leave gaps honest rather than filling them with invented content.

## Accessibility & Inclusion

- Meet WCAG AA contrast.
- Use touch targets of at least 44×44 pt on iOS and 48×48 dp on Android. The Android size replaces DESIGN.md's general 44px minimum.
- Support right-to-left Arabic and mixed Arabic and English text when reading and writing.
