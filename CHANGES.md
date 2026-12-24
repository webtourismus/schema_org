# Changes

## 1.6.3

- llms.txt: singular for one guest, "1 person" ("1 Person") instead of
  "1 persons". The German texts are plural translations now, import them
  with `drush locale:import` (see README).

## 1.6.2

- llms.txt: section titles follow the type of business. Vacation rentals
  get "Accommodation" and "Apartments" instead of "Hotel" and "Rooms",
  campgrounds "Accommodation" and "Accommodation options". Hotels, resorts
  and motels keep "Hotel" and "Rooms". The new titles have their own
  translation context.
- llms.txt: profile links (sameAs) show the name of the platform, e.g.
  "Instagram" or "Tripadvisor", instead of the host name.
- llms.txt: prices use the decimal separator of the language, e.g.
  "35,00 EUR" in German. The JSON-LD keeps the schema.org format.

## 1.6.1

- llms.txt: the booking link of rooms and packages showed "Buch" instead of
  "Buchen" in German, because Drupal's translation of "Book" (the book
  module) was used. The string now has its own context.

## 1.6.0

- The booking URL is translatable in the "Translate schema.org" tab. Before,
  the reservation action and the "Booking" link in llms.txt pointed to the
  booking page of the default language in all languages.
- New method `SchemaGraphBuilder::getBusinessReferenceId()` returns the "@id"
  of the hotel or organization for markup outside the graph, e.g.
  "itemReviewed" of reviews rendered by the theme.

## 1.5.0

- Hotel-wide amenities are plain text, one per line, translatable in the
  "Translate schema.org" tab, instead of terms of the room amenity
  vocabulary. Hotel amenities like spa or sauna no longer show up as
  checkboxes on rooms. Room amenities still come from the room's terms.
- Post update `schema_org_post_update_amenities_as_text` converts the
  configured terms (`amenity_uuids`) to text (`amenities`), translated
  labels go into the language overrides. The terms themselves are kept;
  delete hotel-only terms from the amenity vocabulary manually.

## 1.4.0

- Business types for websites other than accommodation: `Restaurant`,
  `LocalBusiness` (other local business), `NGO` (non-profit organization /
  charity) and `Organization` (other organization / association).
  - Their `@id` is `<base>/#organization`, lodging businesses keep
    `<base>/#hotel`.
  - Only properties of the type are output: no hotel facts (classification,
    check-in/out, rooms, pets) and no rooms, packages or hotel areas;
    organizations also without prices, amenities and coordinates. Languages
    are `knowsLanguage` instead of `availableLanguage`.
  - The settings form hides fields that do not apply to the selected type.
  - llms.txt lists the facts under "About us" and skips rooms, packages and
    hotel areas.
- `SchemaGraphBuilder::isLodgingBusiness()` and `::isLodgingType()`.

## 1.3.0

- New submodule "Schema.org llms.txt" (`schema_org_llms`): generates
  `/llms.txt` (https://llmstxt.org) for AI assistants from the same data as
  the JSON-LD: hotel profile, rooms, packages, hotel areas and further pages,
  per language (e.g. `/en/llms.txt`). Optional additional text in a new
  "llms.txt" tab, translatable together with the hotel profile.
- `SchemaGraphBuilder::buildHotelNode()` and `::buildNodeEntities()` expose
  the hotel and the nodes of rooms, packages and hotel areas independent of
  the current page.

## 1.2.0

- "Schema.org" tab for pages with a page type and additional JSON:
  - About us, contact, FAQ, overview and gallery pages are output as the
    matching WebPage type (`AboutPage`, `ContactPage`, ...).
  - Hotel areas (restaurant, bar, café, spa, fitness, seminar) are output as
    their own place (`Restaurant`, `DaySpa`, ...), contained in the hotel and
    the page's main entity. The hotel lists them in `containsPlace`.
  - The additional JSON is added to the hotel area, otherwise to the page.
- Post update creates the fields on existing sites: run `drush updb` and
  `drush cex`.

## 1.1.1

- Settings page has a "Settings" tab, so config translation adds its
  "Translate schema.org" tab. Before, the translation page was not linked.
- Descriptions of translatable settings name that tab. The additional
  properties (JSON) are not translatable and now say so.

## 1.1.0

- New package fields in the "Schema.org" tab:
  - Category (schema.org `Offer.category`): a fixed list of themes shared by
    all websites, e.g. wellness, skiing, hiking.
  - Target group (schema.org `audience` of the offered service), e.g.
    families, couples, adults only (`PeopleAudience` with minimum age 18).
  - Inclusions (schema.org `Offer.includesObject`), together with the meal
    plan.
- Post update creates the fields on existing sites: run `drush updb` and
  `drush cex`.

## 1.0.1

- README: import only the module's German translation file. `drush
  locale:update` imports translations of all projects and can change
  translated configuration of other modules.

## 1.0.0

- Initial release, extracted from the factory.webtourismus.at starterkit.
- Server-rendered JSON-LD `@graph`: LodgingBusiness (Hotel, Resort, ...),
  WebSite, WebPage, BreadcrumbList, HotelRoom and Offer.
- Settings form for the hotel profile, translatable via config translation.
- "Schema.org" tab for rooms and packages: bed, smoking, pets, price unit,
  validity and additional JSON properties.
- `hook_schema_org_graph_alter()` for per-project changes.
- German interface translation.
