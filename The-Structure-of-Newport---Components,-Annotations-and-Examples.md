This page covers the basics of the Previewer, the structure of components, how the annotations in the scss files are used to drive the examples and how the jsx/mdx structure of the examples works.

## Using the Previewer

[[https://github.com/vlocityinc/newport-design-system/blob/master/docs/previewer.v1.jpg|alt=previewer component/variant/modifier selection]]

The previewer is an interactive tool for creating components.

It runs at the designated url on startup and is the primary means of viewing your work - it will live update as you make changes.

You can choose the component, variant, and modifiers to preview as well as background color and screen size. It also previews the sass docs.

Everything in the design system is driven by [annotations](#annotations) and the previewer is no different. **To see any work in the previewer, you must add annotations to your code.**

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

For a more complex example, see: https://github.com/vlocityinc/newport-design-systemdesign-system/blob/master/ui/components/combobox/base/_index.scss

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
        ├── _doc.scss
        ├── _doc.mdx
        └── advanced/
            └── example.jsx
            └── _index.scss

```

All other selectors which are not `@base/@variant/@modifier` are considered child elements of a component.

## Component Documentation

Documentation is an essential part of the design system as it informs component authors on how the style and markup should be implemented. To contribute docs, add a `docs.mdx` file at the root of your component folder. For example if you want to add docs for `ui/components/buttons`, you would create a file `/ui/components/buttons/docs.mdx`.

### Docs.mdx

Mdx is an extension that means markdown with jsx. It allows you to import react components and mount the actual interactive component amongst the markdown (see https://github.com/jamesknelson/mdxc for more info).

### Example

Here is a hypothetical example of docs for buttons:

```js
import {Button} from './base/example'
import CodeView from '../../../shared/components/CodeView'

# Buttons

Even _you_ can use buttons. Check out these rendered flavors:

  * Success <Button className="nds-button_success">Success</Button>
  * Destructive <Button className="nds-button_destructive">Destructive</Button>
  * Brand <Button className="nds-button_brand">Brand</Button>

Here is the markup:

<CodeView>
  <Button className="nds-button_success">Success</Button>
</CodeView>

Enjoy your buttons!
```

As you can see we are using jsx happily along the standard markdown.

One thing to notice is we have imported a `Button` component. That is, we expect to render it like `<Button>` in our markdown. It is important that we don't import an already rendered element because then mdx cannot distinguish it from normal text. Be careful to export components, not elements.

### Helpers

You can define any helper component you'd like to assist in docs. If it's particularly useful, consider defining it in `./shared/components`. Here, we've brought in `<CodeView>` to help render out the syntax highlighted html of our react component. This is to ensure they don't get out of step.

Helper components can bring in their own styles with `import` (we use the webpack sass loader under the hood)

Here is an example of a helper component that wraps anything in a div with some cool style on it.

```js
import 'lodash';
import './coolStyle.scss';

export default (props) => <div className="cool-style">{props.children}</div>
```

The global doc styles live in `./shared/styles/doc.scss`.

### View Docs

Docs will live-reload in the previewer. Make sure you click the "Documentation" button in the top right of the page to see them. It will fall back to older documentation if there is an error. Leave the web inspector console open to see if there are errors in compilation.

Docs will also appear on the website. We don't recommend this setup, but if you insist, you can clone the site repository and leave it running. You do not have to restart the site server, but you do have to refresh the page to see changes.
