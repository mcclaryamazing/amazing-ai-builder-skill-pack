# Shopify Implementation

Use this reference before creating or changing Shopify theme files, page templates, Shopify Files images, product/variant/cart wiring, metadata, or local implementation previews.

## Core Rule

Prefer real Shopify theme files over pasting a large page into a Custom Liquid section. Large Custom Liquid paste-ins can truncate, lose CSS/JS, or render under theme defaults.

Default file pattern:

```text
sections/<landing-page>.liquid
assets/<landing-page>.css
assets/<landing-page>.js
templates/page.<template-suffix>.json
```

Load assets from the section:

```liquid
{{ 'landing-page.css' | asset_url | stylesheet_tag }}
<script src="{{ 'landing-page.js' | asset_url }}" defer></script>
```

Use a schema preset so the section appears in the Shopify Theme Editor.

## Editable Copy And Saved Content

For Shopify landing pages, make customer-facing copy editable through native section and block settings by default. Cover headlines, eyebrows, body paragraphs, CTA labels, bullets/trust points, comparison labels, review text/attributions, FAQs, captions and image descriptions. Keep the approved layout and copy intact when exposing fields; this is not authorization to rewrite content or change the design. Use clearly named sections/blocks and descriptive labels such as "Hero headline" or "Intro paragraphs", with stable semantic IDs. Group related copy within Shopify's actual schema limits; avoid a single unstructured HTML box or one field per arbitrary text fragment.

Choose the field and rendering together:

- Use `text` for short labels and `textarea` for longer plain text, escaping output. A textarea does not preserve entered newlines in ordinary HTML: explicitly use `newline_to_br` or scoped `white-space: pre-line` when line breaks should display.
- Use `richtext` for body copy that needs multiple paragraphs, emphasis or links. Render the sanitized rich-text value directly inside a `div`, not escaped text or an enclosing `p`. Paragraph spacing should be styled consistently with the design. Sellers should be able to create paragraph breaks in the editor without adding another field or typing HTML.
- Guard blank optional values at the complete element level, including any associated checkmark, icon, border or spacing. Required content should have approved defaults.
- Provide native image pickers and editable alt text/captions where used. Keep product/variant prices, compare-at prices, savings and inventory derived from Shopify's transactional data; explain in the seller handoff where those values are managed.

For example, a paragraph-capable intro uses this markup and matching section setting:

```liquid
{% if section.settings.intro != blank %}
  <div class="landing-intro">{{ section.settings.intro }}</div>
{% endif %}
```

```json
{
  "type": "richtext",
  "id": "intro",
  "label": "Intro paragraphs",
  "default": "<p>Approved introductory copy.</p>"
}
```

Treat Shopify-saved template settings as merchant-owned data. Once a page is installed, ordinary code releases must exclude its saved template JSON and other settings data. Do not regenerate defaults over current values, renumber IDs, or copy one theme's saved content over another's. When a requested change needs new fields or a deliberate migration, pull and back up each target theme's current settings, deploy the compatible schema first, merge only the authorized settings, then read back and compare all unaffected values. Preserve the distinction between an unset field and an intentionally cleared optional field; do not silently restore cleared copy with runtime fallback text.

Before delivery, verify in a preview theme or disposable test instance that a headline, multi-paragraph body field and CTA label can be edited and saved, reloaded, and retained after an ordinary code update. Check paragraph spacing and blank optional content at desktop and phone widths. Restore temporary test copy before publishing. Report the editable section names and any intentionally product-managed values in the seller handoff; do not claim persistence from schema inspection alone.

## Build Workflow

1. Read the full DTC design spec and internally reviewed placeholder-only wireframe. Before selecting, generating or inserting any final image, verify wireframe approval or an explicit end-to-end waiver of the pause. The artifact and internal review cannot be waived.
2. If the spec is missing essential copy, layout, image, offer, product-reference, or copy-strategy details, ask for those details or create a compact spec before coding.
3. Read the store's site/theme knowledge base when one exists.
4. Build and test locally first when the repo supports it.
5. Split markup, CSS, JS, and template files cleanly.
6. Scope all CSS under a unique wrapper and, when needed, a body/template class.
7. Use exact placeholders for every image until the wireframe has passed internal review and the image approval gate.
8. Upload final merchant-facing images to Shopify Files and reference them with `file_url`.
9. Wire CTAs to the actual next step.
10. Verify editable copy, paragraph formatting, saved-value persistence, and desktop/mobile rendering before launch.

