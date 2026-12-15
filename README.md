# College-Town Home Sales Dashboard

## What this site is for

This site is intended to help users get a feel for the average price of housing in certain college towns based on the data. By filtering the options by location, users can easily get a feel for how housing is priced there, and can make decisions on their own budgets. This can involve checking whether a prospective building is far above the average, or if a location is within a user's price range.

## Live site

[onyxcosmium.github.io/campustown-home-sames-site/](https://onyxcosmium.github.io/campustown-home-sales-site/)

## Data notes

The site shows the median `sale_price` by `city` and `state`. It includes 35,371 of the
35,442 source rows: 40 sales below $10,000 and 31 sales above $5,000,000 are excluded because
the data description identifies those prices as impossible outliers. Prices are otherwise used
as reported; the median is calculated from the remaining sale prices, with no averaging or
estimated values.

Each source row is identified by `listing_id`, not `address_street`. Street addresses are not
unique, so the site does not deduplicate by address and does not collapse repeated addresses.
The Explore section calculates Days on Market as `contract_date - list_date`; rows missing either
valid date are excluded, not treated as zero. Q1 through Q6 remain static full-dataset results and
are not affected by the Explore map filter. We do not rely on `home_type`, which the data
description documents as unreliable.

Explore calculates median price per square foot from each valid-price sale's ratio of
`sale_price / living_area_sqft`, excluding missing or non-positive living areas (including the
documented zero-area rows). `lot_size_sqft`, `baths`, `tax_annual_amount`, and
`tax_assessed_value` are not used by this metric; the documented extreme lot, bathroom, and tax
values do not affect it.

## Tools we used

This website was built with assistance from GitHub Copilot.

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.
