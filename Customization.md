While Refined GitHub is [opinionated about options](https://github.com/refined-github/refined-github/wiki/%22Can-you-add-this-feature%3F%22#3-it-doesnt-require-options), it does allow some customization via CSS variables.

## `file-age-color` and `release-download-count`

You can customize the base color used by these features via the `--rgh-heat-color` CSS variable:

```css
:root {
	--rgh-heat-color: <your-color>;
}
```

Rest of the colors will be inferred automatically.