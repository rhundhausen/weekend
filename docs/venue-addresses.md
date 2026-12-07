# Venue addresses

Venues the map can't place at a street address. These are tracked here, not as issues.

To fix one, add its street address to the city's `data/venue-locations.json` entry with `from` set to `manual` (with `lat` and `lon`); the locate job never changes a manual entry. A name that isn't one place belongs in the city's placeholder rules instead.

Counts are upcoming events as of the list's date.

## Known source problems

- Ticketmaster sometimes sends 43.658501, -116.166 (a point north of downtown Boise) for venues all over Boise, and a ZIP-area point for Boise Little Theater. Refine keeps the point a venue's events report most often, so a venue whose events mostly carry the bad point is pinned there. The affected venues have manual entries as of 2026-12-02; a new Ticketmaster venue can still pick up the bad point.

## Boise (2026-12-02)

Checked by hand on 2026-12-02: 78 venues now have manual entries, among them every real place from the 2026-11-27 list that has an address.

### Real places, address unconfirmed

| Venue | Town | Events | Note |
|---|---|---|---|
| Beach Volleyball Complex | Caldwell | 8 | College of Idaho; probably the sand courts by the Marty Holly Athletic Center, not confirmed |
| Boise State University | Boise | 18 | Name-search pin is on campus; good enough unless events name a building |
| The Village at Meridian | Meridian | 5 | Name-search pin is within 0.3 km |
| The Paper Crafting Meridian | Eagle | 1 | No business by this name found |

### Organizations with an office but no event address

| Venue | Town | Events |
|---|---|---|
| Star Chamber of Commerce | Star | 78 |
| Gem County Recreation District | Emmett | 55 |
| Eagle Chamber of Commerce | Eagle | 11 |
| PlayYourCourt Boise Tennis | Boise | 10 |
| Gem County Chamber of Commerce | Emmett | 2 |
| Boise Arts and History | Boise | 1 |

### Not one place (should become placeholders)

| Venue | Town | Events |
|---|---|---|
| Idaho wineries | Other | 19 |
| Boise Women's Singing Meetup | Boise | 10 |
| Cascade | Valley County | 8 |
| Explorer Chicks of Boise | Boise | 5 |
| Weiser | Weiser | 4 |
| Riggins | Valley County | 2 |
| City of Star | Star | 2 |
| City of Kuna | Kuna | 2 |
| Downtown Caldwell | Caldwell | 2 |
| Virtual Event | Boise | 2 |
| Eagle, Emmett, Garden City, Kuna, Meridian, McCall (town names) | | 7 |
| Downtown Eagle, Downtown Kuna, First Thursday, downtown Boise | | 3 |
| TBD, see QR code | Eagle | 2 |
| Divorced Support and Fun!, Conservative GenX Connect, Plant Based Treasure Valley, Idaho Hikers & Backpackers, Boise Women Travel (Meetup groups) | | 5 |

### Source text in the venue name (fix the source)

| Venue | Town | Events |
|---|---|---|
| MING Studios, 420 S. 6th St., Boise, ID | Boise | 1 |

### Possible duplicates

- Idaho (Hillcrest CC) and Idaho (Hillcrest Country Club) are the same club, 4610 W Hillcrest Dr.

## Boulder (2026-12-02)

Checked by hand on 2026-12-02: 24 venues now have manual entries.

### Organizations with an office but no event address

| Venue | Town | Events |
|---|---|---|
| Superior Chamber of Commerce | Superior | 2 |
| Boulder University Women's Club | Boulder | 1 |

### Not one place (should become placeholders)

| Venue | Town | Events |
|---|---|---|
| Virtual via Zoom | Other | 7 |
| Boulder Bookaholics (Meetup group) | Boulder | 5 |
| Boulder Startups (Meetup group) | Boulder | 5 |
| Boulder Wilderness Hiking (Meetup group) | Boulder | 1 |
| City of Longmont, Town of Lyons, Town of Erie, Louisville, North Boulder | | 5 |
| Downtown Erie, Downtown Superior on Main Street and Superior Drive | | 2 |
| Boulder County | Other | 1 |
| Boulder location to be determined | Boulder | 1 |

### Source text in the venue name (fix the source)

| Venue | Town | Events |
|---|---|---|
| Register for Location | Boulder | 1 |
| The event is at West + Main Homes | Louisville | 1 |
| This meeting will be held in person Blue Sport Stable | Superior | 1 |

### Possible duplicates

- MMM HQ Coworking and The FI Collective are the same place (renamed), 712 Main St, Longmont.
