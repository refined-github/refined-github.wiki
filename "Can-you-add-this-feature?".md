Can we add a feature to Refined GitHub? Maybe, as long as it follows these points:

## 1. It doesn't already exist as a [userscript](https://github.com/Mottie/GitHub-userscripts) or extension.

Use it, support it, extend it. Not everything needs to be part of Refined GitHub.

## 2. It makes sense as a default for everyone.

"Disabled by default" means most people don't need it, so it doesn't belong to Refined GitHub. In that case, it's best to keep it as a standalone userscript or extension.

## 3. It doesn't require options.

The extension does not have any per-feature options. It’s just extra complexity and we already have 200+ features to attend to.

Imagine you want a feature to be "per branch", someone else wants it "per organization", etc. The options’ UI would just balloon because of different needs.

## 4. It doesn't require a lot of view/UI, code and effort to maintain.

Refined GitHub is about small refinements and small features. If a feature requires a considerable amount of UI controls or especially its own page/URL, it would risk becoming unmaintained when GitHub breaks it. 

## 5. It doesn't require an external server.

We are privacy conscious and don't want to add 3rd party servers in the mix, with all of that entails. We don't even collect stats.

The extension’s permissions will only include GitHub's own servers.

## 6. It doesn't require too much HTTP traffic.

API calls are fine but not too many and not too often. If a feature requires a query for every page, it better be super useful for every page the user loads.

## 7. It doesn't enhance "Projects"

[Projects](https://github.com/features/issues) are too big of a feature and everyone wants to make a Jira out of it. None of the maintainers use Projects, so it’s best to suggest it to GitHub or create a standalone extension.

## 8. It doesn't hide user content

It would be too easy to forget that the extension is hiding certain content if it were to hide it by default, causing frustration. It's ok to _dim_ content or to add buttons/filters to temporarily hide it though.