# OMEGA LIGHT OSRAM automotive bulbs catalogue (find the right bulb by type, code, barcode or position)

Каталог на автомобилните крушки и аксесоари OSRAM за официалния дистрибутор в България, с търсене по тип, код и баркод.

OMEGA LIGHT is the official distributor of OSRAM and LEDVANCE in Bulgaria. This is its third catalogue built by us: 560 OSRAM automotive bulbs and accessories for service centres, auto parts shops and drivers, searchable by bulb type, OSRAM code or barcode, with a "Which bulb do I need?" selector by position on the car and a quick list-based enquiry. It went live at osram-auto.bg 19 days after the proposal was accepted.

**Live:** https://osram-auto.bg · **Case study:** https://saitami.bg/en/omega-light-osram-car-bulbs-catalog

![Home page: search by type, code or barcode, quick type buttons and selection by position on the car](screenshots/home.webp)

## What it does for the client

- **Search the way buyers actually search.** People arrive with a bulb type (H7, W5W), the OSRAM code from the box (64210) or a barcode. The search understands all three, including just the last six digits of the barcode.
- **Help for those who do not know the type.** "Which bulb do I need?" lets the buyer choose front, rear or interior and shows on a car image which types are most commonly used there.
- **Data from OSRAM, prices from OMEGA LIGHT.** OSRAM's table (around 5 900 products, 275 columns) is linked to OMEGA LIGHT's price list by barcode (EAN). The table gives type, base, voltage, wattage, images and documents; the price list gives the price and the decision what to sell. Of 568 products in the price list, 560 were found in OSRAM's table and are live, each with a Bulgarian description.
- **Bulk enquiries in one paste.** Workshops and shops paste a list from a spreadsheet or email; each line is recognised by barcode, code or name, and unrecognised lines are shown separately. No registration needed; the enquiry reaches the OMEGA LIGHT team by email.
- **Fast because it is the third one.** The Bulgarian administration, email code login, enquiries and business price levels come from OMEGA LIGHT's MEAN WELL (meanwell.bg) and decorative lamp (led-decor.bg) catalogues, and each of the three sites links to the other two.

## Key features

- 560 OSRAM automotive bulbs and accessories
- 14 categories, 58 series and 68 type-based pages (for example "H7 Bulbs" with halogen, LED and accessories for the same type)
- Search by type, OSRAM code, full barcode or its last 6 digits
- "Which bulb do I need?" selection by position on the vehicle
- OSRAM product table linked to the client's price list by barcode
- Bulgarian description for every product
- Quick list-based enquiry from a spreadsheet or email
- Prices in euro including VAT, price levels for business customers after login
- Enquiry without registration, with email notification
- Bulgarian-language administration with code-based login; sitemap and structured data with price for every product

## Architecture

```mermaid
flowchart LR
  buyer["Buyer browser"] --> web["Next.js catalogue"]
  web --> cms["Payload CMS"]
  admin["Bulgarian admin panel"] --> cms
  cms --> db[("PostgreSQL")]
  osram["OSRAM product table"] -- "linked by EAN" --> imp["Product import"]
  prices["Client price list"] --> imp
  imp --> cms
  web -- "enquiries" --> mail["Email to the sales team"]
  web --> seo["Sitemap and structured data"]
```

## Stack

Next.js 16, React 19, TypeScript · Payload CMS 3 · PostgreSQL

## Screenshots

![Which bulb do I need: selection by position on the car](screenshots/bulb-finder-by-position.webp)
"Which bulb do I need?": choose front, rear or interior and see which types are used there.

![The H7 Bulbs page with 49 products](screenshots/type-page-h7.webp)
The "H7 Bulbs" page: 49 products, halogen and LED bulbs plus accessories for the same type.

![NIGHT BREAKER LASER H7 product page](screenshots/product-page.webp)
Product page: OSRAM code, barcode, type, base and price in euro including VAT.

![Search by the last six digits of the barcode](screenshots/barcode-search.webp)
Search with only the last six digits of the barcode: 991392 finds NIGHT BREAKER LASER H7.

![Quick enquiry by list](screenshots/quick-list-enquiry.webp)
Quick enquiry: each line is a barcode, code or name with a quantity; recognised lines go into the enquiry with one click.

## About

Built and run by [Saitami.bg](https://saitami.bg), custom software from Sofia, Bulgaria. The source code is the client's property and lives in a private repository; this page shows the product.

More of our work: [saitami.bg/en/portfolio](https://saitami.bg/en/portfolio)
