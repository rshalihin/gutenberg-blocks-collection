# Gutenberg blocks collection

Custom WordPress block editor (Gutenberg) blocks I built in 2024. Each folder is a standalone WordPress
plugin, built with `@wordpress/scripts` (Create Block), and was originally its own repository. Its commit
history is kept here.

| Folder | Block | What it does |
|---|---|---|
| [`product-showcase-block`](product-showcase-block) | Product Showcase | Dynamic block that shows a chosen set of online store products |
| [`mrs-products-grid`](mrs-products-grid) | MRS Products Grid | WooCommerce products grid with category filtering, sale badge, rating stars, price and add-to-cart button |
| [`post-grid-block`](post-grid-block) | Sapphire Post Grid | Shows posts as a grid |
| [`sundor-logo-carousel`](sundor-logo-carousel) | Sundor Logo Carousel | Logo carousel with autoplay, loop, navigation arrows and pagination dots |
| [`simple-block-tabs`](simple-block-tabs) | MRS Tabs Block | Displays multiple tabs in a row |
| [`mrs-team-members-block`](mrs-team-members-block) | MRS Team Members | Organises and shows team member details |
| [`block-dev-team-member`](block-dev-team-member) | Team Members | Team member card block |
| [`mrs-simple-testimonial`](mrs-simple-testimonial) | Mrs Testimonial Block | Testimonial with name, profession, quote and image |
| [`block-form`](block-form) | Mrs Form (+ Mrs Button) | Simple form block, with a button block |
| [`react_chart_view-wp-plugin`](react_chart_view-wp-plugin) | View Chart With React | Not a block: a React chart in the WordPress dashboard, fed by the REST API |

## Try one

Copy a folder into `wp-content/plugins/`, then inside it:

```bash
npm install
npm run build
```

Activate the plugin in **Plugins**, then add the block in the editor.
