## Feature styles

Styles imported in individual features are associated. Disabling a feature would prevent its styles from applying.

Example: to restore commits, forks and new followers on dashboard, disable [`hide-noisy-newsfeed-events`](https://github.com/refined-github/refined-github/blob/main/source/features/hide-noisy-newsfeed-events.tsx).

## Global styles

Styles imported in [`refined-github.ts`](https://github.com/refined-github/refined-github/blob/main/source/refined-github.ts) are applied global and thus cannot be disabled directly. Use the **Custom CSS** field in extension options page to undo them.

Here is a list of reverts that might be useful:

- Avatar left to the commit form: [`clean-commit-form`](https://github.com/refined-github/refined-github/pull/5350#issuecomment-1033719565)
- Watch and fork count in the repository header: [`hide-watch-and-fork-count`](https://github.com/refined-github/refined-github/issues/5406#issuecomment-1037658049)
- "New" button on dashboard: [`clean-dashboard`](https://github.com/refined-github/refined-github/issues/5137#issuecomment-984060503)
- Centered repository header: [`align-repository-header`](https://github.com/refined-github/refined-github/issues/3785#issuecomment-739625313)

<details>
<summary>Draft pull request icon (<code>emphasize-draft-pr-label</code>)</summary>

```css
@media (-webkit-min-device-pixel-ratio: 2) {
    .js-issue-row [aria-label='Open draft pull request'] svg {
        stroke: none;
        color: var(--color-fg-muted) !important;
    }
}
```

</details>

## CSS features

Some global styles appear as a standalone feature and can be toggled without writing custom CSS. They can be find via the [`addCssFeature`](https://github.com/refined-github/refined-github/search?q=addCssFeature) keyword.