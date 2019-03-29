This page covers the basics of the Previewer, the structure of components, how the annotations in the scss files are used to drive the examples and how the jsx/mdx structure of the examples works.

**Warning** These docs are slightly out of date. The new previewer is implemented using [Storybook.js](https://storybook.js.org/), as such all examples are now found in `<name>.stories.js` files in each component.

## Using the Previewer

[[https://github.com/vlocityinc/newport-design-system/blob/master/docs/previewer.v1.png|alt=previewer component/variant/modifier selection]]

The previewer is an interactive tool for creating components.

It runs at the designated url on startup and is the primary means of viewing your work - it will live update as you make changes.

You can choose the component, variant, and modifiers to preview as well as background color and screen size. It also previews the sass docs.

## Annotations

Annotations are the metadata that describe the entire system.

The most intriguing part is the `@selector/@restrict` pair. Each CSS selector should have a corresponding selector describing where it can be applied. Both are normal CSS selectors that will behave like a DOM query.

**For example:**

```scss
/**
 * @selector .nds-button
 * @restrict button, a, span
 */
.nds-button {
  ...
}
/**
 * @selector .nds-button_brand
 * @restrict .nds-button
 */
.nds-button_brand {
  ...
}
```

In this example we can see that `.nds-button_brand` must be applied to a `.nds-button`, which, in turn, must be applied to a `button, a, span`.

It's important to know that `nds-button_brand` will only be associated to the button component via this `@restrict`chain. Each rule uses its `@restrict` to declare its place in the hierarchy - **it is not the the file that tells us to which component a selector belongs**

For a more complex example, see: https://github.com/vlocityinc/newport-design-system/blob/master/ui/components/combobox/base/_index.scss

While there is a handful of annotations used throughout the codebase, you'll only need to know a few to get started:

* `@base`: creates a new component
* `@variant`: a component implementation with corresponding markup
* `@modifier`: a class that alters appearance when applied to existing markup

The markup for a `@variant` will be required from the `/ui/:component/:variant/example.jsx`.

**For example:**

```scss
/**
 * @name advanced
 * @selector .nds-table_fixed-layout
 * @restrict .nds-table
 * @variant
 */
```

**Folder Structure:**

```
ui/
└── components/
    └── data-tables/
        ├── data-tables.stories.js
        ├── doc.md
        └── base/
            └── _index.scss
        └── advanced/
            └── data-tables.advanced.stories.js
            └── _index.scss

```

All other selectors which are not `@base/@variant/@modifier` are considered child elements of a component.

## Component Documentation

Documentation is an essential part of the design system as it informs component authors on how the style and markup should be implemented. To contribute docs, add a `doc.md` file at the root of your component folder. For example if you want to add docs for `ui/components/buttons`, you would create a file `/ui/components/buttons/docs.md`.

### Doc.md

This should contain details about usage of this component for developers. The title and first line are hoisted to the start of the docs and everything else will appear below the contents of the story.

### Example

Here is a hypothetical example of docs for buttons:

```js
# Button

Even _you_ can use buttons. 

Check out these rendered flavors:

  * Success <button class="nds-button nds-button_success">Success</button>
  * Destructive <button class="nds-button nds-button_destructive">Destructive</button>
  * Brand <button class="nds-button nds-button_brand">Brand</button>

Here is the markup:

```html
  <button class="nds-button nds-button_success">Success</button>
```

Enjoy your buttons!
```
