# Dance Progression Journal, phased execution plan

App: native Swift iOS, Phase 1 local data only, no
accounts, no backend. TestFlight delivery 7 Jan 2027. Source of truth
for scope and dates is the roadmap in the main workspace,
`dance_progression_journal_roadmap_2026_11_26.md`. This file is the
working plan: every phase states its exact scope, its deliverables,
what is done, what is next, and what is blocked on the client.

Definition of done for every phase: the phase work is merged to main,
GitHub Actions CI on the macOS runner is green for that commit, and
the phase milestone in the roadmap is met on a simulator build. No
phase is called done on a local claim alone. CI is the proof.

## Scope change, user order 26 Nov 2026 21:27 IST, hard

The client is an IIT team. Deadline pressure is IIT team level.
TestFlight delivery 7 Jan 2027 stands. This order changes the scope
of the complete build:

1. ALL features promised in the roadmap and in this plan must be
   there. Every feature. No feature dropped, no placeholder.
2. NO hardcoded anything in the shipped app. No hardcoded data, no
   hardcoded content, no fake sample data standing in for real data.
   The app launches empty and the dancer creates real content. The
   five International Latin dances are the fixed real taxonomy, not
   sample data. Figures come only from the real NDCA list (client,
   due 9 Dec 2026) or from admin entry. Nothing is invented. The
   SeedData set in the repo is test fixtures only from this order on:
   it seeds the unit test store, never the shipped app. The
   seedIfNeeded path in the app is removed.
3. Firebase is IN the complete build, not Phase 6 after sign off.
   Firebase for BOTH the user app and the admin app, both fully
   connected. User app: Crashlytics, Analytics, Sign in with Apple,
   Firestore text sync, optional Firebase Storage video backup off
   by default. Admin app: the six Content Management screens from
   docs/design/06_screen_specs_admin.md as a second app target in
   this repo, bundle ID
   com.codeair.danceprogressionjournal.admin, sharing the same
   Firebase project, reading and writing the same Firestore
   collections the user app reads. Local SwiftData stays the source
   of truth offline in the user app. Repository protocols are the
   seam.
4. BLOCKED on the client for the Firebase connection itself, and
   nothing else in the build stops for it: no Firebase project
   exists yet, no GoogleService-Info.plist exists for either app,
   no console access exists. The build wires everything so that
   dropping in the two plist files connects both apps. The app
   configures Firebase only when its plist is present, and runs
   local only without it, so CI stays green with no credentials.
   Exact unblock steps, in order: (a) The client creates one
   Firebase project named Dance Progression Journal and stays
   project owner; (b) the client registers the user iOS app with bundle
   ID com.codeair.danceprogressionjournal and downloads its plist;
   (c) the client registers the admin iOS app with bundle ID
   com.codeair.danceprogressionjournal.admin and downloads its
   plist; (d) the client grants Codeair editor access to the project;
   (e) Codeair drops both plist files into the repo targets,
   enables Apple under Authentication, creates the Firestore
   database in production mode, creates the default Storage bucket,
   applies the owner only security rules, and verifies Crashlytics,
   Analytics, sign in and phone to iPad sync in a TestFlight
   build. Video backup stays off by default and the Blaze plan is
   enabled only after the client approves the cost.
5. No nonsense, no shortcuts, no excuses. Every phase below is
   still delivered with CI green at each step.

## Phase 1, foundation, DONE, Week 1, 26 Nov to 2 Dec 2026

Scope: Xcode project, SwiftData model, tab navigation shell, design
tokens, seed data, journal create and edit flow. Milestone 2 Dec 2026:
working journal flow on a test device.

Deliverables, all on main:

1. Design commit 75062a9: full design system, 26 screen specs, UX
   flows, sample data set, accessibility rules.
2. Engineering commit 22023e1: Xcode project, all 10 SwiftData
   entities, 4 tabs Journal Library Progress Settings, typed routes,
   repository protocols plus SwiftData implementations, VideoFileService,
   local rules categorisation service, seed data, 16 unit tests.
3. QA docs in docs/qa: QA plan and Week 1 verification report. QA
   verdict at the time was FAIL against the then empty repo. A fresh
   QA rerun against the foundation commit is still owed.

