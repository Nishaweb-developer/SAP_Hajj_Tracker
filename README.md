# Hajj and Umrah Service Tracker

A SAP RAP application for managing Hajj and Umrah service bookings on the SAP BTP ABAP Environment, with a Fiori Elements UI.

> **Synthetic data only.** All names, dates, passport references and bookings in this repository are invented for testing. No real personal data is included.

## Status

| Area | Status |
|---|---|
| Data model design | Complete |
| UI design (booking object page) | Complete |
| Database tables (9) | Created and active in ABAP Development Tools |
| CDS views and behavior definitions | Next |
| Fiori service and preview | Not started |
| AI-assisted complaint triage | Planned, mocked first |

## What it does

- Tracks umrah and hajj bookings for family groups and separate travellers
- Copies each package's journey steps into the booking when it's created
- Assigns verified providers (hotels, transport, guides) to each journey step
- Flags missing passports and unverified documents
- Records guest complaints, optionally linked to one traveller
- Shows a complaint sentiment summary for each booking

## Packages

| Package | Type | Duration | Notes |
|---|---|---|---|
| Umrah Standard | Umrah | 10 days | Standard steps |
| Umrah Premium | Umrah | 14 days | Adds meals and a longer stay |
| Hajj Standard | Hajj | 18 days | Includes Mina and Arafat |
| Hajj Premium | Hajj | 22 days | Adds meals and a longer stay |

Prices are placeholder test values and are not included here.

## Data model

## Database tables

![Tables in ZHAJJ_TRACKER](screenshots/tables_view.png)

![Data model](docs/images/hajj_umrah_data_model_relationships.png)

Catalogue tables (package, package feature, package step) define each package once. Bookings copy the steps, so later changes to a package don't affect existing bookings.

| Table | Purpose |
|---|---|
| `zhajj_package` | Package catalogue, fixed price and duration |
| `zhajj_pkg_step` | Step template for each package |
| `zhajj_pkg_feat` | Premium extras for each package |
| `zhajj_provider` | Shared service providers |
| `zhajj_booking` | Booking header |
| `zhajj_traveller` | Travellers, with a self-link to the family head |
| `zhajj_bk_step` | Journey steps copied into each booking |
| `zhajj_complaint` | Guest complaints, optional traveller link |
| `zhajj_document` | Traveller documents, used for the passport alert |

The table source files are in `src/tables/`.

## Business rules (to be implemented in the behavior definition)

- A dependent's head traveller must be in the same booking. Separate travellers have no head.
- A complaint's traveller, if set, must belong to the same booking.
- Deleting a booking removes its travellers, steps, complaints and documents.
- Deleting a traveller clears the complaint link but keeps the complaint.
- Traveller count, end date and planned step dates are calculated, not typed in.

## Booking UI

![Booking object page](docs/images/Booking_object_page.png)

The design follows the SAP Fiori object page layout, with a journey timeline, provider table, complaint sentiment meter and an attention panel.

## RAP features planned

Draft handling, compositions with cascade delete, determinations, validations, feature control, actions, virtual elements, value helps, multi-language text tables, OData V4 service, and business events.

## Sample data and tests

- `data/Hajj_Umrah_Sample_Data.xlsx` contains sample packages, bookings, travellers, steps, complaints and documents, with formulas for traveller count and end date.
- The `TestCases` sheet lists twelve checks, including the family and separate-travel rules, the missing-passport alert, and cascade delete.

## AI-assisted complaint triage (planned)

A "Suggest category" action will propose a complaint category and severity from the complaint text. A staff member always confirms or changes the suggestion before it's saved. The first version will return fixed sample results. A real model call will replace it once an endpoint is available in my own account.

## Setup

1. Create the package `ZHAJJ_TRACKER` in ABAP Development Tools (Eclipse), connected to your BTP ABAP Environment.
2. Create the tables from `src/tables/`.
3. Create the CDS views, behavior definitions and service definition (source to be added under `src/`).
4. Load the sample data from the workbook.
5. Preview the service in Fiori Launchpad.

## Author

Sharfunisa Shajahan, SAP ABAP Developer
