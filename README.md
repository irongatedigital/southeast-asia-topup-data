# Southeast Asia Prepaid and Game Top-Up Data

Which mobile operators can be topped up in Southeast Asia and Bangladesh, in what amounts, and which mobile games lead in each country. Two small CSV files, maintained by Irongate Digital Solutions Limited (IDSL), a Hong Kong B2B supplier of mobile top-up, game top-up, gift cards and travel eSIM.

**Last updated:** 27 December 2026

## Who uses this data

Businesses that sell mobile top-up and bill payment to migrant workers, for example remittance apps, e-wallets and telcos. Indonesian and Filipino workers in Hong Kong, Taiwan, Malaysia, Singapore, Saudi Arabia, the UAE, South Korea and Japan often pay for mobile credit, electricity and bills for family at home.

IDSL supplies these products to registered businesses through one B2B API, settled in USD or USDT:

- **Indonesia:** mobile credit (pulsa), data packages, PLN electricity tokens, PLN postpaid, BPJS, PDAM water, PGN gas, internet and TV bills, and e-wallet top-up. See [Top-up and bill payment API for Indonesian migrant workers](https://irongatedigital.com/indonesian-migrant-workers-top-up-bill-payment-api).
- **Philippines:** eload, data, Meralco prepaid electricity, Cignal TV, and GCash and Maya vouchers. See [Eload, bills and e-wallet API for OFWs](https://irongatedigital.com/filipino-ofw-load-bills-e-wallet-api).

Rewards, survey and gift card platforms with users in Indonesia use the same API for e-wallet top-up, airtime, rupiah gift cards, and Indomaret, Alfamart and MAP shopping vouchers. See [Gift Card API](https://irongatedigital.com/gift-card-api).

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
