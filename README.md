# Glow Botanicals — Shopify Theme Customization

A polished, high-performance Shopify theme customization portfolio project built to demonstrate advanced Liquid coding, dynamic data routing, and native theme modification skills. 

**Note:** This is a portfolio demo project built on a Shopify Partner development store. The live URL may expire or be password-protected, which is why comprehensive visual evidence and code samples are provided below.

## 🛠 Tech Stack
* **Platform:** Shopify OS 2.0
* **Base Theme:** Horizon
* **Languages:** Liquid, HTML5, CSS3, Vanilla JavaScript
* **Data Management:** Shopify Metafields, Product Recommendations API

---

## 📖 Case Study

**The Problem:** 
A skincare brand needed a Shopify storefront that felt premium, minimalist, and ingredient-focused. They required an easy way for customers to understand the clinical components of each product and receive styled, dynamic upsell suggestions—features that the default Horizon theme does not provide out of the box without relying on heavy, slow third-party apps.

**What I Built:** 
I completely overhauled the global styling (typography and color palette) via CSS to match a clean beauty aesthetic. I restructured the homepage using JSON templates to include a custom hero, a "Shop by Concern" section, and a newsletter block. For the technical core, I engineered a custom Liquid section that dynamically pulls product-specific Metafields into an expandable "Ingredients & Benefits" accordion, and built an asynchronous "Complete the Ritual" upsell block utilizing Shopify's native Product Recommendations API.

**The Result:** 
A highly performant, fully responsive storefront that elevates the brand's clinical identity. By using native HTML `<details>` tags for the accordion and optimizing the Liquid structure, the site maintains blazing-fast load speeds while delivering a highly customized user experience.

### ⚡ Performance Audit (Lighthouse)
* **Before (Default Theme):** [Insert your Before Score here, e.g., 88]
* **After (Customized):** [Insert your After Score here, e.g., 95]

---

## ⚙️ Key Technical Implementations
* **Global Brand Identity:** Overrode default theme settings (`settings_data.json` and `base.css`) to enforce the clinical-but-warm color palette and inject Google Fonts (Fraunces & Inter) globally.
* **Dynamic Metafield Routing:** Built `custom-ingredients-accordion.liquid` from scratch to conditionally render product ingredients and usage instructions based on custom data fields.
* **Asynchronous Product Upsells:** Developed `custom-ritual-upsell.liquid` to fetch and render targeted related products asynchronously, bypassing the need for paid upsell apps.
* **JSON Template Structuring:** Programmatically structured `index.json` and `product.json` to ensure a seamless layout that remains fully editable for the merchant via the Shopify Visual Editor.
* **Mobile Responsiveness:** Ensured all custom blocks stack cleanly and remain touch-friendly across 390px, 768px, and 1440px breakpoints.

---

## 📸 Before & After Evidence

### The Homepage Transformation
| State | Desktop View | Mobile View |
| :--- | :--- | :--- |
| **Before** |  <img src="screenshots/glow-theme-demo-BEFORE.png" width="200"/> |
| **After** |  <img src="screenshots/glow-theme-demo-AFTER.png" width="200"/> |

### The Product Page & Custom Liquid Sections
| State | Desktop View | Mobile View |
| :--- | :--- | :--- |
| **Before** | <img src="screenshots/01-product-before-desktop.png" width="400"/> | <img src="screenshots/01-product-before-mobile.png" width="200"/> |
| **After (Custom Accordion)** | <img src="screenshots/02-product-after-desktop.png" width="400"/> | <img src="screenshots/02-product-after-mobile.png" width="200"/> |

### Custom "Complete the Ritual" Upsell Block
<img src="screenshots/02-upsell-closeup.png" width="600"/>