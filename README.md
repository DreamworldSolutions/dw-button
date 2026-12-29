# dw-button

A Material Design button with a filled style, ready-made colours and a height you can change.

## When to use

- Use it for an action the user starts, such as "Save", "Cancel" or "Delete".
- Do not use it for a button that has only an icon. Use [`dw-icon-button`](https://github.com/DreamworldSolutions/dw-icon-button) instead.
- Do not use it to go to another page. Use a link (`<a>`) instead.
- Why not `mwc-button`: `dw-button` adds the `filled` style, the `secondary`, `error` and `text` colours, and a height you can change. It also hides the focus effect after a click or tap, and still shows it for keyboard users.

## Installation

```bash
yarn add @dreamworld/dw-button
```

```js
import '@dreamworld/dw-button/dw-button.js';
```

### Setup

Set the theme colours once in the app. Without them, a `filled` button has no background, the colour classes do nothing, and the text of a disabled button is not grey.

```css
:root {
  --mdc-theme-primary: #6200ee;
  --mdc-theme-on-primary: #ffffff;
  --mdc-theme-secondary: #018786;
  --mdc-theme-on-secondary: #ffffff;
  --mdc-theme-error: #b00020;
  --mdc-theme-surface: #ffffff;
  --mdc-theme-text-primary: rgba(0, 0, 0, 0.87);
  --mdc-theme-text-disabled: rgba(0, 0, 0, 0.38);
  --mdc-theme-divider-on-light: rgba(0, 0, 0, 0.12);
}
```

To use the `icon` property, also load the Material Icons font. The package does not load it.

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
```

## Examples

### Basic

```html
<dw-button label="Save"></dw-button>
```

### Handle a click

```html
<dw-button id="save" label="Save"></dw-button>

<script type="module">
  document.querySelector('#save').addEventListener('click', () => {
    console.log('Saved');
  });
</script>
```

### Styles

```html
<dw-button label="Default"></dw-button>
<dw-button label="Outlined" outlined></dw-button>
<dw-button label="Filled" filled unelevated></dw-button>
<dw-button label="Raised" filled raised></dw-button>
```

`filled` works without `unelevated`, but then the hover and focus effects cannot be seen. See [Known issues](#known-issues).

### Colours

```html
<dw-button label="Save"></dw-button>
<dw-button label="Cancel" class="secondary"></dw-button>
<dw-button label="Delete" class="error"></dw-button>
<dw-button label="Learn more" class="text"></dw-button>
```

### With an icon

```html
<dw-button label="Add" icon="add"></dw-button>
<dw-button label="Next" icon="arrow_forward" trailingIcon></dw-button>
```

### With your own icon

```html
<dw-button label="Add">
  <svg slot="icon" viewBox="0 0 24 24" fill="currentColor"><path d="M19 13h-6v6h-2v-6H5v-2h6V5h2v6h6z"/></svg>
</dw-button>
```

### Disabled

```html
<dw-button label="Save" disabled></dw-button>
```

### Full width and custom height

```html
<dw-button label="Continue" outlined fullwidth style="--dw-button-height: 48px"></dw-button>
```

## API

### Properties

| Property | Attribute | Type | Default | Description |
|---|---|---|---|---|
| `filled` | `filled` | `Boolean` | `false` | Input. Fills the background with the button colour. |
| `label` | `label` | `String` | `''` | Input. Text of the button. Screen readers also read it. |
| `icon` | `icon` | `String` | `''` | Input. Name of the Material icon to show before the label. |
| `trailingIcon` | `trailingIcon` | `Boolean` | `false` | Input. Shows the icon after the label. |
| `outlined` | `outlined` | `Boolean` | `false` | Input. Shows a border. Do not use it together with `raised`. |
| `raised` | `raised` | `Boolean` | `false` | Input. Fills the background and adds a shadow. |
| `unelevated` | `unelevated` | `Boolean` | `false` | Input. Fills the background, without a shadow. |
| `disabled` | `disabled` | `Boolean` | `false` | Input. The user cannot click or focus the button. |
| `fullwidth` | `fullwidth` | `Boolean` | `false` | Input. Makes the button as wide as its container. |

Other properties come from [`mwc-button`](https://github.com/material-components/material-web/tree/mwc/packages/button#propertiesattributes). `buttonFocusDisabled` and `tabindex` come from the [`buttonFocus` mixin](https://github.com/DreamworldSolutions/pwa-helpers/blob/master/docs/button-focus.md).

### Events

No custom events. Use the standard DOM events, such as `click`, `focus` and `blur`.

### Methods

| Method | Description |
|---|---|
| `focus()` | Moves the focus to the button. |
| `blur()` | Removes the focus from the button. |

### Slots

| Slot | Description |
|---|---|
| (default) | Content to show after the label. Set `label` too, so that screen readers read the right text. |
| `icon` | Your own icon before the label, such as an SVG. It replaces the `icon` property. |
| `trailingIcon` | Your own icon after the label. It replaces the icon that `trailingIcon` shows. |

### CSS classes

Set these on `<dw-button>`. Without a class, the button uses `--mdc-theme-primary`.

| Class | Description |
|---|---|
| `secondary` | Uses `--mdc-theme-secondary`. |
| `error` | Uses `--mdc-theme-error`. |
| `text` | Uses `--mdc-theme-text-primary`. |

With `raised` but not `filled`, the `secondary` and `error` classes colour the text, and the background is `--mdc-theme-surface`.

### CSS properties

| Name | Default | Description |
|---|---|---|
| `--dw-button-height` | `36px` | Height of the button. |
| `--dw-disabled-background-color` | `var(--mdc-theme-divider-on-light)` | Background of a `filled` button when it is disabled. |

The theme colours are in [Setup](#setup). Other CSS properties, such as padding and shadow, come from [`mwc-button`](https://github.com/material-components/material-web/tree/mwc/packages/button#css-custom-properties).

## Accessibility

- **Keyboard:** `Tab` moves focus to the button. `Enter` or `Space` clicks it. `Tab` skips a disabled button.
- **Label:** always set `label`. If it is empty, screen readers read the `icon` name, such as "add".
- **Menu or dialog:** if the button opens one, set `aria-haspopup`, for example `aria-haspopup="menu"`.
- **Focus:** the focus effect shows for keyboard focus. After a click or tap it stays hidden until the button loses focus.

## Known issues

- **`filled` alone shows no hover or focus effect.** The effect has the same colour as the background. Add `unelevated` (flat) or `raised` (with a shadow).
- **`filled raised` with the `error` class is not filled.** It shows error-coloured text on the surface colour. Use `filled unelevated` with the `error` class instead.
- **`raised` in the primary colour is always filled.** You cannot get primary text on the surface colour, as you can with `secondary` and `error`.
- **`dense` does not make the button smaller.** Use `--dw-button-height` instead.
- **A long label does not wrap.** If there is not enough space, the text is cut off. Keep labels short.
- **It does not submit a form.** Call `form.requestSubmit()` in a `click` listener.
- **Safari, and Chrome on iOS: `tabindex` becomes `NaN`** when a button is disabled and then enabled again. Set `button.tabindex = 0` each time you enable it.

## Related

- [`mwc-button`](https://github.com/material-components/material-web/tree/mwc/packages/button): the parent component.
- [`dw-icon-button`](https://github.com/DreamworldSolutions/dw-icon-button): a button with only an icon.

## More docs

- [How it works](docs/how-it-works.md): how the component works inside.
- [Development](docs/development.md): how to change, test and release it.
