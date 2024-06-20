While Refined GitHub is [opinionated about options](https://github.com/refined-github/refined-github/wiki/%22Can-you-add-this-feature%3F%22#3-it-doesnt-require-options), it does allow some customization via CSS variables.

Some CSS cannot be disabled because it's applied globally. You can override it using the **Custom CSS** field in extension options page.

## `file-age-color` and `release-download-count`

You can customize the base color used by these features via the `--rgh-heat-color` CSS variable:

```css
:root {
	--rgh-heat-color: <your-color>;
}
```

Rest of the colors will be inferred automatically.

## [`tab-size`](https://github.com/refined-github/refined-github/blob/main/source/features/tab-size.css)

Refined GitHub respects your [tab size preference](https://github.com/settings/appearance#tab-size-heading) where applicable, and sets a sensible tab size of 4 otherwise.

You can customize this via the the `--tab-size` CSS variable:

```css
:root,
.comment-body .tab-size[data-tab-size='8'] {
	--tab-size: <your-choice-of-tab-size>;
}
```