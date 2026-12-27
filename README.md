# Slotmill game specifications and RTP variants

This snapshot comes from [Slotmill Demo](https://slotmill.app/), an independent guide to Slotmill games. Slotmill Demo is not the game studio. The studio's own website is [slotmill.com](https://slotmill.com/). The guide contains affiliate links to Rainbet; this repository contains none.

The data covers 63 games released between 2020 and 2026 and records the return-to-player (RTP) figures in the studio's published specifications. The snapshot date is 26 December 2026. One value was corrected on 27 December 2026.

## Files

- [CSV](slotmill-rtp.csv) contains one row per game. Join on the stable slug or game ID. Preserve release dates as text because some sources give a month without a day.
- [JSON](slotmill-games.json) adds language lists, product sheet links and the source for each game. Missing values are left empty or null.
- [BibTeX](slotmill-games.bib) and [RIS](slotmill-games.ris) provide reference metadata.

## RTP fields

| `rtp_type` | Meaning | Games |
| --- | --- | --- |
| `dual` | Two published versions, in `rtp_variant_1` and `rtp_variant_2` | 39 |
| `single` | One published value, in `rtp_variant_1` | 23 |
| `range` | A published range from `rtp_min` to `rtp_max`, with no separate versions (Three Samurai) | 1 |

RTP values are numbers in percentage points, so 96.04 means 96.04%. `primaryRtp` in the JSON is the highest published value. It does not show which version an operator runs. `bet_min` and `bet_max` are the published stake limits. `max_win_num` is a multiple of the stake. Volatility labels follow the publisher's descriptions.

## Correction on 27 December 2026

- Wild Bison Stampede has 20 paylines, not 40. The game rules and the product sheet text both say 20. The earlier value came from the specification field on the studio's website, which says 40. No other value changed.

## Changes on 26 December 2026

- New CSV columns: `rtp_type`, `rtp_min`, `rtp_max`, `bet_min` and `bet_max`. The last two replace `bet_range`.
- RTP columns no longer contain a percent sign.
- New JSON fields: `rtpType`, `rtpRange`, `betMin` and `betMax`. Three Samurai is now a range and has no entries in `rtpVariants`.

## Reproduce the figures

Count games by release year from the CSV, then count the rows whose `rtp_type` is `dual`. To calculate the mean of the highest published values, take the arithmetic mean of the non-null `primaryRtp` fields. The results describe a catalog, without any weighting by number of players or wagers.

See [methodology](https://slotmill.app/methodology/), [checking a specific game version](https://slotmill.app/rtp-check-guide/) and [corrections](https://slotmill.app/contact/). Refer to the [Slotmill catalog](https://slotmill.com/games/) for the published product specifications.

## Attribution

Slotmill Demo (2026). *Slotmill game specifications and RTP variants*. https://slotmill.app/data-report/

The compilation is published under [CC BY 4.0](LICENSE). Credit Slotmill Demo, link to the license and identify changes. Referenced third-party documents, images, games and marks remain with their respective owners.
