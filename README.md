# Fashion Products Dataset

Source: https://www.kaggle.com/datasets/bhanupratapbiswas/fashion-products

Catalog of fashion products.
File: `fashion_products.csv`.

## All attributes

| Attribute | Type |
|---|---|
| User ID | int |
| Product ID | int |
| Product Name | string |
| Brand | string |
| Category | string |
| Price | int |
| Rating | double |
| Color | string |
| Size | string |

## Selected attributes (Recombee item properties)

| Property | Type |
|---|---|
| product_name | string |
| brand | string |
| price | int |
| rating | double |
| size | string |

## Interactions and recommendations (`recombee_interactions.py`)

Interactions sent:

- **Users:** `user_001` .. `user_020` and `demo_user`. Recombee creates them automatically through `cascade_create=True`.
- **Interactions:** 1153 `AddDetailView` requests on valid `Product ID` values from `fashion_products.csv`, sent with `Batch` in batches of 100.
  - **First run** (153 interactions): `demo_user` first views items `1`, `2` and `3`, followed by 150 random `(user, item)` pairs generated with seed 42.
  - **Second run** (1000 interactions): 1000 more random pairs, generated with seed 43. They do not repeat `demo_user`'s first 3 views.

Example: 5 recommendations from `RecommendItemsToUser` for `demo_user`, with `return_properties=True`.

**After the first run (153 interactions):**

| # | itemId | product_name | brand | price | rating | size |
|---|---|---|---|---|---|---|
| 1 | 474 | Dress | H&M | 68 | 1.37 | L |
| 2 | 583 | Dress | H&M | 64 | 4.45 | L |
| 3 | 761 | Dress | H&M | 92 | 3.64 | L |
| 4 | 252 | Dress | H&M | 25 | 1.66 | L |
| 5 | 359 | Dress | Nike | 68 | 4.45 | L |

**After the second run (1153 interactions in total):**

| # | itemId | product_name | brand | price | rating | size |
|---|---|---|---|---|---|---|
| 1 | 28 | Shoes | Zara | 32 | 2.82 | L |
| 2 | 597 | Jeans | H&M | 38 | 3.24 | M |
| 3 | 516 | Shoes | Gucci | 33 | 1.60 | S |
| 4 | 531 | Dress | H&M | 45 | 2.89 | L |
| 5 | 836 | Jeans | Gucci | 21 | 4.25 | L |
