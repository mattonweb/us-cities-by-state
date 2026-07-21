# US Cities by State

Every U.S. city, town, and village as a free CSV — split by state. 48,490 places compiled from
U.S. Census Bureau data and keyed on FIPS.

Maintained by **[US City List](https://uscitylist.com/lists/cities)**.

## Coverage

48,490 places across all 50 states, the District of Columbia, and Puerto Rico. One CSV per state
in [`data/by-state`](data/by-state), plus a combined [`data/us-cities.csv`](data/us-cities.csv).

## What's in each file

Every file is UTF-8 CSV with a header row and these columns:

| Column | Type | Description |
|---|---|---|
| `fips_place_code` | text | Place GEOID (state + place FIPS). The join key. |
| `name` | text | Place name. |
| `name_ascii` | text | ASCII-only version of the name (diacritics removed). |
| `state_code` | text | USPS two-letter code. |
| `state_name` | text | Full state or territory name. |
| `type` | text | Place type (city, town, village, CDP, and similar Census classifications). |
| `incorporated` | boolean | `TRUE` for incorporated municipalities; `FALSE` for CDPs, townships, etc. |
| `county_fips` | text | County FIPS code. |
| `county_name` | text | County name. |

## Attribution

This dataset is licensed under [CC BY 4.0](LICENSE.md). Use it freely, but attribution is
required — credit the source with a link:

> Data from [US City List](https://uscitylist.com/)

## Using it

UTF-8 CSV. Opens in Excel, Google Sheets, pandas, or any database. Join to other datasets on
`fips_place_code` (or `name` + `state_code` as a fallback).

## Files by state

| State | File |
|---|---|
| Alabama | [us-cities-al.csv](data/by-state/us-cities-al.csv) |
| Alaska | [us-cities-ak.csv](data/by-state/us-cities-ak.csv) |
| Arizona | [us-cities-az.csv](data/by-state/us-cities-az.csv) |
| Arkansas | [us-cities-ar.csv](data/by-state/us-cities-ar.csv) |
| California | [us-cities-ca.csv](data/by-state/us-cities-ca.csv) |
| Colorado | [us-cities-co.csv](data/by-state/us-cities-co.csv) |
| Connecticut | [us-cities-ct.csv](data/by-state/us-cities-ct.csv) |
| Delaware | [us-cities-de.csv](data/by-state/us-cities-de.csv) |
| District of Columbia | [us-cities-dc.csv](data/by-state/us-cities-dc.csv) |
| Florida | [us-cities-fl.csv](data/by-state/us-cities-fl.csv) |
| Georgia | [us-cities-ga.csv](data/by-state/us-cities-ga.csv) |
| Hawaii | [us-cities-hi.csv](data/by-state/us-cities-hi.csv) |
| Idaho | [us-cities-id.csv](data/by-state/us-cities-id.csv) |
| Illinois | [us-cities-il.csv](data/by-state/us-cities-il.csv) |
| Indiana | [us-cities-in.csv](data/by-state/us-cities-in.csv) |
| Iowa | [us-cities-ia.csv](data/by-state/us-cities-ia.csv) |
| Kansas | [us-cities-ks.csv](data/by-state/us-cities-ks.csv) |
| Kentucky | [us-cities-ky.csv](data/by-state/us-cities-ky.csv) |
| Louisiana | [us-cities-la.csv](data/by-state/us-cities-la.csv) |
| Maine | [us-cities-me.csv](data/by-state/us-cities-me.csv) |
| Maryland | [us-cities-md.csv](data/by-state/us-cities-md.csv) |
| Massachusetts | [us-cities-ma.csv](data/by-state/us-cities-ma.csv) |
| Michigan | [us-cities-mi.csv](data/by-state/us-cities-mi.csv) |
| Minnesota | [us-cities-mn.csv](data/by-state/us-cities-mn.csv) |
| Mississippi | [us-cities-ms.csv](data/by-state/us-cities-ms.csv) |
| Missouri | [us-cities-mo.csv](data/by-state/us-cities-mo.csv) |
| Montana | [us-cities-mt.csv](data/by-state/us-cities-mt.csv) |
| Nebraska | [us-cities-ne.csv](data/by-state/us-cities-ne.csv) |
| Nevada | [us-cities-nv.csv](data/by-state/us-cities-nv.csv) |
| New Hampshire | [us-cities-nh.csv](data/by-state/us-cities-nh.csv) |
| New Jersey | [us-cities-nj.csv](data/by-state/us-cities-nj.csv) |
| New Mexico | [us-cities-nm.csv](data/by-state/us-cities-nm.csv) |
| New York | [us-cities-ny.csv](data/by-state/us-cities-ny.csv) |
| North Carolina | [us-cities-nc.csv](data/by-state/us-cities-nc.csv) |
| North Dakota | [us-cities-nd.csv](data/by-state/us-cities-nd.csv) |
| Ohio | [us-cities-oh.csv](data/by-state/us-cities-oh.csv) |
| Oklahoma | [us-cities-ok.csv](data/by-state/us-cities-ok.csv) |
| Oregon | [us-cities-or.csv](data/by-state/us-cities-or.csv) |
| Pennsylvania | [us-cities-pa.csv](data/by-state/us-cities-pa.csv) |
| Puerto Rico | [us-cities-pr.csv](data/by-state/us-cities-pr.csv) |
| Rhode Island | [us-cities-ri.csv](data/by-state/us-cities-ri.csv) |
| South Carolina | [us-cities-sc.csv](data/by-state/us-cities-sc.csv) |
| South Dakota | [us-cities-sd.csv](data/by-state/us-cities-sd.csv) |
| Tennessee | [us-cities-tn.csv](data/by-state/us-cities-tn.csv) |
| Texas | [us-cities-tx.csv](data/by-state/us-cities-tx.csv) |
| Utah | [us-cities-ut.csv](data/by-state/us-cities-ut.csv) |
| Vermont | [us-cities-vt.csv](data/by-state/us-cities-vt.csv) |
| Virginia | [us-cities-va.csv](data/by-state/us-cities-va.csv) |
| Washington | [us-cities-wa.csv](data/by-state/us-cities-wa.csv) |
| West Virginia | [us-cities-wv.csv](data/by-state/us-cities-wv.csv) |
| Wisconsin | [us-cities-wi.csv](data/by-state/us-cities-wi.csv) |
| Wyoming | [us-cities-wy.csv](data/by-state/us-cities-wy.csv) |

## More data

This is the free identification-only list. Expanded editions with additional fields and tiers —
including coordinates and demographics — are available at
[US City List](https://uscitylist.com/lists/cities).

## License

Released under [CC BY 4.0](LICENSE.md). In plain terms: you're free to use, share, and adapt this
data — including commercially — as long as you credit US City List with a link (see
[Attribution](#attribution) above). This is a summary, not a substitute; the full and authoritative
terms are in [LICENSE.md](LICENSE.md).

## Source

Compiled from U.S. Census Bureau data.