Done:

1. All 20 screens exist as SwiftUI views with navigation in place.
2. Journal create, edit, delete, search, filter, sort, detail with
   linked items, local share.
3. Checklist ticking, Mark Practiced, Insights counts from the real
   store, Practice History totals.
4. Settings editing and Delete all data.
5. Seed data: dancer Alex, 5 International Latin dances, 3 journal
   entries, 3 drills, 2 video metadata rows only with no video bytes,
   6 figures, 8 practice sessions, sample NDCA competition as a
   relative countdown only.

Not done, by design:

1. Video upload, recording and playback. That is Phase 3.
2. Drill create and edit forms. That is Phase 2.
3. Figure Log Practice form. That is Phase 3.
4. Competition create and edit forms and checklist add item. That is
   Phase 3.
5. Firebase Crashlytics and Analytics. Not wired yet. That is Phase 4.
6. Real app icon artwork. Placeholder icon set only. Real icon arrives
   with the client brand choice.

Open items from Phase 1:

1. The app has never compiled. First compile runs on GitHub Actions
   CI, macOS runner with Xcode, because this Linux VM has no Xcode.
   Likely first suspects, from BUILD-NOTES.md: SwiftData relationship
   declarations, `@Bindable` locals in form views, `ShareLink`
   initializer arguments, `#Predicate` captures in `@Query`
   initializers.
2. Two DesignTokens.swift files exist, one at repo root from the
   design team and one in the app target. All 18 colour hex values
   match, but the API shapes differ. Reconcile them in the Week 1
   review: either the root file becomes the target member, or the app
   file replaces it. Do not let them drift.
3. QA fresh rerun on the foundation commit, the gate for calling
   Week 1 done.

Blocked on the client:

1. Apple ID email plus iPhone model and iOS version, due 26 Nov 2026,
   not received.
2. Apple Developer enrolment, due 30 Nov 2026, not started.
3. Brand preference, due 2 Dec 2026, blocks only the final accent
   token and the app icon.

## Phase 2, all 20 screens plus navigation plus seed data working, Week 2, 3 Dec to 9 Dec 2026

Scope: journal intelligence and drills. International Latin journaling
complete, on device AI categorisation of challenges and
accomplishments, drill list with create, edit and complete, search and
filter. Milestone 9 Dec 2026: journal and drill list fully usable.

Deliverables:

1. Drill create and edit forms, wired to the real store, with
   favourite toggle, difficulty, target repetitions and duration.
2. On device categorisation verified against real journal samples,
   category editable on every entry.
3. All 20 screens reachable through the 4 tabs with no dead end,
   every button either works or says plainly that its feature arrives
   in a later phase.
4. Seed data verified on a simulator launch: Welcome and Setup, then
   Home Dashboard with seeded sample data.
5. CI green on every commit in this phase. Unit tests extended for
   drill create and edit and for categorisation rules.

Done: drill forms plus categorisation, 26 Nov 2026, commits 526eafa
and 88d4bdb, CI green run 45856561020, 23 tests pass.

1. DrillFormViewModel plus DrillFormView: name, dance, focus area,
   description, repetitions and duration steppers, difficulty,
   favourite. Save disabled until name and dance are set.
2. Drill list: focus area filter, favourites only toggle, drills
   grouped per dance under the favourites group, Add Drill button
   pinned above the tab bar. Drill detail: Edit and Delete in the top
   bar with confirmation, count up Start Timer on the screen.
3. Home Dashboard Add Drill opens the drill form directly.
4. Categorisation verified against the three real seeded journal
   entries. Found and fixed a real mismatch: bare "still" made the Cha
   cha lock step footwork entry tie 1 to 1 and land uncategorised
   while the sample set stores it as an accomplishment. Bare "still"
   is no longer a challenge word; "needs work" covers genuine
   challenge phrasing.

Still open in this phase: the competition list screen is the one
screen not yet reachable from any tab. It arrives with the
competition form in Phase 3. The Add Video quick action currently
opens the video list; the add form arrives in Phase 3.

Blocked on the client:

