
- [Current Issues](#current-issues)
  - [The light-dark function](#use-of-the-light-dark-css-function)
  - [The page position on navigation](#page-position-will-not-reset-on-navigation)
  - [The image load time](#images-may-take-a-while-to-load)
  - [The icon load time](#material-icons-may-take-a-while-to-load)
- [Archived Issues](#archived-issues)
  - [The alpha route](#the-non-public-alpha-route)


## Current Issues

| Summary | Status | Last Updated |
| :------ | :----- | :----------- |
| Use of the `light-dark` css function. | Confirmed | 12-08-2025 |
| Page position will not reset on navigation. | Confirmed | 12-08-2025 |
| Images may take a while to load. | Confirmed | 12-08-2025 |
| Material Icons may take a while to load. | Confirmed | 12-08-2025 |

### Use of the `light-dark` css function

The `light-dark` function, although has full browser support, may not be compatible with
older browser versions. The [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/light-dark#browser_compatibility) states that this feature is "newly available" with a 2024 baseline.

The best solution is to ensure that user updates to the latest version of their preferred browser.


### Page position will not reset on navigation

The current implementation of links may cause the issue of not scrolling the page to the
top when navigating. This is because of the component library using a generic
`component` tag instead of `RouterLink` or `a`.

**v4006.2.0**: The Button Component has been updated to use semantic HTML and the router scrolls the page up on navigation. However, this issue currently persists in the Mobile version of Firefox (for Android, iOS has not be verified). This is not can issue on the Windows Desktop version.

### Images may take a while to load

The images used on the site use the PNG or JPG format, which require more bandwidth than
the recommended AVIF or WEBP formats.

**Next Steps**: These new formats will be added with the previous as a compability
fallback.

### Material Icons may take a while to load

The material icons, when first loading may be partially available or show their text
versions.

**v4006.2.0**: The full stylesheet is no longer used (`index` and `fill` variants only). This has been a minor performance improvement.

## Archived Issues

| Summary | Status | Last Updated |
| :------ | :----- | :----------- |
| The non-public `/alpha` route. | Resolved | 12-08-2025 |


### The non public alpha route

This route has been removed from the router as of v4006.2.0. If the user attempts to navigate to `/alpha` the not found page will be displayed.