The target Shopify theme is the delivery surface, not the creative ceiling. Do not flatten the approved design around theme defaults unless a hard implementation constraint requires it. Document any deviation.

## Shopify Files And Images

Before final-image reference selection or production, read `product-image-production.md`. It routes to the current available `amazing-product-photography` skill or a self-contained distilled fallback. Complete fidelity and aesthetic review/remediation before inserting accepted images, then verify their rendered page crops.

Use Shopify Files for merchant-facing landing-page images:

```text
hero images
product and package images
lifestyle images
gallery images
offer and bundle images
comparison/proof images
page-specific brand or social-preview imagery
```

Reference them with `file_url`:

```liquid
<img src="{{ 'hero-shot.jpg' | file_url }}" alt="..." width="1200" height="1500">
```

Use theme `asset_url` only for CSS, JS, fonts, small icons, and code-owned decoration.

For final images:

- use simple lowercase filenames when possible
- optimize images to the display size
- include meaningful `alt`, explicit `width`, and explicit `height`
- verify live rendered HTML contains `/files/<filename>`, not `/assets/<filename>`
- make meaningful product, gallery, hero, lifestyle, offer, proof, and kit images click-to-zoom by default unless decorative or too small to inspect

## Placeholder Standard

In the first wireframe, render visible placeholders for every image, even when assets exist. After the image approval gate, retain placeholders where final images remain unavailable. Preserve the final desktop/mobile position, aspect ratio, size behavior, crop behavior, alignment, and spacing.

Visible placeholder content should be:

```text
IMAGE: <SLOT-ID>
ASPECT RATIO: <RATIO> | SIZE: <WIDTH> X <HEIGHT> PX
Description: <final image description/crop notes>
```

Use a dashed inner frame, transparent overlay treatment, camera icon, and no opaque text panel behind the placeholder copy. Do not display marketing-style placeholder headlines, Image Studio labels, internal implementation notes, or instructions such as "no random placeholder" inside the frame.

## Theme-Bleed Checks

Base themes may restyle bare elements. Detect the actual theme behavior before hardcoding fixes.

Watch for:

```text
section margins that open gaps
img width rules that balloon logos or icons
h1/h2 text-transform or inherited low-contrast colors
global link hover/focus styles overriding CTA states
footer/header styles missing on standalone pages
floating app widgets bleeding into the campaign page
```

Reset only inside the landing-page scope or template body class.

For every light and dark section, set heading, body, eyebrow, CTA, badge, card, and placeholder colors inside the landing-page scope. Do not rely on inherited theme colors.

## Product And Checkout Wiring

Resolve product and variant assumptions before wiring the page. When Admin credentials are available, verify products through Admin GraphQL. In Liquid, resolve the storefront purchase variant from live product data:

```liquid
{% assign landing_product = all_products['product-handle'] %}
{% assign landing_variant = landing_product.selected_or_first_available_variant %}
```

For a direct purchase CTA, use a real add-to-cart form:

```liquid
{% if landing_variant %}
  <form class="landing-form" action="{{ routes.cart_add_url }}" method="post">
    <input type="hidden" name="id" value="{{ landing_variant.id }}">
    <input type="hidden" name="quantity" value="1">
    <input type="hidden" name="return_to" value="/checkout">
    <button class="button button-primary" type="submit"{% unless landing_variant.available %} disabled{% endunless %}>
      {% if landing_variant.available %}Add to Cart{% else %}Sold Out{% endif %}
    </button>
  </form>
{% else %}
  <a class="button button-primary" href="/products/product-handle">View Product</a>
{% endif %}
```

Keep top-of-page CTAs as anchor links to the purchase module unless the user wants every button to submit to cart.

Test the actual page buttons for the offered product, variant, bundle, discount and subscription paths as applicable. Confirm selected items and quantities, resulting product subtotal after discounts, and purchase frequency and renewal price where applicable. Compare displayed savings with the actual offer basis. Keep taxes and location-dependent shipping separate from the product subtotal. Check market eligibility where the offer is geographically scoped. If the live price, offer setup, or purchase path cannot be verified, keep the page private and disable shopper checkout until resolved.

CTA wiring patterns:

```text
Single product: add-to-cart form or anchored buy box
Variant/size/flavor selection: selectors before add-to-cart
Bundle offer: exact parent variant or bundle builder state
Quiz funnel: quiz start and results path
Lead capture: form submission and privacy text
Collection splitter: segment-specific collection links
Custom goods: customization or upload flow
Verification offer: eligibility flow
```