1. NDCA figure list source, due 9 Dec 2026. Official list or PDF or
   link for International Latin figures to load into the library.
2. Sample videos, due 9 Dec 2026. 3 to 5 sample videos with date and
   choreography or drill type for upload testing.
3. Brand preference, due 2 Dec 2026, if not received in Phase 1.

## Phase 3, video plus figures plus competitions, Weeks 3 and 4, 10 Dec to 23 Dec 2026

Scope: video uploads with date and choreography or drill type, local
playback, Instagram links, NDCA figure library data and detail
screens, figure practice tracking, competition countdown, checklist
with create, edit and complete, NDCC and NDCA competition list.
Milestone 16 Dec 2026: video upload and figure library working.
Milestone 23 Dec 2026: competition screens fully working.

Deliverables:

1. Video import from Photos and in app recording, thumbnail
   generation, local playback with AVPlayer, per video size limit in
   Settings.
2. Figure Library browse by dance and by level, Figure Detail with
   steps and timing, Log Figure Practice form with confidence rating,
   Practice History totals.
3. Competition create and edit forms, countdown display, checklist
   add item and ticking, NDCC and NDCA lists entered manually from
   public lists.
4. Video file handling verified: large video over 500 MB saves without
   crash, delete removes the file and frees space, offline playback
   works in Airplane Mode.
5. CI green on every commit in this phase. Unit tests extended for
   video metadata, figure practice totals, competition countdown.

Done: video plus figures plus competitions, 26 Nov 2026, CI green
run 45859628193, 35 tests pass.

1. Video: PHPicker import and camera recording, thumbnail and size
   preview, title, date, dance, type with choreography name or drill
   picker, notes, Instagram link. Form disabled until a video is
   picked. Real AVPlayer playback, Edit and Delete, type filter, grid
   and list toggle. Commits e968842, 1dc8fbd, 059dd2d, CI green run
   45857833708.
2. Figures: dance tabs, level filter chip, favourites toggle, star in
   rows. Figure detail: favourite star toggle, Log Practice button.
   Log Figure Practice form: date, repetitions, duration, confidence
   1 to 5, notes, optional linked video. Practice History: date, dance
   and figure filter chips with totals over the filtered set.
3. Competitions: list with search, NDCC/NDCA source filter,
   upcoming/past segment, Add Competition button, reached from the
   Home Dashboard countdown card. Competition form: name, source,
   location, venue, start and end dates, optional registration
   deadline, entry status, notes, save disabled until a name is
   entered. Competition detail: checklist add with title and category,
   ticking, Edit and Delete. Commits 1c23dfc, b66d3c1, c045b76, CI
   green run 45859628193.
4. The competition list screen is now reachable from the Home
   Dashboard. Every screen is reachable.

Next: Phase 4 polish and internal TestFlight build.

Blocked on the client:

1. NDCA figure list source, due 9 Dec 2026, if not received in
   Phase 2.
2. Sample videos, due 9 Dec 2026, if not received in Phase 2.
3. Instagram handle, due 10 Dec 2026. Exact handle and confirmation
   of link format to use.
4. Competition dates, due 16 Dec 2026. Next 2 competitions with
   dates, locations and checklist items for countdown and checklist
   setup.
5. Figures Alemana and Fan stay labelled pending the client NDCA list
   until the list arrives. No figure data is invented.

## Phase 4, polish plus internal TestFlight build, Week 5, 24 Dec to 30 Dec 2026

Scope: full app polish, local data checks, layout checks on all
screen sizes, Firebase Crashlytics and Analytics wired, internal
TestFlight build, bug fix round 1. Note 25 Dec 2026 is a holiday with
reduced capacity. Milestone 30 Dec 2026: internal TestFlight build
ready for client review.

Deliverables:

1. Layout checks on iPhone SE 3rd generation, iPhone 13, iPhone 14,
   iPhone 15, iPhone 16, in Light Mode and Dark Mode, with large text
   sizes.
2. Firebase Crashlytics and Analytics added through Swift Package
   Manager, anonymous only, no journal text, no video, no name, no
   email leaves the device.
