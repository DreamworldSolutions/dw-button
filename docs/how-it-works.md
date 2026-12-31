# How dw-button works

For properties, methods, slots, CSS classes and CSS properties, see the [README](../README.md#api).

## Built on

`DwButton` extends two things:

- **`Button` from `@material/mwc-button`.** It draws the button, the label, the icon and the ripple (the effect on hover, focus and press).
- **The `buttonFocus` mixin from `@dreamworld/pwa-helpers`.** In Safari, and in Chrome on iOS, a click does not focus a `<button>`. The mixin sets `tabindex` on `<dw-button>` in these browsers, so that it can get focus. It removes `tabindex` when the button is disabled.

`dw-button` adds:

- the `filled` property
- the colour classes
- the CSS properties for the height and the disabled background
- the code that hides the focus effect after a click or tap

It does not have its own `render()` method. The HTML comes from `mwc-button`.

## Parts

All parts are in the shadow DOM, and come from `mwc-button`.

| Part | What it does |
|---|---|
| `<button id="button" class="mdc-button">` | The real button. It gets the focus and the clicks. Most styles of `dw-button` are on it. |
| `<mwc-ripple>` | Shows the hover, focus and press effects. It is added only when the user first hovers over, focuses or presses the button. |
| `.leading-icon` | Holds the icon before the label, and the `icon` slot. |
| `.mdc-button__label` | Holds the label. |
| `.slot-container` | Holds the default slot. |
| `.trailing-icon` | Holds the icon after the label, and the `trailingIcon` slot. |

## Flow

### Click or tap

1. The user presses the button. The browser sends `pointerdown`.
2. `_noFocusEffect` becomes true, and the `no-focus-effect` attribute is added.
3. The CSS for this attribute sets `--mdc-ripple-focus-opacity` to `0`, so the focus effect cannot be seen.
4. The button gets focus, and the browser sends `click`.
5. The button keeps the focus. The focus effect stays hidden.
6. The user moves to another element. The browser sends `blur`.
7. `_noFocusEffect` becomes false, and the attribute is removed.

### Keyboard

1. The user moves to the button with `Tab`. There is no `pointerdown`, so `_noFocusEffect` stays false.
2. The focus effect shows.
3. The user presses `Enter` or `Space`. The browser sends `click`.

### Colours

Each colour class changes `--mdc-theme-primary` inside the button. `mwc-button` already uses this value for its text, its background and its ripple, so they all change together.

`filled` sets the background and text colours itself. It does not change the ripple colour. So with `filled` alone, the ripple has the same colour as the background and cannot be seen. `raised` and `unelevated` make the ripple white.

## State

| Value | When it changes | Changed by |
|---|---|---|
| `_noFocusEffect` (attribute `no-focus-effect`) | True on `pointerdown`, false on `blur` | The component. It is internal. If the app sets it, the next `blur` clears it. |
| `tabindex` attribute | Added when the button is enabled, removed when it is disabled. Only in Safari, and in Chrome on iOS. | The `buttonFocus` mixin |
| `shouldRenderRipple` | True on the first hover, focus or press. It stays true. | `mwc-button` |

The app sets all the other properties. The component does not change them.
