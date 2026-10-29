# Catalog and card pages

## Choose a game and market

Open **Catalog**. The main tabs group related catalogs. Pokémon and Yu-Gi-Oh! have regional subdivisions: use the market matching the physical card. Filters depend on the selected game; a Pokémon Asia card is not an international printing merely because its name translates to the same Pokémon.

The all-games view respects your catalog visibility preferences. Game metadata, available languages, finishes and filters come from the server's installed providers.

## Search by name or code

Name search is a substring search across localized names. Case and accents are ignored: `foret` can match `Forêt`. Exact and prefix matches receive priority under relevance sorting. Non-Latin names may be displayed with a Latin translation beside them when available.

The search parser also recognizes supported game aliases and set/number combinations. For example, the code explicitly documents `mtg j25 158` and `pkm lugia`. Use a normal name search if the set alias is ambiguous or not present in the local catalog. The complete Scryfall or other upstream query language is not supported.

The catalog API accepts a query up to 200 characters. For integration details, see [API endpoints](API-endpoints).

## Filters and views

Depending on the selected game, use:

- Set and printing language.
- Colors, elements, types or other game-specific color vocabulary.
- Advanced attributes such as type, subtype, rarity or archetype.
- Image and list views.
- Pagination and available sort controls.

For colors, “include” means the card contains the selected colors; “exact” excludes additional colors. Advanced attribute filters require a game. Available values are computed from locally imported cards, so an empty or incomplete catalog also limits its filter choices.

The list groups printings under a card. A displayed price range can span different printings or finishes; open the card page before choosing a copy to add.

## Inspect a card

The card page presents the card's metadata and available printings. Select the edition using its set, collector number, rarity, illustration and language. For double-faced cards, a back image may be available. Horizontal cards retain their orientation where identified by the source.

Prices are tied to the printing and finish. External marketplace links are offered when source identifiers are available; a missing link does not prevent ownership tracking.

## Add or remove copies

Open the stock dialog for the desired printing. If several versions are available in the dialog, select **Version** first, then verify finish and language because changing version can reset incompatible choices. Set condition and quantity, then choose **Add** or **Remove**.

See [Managing your collection](Managing-your-collection) for undo, corrections and permanent deletion.

## Missing data

A placeholder means that an image is unavailable; it does not necessarily mean the printing is unknown. Interface language is a display preference, not proof that an image exists in that language.

Opening an outdated or incomplete card can request a background refresh, throttled to at most one attempt per hour for that card. The response may still show the existing data while that refresh is pending. External sources, quotas and worker progress determine how quickly missing details appear.

## Implementation references

- [`web/src/pages/Catalog.tsx`](https://github.com/FoxOps/zukan/blob/03eaecbc6228ab75cdd8aa60dbea44a9c45644d2/web/src/pages/Catalog.tsx)
- [`web/src/pages/CardDetail.tsx`](https://github.com/FoxOps/zukan/blob/03eaecbc6228ab75cdd8aa60dbea44a9c45644d2/web/src/pages/CardDetail.tsx)
- [`backend/app/api/catalog.py`](https://github.com/FoxOps/zukan/blob/03eaecbc6228ab75cdd8aa60dbea44a9c45644d2/backend/app/api/catalog.py)
