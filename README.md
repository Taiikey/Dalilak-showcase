# Dalilak Market

**Dalilak** is a two-sided local marketplace built with two native Android apps (Kotlin) and a Node.js, Express, and PostgreSQL backend (`Dalilak-Backend`):

- **`SooqDalilak/`** — Customer app for browsing stores, categories, and products, managing a cart, and placing orders.
- **`Merchant_Dalilak/`** — Merchant app for setting up a storefront, managing products, and fulfilling customer orders.

## Preview of the two apps

![Methodology](Pictures/Methodology.png)

Both apps connect directly to the same platform: shoppers browse and filter local stores by category in **Sooq Dalilak** (left), while store owners manage their branding, custom categories, and product listings in **Dalilak** (right).

## Sections & Product Browsing

![Sections and Product Discovery](Pictures/the_sections.png)

Customers explore the catalog in **Sooq Dalilak** by selecting a main category and subcategory (`الفئات`), viewing matching products across active stores, and opening any item's detail page (`تفاصيل المنتج`) to add it to their cart or buy immediately.

## Ordering & Order Management

![Checkout and Order Management](Pictures/Ordering_item.png)

When a customer completes checkout (`الدفع`) in **Sooq Dalilak** (left) by confirming delivery details and payment method, the order appears in the merchant's **Orders (`الطلبات`)** screen in **Dalilak** (right) to review and update its status.
