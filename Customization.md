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

Refined GitHub respects your [tab size preference](https://github.com/settings/appearance#tab-size-heading) where applicable, and sets a sensible tab size of 4 elsewhere.

You can customize this via the the `--tab-size` CSS variable:

```css
:root,
.comment-body .tab-size[data-tab-size='8'] {
	--tab-size: <your-choice-of-tab-size>;
}
```

## `conventional-commits`

The feature only supports the base types defined by Angular/[Conventional Changelog](https://github.com/conventional-changelog/commitlint/tree/master/%40commitlint/config-conventional#rules). This list is not customizable.

You can customize the style/colors of matched types with some CSS, for example:

```css
[rgh-conventional-commits] {
    --label-r: 255;
    --label-g: 255;
    --label-b: 255;
    --label-h: 0;
    --label-s: 0;
    --label-l: 100;
}
[rgh-conventional-commits="feat"]:before {content: '✨ '}
[rgh-conventional-commits="fix"]:before {content: '🐛 '}
[rgh-conventional-commits="docs"]:before {content: '📚 '}
[rgh-conventional-commits="style"]:before {content: '💎 '}
[rgh-conventional-commits="refactor"]:before {content: '📦 '}
[rgh-conventional-commits="perf"]:before {content: '🚀 '}
[rgh-conventional-commits="test"]:before {content: '🚨 '}
[rgh-conventional-commits="build"]:before {content: '🛠 '}
[rgh-conventional-commits="ci"]:before {content: '⚙️ '}
[rgh-conventional-commits="chore"]:before {content: '♻️ '}
[rgh-conventional-commits="revert"]:before {content: '🗑 '}
```

![filler to allow extra scroll](https://user-images.githubusercontent.com/1402241/206868763-12b295d3-9f28-45ec-aad3-86b755fc1839.png)