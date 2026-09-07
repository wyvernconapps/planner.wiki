Welcome to the planner wiki!


# Changelog

WyvernCon Schedule — an unofficial Dragon Con 2026 planner.
Single self-contained HTML file, no build step, no server.

Reconstructed after the fact, so entries group by feature rather than mapping
one-to-one onto commits. Everything below shipped during Dragon Con 2026,
4–7 September.

---

## 1.4 — final con build

- Your next picks on **Now** obeys the active filter and sort, and says how
  many picks the filters are hiding
- Interest sort breaks ties by location, then time

## 1.3 — who's on it, and getting the header out of the way

- Panel badges name what people **do** — ACTOR, AUTHOR, ARTIST, MUSICIAN,
  COSTUMER, CREATOR, SCIENTIST, PERFORMER — taken from each guest's bio in the
  2026 Program Book, replacing the meaningless GUEST and CREATOR tags
- Expanding a row names the people on the panel and how the book bills them
- Guests of Honor parsed from their own page; they were missing entirely
- Kind filter: spotlight guests, authors, artists, expert-led, parties, fan panels
- Group headings stick under the app bar instead of scrolling away
- Header hides on scroll down, returns on scroll up, with a jump-to-top button
- **Already running** section split from **Just started**, collapsible, sorted
  by proportion of the event remaining
- All-day drop-ins separated out of Now

## 1.2 — planning around a dog, and around other people

- **Trip planner**: two runs a day inside configurable feeding windows, costed
  against your picks, with a Saturday parade blackout and parking-hotel awareness
- **Friends**: import someone's share link and it stays beside your picks
  rather than merging; shared panels get their name
- Multi-hotel selection in Browse and Grid
- Sort control — Time, Interest, Place, Distance — with distance worked out
  from your currently running pick
- Rule an option out of a slot without unstarring it
- Move a pick to a later showing of the same panel in one tap
- My Con grouped by time slot instead of a flat list of clash warnings
- Clear-filters button and All chips per category

## 1.1 — better data, and picks that survive a rebuild

- Picks keyed to each event's own ID instead of its list position, which had
  been silently re-pointing them whenever the schedule was rebuilt
- Three interest levels: none, interested, must see
- **DCTV** air times matched by title against the published streaming schedule
- **Repeat sessions** detected, so a clash you can catch later reads differently
- Payload gzipped and base64'd — full descriptions at roughly half the bytes
- Schedule rebuilt from the 5 September export (John Billingsley off four
  panels, one new panel, character-encoding fixes)
- Disclaimer, `noindex`, home-screen support, build stamp in the footer
- Hide past toggle

## 1.0 — first working build

- Four tabs: **Now**, **Browse**, **Grid**, **My Con**
- Grid lays rooms down the side and time across the top, with room names and
  the time ruler pinned
- Room floors read off Dragon Con's own venue maps for all five hotels and both
  AmericasMart buildings
- Room size tiers inferred from how many tracks share a room
- Walk-time estimates between hotels, with warnings when a gap will not cover it
- Ballroom queue policy surfaced from the Quick Start Guide
- Vendor halls, photo ops, signings and gaming signups excluded from the payload
- Share link to move picks between devices

---

## Known gaps

Carried forward into v2 planning:

- Walk times are estimates, never measured
- Four room tiers are wrong against published capacities — Hilton Galleria 2-3,
  Courtland Atlanta 1-2, Hyatt Hanover C-E, Hyatt Regency V
- The Video Gaming track filter may still be hiding real guest panels
- 80 of 795 guest bios yield no role, so those show billing only
- 112 of 825 presenters match no guest list — bands, theatre companies, and
  people confirmed after the book went to print

## Sources

- Schedule: CSV export from the official Dragon Con app
- Floors: Dragon Con venue maps, screenshotted from the app
- Guest names and roles: 2026 Program Book
- Room policy and courtesy bus: 2026 Quick Start Guide
- Broadcast times: DCTV published streaming schedule
