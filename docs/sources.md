# Sources

This is the reference for every city's `ingestion/sources.json`: the fields, the adapters, and the status of ideas. Examples name WeekendBoise sources.

A city repo's `ingestion/sources.json` lists every source: the ones ingest runs, configured ones waiting on credentials, ideas, and sites already ruled out. Ingest runs only entries whose `status` is `running`. It is hand-edited: keep entries sorted by `displayName`, ignoring case. Run the core's `ingestion/scripts/Test-Sources.ps1` from the city repo after editing (`../weekend/ingestion/scripts/Test-Sources.ps1` with the core checked out next to it).

**Check it before probing any site.** See [Status lifecycle](#status-lifecycle) below.

## Common fields

An idea needs only `displayName`. An entry with a `name` is a configured source and needs every field marked "configured".

| Field | Required | Notes |
| --- | --- | --- |
| `displayName` | always | The place, organization, or site. Unique, ignoring case |
| `status` | no | `idea` (the default when missing) or another status in [Status lifecycle](#status-lifecycle). Ingest runs only `running` |
| `reason` | `ruled-out` | Why it was ruled out |
| `name` | `running` | Unique slug, also the per-source output file name. Setting it makes the entry a configured source |
| `adapter` | configured, `ready` | `cityofboise`, `eventastic`, `googlecalendar`, `ics`, `meetup`, `rss`, `sales`, `tribe`, `ticketmaster`, `eventbrite`, `eventbrite-search`, `seatgeek`, `songkick`, `bandsintown`, or `scrape`. `other` is allowed on ideas that need a new adapter, never on a configured entry |
| `url` | configured, `feed-found`, `ready` | Feed or API endpoint, or the site for an idea |
| `category` | configured | An id from the categories (`ingestion/vocabulary/categories.json`), used for this source's events. With `inferCategory`, it's the fallback |
| `inferCategory` | no | `true` chooses each event's category from its tags. Use it for sources that mix many kinds of event. See [schema.md](schema.md#categories-and-tags) |
| `city` | configured | Fallback city. Use `Other` for aggregators |
| `venue` | configured | Fallback venue display name |
| `venueKey` | configured | Fallback venue slug |
| `priority` | no | Integer, default 50, lower is better. When sources report the same event, the url comes from the lowest number. Official sources use 20 and aggregators use 80 |
| `local` | no | `true` for a site that turns away or times out on GitHub's servers but loads from a home connection. The nightly ingest skips it and keeps its last fetch; `Invoke-LocalIngest.ps1` runs it from a PC, and the Sunday ingest emails a weekly reminder. See [development.md](development.md#nightly-workflows) |
| `robotsChecked`, `termsChecked` | no | `YYYY-MM-DD`. The outcome goes in `notes`, or in `reason` if it ruled the site out |
| `organizer` | no | Free text |
| `notes` | no | Free text. For ideas, what was tried and found |

`venue`, `venueKey`, and `city` are fallbacks. When an event reports its own location, that wins. The exception is `ticketmaster`, which always uses the entry's values so a venue's key matches the key other sources use for it.

Unknown fields fail validation, so a typo can't silently turn a setting off. A new adapter field must also be added to `ingestion/schema/sources.schema.json`.

## Per-adapter fields

### ics

| Field | Required | Notes |
| --- | --- | --- |
| `locationFilter` | no | Regex. Only events whose `LOCATION` matches are kept. Athletics feeds use it to remove away games |
| `fixedVenue` | no | `true` uses the entry's venue for every event. The library LibCal feeds need it, because their `LOCATION` names rooms ("Children's Area"), not the building |
| `excludeTitlePattern` | no | Regex. Matching titles are skipped, such as library closures and board meetings |
| `localTimeAsUtc` | no | `true` for Events Calendar sites set to UTC+0 (Tamarack Resort): their `?ical=1` feed labels local wall-clock time `TZID=UTC`, which would make every timed event early by the city's UTC offset |

`url` is the ICS feed. `RRULE` isn't expanded yet: a recurring event yields its first occurrence and logs a warning.

### meetup

One entry per Meetup group, named `meetup-<group slug>` (lowercase, underscores as hyphens), with `url` set to `https://www.meetup.com/<group slug>/events/ical/`. Meetup's feed has each event's title, times, description, and link, but no `LOCATION`, so for each new event the adapter reads its Meetup page once, whose schema.org data gives the venue, the city, and whether the event is online. Online events and events whose city isn't one this site covers are dropped. Events already in `data/raw-events.json` from an earlier night reuse the venue and city stored there, so only new events cost a request; a page that can't be read drops that event for the night with a warning. Canceled and past events are skipped before any page is read, and the group's name is removed from the start of each description.

robots.txt allows the iCal feeds and event pages (it disallows Meetup's atom, rss, and xml feeds). It is read once per run for every Meetup source, and requests to meetup.com are at least 1 second apart across all of them. A private group's feed answers 403; those are `ruled-out`, never worked around. `venue`, `venueKey`, and `city` are fallbacks only. The ingest email sums the groups up in one "Meetup groups" line, since a group with nothing scheduled is normal.

### sales

The Auctions and Estate Sales category (`auctions-estate-sales`). `salesMode` picks the reader: `ics` (an Events Calendar iCal export, Downs Auction), `corbett` (the upcoming auctions on corbettauctions.com's home page), `onthewater` (the UPCOMING SALES lines on onthewaterestatesales.com), `estatesales-net` (EstateSales.NET city pages), or `estatesales-org` (EstateSales.org city pages). One page a night per web source, or per entry in `pages` for the two estate sale sites, after robots.txt and its Crawl-delay, at least 1 second apart; no link is followed, so Corbett's HiBid lots and the estate sale sites' sale pages are never fetched. Every mode applies the same rules from `lib/Sales.ps1`:

- **In-person rule:** an event whose title or text says "online" (any case), or that has no street address or place, is dropped.
- **No real estate:** auctions of a house or land are dropped, by the site's own marker (Downs' Real Estate category, Corbett's Real Estate card type) or "real estate" in the title. Only live auctions of goods and estate sales stay, unless the entry sets `keepRealEstate` (below).
- **City filter:** only the cities the site already covers are kept (`Resolve-WkCity`, so Mountain Home stays and the mountain towns become Valley County).
- **Minimal data:** only title, company (as the venue), city, start and end, and the link to the event on the company's site. No address, photos, description, contact details, or price. The link is the company's own event page, whose slug can contain the street. A real estate auction kept with `keepRealEstate` is the exception: its title is the property's street address, which is where the auction is held.

The two estate sale modes read a platform's city pages, listed in the entry's `pages`, and only with the platform's written permission (record it in the entry's notes). `estatesales-net` reads the sales in each page's server-rendered state, from the first day's start to the last day's end, and keeps estate sales, moving sales, and business closings. `estatesales-org` reads each sale card's one time: "Sale starts" becomes a timed start, and "Sale ends" (a sale already open) an all-day event on its last day. Both drop online auctions and read a sale near several cities once. Markdown emphasis is removed from titles, and so is any part of a title with a price ("Moving Sale - Everything $1 Each!" becomes "Moving Sale"). `ingestion/scripts/adapters/sales.ps1` has the details.

`keepRealEstate: true` keeps real estate auctions for one entry. Use it only for a company whose real estate auctions are live and held at the property: Downs Auction, since 2026-11-10 (its event pages say "sold at live Absolute Auction", with the property as the location).

Dates without a year (Corbett, On The Water) are read as their next occurrence: this year, unless that is more than six months gone. `Invoke-Ingest.ps1 -Verbose` prints what each rule dropped. `venue`, `venueKey`, and `city` are fallbacks only.

### tribe

| Field | Required | Notes |
| --- | --- | --- |
| `fixedVenue` | no | `true` uses the entry's venue for every event. Use it when a site lists rooms or buildings as venues, like Expo Idaho |
| `excludeTitlePattern` | no | Regex. Matching titles are skipped, such as the Idaho Wine Commission's weekly happy hours |
| `localTimeAsUtc` | no | `true` for a site set to UTC+0 (as Donnelly Library is), whose `utc_start_date` is really local wall-clock time. Reads `start_date` as local instead |

`url` is the REST events endpoint, ending in `/wp-json/tribe/events/v1/events`. The site's event categories feed tag matching.

### eventastic

For WordPress sites running the Eventastic plugin by Madden Media (Visit McCall; Visit Nampa uses it too). `url` is the site's events page. The calendar on that page fills itself by posting `action=get_events_date_ordered` with `start_date` and `end_date` to `/wp-admin/admin-ajax.php`; the adapter checks robots.txt for that path and makes the same request once, for today through the next 365 days. A weekly event lists its dates in `pattern_dates`, and each one becomes its own event; any other event runs from `start_date` to `end_date`. Times are like "5:30 pm"; an event without one is all-day. The venue is the event's venue term, or the entry's venue when it has none, and `meta.city` sets the city when it is a known one. `excludeTitlePattern` (regex) skips matching titles. The `?ical=1` trick for The Events Calendar does not work on these sites: it returns the HTML page.

### ticketmaster

| Field | Required | Notes |
| --- | --- | --- |
| `venueId` | one of these | Discovery API venue id. Reads one venue, and uses the entry's venue |
| `latlong`, `radius` | one of these | Center as `lat,lon`, and radius in miles. Reads an area, and uses each event's venue |
| `excludeVenueIds` | no | Venues another source covers |
| `excludeSegments` | no | Whole segments to skip, such as `Sports` |
| `excludeTitlePattern` | no | Regex. Matching titles are skipped, for listings that aren't events and games a team feed covers |

`url` is `https://app.ticketmaster.com/discovery/v2/events.json`. Requires the `TICKETMASTER_KEY` environment variable. Category comes from the Ticketmaster segment, and the entry's `category` applies when the segment has no mapping. Segment and genre names also feed tag matching. The API stops at 1,000 results for one search.

### eventbrite

| Field | Required | Notes |
| --- | --- | --- |
| `organizationIds` | one of these | Organizations to read |
| `venueIds` | one of these | Venues to read |

`url` is `https://www.eventbriteapi.com/v3`. Requires the `EVENTBRITE_TOKEN` environment variable. Online and cancelled events are skipped. Disabled: built from the documented response and never run live.

### eventbrite-search

`url` is an Eventbrite browse page, such as `https://www.eventbrite.com/d/id--emmett/events/`. No key is needed. Events come from the page's `window.__SERVER_DATA__` JSON (`buckets[].events[]`), with start and end in the event's own zone. Online events, cancelled events, and events with no address or an address outside the city's state are skipped. A "near Emmett" page covers the wider valley, so venue and city come from each event. The listing has no prices, so each kept event's page is read once a run for its schema.org offers, which set the cost tier; a lowest price of 0 there means free. Requests follow robots.txt and are at least 1 second apart. To add another town, add an entry with that town's browse page.

### seatgeek

| Field | Required | Notes |
| --- | --- | --- |
| `latlong`, `radius` | yes | Center as `lat,lon`, and radius in miles |

`url` is `https://api.seatgeek.com/2/events`. Requires the `SEATGEEK_CLIENT_ID` environment variable. Only venues in the city's state are kept. The lowest price sets the cost tier; the price itself is not stored. Disabled: built from the documented response and never run live.

### googlecalendar

| Field | Required | Notes |
| --- | --- | --- |
| `calendarId` | yes | The public calendar's id, such as `name@gmail.com` or `...@group.calendar.google.com`. It is in the embed's `src=` |
| `excludeTitles` | no | Titles to skip, matched from the start of the title, ignoring case. Added to the defaults: Library Closed, Library closed-, City Council Meeting, Planning and Zoning Meeting, School Board Meeting, Library Board Meeting |
| `venueAliases` | no | Location text to canonical venue name, so variant spellings become one venue. A location matches on its whole text or any comma-separated part, ignoring case. Naming the entry's `venue` keeps its `venueKey` |
| `excludeTitlePattern` | no | Regex, as for the other adapters |

Reads a public Google Calendar through the Calendar API v3 (`events.list` on `www.googleapis.com`, which has no robots.txt). This is Google's supported way for programs to read a calendar; `calendar.google.com` itself disallows crawling, so its embed and iCal links are never read. `url` is the organization's own calendar page, for people. Requires the `GOOGLE_CALENDAR_API_KEY` environment variable.

It asks for the next 90 days with `singleEvents=true` and `orderBy=startTime`, so Google expands repeating events and applies each instance's changes and exclusions; no RRULE is parsed here. Times are requested in the city's time zone and stored with its offset; all-day events keep their dates, with the API's exclusive end date made inclusive. Cancelled events, and titles starting with "Canceled" or "Cancelled" in any case, are skipped. Descriptions lose their HTML. A blank location uses the entry's `venue` and `city`. Each event links to its Google Calendar page (`htmlLink`), and an event id listed twice at the same start is kept once.

Without the key, or when the API answers 403 or 404 (the calendar is not public, or the id is wrong), only that source fails; the rest of the run goes on. Adding another calendar needs only a new entry.

### songkick

| Field | Required | Notes |
| --- | --- | --- |
| `metroAreaId` | yes | Metro area id. It's the number in a Songkick metro page URL |

`url` is `https://api.songkick.com/api/3.0`. Requires the `SONGKICK_API_KEY` environment variable. Disabled: never run live, and the official docs could not be confirmed, so check the endpoint and field names against a real response before enabling it.

### bandsintown

| Field | Required | Notes |
| --- | --- | --- |
| `artistOrVenue` | yes | Name to look up. The API is keyed by artist |

`url` is `https://rest.bandsintown.com`. Requires the `BANDSINTOWN_APP_ID` environment variable. Only dates in the city's state are kept.

No source runs this adapter yet, and it has never run against the live API. Its test fixture is written by hand from the documented response shape.

### scrape

The last resort, for sites with no API or feed. Check for a feed first: a working feed is always better.

| Field | Required | Notes |
| --- | --- | --- |
| `scrapeMode` | yes | `jsonld`, `cards`, `calendarapp`, `civicplus`, `chambermaster`, `sveltekit`, `iheart`, or `vividseats`, see below |
| `eventLinkPattern` | no | `jsonld`: regex for event links on the list page. Each linked page is read. Without it, the list page itself is read |
| `maxPages` | no | `jsonld`: most event pages to read in one run. Defaults to 40. `civicplus` and `chambermaster`: months to read, starting with this one. Defaults to 3. `vividseats`: list pages of 10 to read. Defaults to 30 |
| `itemPattern` | `cards` | Regex matching one event's HTML block |
| `datePattern` | no | `cards`: regex with named groups `month` and `day`, matched inside a card. Defaults to `month` and `day` spans. Add a `year` group to read the year as given: a numeric date, such as `date=2026-11-14` in a link (The Little Gym), or a month name with the year elsewhere in the card (Fiddlers' Contest) |
| `yearFromTitle` | no | `cards`: `true` takes the year of the dates from a year in the card title, such as "Winter Carnival 2027", instead of guessing it from the month (McCall Winter Carnival). A later date before the first is the next year's |
| `titlePattern` | no | `cards`: regex with a named group `title`. Defaults to the first heading |
| `titlePrefix` | no | `cards`: text put in front of each title that does not already contain it, so "Off Script! Improv Comedy Show" becomes "Recycled Minds: Off Script! Improv Comedy Show" (Recycled Minds) |
| `timePattern` | no | `cards`: regex with named groups `start` and optional `end`, such as `3:00 pm`. Without a match, the event is all-day |
| `localTimeAsUtc` | no | `true` corrects sites that write local time as UTC |
| `fixedVenue` | no | `true` uses the entry's venue for every event |
| `excludeTitlePattern` | no | `jsonld`, `cards`, `civicplus`, `chambermaster`, `sveltekit`, `iheart`, and `vividseats`: regex. Matching titles are skipped, such as meetings and closures |
| `excludeDescriptionPattern` | no | `jsonld`: regex, matched against the description as plain text with WordPress shortcodes such as `[post_title]` removed. Matching events are skipped. Bluebird Social uses it to skip food trucks, whose descriptions are only shortcodes |

`url` is the list page.

- **`jsonld`** reads schema.org `Event` data embedded in the page. This is the preferred mode, because the site publishes it for machines and it survives a redesign.
- **`cards`** reads HTML blocks: dates with no year, a title, a link, and optionally a time. It breaks when the site's markup changes, so use it only when `jsonld` isn't possible. `jump-boise` shows the pattern fields.
- **`calendarapp`** reads the event JSON that City of Boise calendar pages (boiseartsandhistory.org) embed in the `data-config` attribute of `#calendar-app`. It reads the `start` and `end` fields, which are Boise wall-clock time, and skips past events.
- **`civicplus`** reads a CivicPlus city calendar (`Calendar.aspx`, as on staridaho.org and kunacity.id.gov). `url` is the `Calendar.aspx` page. Each month is its own page (`?month=12&year=2026&day=1`), so one run makes `maxPages` requests at the site's crawl delay. It reads each event's title and date line ("November 10, 2026, 6:30 PM - 8:00 PM", "All Day", or a range of dates), and the hidden schema.org microdata for the place, city, and description when it's there. The placeholder place "Event Location" falls back to the entry's venue. CivicPlus sites disallow their iCalendar export and RSS.aspx in robots.txt, which is why this reads the HTML. City calendars are mostly meetings and closures, so set `excludeTitlePattern`.
- **`chambermaster`** reads a ChamberMaster or GrowthZone chamber calendar (as on business.emmettidaho.com). `url` is the `/events/calendar/` page. Later months are `/events/calendar/YYYY-MM-01`. Each month page lists every day's events as links to `/events/details/<slug>-<id>`, and a multi-day event is listed on every day. Titles are filtered with `excludeTitlePattern` and past events are skipped on the list, before anything else is fetched. Each remaining event is read from its iCal file at `/events/ical/<slug>-<id>.ics`, at most 150 a run. The location reads "Name 123 Street City, ID": the name ends at the house number, and a location with no name falls back to the entry's venue. Chamber calendars carry many weekly church services and classes, so set `excludeTitlePattern`.
- **`sveltekit`** reads a SvelteKit chamber site that serves its ChamberMaster calendar as page data (as on staridahochamber.com/events), in one request. The page's `kit.start(...)` call lists `data` for each page node, written as a JavaScript function whose arguments stand in for repeated values; `ConvertFrom-WkJsLiteral` (lib/Scrape.ps1) reads it without running anything. The events node has `events` (Id, Name, Description, StartTime, EndTime, IsAllDay, Slug, in Boise wall-clock time) and `eventDetails` (EventLocation). Each event links to `/events/details/<slug>-<id>`. The venue comes from "(@ Star Library)" in the title, which is then dropped from the title, or "@ Helina Marie's", which stays; otherwise from the location's first line when a street line follows it, else the entry's venue. The city comes from the location, else the entry's city. Set `excludeTitlePattern` for chamber business.
- **`iheart`** reads an iHeart station's calendar (as on kbco.iheart.com/calendar/), in one request. `url` is the station's `/calendar/` page, whose `window.__PRELOADED_STATE__` page data holds every listed event: title, venue name and address, one or more start times (and an end when set; "hide start time" makes an all-day event), and the station's categories (Concerts, Community, Holiday, and so on), which feed tag matching. A station covers a whole metro, so an event is kept only when its address names the city's state and one of its cities or ZIP codes; one with no address, such as a station promotion, is skipped. Each event links to its page on the station site. Use `inferCategory` with `category` as the fallback.
- **`vividseats`** reads a Vivid Seats region page (as on www.vividseats.com/geo/usa/id/boise). Use it only with Vivid Seats' written permission: its terms otherwise forbid reusing listings. `url` is the region page, whose Next.js page data (`script#__NEXT_DATA__`, `initialProductionsData`) holds 10 productions and the page count; later pages are `?page=N`, read 1 second apart, at most `maxPages`. Each production gives the title, start time (the wall-clock time in `localDate`, read in the city's time zone, because some venues are filed in the wrong zone; "time TBD" makes an all-day event, and "date TBD" is skipped), the venue with its address and coordinates, and the performer's category and subcategory (Concerts, Classical, Comedy, Hockey), which feed tag matching. A region is a radius around the city that reaches other towns and states, so an event is kept only when its venue names the city's state and one of its cities or ZIP codes. A trailing " - ID" or " - Boise" is dropped from venue names. Prices are resale prices, so they are not read. Vivid Seats is a resale marketplace that repeats events primary sellers already list, so give it a high `priority` number, so the primary seller's link wins.

Compare scraped times with what the site displays before enabling a source. Modern Events Calendar sites write local time as if it were UTC, which makes every event early by the city's UTC offset. Idaho History, Visit Boise, and Bluebird Social need `localTimeAsUtc`.

The adapter's rules, enforced in code and covered by tests:

- It reads `robots.txt` first, and checks every URL against it. A disallowed URL is never requested.
- If `robots.txt` can't be read, other than a 404, the source fails.
- A 403 or a challenge page fails the source. It never retries around one or changes its identity. A site that refuses us stays out.
- Requests are at least 1 second apart, or the site's `Crawl-delay` if that's longer.
- A `Crawl-delay` over 60 seconds fails the source, so one site can't stall the run. The delay is never ignored.

### cityofboise

Reads `/umbraco/api/events/events`, the JSON API behind cityofboise.org/events, 10 events a page, 1 second apart, starting today. Times are Boise wall-clock time. Events titled "Canceled - ..." are skipped. No extra fields.

### rss

Reads an RSS 2.0 feed that uses the RSS event module (`ev:` namespace), which carbonhouse venue sites publish at `/events/rss`. Items need `ev:startdate`; items without one, like news posts, are skipped. `ev:enddate` gives a multi-day end, and `ev:type` is passed on as a publisher label for classification. Times in the feed are UTC.

| Field | Required | Meaning |
| --- | --- | --- |
| `venuePrefix` | no | Put in front of each item's `ev:location` to make the venue, so "Arena" becomes "Ford Idaho Center Arena" |
| `fixedVenue` | no | `true` uses the entry's venue for every event |
| `excludeTitlePattern` | no | Regex. Matching titles are skipped |

## Finding an ICS feed

1. Look for a "Subscribe" or "Add to calendar" link on the schedule page. A `webcal://` link is the feed: replace `webcal` with `https`.
2. Search the page source for `.ics`. The Idaho Steelheads links are in the schedule page's HTML.
3. Try the URL patterns for common platforms:
   - SIDEARM athletics sites: `/calendar.ashx/calendar.ics`
   - Localist calendars: `/calendar.ics`, which accepts `?event_types[]=<id>`. List the ids at `/api/2/events/filters`
   - The Events Calendar: `/events/?ical=1`, though the REST endpoint below gives more data

Check that the response is `text/calendar` and contains `BEGIN:VEVENT`. Read the site's `robots.txt` before trying a URL pattern.

## Finding a tribe endpoint

Request `/wp-json/tribe/events/v1/events?per_page=1` on the site:

- HTTP 200 with JSON and an `X-TEC-Total` header: it works. Add `start_date=2026-01-01` to see past events, since a seasonal site can report zero upcoming.
- HTTP 404 with `rest_no_route`: WordPress, but not this plugin.
- HTML: the site isn't exposing this API.

Use the host the site redirects to. For example, the Idaho Botanical Garden only works on `www`.

## Looking up a Ticketmaster venue id

```powershell
. ./ingestion/.env.ps1
$url = "https://app.ticketmaster.com/discovery/v2/venues.json?stateCode=ID&keyword=Knitting%20Factory&apikey=$env:TICKETMASTER_KEY"
(Invoke-RestMethod $url)._embedded.venues | Select-Object id, name, @{ n = 'city'; e = { $_.city.name } }, @{ n = 'upcoming'; e = { $_.upcomingEvents._total } }
```

A venue can have several ids. Use the one with upcoming events. A venue with its own source must also be added to `excludeVenueIds` on `ticketmaster-metro`, or its events are fetched twice.

## Ideas and the status lifecycle

Ideas, candidates, and ruled-out sites live in `sources.json` with the running sources, so there is one place to check and nothing to keep in step. A `ruled-out` entry's `reason` says why; don't re-probe those, and never work around a refusal. They need the publisher's permission or a different feed. An `investigating` entry's `notes` say what was tried, so the next probe can try something else.

### Adding an idea

An entry is valid with nothing but a displayName:

```json
{ "displayName": "Egyptian Theatre" }
```

Add it to `sources`, keep the list sorted by `displayName`, and run `../weekend/ingestion/scripts/Test-Sources.ps1` from the city repo. Fill in the rest as you learn it.

### Status lifecycle

| Status | Means | Needs |
| --- | --- | --- |
| `idea` | Someone thought of it. Nothing checked | `displayName` |
| `investigating` | Probed, nothing usable found yet. `notes` say what was tried | `displayName` |
| `feed-found` | A feed, endpoint, or venue id exists | `url` |
| `ready` | Adapter known; waiting on credentials, terms, or a decision | `url`, `adapter` |
| `running` | Ingest reads it every night | `name` and the full configuration |
| `ruled-out` | Don't re-probe | `reason` |
| `awaiting-reply` | We asked the owner for permission or a feed. `contact` says whom | `displayName` |
| `needs-contact` | No working email yet; phone, Facebook, or a directory listing only | `displayName` |
| `declined` | The owner said no. Never ingest; also list it in `doNotIngest` | `displayName` |
| `blocked-by-terms` | The site's terms forbid automated collection | `displayName` |
| `online-only` | Online bidding only, so out of scope for the in-person rule | `displayName` |
| `defunct` | No longer operating | `displayName` |
| `out-of-scope` | Not a local in-person event source (another state, benefit auctioneer, aggregator) | `displayName` |

The Auctions and Estate Sales entries also carry `type` (`auction`, `estate-sale`, or `platform`), `contact`, `lastChecked`, and, on running ones, `optOut`. A running source whose owner was asked for permission keeps `status: running` and records the request in `outreach` (Corbett Auctions).

### Removing a company: doNotIngest

The top-level `doNotIngest` list in `sources.json` names companies and sites never to ingest, such as one that asked to be removed. Each item is matched, ignoring case, against a source's `name`, its `displayName`, or its url's host with or without `www.`. Adding one is the whole edit: every run skips a match (a `-Source` run of one refuses), and its stored events leave the raw file on the next ingest, so the site drops them after refine. Then set its status to `declined`. EstateSales.NET was listed after it declined in writing on 2026-11-09, and was taken off on 2026-11-11 when it gave permission.

To start running an idea, give it a `name` and its adapter's fields, set `status` to `running`, and keep its `notes`: they are the record of how the source was found. To try a configured source without running it nightly, leave it `ready` and run `Invoke-Ingest.ps1 -Source <name> -NoWrite`.

### Validation

`Test-Sources.ps1` checks each entry on its own. It runs at the start of every ingest.

- A problem in a `running` entry, a duplicate `name`, or a file that doesn't parse fails the run, because ingest can't run safely.
- A problem in any other entry, or two displayNames that differ only in case, is a warning. A half-written idea never stops the nightly run.
- Unknown fields are a problem everywhere, so a typo can't silently turn a setting off.

### Platform notes

- Showclix, TicketLeap, and Tix sell tickets for individual organizers, so there is no local list to read. Add an organizer as its own idea instead.
- Squarespace sites: `robots.txt` disallows the `format=ical` and `format=json` URLs, so `scrape` reads event pages instead.
  - Each event's own page carries schema.org `Event` data, so `scrapeMode: jsonld` works with an `eventLinkPattern` for the links on the list page. The list is not always at `/events`: look at the links the list page really has, such as `(?<=href=")/events/[^"?#]+`, `(?<=href=")/calendar/[^"?#]+`, or dated ones like `(?<=href=")/calendar/\d{4}/\d+/\d+/[^"?#]+`.
  - Page titles read "Event Name - Site Name". The reader trims that ending only when it equals the entry's `displayName` (case ignored), so set `displayName` to the site's own name as its titles spell it. A site whose titles end some other way, such as "| Name | City", or whose event pages all carry the site name as the event name, can't be used.
  - One run reads at most `maxPages` event pages (40 by default). Raise it for a busy venue.
  - A site that draws its calendar with a script (a "calendar block") has no event links on the list page, so there is nothing to follow.
  - Squarespace answers 429 when several of its sites are read at once from one address. Dry-run these sources one at a time.
- ChamberMaster and GrowthZone calendars on a chamber's own domain can usually be read. Those on `business.` or `members.` hosts often answer 403, which ends the attempt.
- BiblioCommons library calendars set a `Crawl-delay` of 120 seconds, over the limit, so they can't be read. Eleyo (community education) calendars have no reader.
- LibCal library calendars (`<name>.libcal.com`, or a custom host such as events.griver.org) have an iCal feed the `ics` adapter reads: `/ical_subscribe.php?src=p&cid=<id>`, where the id is `baseCalendarId` in the `/calendar` page's script. The branch ids in the page's filter list answer "invalid calendar id"; some systems instead keep one calendar per branch, so check that the base feed lists the branches.
  - A county system's feed covers every branch and gives `LOCATION` as "room, branch". Add one entry per branch on the same url, with a `locationFilter` on the branch name, `fixedVenue`, and the branch's city. The `ics` adapter fetches a url once per run and reuses it, so the branches cost one request.
  - The feed holds at most 500 events, about a month back and six to eight weeks ahead for a large system.
- Joomla sites with DPCalendar (the page loads `com_dpcalendar` styles) offer an iCal feed per calendar: `index.php?option=com_dpcalendar&task=ical.download&id=<n>`, linked next to each calendar name. Repeating events use `RRULE`, which the `ics` adapter does not expand.
- Eventbrite browse pages (`/d/<st>--<city>/`) no longer carry `buckets[].events[]` in `window.__SERVER_DATA__`; their events are in a schema.org `ItemList` with dates but no times, so `eventbrite-search` finds nothing until it is updated.
- City government sites: CivicPlus (`Calendar.aspx`) is read by `scrapeMode: civicplus`. Granicus OpenCities, Revize, Vision, and most Drupal city calendars offer no feed or event data. Several CivicPlus cities answer 403 even for `robots.txt`, which ends the attempt; an old `ci.<town>.<st>.us` domain often redirects to a new `.gov` one over plain http, so read the new domain's `robots.txt` directly.
- Meetup: a group's iCal feed sometimes answers 403 or 404 while the group page loads. That ends the attempt for that group.
  - To find groups, search the web limited to meetup.com by topic and suburb, then read each candidate's `/<slug>/events/ical/` once to see whether it answers and lists upcoming events. Meetup's own `/find/?location=` search is disallowed in robots.txt, and its city pages list only about 30 groups.
- LiveWhale calendars (many colleges, such as events.tc.umn.edu and events.macalester.edu; the page loads `/live/resource/` styles) have an iCal feed at `/live/ical/events`, which the `ics` adapter reads. Narrow it in the path: `/live/ical/events/exclude_category/Exhibition/exclude_category/Student%20Life` drops whole categories. Without that, an exhibition is listed once for every day it is open. College feeds are mostly internal, so pair the url with a keep-only `excludeTitlePattern`.
- Barnes & Noble store calendars use the `cards` pattern of WeekendBoise's `barnes-noble-boise` with the store id swapped. The store locator guesses the location from the requester's IP; `https://stores.barnesandnoble.com/stores?searchText=<City>%2C%20<ST>` lists the stores near a city with their ids.
