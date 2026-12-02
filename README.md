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
| [`mrs-simple-testimonial`](mrs-simple-testimonial) | Mrs Testimonial Block | Work in progress: the name, profession, quote and image fields are defined, but the block does not display them yet |
| [`block-form`](block-form) | Mrs Form (+ Mrs Button) | Work in progress: the form and the button's settings work in the editor, but the front end still shows placeholder text |
| [`react_chart_view-wp-plugin`](react_chart_view-wp-plugin) | View Chart With React | Not a block: a React chart in the WordPress dashboard, fed by the REST API |

## Screenshots

Taken on WordPress 7.1 with WooCommerce 11.3, using WooCommerce's sample products and sample posts.

### Product Showcase

![Product Showcase block showing eight WooCommerce sample products in four columns](screenshots/product-showcase-block.png)

### MRS Products Grid

![MRS Products Grid block showing products with categories, prices, a sale badge and add-to-cart buttons](screenshots/mrs-products-grid.png)

### Sapphire Post Grid

![Post grid block showing six posts with featured images and excerpts in three columns](screenshots/post-grid-block.png)

### Sundor Logo Carousel

![Logo carousel block with three slides, navigation arrows and pagination dots](screenshots/sundor-logo-carousel.png)

### MRS Tabs Block

![Tabs block with three tabs and the first tab's content showing](screenshots/simple-block-tabs.png)

### MRS Team Members

![MRS Team Members block with two member cards](screenshots/mrs-team-members-block.png)

### Team Members

![Team Members block with two member cards](screenshots/block-dev-team-member.png)

### View Chart With React

![React line chart in a WordPress dashboard widget, with a 7-day range selector](screenshots/react_chart_view-wp-plugin.png)

## Try one

Copy a folder into `wp-content/plugins/`, then inside it:

```bash
npm install
npm run build
```

Activate the plugin in **Plugins**, then add the block in the editor.
