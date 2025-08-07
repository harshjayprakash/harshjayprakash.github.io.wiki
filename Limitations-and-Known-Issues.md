- [Open Issues](#open-issues)
  - [Newly available `light-dark` css function is used](#newly-available-light-dark-css-function-is-used)
  - [The `/alpha` route is not avilable for public use](#the-alpha-route-is-not-avilable-for-public-use)
  - [Navigation may not reset page position](#navigation-may-not-reset-page-position)
  - [Images may take a while to load](#images-may-take-a-while-to-load)
  - [Material Icons may take a while to load](#material-icons-may-take-a-while-to-load)

## Open Issues

### Newly available `light-dark` css function is used

| Status | Originating Version | History |
| :----- | :------------------ | :------ |
| Confirmed | v4004.0 | N/A |

The `light-dark` function, although has full browser support, may not be compatible with
older browsers versions. For more information, visit the MDN Web Docs: <https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/light-dark#browser_compatibility>

**Resolution**: The best solution is to ensure that the user updates to the latest version
of their preferred browser.


### The `/alpha` route is not avilable for public use

| Status | Originating Version | History |
| :----- | :------------------ | :------ |
| Confirmed | v4004.0 | N/A |

A user can only navigate to this route by manually typing the address. This page is used
for internal development processes and visual component testing.

The average user will likely not come across this route, unless informed as no clickable
links are available.

**Next Steps**: The alpha route will be removed in future versions when a development
sprint has been completed.

### Navigation may not reset page position

| Status | Originating Version | History |
| :----- | :------------------ | :------ |
| Confirmed | v4005.0 | Opened: 07-08-2025 |

The current implementation of links may cause the issue of not scrolling the page to the
top when navigating. This is because of the component library using a generic
`component` tag instead of `RouterLink` or `a`.

**Next Step**: The implementation of the links will be updated to use semantic HTML
components instead of the generic version.

### Images may take a while to load

| Status | Originating Version | History |
| :----- | :------------------ | :------ |
| Confirmed | v4005.0 | Opened: 07-08-2025 |

The images used on the site use the PNG or JPG format, which require more bandwidth than
the recommended AVIF or WEBP formats.

**Next Steps**: These new formats will be added with the previous as a compability
fallback.

### Material Icons may take a while to load

| Status | Originating Version | History |
| :----- | :------------------ | :------ |
| Confirmed | v4005.0 | Opened: 07-08-2025 |

The material icons, when first loading may be partially available or show their text
versions. This is due to the material icons full stylesheet size.

**Next Steps**: Include a partial version of material icons for faster loading.