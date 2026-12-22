# Slotmill game specifications and RTP variants

This independent snapshot from [Slotmill Demo](https://slotmill.app/data-report/) covers 63 games released between 2020 and 2026. It records the available return-to-player (RTP) variants from the studio's published specifications. The snapshot date is 18 December 2026.

## Files

- [CSV](slotmill-rtp.csv) contains one row per game. Join on the stable slug or game ID. Preserve release dates as text because some sources give a month without a day.
- [JSON](slotmill-games.json) includes all variants, language lists, product sheet links and the source for each game. Missing values are left empty or null.
- [BibTeX](slotmill-games.bib) and [RIS](slotmill-games.ris) provide reference metadata.

Values such as 96.04% represent percentages. The numerical primaryRtp field in JSON is the highest published variant, expressed in percentage points. It does not establish the setting at any operator. maxWinNum is a multiplier of the stake. Volatility labels follow the publisher's descriptions.

## Reproduce the figures

Use the CSV to count games by release year, then compare the number of rows with a second RTP variant. To calculate the mean of the highest published variants, take the arithmetic mean of the non-null primaryRtp fields. The results describe a catalog, without any weighting by number of players or wagers.

See [methodology](https://slotmill.app/methodology/), [checking a specific game version](https://slotmill.app/rtp-check-guide/) and [corrections](https://slotmill.app/contact/). Refer to the linked [Slotmill catalog](https://slotmill.com/games/) for published product specifications.

## Attribution

Slotmill Demo (2026). *Slotmill game specifications and RTP variants*. https://slotmill.app/data-report/

The compilation is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit Slotmill Demo, link to the license and identify changes. Referenced third-party documents, images, games and marks remain with their respective owners.
