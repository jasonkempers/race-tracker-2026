# 🏁 Jason's 2026 Race Tracker

A personal race planning tool for Ontario gravel cycling and running events across the 2026 season, plus February and March 2027.

**Live:** https://jasonkempers.github.io/race-tracker-2026/race-tracker.html

---

## What it does

- Tracks 27 pre-loaded races: 8 cycling/gravel, 16 running, 3 run + bike combos (all in Ontario except two US duathlons)
- Mark each race as **Interested / Doing / Maybe / Skip**
- One-click **Add to Google Calendar** per race
- Export your "Doing" races as a `.ics` file to import into any calendar
- Detects same-day **conflicts** between races
- Add, edit, or delete races via built-in modal
- Filter by type, status, or search by name
- No login, no backend — everything saves in the browser

---

## Races included

### 🚵 Cycling / Gravel
| Race | Date | Distance |
|------|------|----------|
| Paris to Ancaster (P2A) | Apr 26 | 110km, 60km, 30km |
| Scrappy Badger Gravel | May 2 | TBD |
| R3G3 Gravel Cup Canada | May 30 | TBD |
| Screaming Squirrel | Jun 7 | 85km, 30km |
| Blue Mountains Gravel Fondo | Jun 20 | ~120km, ~80km |
| Rideau Lakes Cycle Tour | Jun 20–21 | 210km, 171km, 170km |
| Reggie Ramble Gravel Grinder | Jul 11 | 200km, 130km, 65km |
| Woodstock Fat Bike Race | Feb 14, 2027 | TBD |

### 🏃 Running
| Race | Date | Distance |
|------|------|----------|
| Credit Valley Trail Marathon | Apr 26 | 42km, 21km |
| Beneva Mississauga Marathon | Apr 26 | 42km, 21km |
| GoodLife Toronto Marathon | May 3 | 42km, 21km |
| Sporting Life 10K | May 10 | 10km |
| Tamarack Ottawa Race Weekend | May 23–24 | 42km, 21km, 10km |
| Oakville 21.1 | Oct 4 | 21.1km, 10km, 5km |
| The County Marathon (Picton) | Oct 4 | 42km, 21.1km, 5km |
| Fanshawe Trail Race (London) | Oct 17 | 50km, 25km |
| TCS Toronto Waterfront Marathon | Oct 18 | 42km, 21.1km, 5km |
| Niagara Falls 10K, Half & Marathon | Oct 25 | 42km, 21.1km, 10km |
| Hamilton Marathon Road2Hope | Nov 1 | 42km, 21.1km, 10km, 5km |
| Boxing Day 10 Miler (Hamilton) | Dec 26 | 16.1km, 6.4km |
| Re-Fridgee-Eighter (Waterloo) | Feb 14, 2027 | 12.9km, 5km |
| Chilly Half Marathon (Burlington) | Feb 28, 2027 | 21.1km |
| Frigid 10K & Frosty 5K (Hamilton) | Mar 7, 2027 | 10km, 5km |
| Toronto St. Patrick's Day Run | Mar 14, 2027 | 10km, 5km |

### 🏃🚵 Combo
| Race | Date | Format |
|------|------|--------|
| Hart House Indoor Triathlon (Toronto) | Feb 6, 2027 | 15 min each: swim, stationary bike, track run |
| Abominable Snow Tri: Duathlon (Belmont, MI) | Feb 21, 2027 | ~5km trail run, ~10km fat bike |
| March Classic Duathlon (New York, NY) | Mar 14, 2027 | 2.2mi run, 12mi bike, 2.2mi run |

> **Availability note (as of Dec 28, 2026):** every 2026 race above has passed. All the 2027 races are open for registration except Woodstock, which opens Jan 1. Dec 31 is the last day at the current price for all three combo races, and Hart House had 31 solo spots left. No outdoor duathlon was found in Ontario for February or March; the organizer of Ottawa's May 22 race bills it as the province's earliest of 2027.

---

## How to use

1. Open `race-tracker.html` in any browser (or use the live link above)
2. Use the dropdown on each race card to set your status
3. Click **+ Add to Google Calendar** to add a race to GCal
4. Click **+ Add Race** to add a new event
5. Use **Export "Doing" to .ics** to download a calendar file for bulk import

> **Tip:** Import the `.ics` into Google Calendar via Settings → Import to check for conflicts with existing events.

---

## Tech

Plain HTML, CSS, and JavaScript. Zero dependencies. No build step. Open the file and it works.

---

## Updating races

Edit the `races` array at the top of the `<script>` block in `race-tracker.html`. Each race object looks like:

```js
{
  id: 1,
  name: "Paris to Ancaster (P2A)",
  type: "bike",           // "bike", "run" or "combo"
  date: "2026-04-26",
  location: "Paris → Ancaster, ON",
  distances: "110km, 60km, 30km",
  status: "interested",   // "interested", "doing", "maybe", "skip"
  url: "https://www.parisancaster.com",
  tags: ["gravel", "UCI", "featured"],
  notes: "Biggest gravel event in Canada."
}
```
