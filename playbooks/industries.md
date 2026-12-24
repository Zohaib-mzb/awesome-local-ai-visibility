# Industry Playbooks

The basics in the [checklist](../checklist.md) apply to every business. This page lists what to add on top for specific industries, including the Schema.org type to use.

## Contents

- [Restaurants and Cafes](#restaurants-and-cafes)
- [Home Services](#home-services)
- [Dental and Medical Clinics](#dental-and-medical-clinics)
- [Salons, Spas and Pet Care](#salons-spas-and-pet-care)
- [Auto Repair](#auto-repair)
- [Logistics, Courier and 3PL](#logistics-courier-and-3pl)
- [Lawyers, Accountants and Agencies](#lawyers-accountants-and-agencies)

## Restaurants and Cafes

**Schema type:** `Restaurant`, `CafeOrCoffeeShop`, `Bakery`

- Publish the menu as HTML text with prices, not only as a PDF or photo.
- Use the `servesCuisine`, `hasMenu` and `acceptsReservations` properties.
- Spell out dietary options (vegan, halal, gluten-free) on the menu page and in your Business Profile attributes. People ask assistants for these constantly.
- Keep reservation and ordering links working in Google, Apple Maps and on your site.
- Photos of real dishes, refreshed every season.

## Home Services

Plumbers, electricians, HVAC, roofers, cleaners, movers and landscapers.

**Schema type:** `Plumber`, `Electrician`, `HVACBusiness`, `RoofingContractor`, `HousePainter`, `MovingCompany`, `HomeAndConstructionBusiness`

- One page per service and, if you serve several cities, a genuinely useful page per main city. No copy-paste city pages.
- State emergency availability and typical response time in plain text.
- Give price ranges or a call-out fee. Assistants prefer businesses that answer "how much".
- Show licence numbers, insurance and warranties.
- If you hide your address on Google, mark the service area with `areaServed` instead.
- Home repair is one of the categories Ask Maps can now find appointments for and call about. Online booking and a phone that gets answered both matter.

## Dental and Medical Clinics

**Schema type:** `Dentist`, `MedicalClinic`, `Physician`, `Optician`

- List every practitioner with their own short page: qualifications, languages spoken and services.
- State which insurance plans you accept and whether you take new patients.
- Publish accessibility details (parking, wheelchair access) and after-hours instructions.
- Keep medical claims accurate and conservative. AI systems weigh trust heavily in health topics.

## Salons, Spas and Pet Care

**Schema type:** `BeautySalon`, `HairSalon`, `NailSalon`, `DaySpa`, and `LocalBusiness` for pet groomers

- Beauty and pet care are categories Ask Maps can book or call for. Connect an online booking system and keep real availability in it.
- List every service with duration and starting price.
- Add stylist or groomer profiles with photos of their work.

## Auto Repair

**Schema type:** `AutoRepair`, `AutoBodyShop`, `TireShop`, `AutoDealer`

- List the makes you specialise in and the services you do not offer.
- Publish typical turnaround times and whether you offer loaner cars or shuttles.
- Auto repair is also an Ask Maps booking category, so online booking helps.
- Certifications (manufacturer, ASE or local equivalents) belong on the site and in your profile.

## Logistics, Courier and 3PL

There is no specific Schema.org type for couriers. Use `LocalBusiness` or `ProfessionalService` with detailed `Service` entries.

- Write one page per service: same-day delivery, last-mile, warehousing, pick and pack, FBA prep, freight.
- State coverage clearly: cities, postal code areas, cut-off times and delivery windows.
- Publish capabilities buyers filter on: storage size, temperature control, integrations (Shopify, Amazon), insurance limits.
- Add case studies with numbers, such as orders per day or on-time rate.
- Many logistics companies work B2B without walk-in customers. Check Google's eligibility rules before creating a Business Profile, and lean on your website, Bing Places, LinkedIn and industry directories.

## Lawyers, Accountants and Agencies

**Schema type:** `LegalService`, `Attorney`, `AccountingService`, `ProfessionalService`

- One page per practice area or service, written in the language clients use.
- Professional profiles for each person, with credentials and bar or licence numbers where applicable.
- Clear first-step information: free consultation, fixed fees or how billing works.
- Publish answers to common client questions. These are the queries assistants receive.