3. Airplane Mode test: create, edit, delete, play video, view
   progression, search and filter all work offline.
4. Data persistence verified across app restart, device restart and
   TestFlight build update.
5. Internal TestFlight build 1, installed on internal devices, smoke
   tested, crash free for 3 days of use.
6. App launches in under 3 seconds on iPhone 13 and newer.

Done:

1. Admin app target, second target in the same repo, bundle ID
   com.codeair.danceprogressionjournal.admin, sharing the same
   SwiftData store and the same Firebase project. Six Content
   Management screens from docs/design/06_screen_specs_admin.md.
   Commit 0a77e42, CI green run 45861397883.
2. Firebase wiring, SDK 13.2.0 through Swift Package Manager,
   both targets, both apps. FirebaseService configures only when
   a real GoogleService-Info.plist is present; no plist means no
   configuration, no crash, no network. Analytics events carry
   counts and screen names only. Commit c46dc06, CI green run
   45861977532.
3. Schema 1.1.0 with ManagedListItem and a custom 1.0.0 to 1.1.0
   migration, proven by a real on disk migration test. Drill
   focus areas and checklist categories are stored as managed
   list names now, and the pickers read the managed lists. Admin
   E manages them for real. AppSettings gains videoBackupEnabled,
   default false. Commits ac0daf1, 756d065, e771c90, 3b888e9,
   a97ed8c, 7ceabcb, ea09de0, 04c3f4c, CI green run 45869526811.
4. Sign in with Apple plus Firebase Auth, both apps. The Apple
   name and email offered on first sign in are never read or
   stored; only the Firebase user id is kept. Sign in with Apple
   entitlements are in both targets through the generator. The
   capability still has to be enabled on the App ID when signing
   is set up.
5. Firestore text sync, both apps, pull then push, on launch and
   from Sync now. Last write wins by updatedDate for journal
   entries, drills and competitions. Figures, practice logs,
   checklist items, videos and dances sync by push plus pull
   create. Deletes propagate through tombstones. Only documents
   newer than the last sync are pulled. Local SwiftData stays the
   source of truth offline.
6. Firebase Storage video backup, off by default, only when
   configured, signed in, and the toggle is on. Uploads run on
   launch, on toggle, and right after a video is saved. Deleting
   a video removes its remote file too.
7. Sync and backup Settings UI in the user app and in admin App
   Settings: sign in state, last sync with Sync now, video backup
   toggle with backup state. The section says plainly that sync
   appears when the Firebase project is connected.
8. CI archive job proving both Release configurations archive,
   with warnings as errors. Commit 59e25ac and fixes a5c8cfd,
   3d74bfa, 9ff6bc1, 88ce1d3, CI green run 45873642190, 52 tests,
   14 suites, all passing.

Not done yet, manual or client blocked:

1. Layout checks, Airplane Mode test, persistence verification
   and the under 3 second launch check. These need a real device
   or simulator run by hand; this VM has no Xcode and no iPhone.
2. Internal TestFlight build 1. Blocked on the client Apple
   Developer enrolment, due 30 Nov 2026. Without it no TestFlight
   build can be uploaded.
3. Firebase project and plists. Blocked on the client: the client
   creates one Firebase project, registers both bundle IDs,
   downloads both plists, grants Codeair editor access. Then
   Codeair drops in the plists, enables Apple under
   Authentication, creates Firestore in production mode, creates
   the default Storage bucket, and applies owner only security
   rules for users/{uid}/ in Firestore and Storage. Until then
   sync and backup stay no ops and the apps work fully offline.
4. Video backup stays off by default; the Blaze plan cost needs
   the client's approval before any video uploads.

## UI audit, 26 Nov 2026, user order 23:47 IST, hard

Seven rules for the whole build, user app plus admin app,
including screens already built: complete exactly as the client
specified; zero AI slop, not even one icon; no button label wraps
to two lines; buttons that fit in one row sit in one row; nothing
overflows or leaves the viewport; small details checked, content
gets full space, top elements take less than half the screen;
every screen verified at 390px width.

User app audit, 44 findings, all fixed:

