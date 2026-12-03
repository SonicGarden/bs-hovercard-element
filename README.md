# &lt;bs-hovercard&gt; element

A hover card custom element built on Bootstrap 5 Popover.

## Installation

```
$ npm install @sonicgarden/bs-hovercard-element bootstrap @popperjs/core
```

`bootstrap` (^5.3) and `@popperjs/core` are peer dependencies, and Bootstrap's CSS must be loaded on the page.

## Usage

```js
import "@sonicgarden/bs-hovercard-element";
```

```html
<bs-hovercard placement="bottom">
  <a href="https://github.com/SonicGarden">@SonicGarden</a>
  <template slot="content">
    <strong>SonicGarden Inc.</strong>
    <div class="text-muted">1,960 followers</div>
  </template>
</bs-hovercard>
```

The element's children are the hover trigger, and the content of `<template slot="content">` is rendered as the card.

## Attributes

| Attribute   | Values                                              |
| ----------- | --------------------------------------------------- |
| `placement` | `auto` (default), `top`, `bottom`, `left`, `right`  |

## Behavior

- The card is shown 500ms after the mouse enters the element.
- The card is hidden 200ms after the mouse leaves.
- The card stays open while the pointer is over it.

## Browser support

Browsers without native [custom element support][support] require a [polyfill][].

- Chrome
- Firefox
- Safari
- Microsoft Edge

[support]: https://caniuse.com/#feat=custom-elementsv1
[polyfill]: https://github.com/webcomponents/custom-elements

## Development

```
pnpm i
pnpm dev
```

## License

Distributed under the MIT license. See LICENSE for details.