## Page Creation And Metadata

Create a JSON page template:

```json
{
  "sections": {
    "main": {
      "type": "landing-page"
    }
  },
  "order": ["main"]
}
```

Name it `templates/page.<template-suffix>.json`. The suffix is what Admin GraphQL passes as `templateSuffix` when creating or updating the Shopify Page.

Set page metadata as part of every landing-page install:

- Page title: clear and offer-aware
- Body: short HTML summary, even if the custom template does not visibly render it
- SEO title: concise, accurate, and compelling
- Meta description: benefit-driven and accurate
- Open Graph/Twitter preview tags for campaign pages
- Social preview image, ideally purpose-built at `1200 x 630`

Verify both Admin values and live rendered HTML. Shopify may briefly serve stale head tags; retry with cache-busting before assuming failure.

## Required landing-page head check

Apply this to every landing page, including standalone layouts, rebuilds and migrations. Compare a normal storefront page with the actual landing layout. Reuse the theme’s current brand settings and shared head snippets where possible. A custom layout must supply anything it bypasses.

- Render one approved offer-specific title and meta description, the clean canonical URL and the intended search policy. Preserve the approved indexing choice. Keep price claims aligned with the current offer.
- Include the store’s branded favicon (`rel="icon"`) and Apple touch icon (`rel="apple-touch-icon"`). Prefer the configured theme favicon and an approved high-resolution touch icon when available. Never assume a browser fallback or a requested resize proves the asset exists.
- Include Open Graph site name, type, title, description, URL, image, dimensions and image alt text. Include X/Twitter card type, title, description, image and alt text. Use absolute HTTPS URLs, a campaign-specific image and `summary_large_image` for a large photo card.
- Before launch, inspect the initial HTML and rendered browser head on the preview. After authorized publication repeat on the clean public URL without preview cookies or cache-busting parameters. Check the deployed theme, desktop and mobile title and branding, page-specific values, canonical destination, and missing, empty, conflicting or duplicate tags. Compare Admin values where supported. Distinguish browser extension badges from the actual favicon.
- Fetch and decode both icon URLs and every distinct social image. Verify successful image responses, actual pixel dimensions, brand and content. Reject error pages, generic icons, stale artwork and inaccurate size declarations. Flag a low-resolution touch icon even if the URL requests a larger size.
- Record the URL, title, indexing policy, tag results and image status and dimensions for each verified environment. Missing or broken required metadata or icons block a ready verdict. Fix within scope and retest, or report the exact gap. Keep live verification pending when only preview is authorized.

## Accessibility, Performance, And UX

Use:

```text
semantic HTML
real buttons for actions
accessible accordions
focus-visible states
reserved image dimensions
mobile-first layout
sticky CTA safe-area padding
compressed images
lazy loading below-fold images
minimal JavaScript
```

Avoid:

```text
non-clickable CTA-looking elements
text embedded in images
layout shifts from unreserved image space
content-blocking overlays
sticky bars that hide forms or legal copy
placeholder product data reaching the published page
```

For side-by-side offer cards, make the cards flex columns and put the form/button area at `margin-top: auto` so buttons align even when copy lengths differ.

Do not gate the above-the-fold hero behind a scroll-reveal IntersectionObserver. The first viewport must paint immediately.

## Local And Browser QA

Before presenting an implemented page as ready, verify:

```text
approved spec is recognizable in the build
section sequence and copy match the spec
hero product, compelling benefit, offer, and CTA are clear
CTA actions match the actual response path
image placeholders/final images preserve exact slots
all merchant-facing final images use Shopify Files and file_url
desktop layout works
mobile layout works
no horizontal overflow
text is readable in every section
no mojibake or encoding artifacts
copy fields save and reload in Theme Editor; body paragraphs retain their breaks
saved copy and image selections remain intact after code updates
blank optional fields leave no empty checkmarks, icons or layout gaps
FAQ and interactive controls work
sticky CTA appears only where intended
required landing-page head check passed, including decoded favicon, Apple touch icon and social images
meaningful final images support zoom when included
actual page buttons select the right items and quantities, and configured prices and terms match the presented offer without placing an order
```

For storefront pages with lazy loading, reveal animations, counters, or sticky CTA observers, scroll from top to bottom and back before final screenshots or conclusions.
