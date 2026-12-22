# plocks Idea Grid

A searchable, responsive masonry feed with local photography, categories, and saved ideas. Opening a pin shows a closeup page: the full image with like, share and save actions, creator details with a follow button, comments, and a "More like this" grid. Phones get a single column; wider screens show the image and details side by side in a card.

[Run the web demo](https://plocks.dev/demos/idea-grid/) · [Browse its source](https://plocks.dev/demos/idea-grid/source.html)

This standalone Expo example uses the `@plocks/ui` Masonry component and a `PlocksProvider` theme. Saved pins are stored on device. Its feed and detail view live in [`App.tsx`](./App.tsx).

The sample photos are by [The Prototype](https://unsplash.com/photos/cozy-reading-nook-with-a-vintage-inspired-decor--slJ9vT3sFc), [Chloe Bolton](https://unsplash.com/photos/white-and-brown-ceramic-vase-R0qthXq3jec), [marisuu](https://unsplash.com/photos/modern-building-with-a-balcony-garden-ga8ZcHbZWiM), [Annie Spratt](https://unsplash.com/photos/assorted-flowers-in-vase-oWsQ4ZVtOZo), [Hannah Busing](https://unsplash.com/photos/photo-of-living-room-U-k6XLlml1I), [Lgnwvr](https://unsplash.com/photos/a-modern-desk-setup-with-laptop-and-books-xjyHDnA93Pk), [Trent Erwin](https://unsplash.com/photos/flat-lay-photography-teacup-on-top-of-saucer-fKImVjUwkXc), [Wasa Crispbread](https://unsplash.com/photos/a-table-with-plates-of-food-f35s7D8W9Qg), [Toa Heftiba](https://unsplash.com/photos/ceramic-vase-beside-glass-window-jzUMAOgiDuc), [Jakub Żerdzicki](https://unsplash.com/photos/desk-setup-with-digital-camera-keyboard-and-other-accessories-EGNJ55GsyFo), [Sara Erasmo](https://unsplash.com/photos/flowers-in-vase-wE8qGTnDIHs), and [Francesca Tosolini](https://unsplash.com/photos/interior-of-a-living-room-XyGvEj587Mc), under the [Unsplash License](https://unsplash.com/license).

## Run

From the `plocks` repository root:

```bash
npm install
npm run web -w @plocks/idea-grid
```

Use `npm run start -w @plocks/idea-grid` for Expo, or `npm run typecheck -w @plocks/idea-grid` to check TypeScript.
