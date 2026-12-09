# New Leaf — website only

This repository contains **only the public web pages** for the **New Leaf** iOS app,
published with GitHub Pages. **It is not the app's source code**, which is kept separately
and isn't published here.

| Page | URL | Used for |
|---|---|---|
| Home | https://nothal.github.io/new-leaf/ | App overview |
| Privacy policy | https://nothal.github.io/new-leaf/privacy/ | App Store privacy policy URL |
| Support | https://nothal.github.io/new-leaf/support/ | App Store support URL |

[Issues](https://github.com/nothal/new-leaf/issues) on this repository are the support
contact for people using the app.

## Updating the pages

The pages are edited in the app's project, in its `Site/` folder, and published here from
there. Don't edit them in this repository directly; changes here would be overwritten.

```sh
# from the app's project
git subtree split --prefix Site -b site-pages
git push https://github.com/nothal/new-leaf.git site-pages:main --force
```
