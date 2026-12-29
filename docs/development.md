# Development of dw-button

To learn how the component works inside, read [How it works](how-it-works.md) first.

## Files

| File | What it does |
|---|---|
| `dw-button.js` | The component: styles, properties and focus code. |
| `demo/index.html` | The demo page. It shows the styles in a light and a dark theme. |
| `index.html` | Sends the browser to the demo page. |
| `.github/workflows/release.yml` | Releases the package from GitHub Actions. |
| `package.json` | Dependencies, the `start` command and the release branches. |

## Run the demo

```bash
yarn install
yarn start
```

The demo opens in the browser. It reloads when you change a file.

## Test

There are no automated tests. `yarn test` always fails. Before a release, check these in the demo:

- All styles and colours look right, in the light and the dark theme.
- `Tab` to a button shows the focus effect.
- A click does not leave the focus effect on the button.
- After a click, move to another element, then come back with `Tab`. The focus effect shows again.
- `Enter` and `Space` click the button.
- `Tab` skips disabled buttons.
- In Safari, and in Chrome on iOS, a click focuses the button.

The demo does not show icons, `unelevated`, `fullwidth`, `--dw-button-height`, or `filled` with the `error` class. If your change affects one of these, add it to the demo and check it.

## Release

GitHub Actions releases the package with `semantic-release` when you push to one of these branches:

| Branch | Release |
|---|---|
| `master` | A normal release on npm. |
| `feature/*` or `fix/*` | A test version, in the snapshot registry. |

The commit messages decide the new version:

| Commit message | Version |
|---|---|
| Starts with `fix:` or `perf:` | Patch, such as 1.0.0 to 1.0.1 |
| Starts with `feat:` | Minor, such as 1.0.0 to 1.1.0 |
| Has `BREAKING CHANGE:` in the footer | Major, such as 1.0.0 to 2.0.0 |

Other types, such as `docs:`, do not make a release. Do not change `version` in `package.json`. `semantic-release` sets it.

## Decisions

- **The focus effect is hidden after a click, but the button keeps the focus.** Only the look changes, through the `no-focus-effect` attribute. The effect must come back for keyboard users after `blur`.
- **The old export name `DWButton` is kept**, so that old apps do not break. It can be removed in the next major version. Use `DwButton` in new code.
- **The styles use class names from inside `mwc-button`**, such as `.mdc-button--raised`. A new version of `mwc-button` can change them. Check all styles after you update it.
- **`Button.styles` must stay first in `styles`.** Some rules of `dw-button`, such as the height and the hidden focus effect, work only because they come after the rules of `mwc-button`.
- **Always call `super` in lifecycle methods**, such as `connectedCallback` and `updated`. The `buttonFocus` mixin needs it.
