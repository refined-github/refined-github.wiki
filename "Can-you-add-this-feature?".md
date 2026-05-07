Can we add a feature to Refined GitHub? Maybe, as long as it follows these points:

Can we add a feature to Refined GitHub? Maybe, as long as it follows these points:

## Prefer existing solutions

If an extension or userscript already exists: use it, support it, extend it. Not everything needs to be part of Refined GitHub.

## Only enabled by default

"Disabled by default" means most people don't need it, so it doesn't belong to Refined GitHub. In that case, it's best to keep it as a standalone userscript or extension.

## No customization

The extension does not have any per-feature options. It’s just extra complexity and we already have 200+ features to attend to.

Imagine you want a feature to be "per branch", someone else wants it "per organization", etc. The options’ UI would just balloon because of different needs.

## No complexity

Refined GitHub is about small refinements and small features. If a feature requires a considerable amount of UI controls or especially its own page/URL, it would risk becoming unmaintained when GitHub breaks it. 

## No external servers

We are privacy conscious and don't want to add 3rd party servers in the mix, with all of that entails. We don't even collect stats.

The extension’s permissions will only include GitHub's own servers.

## Limited HTTP traffic

API calls are fine but not too many and not too often. If a feature requires a query for every page, it better be super useful for every page the user loads.

## No Projects

[Projects](https://github.com/features/issues) are too big of a feature and everyone wants to make a Jira out of it. None of the maintainers use Projects, so it’s best to suggest it to GitHub or create a standalone extension.

## Don't hide user content

It would be too easy to forget that the extension is hiding certain content if it were to hide it by default, causing frustration. It's ok to _dim_ content or to add buttons/filters to temporarily hide it though.