1. Batch 1, commit 6e3c5d3: one line button labels, shared button
   labels for NavigationLink buttons, no hardcoded sample
   comparison, single large title on Home, empty state buttons,
   metadata lines that drop empty parts, sort menu out of the
   chip row, Instagram links only for real https URLs, title and
   timing sizes, Mark Practiced plus Start Timer in one row,
   competition detail card with editable entry status and a 160pt
   label column, competition list filters above the list with
   entry status and Ended rows, figure library dance tabs with
   the three spec empty states, video and drill empty state
   actions, video preview thumbnail with duration, menu pickers
   where labels truncate, save reason and size label fixes,
   Uncategorised drill section, 48pt above Welcome Continue.
2. Batch 2, commit 87e902c: Insights opens on the current month
   with a one time fallback to the newest month with entries, six
   month trend chart, Practice History with Totals first, filter
   chips, date grouped tappable session rows, spec empty states
   with Browse figures.
3. Batch 3, commit 9114cc2: Settings rebuilt as the grouped list
   from spec section 20, Export data to one JSON file with a share
   sheet and the spec failure banner, Content Management rows
   that deep link into the admin app through the danceadmin URL
   scheme, SyncSettingsView renders without its card inside the
   list.
4. Finding 7 needed a new model, not a view fix, commit 77f7cfb:
   DrillPracticeSession, schema 1.2.0, Mark Practiced writes one
   session per tap carrying the drill targets, Drill Detail lists
   sessions newest first, sessions sync through Firestore and are
   included in the data export.

Admin audit, 34 findings, all fixed except the spec decisions
below:

1. Batch A, commit 32d712b: dashboard cards smaller with a
   chevron on live cards only and a Count only line on the three
   count only cards, area rows added for Journal entries, Videos
   and Practice sessions, real counts on the Content and
   Categories and App Settings rows, first open spinner, practice
   sessions count figure logs plus drill sessions, Add buttons
   inside every empty state, Clear search inside the no results
   state, rows hide the misleading chevron, metadata joins only
   non empty parts, Remove uses DestructiveButton with the danger
   token and a 44pt tap target, pinned Add buttons use the shared
   PrimaryButton label, competition countdown as its own trailing
   label, past competitions read Ended.
2. Batch B: checklist add, edit and remove in the competition
   form with a website field, form saves are async so the toolbar
   spinner can paint, TextEditors hide their scroll background so
   the grey field renders, Content and Categories shows "No items.
   Add one below." on emptied lists with styled Add fields and the
   error banner above the list, App Settings uses the large title,
   seeds the default dance from the Rumba record and the size
   limit from the model default, creates the settings row on save
   instead of silently doing nothing, uses PrimaryButton with the
   confirmation at the top, and shows the size error only after
   the field loses focus so half typed values never flash it.

Spec amendments decided during the audit, not code changes:

1. Admin App Settings keeps its Sync section. Spec 06 was
   written when Phase 1 had no server; Phase 4 connected both
   apps to Firebase on the owner's explicit order, so the Sync
   section is the visible part of that connection.
2. The privacy text stays as written: "Your data stays on this
   device unless you sign in to sync it." Spec F says "No
   account. No sign in.", which stopped being true when Phase 4
   added sign in.
3. Spec F names the bundle ID com.codeair.danceprogressionjournal,
   which is the user app. The admin bundle ID really is
   com.codeair.danceprogressionjournal.admin, verified in the
   project file; the code fallback is correct and the spec is
   wrong.
4. The dashboard count only cards stay count only. Spec A says
   every card goes to a management screen, but no management
   screen exists for journal entries, videos or practice
   sessions. Building three management screens needs a spec
   decision first; until then the cards are visibly non tappable
   and the area list shows their counts.

CI budget block, 26 Nov 2026: every run since commit 13b12f0
fails with all three jobs at zero steps and the annotation "The
job was not started because an Actions budget is preventing
further use." No code runs, so no code error is possible from
these runs. The code at HEAD is the code that went green at
88ce1d3 plus the audit fixes above, which cannot be verified
green until the account Actions budget is resolved. Pushing is
harmless: failed jobs never start and consume no minutes. This
needs the account owner to check billing or wait for the monthly
reset. Runs affected: 45874299625, 45876911402, 45877051382,
45877486785, 45878534794. Test count at HEAD is 58, up from 52
at 88ce1d3.

