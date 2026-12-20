# Launch checklist — annaandjoshuasayido.com

Everything on this list is either a placeholder on the page or a fact nobody has
confirmed to me yet. Nothing here is invented; where the page doesn't know
something it says so out loud ("More times and details to be announced",
"Booking link and details coming soon") rather than guessing.

Last updated: 2026-10-22 (Anna's round: poster titles, Things to do, neighborhood maps, style guides)

---

## 1. Blockers — the link should not go out until these are done

- [ ] **Anna's approval** on the copy and the colours.
- [ ] **The designer's sign-off** on the final build.
- [x] **Phase 2 is done.** https://annaandjoshuasayido.com is live with a valid
      Let's Encrypt certificate covering both the apex and www, and Enforce HTTPS
      is on. http redirects to https; www redirects to the apex.

## 2. Placeholders visible on the page

| Where | What it says now | What it needs |
|---|---|---|
| Weekend section | "More times and details to be announced." | Real start times for Fri June 4, Sat June 5, Sun June 6 |
| Stay section | "Booking link and details coming soon." | **Marriott booking link** and room-block details for the Philadelphia Marriott Old City. Guests should mention **"the Becker wedding"** when booking; exact wording for the page still TBD. No Marriott link on the page yet (on purpose). |
| FAQ, "What do I wear?" | "We'll have style guides up soon." + two greyed-out pills, "Style guide for women" / "Style guide for men", each marked *coming soon* | **Pinterest style-guide links** for women and for men. In `index.html` search for `PINTEREST STYLE GUIDES`; the comment there shows the exact `<a class="ilink">` line to swap in for each `<span>`. |

**Things to do (#6): no [TBD]s.** Every place was checked on 2026-10-22 and
is open, with its official site linked:

- [x] Comfort & Floyd: comfortandfloyd.com is live with current hours (Thu–Mon 8–3); 1301 S. 11th St at Wharton
- [x] Mighty Bread: mightybreadco.com lists the bakery-café at 1211 Gerritt St with current hours.
      (They've also opened a second café at 1644 Pine St; the page says East Passyunk as Anna wrote it.)
- [x] Machine Shop: still inside Bok, ground floor, **entrance on Dudley St**
      (machineshopphilly.com, Wed–Sun 8–3). That's its "current location" on the page.
- [x] Oyster House: oysterhousephilly.com, 1516 Sansom St, open Tue–Sat
- [x] Fishtown: a neighborhood, so it links to Visit Philly's Fishtown guide
- No addresses or hours are printed on the page (they change); the links carry them.

**Neighborhood maps (#5).** Hand-drawn SVG in a full-screen pop-up from the
"See the neighborhood maps" button in Stay. Street positions come from
OpenStreetMap; **1123 Linn St** was confirmed by both the US Census geocoder and
OpenStreetMap's building record (Passyunk Square, 19147). Linn St is a short
diagonal street from 12th St down to Tasker, a few steps from the Singing
Fountain. Worth a 10-second look from Anna and Joshua that the house pin is on the right
side of the street. Note this puts the home address on a public page; that was Anna's copy.

**Hidden until ready: the registry.** The Registry button, the "we set up a
fund…" paragraph and the word "registry" in the RSVP section are commented out
in `index.html` (search for `registry hidden`). To bring it back, delete the
three `registry hidden` lines and uncomment the originals next to them.

**Resolved:** the ceremony location. Joshua confirmed the ceremony and cocktails
are up on the roof at Bok and dinner stays in the gym, so the illustration reads
"ceremony + cocktails up here!" and the Saturday poster and dinner menu are
unchanged.

## 3. Facts already on the page that I have NOT verified

These were written before I got here. I have left every one of them exactly as
found — please confirm or correct each before launch.

**Food / Friday**
- [ ] Party Girl is the caterer, and it is Mallory Valvano's Party Girl
      (partygirlworldwide.com) — the brief flags this as unconfirmed
- [ ] Party Girl started in 2021 as "Party Girl Bake Club"
- [ ] Daniel Daley is executive chef
- [ ] Friday tacos are by Mission Taqueria
- [ ] Sunday is coffee and pastries at The Deacon

**The weekend**
- [ ] Friday welcome party is at The Deacon, 1600 Christian St
- [ ] Saturday: cocktail hour on the roof, family-style dinner in the gym, dancing
- [ ] Sunday coffee is at The Deacon

**FAQ answers**
- [x] Wedding (Saturday) is adults only; kids are welcome at the Friday welcome
      party (Anna, 2026-10-13) and the Sunday goodbye morning (2026-10-14)
- [ ] Childcare at The Deacon on Saturday night
- [ ] The ceremony is unplugged
- [ ] Open bar all night (still on the dinner menu card; the FAQ question
      "Will there be a bar?" was removed 2026-10-14)
- [ ] Dress code is "fancy but fun" (changed from "fancy funky" 2026-12-20 so guests don't come in costumes)

**Bok history + addresses**
- [ ] 1935 construction starts / 1938 opens / 1986 National Register / 2013 closes
      / 2014 Scout buys it
- [ ] "more than 200 artists, makers and small businesses" inside
- [ ] There is a rooftop bar
- [ ] Bok address: 1901 S. 9th St, Philadelphia, PA 19148
- [ ] The Deacon address: 1600 Christian St, Philadelphia, PA 19146
      (street confirmed by Anna 2026-10-13; ZIP not yet confirmed)
- [x] Guests stay at the Philadelphia Marriott Old City, One Dock Street,
      Philadelphia, PA 19106; Deacon rooms are already arranged (Anna, 2026-10-13)
- [ ] The Deacon is a 1906 church in Graduate Hospital

## 4. Done in Phase 1

- [x] Git repo, `.gitignore`, `.nojekyll`
- [x] GitHub repo, pushed to `main`; Pages building from `main` / `/`
- [x] Preview live at https://joshua-albert.github.io/wedding-site/
- [x] Draft switch removed; **B Blue** locked in as the site's colours
      (A Plum kept commented in the CSS — see `:root` and the four lines marked
      `palette A` — so it can be flipped back)
- [x] No `localStorage` anywhere on the page; no analytics, no cookies, no tracking
- [x] `<meta name="robots" content="noindex,nofollow">` + `robots.txt` disallowing all
- [x] Title, description, favicon (disco ball), apple-touch-icon
- [x] Open Graph share image `og.png`, 1200×630, made from the hero
- [x] All four Google Fonts load; zero console errors; no horizontal scroll at 390px
- [x] Vendor Instagram links (Party Girl, The Deacon, Bok), all open in a new tab
- [x] Works with iOS **Reduce Motion** switched on: the ball still spins when you
      swipe it. (The yellow ticker and the moving Friday banner were removed on
      2026-10-13 at Casey's request.) Tested in real WebKit (iPhone
      emulation) at 390px and 402px, with Reduce Motion both on and off.
- [x] Ten small bumblebees spread from the hero down to the footer, all tucked
      inside illustrations so they can't cover text or buttons (checked
      automatically against every link, button and text node at 390px and 402px)
- [x] The "give it a spin!" note stays visible at all times
- [x] **Flash safety (WCAG 2.3.1, no more than 3 flashes/second).** Measured after
      the hardest possible flick: glints 1.99/s, ink-line jitter 2.5/s (was 5.6/s),
      ball capped at ~1.5 turns/sec (was 3.2). With Reduce Motion on, the glint
      layer drops to 25% and the ink lines stop boiling.
- [x] "website built by Joshua" in the footer
- [x] All four visible Zola buttons go to `/annaandjoshuaphl/rsvp` (top bar,
      hero, RSVP section, footer) and open in a new tab. The fifth, the Registry
      button to `/annaandjoshuaphl/registry`, is hidden for now (see section 2).

## 5. Things to know

- **The repo is public.** GitHub's free plan won't serve Pages from a private
  repo, and Joshua chose public over a $4/month Pro upgrade. There's no guest
  data and no secrets in here, but the source is browsable at
  github.com/joshua-albert/wedding-site by anyone who looks. Upgrading to Pro
  later and flipping it back to private is a two-minute change.
- **On the github.io preview URL, `robots.txt` does nothing.** Crawlers only
  read `joshua-albert.github.io/robots.txt`, which is GitHub's, not ours. The
  `noindex,nofollow` meta tag is doing the work for now; our robots.txt starts
  applying in Phase 2 once the site is at its own domain.
- **The share image won't preview until the domain is live.** `og:image` and
  `og:url` point at `https://annaandjoshuasayido.com/`, because that's the link
  guests will actually be texted. On the temporary github.io preview URL, the
  image won't show in iMessage. That's expected and fixes itself in Phase 2.
- **`reference/dinner-club/` and `reference/the-mix/` are in the repo** so the
  other two concepts aren't lost. They're never linked from the site, and
  robots.txt blocks everything, but they *are* reachable by anyone who guesses
  the URL. Say the word and I'll pull them out of the deployed folder.
- **`tools/`** holds the two source files the share image and app icon were
  rendered from. Not part of the site; kept so they can be regenerated.
- The countdown in the hero is computed live in the browser from June 5, 2027.
  Nothing to maintain.

## 6. After the domain is connected (Phase 2)

- [x] `CNAME` file committed (contains `annaandjoshuasayido.com`)
- [x] Custom domain set on the Pages site (`cname` now reads annaandjoshuasayido.com)
- [x] GoDaddy DNS done by Joshua
- [x] A records resolve to 185.199.108.153 / .109.153 / .110.153 / .111.153
- [x] `www` CNAME resolves to joshua-albert.github.io
- [x] Certificate issued, **Enforce HTTPS** turned on
- [x] `https://annaandjoshuasayido.com` and `https://www.` both load
- [ ] Re-check the share image in an actual iMessage before sending the link out
      (now that the domain is live, the absolute og:image URL finally resolves)

**Note for next time:** GitHub sat on the certificate for 11 hours while its own
health check reported the domain valid and HTTPS-eligible the whole time.
Removing the custom domain and re-adding it got it issued within seconds. GitHub
deletes and recreates the `CNAME` file when you do that, which is harmless.
