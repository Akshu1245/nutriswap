# Scrub log — NutriSwap consolidation

What was removed or replaced while consolidating the five previous modules into this one repo. Nothing below reproduces the removed text.

## Removed

- The previous team credit line in the footer and about text of all four main modules (it named four people and a university). Footers now read NutriSwap.
- The previous product name everywhere user-visible (page titles, brand header, report export, readmes): renamed to NutriSwap.
- The previous score name: renamed to NutriSwap Score.
- The previous hosting account's Pages URLs used for the student QR codes (two URLs): replaced with links built from the current page address at runtime, so they work wherever the app is hosted.
- The previous database project's URL and publishable key embedded in the voice, mess and student bundles: removed. Cloud sync is off; the app stores everything on the device until the owner's own database project is wired in (see student/supabase-student-setup.sql).
- The previous build markers and storage keys: renamed to the new build name.
- The previous product name in the database setup file header comment: renamed.

## Kept

- The 54-dish bank and the swap engine: untouched. The Recipe Bank browsing tab was removed, but the dish data it displayed stays, because the swap engine reads it.
- All other features: headcount, swap screen, skip counter, feedback + QR, CSV export, pilot tracking.