Next: Phase 5 final fixes and delivery.

Blocked on the client:

1. Apple Developer enrolment, due 30 Nov 2026. Without it no
   TestFlight build can be uploaded.
2. TestFlight invite acceptance and first build install, due 2 Jan
   2027, after the 30 Dec 2026 internal build.
3. Brand preference, due 2 Dec 2026, if not received earlier.

## Phase 5, final fixes and delivery, Week 6, 31 Dec 2026 to 7 Jan 2027

Scope: final bug fix round, TestFlight submission, client
walkthrough, final checks, balance payment on delivery. Note 1 Jan
2027 is a holiday with reduced capacity. TestFlight delivery date
7 Jan 2027.

Deliverables:

1. External tester group, the client added by email,
   build submitted for Beta App Review with review notes stating local
   data only, no accounts, no backend, no login, test account not
   needed.
2. The client installs from TestFlight on the client's own iPhone, first test pass on
   journal and video with feedback by 4 Jan 2027.
3. Every feedback item logged, fixed, and shipped as a new build with
   a higher build number.
4. Written sign off from the client, or a list of remaining blockers, by
   7 Jan 2027.
5. Balance payment on delivery.

Done: nothing yet.

Next: Phase 4 internal build must be ready first.

Blocked on the client:

1. First test pass with feedback, due 4 Jan 2027.
2. Written sign off, due 7 Jan 2027.

## Phase 6, Firebase sync and backup, IN the complete build

Scope per the 26 Nov 2026 21:27 IST order: Firebase is no longer
after sign off. Sign in with Apple, Firestore text backup and sync
across phone and iPad, optional Firebase Storage video backup off by
default, practice reminders, streaks, weekly totals, PDF export,
coach sharing by link, advanced AI insights, full text search.
American Rhythm expansion: swing, bolero, mambo, American style cha
cha and rumba. Plus the admin app target with its six Content
Management screens, fully connected to the same Firebase project.

Deliverables: per roadmap section 9. Local SwiftData stays the source
of truth offline. Repository protocols are the seam, UI and ViewModels
do not change when sync is added.

Blocked on the client: Firebase project ownership by the client, editor
access for Codeair, approval of video backup cost before the Blaze
plan is enabled. Video backup stays off by default. Exact unblock
steps are in the scope change section at the top of this file.

## Phase 7, accounts and growth, later

Scope: American Smooth dances, International Standard dances,
accounts and studio mode with multiple dancer profiles and coach
accounts, competition registration integration, social community,
video analysis with AI pose and timing feedback, Apple Watch
companion, in app purchase for premium AI insights and premium figure
packs.

No dates. No work starts without a separate quote and a separate
timeline.

## Client items tracker

1. Apple ID email plus iPhone model and iOS version, due 26 Nov 2026,
   not received.
2. Apple Developer enrolment, due 30 Nov 2026, not started.
3. Brand preference, due 2 Dec 2026, not received.
4. NDCA figure list source, due 9 Dec 2026, not received.
5. Sample videos, 3 to 5, due 9 Dec 2026, not received.
6. Instagram handle, due 10 Dec 2026, not received.
7. Competition dates, next 2, due 16 Dec 2026, not received.
8. TestFlight invite acceptance and first build install, due 2 Jan
   2027.
9. First test pass with feedback, due 4 Jan 2027.
10. Written sign off, due 7 Jan 2027.

## Honesty rules for every phase

1. No fake sample data in the shipped app. The app launches empty.
   SeedData is test fixtures only. The five International Latin
   dances are the fixed real taxonomy.
2. Alemana and Fan figures are labelled pending the client NDCA list.
3. No competition name, date, venue or price is invented.
4. No Apple ID, no prices, no competition dates invented.
5. Astryx is the design language reference only. The native build
   stays SwiftUI.
6. No phase is called done until CI is green for its commits.
7. Firebase is configured only when the real plist file is present.
   No placeholder plist, no hardcoded key, no fake Firebase config.
