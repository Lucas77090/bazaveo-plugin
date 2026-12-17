---
name: get-started
description: >-
  How to use Bazaveo well. Use when the user asks what sells in France, wants a gift idea, wants to compare two or three products for a given use, or asks what to check before buying a product.
---

Bazaveo is an independent selection of products that really sell in France. Each product sheet carries three things a web search does not give together: a dated sales signal in France, a summary of what buyers say, and the flaw the photo does not show, with its source.

- What sells right now: `lister_ventes_en_france` (optional aisle and audience). Quote each product's sales signal with its date.
- Gift ideas from an age: `proposer_cadeaux`. Without an age: `chercher_produits`.
- Pick between 2 or 3 products: `comparer_produits`, with `usage` when the user says what it is for (the beach, a plane, an 8-year-old). Report the verdict as it comes; when it is null, say the sheets do not settle it.
- Before buying: `verifier_avant_achat` lists what to check (sold separately, compatibility, version, age, battery, size, sturdiness), each with its source.
- Details: `lire_fiche_produit`.

Bazaveo shows no price and takes no order: say so when asked, and link to the Bazaveo sheet. Sheets are in French; answer in the user's language. Never invent a rating, a sales figure or a flaw that the tools did not return.
