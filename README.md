# Southeast Asia Prepaid and Game Top-Up Data

Which mobile operators can be topped up in Southeast Asia and Bangladesh, in what amounts, and which mobile games lead in each country. Two small CSV files, maintained by Irongate Digital Solutions Limited (IDSL), a Hong Kong B2B supplier of mobile top-up, game top-up, gift cards and travel eSIM.

**Last updated:** 27 December 2026

## Files

### `data/operators.csv`

Mobile operator brands in Indonesia, Malaysia, the Philippines, Singapore, Thailand, Vietnam and Bangladesh.

| Column | Meaning |
|---|---|
| `country` | Country of the operator |
| `operator_brand` | Brand name the customer sees |
| `airtime` | `yes` if IDSL supplies plain airtime for this brand |
| `data_or_bundles` | `yes` if IDSL supplies data packages or bundles for this brand |
| `airtime_min`, `airtime_max` | Smallest and largest airtime amount, in local currency |
| `currency` | Currency of the airtime amounts (ISO 4217) |
| `more_info` | Country page with more detail |

This file describes the IDSL catalogue. It is not a list of every operator or amount in each country, and it contains no prices.

### `data/games_by_country.csv`

Leading mobile games in six Southeast Asian countries, from published third-party charts. The `measure`, `period` and `source` columns say what each rank means.

- **Indonesia, Philippines, Thailand, Vietnam:** app store revenue in Q1 2025, as published by Sensor Tower.
- **Malaysia, Singapore:** Google Play top-grossing chart on 23 December 2026, as shown by Similarweb. This is a one-day snapshot.

The two measures are different, so do not compare ranks across them. App store figures also exclude direct top-up, vouchers and web shops. There is no public game revenue ranking for Bangladesh.

## Sources

- IDSL product catalogue: https://irongatedigital.com/product-catalogue
- Sensor Tower, Southeast Asia Mobile Game Market Insights 2025: https://investgame.net/wp-content/uploads/2025/06/2025_Southeast_Asia_Mobile_Game_Insights.pdf
- Similarweb, Google Play top-grossing games: https://www.similarweb.com/top-apps/google/malaysia/games/top-grossing/ and https://www.similarweb.com/top-apps/google/singapore/games/top-grossing/

## Related reports

- [Southeast Asia Game Top-Up Index Q4 2026](https://irongatedigital.com/southeast-asia-game-top-up-index-q4-2026)
- [Southeast Asia Prepaid and Digital Goods Market Report 2026](https://irongatedigital.com/southeast-asia-prepaid-market-report-2026)
- [Mobile top-up coverage by country](https://irongatedigital.com/southeast-asia-mobile-top-up-coverage)

## Licence and citation

`operators.csv` and this text may be reused with credit under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The rankings in `games_by_country.csv` belong to their original publishers; please cite them directly.

Suggested citation:

> Irongate Digital Solutions Limited (IDSL), Southeast Asia Prepaid and Game Top-Up Data, December 2026, https://irongatedigital.com

## Contact

Corrections are welcome as an issue in this repository. For business enquiries: contact@irongatedigital.com. IDSL supplies registered businesses only and does not sell to consumers.
