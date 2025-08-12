
- [Skip link](#skip-link)
- [Navigation](#navigation)
- [Focal point](#focal-point)
- [Link styles](#link-styles)
- [Box decoration](#box-decoration)
- [Text variance](#text-variance)
- [Project filter](#project-filter)
- [Footer](#footer)

## Skip link

<p align="center">
  <img 
    src="./assets/design-annotated/ppw-feature-skip-nav.png" 
    alt="Skip Navigation Link - Annotated"
    title="Skip Navigation Link - Annotated">
</p>

The first link on each page is labelled "Skip to main content". Visually hidden until the
first tab key is pressed. This link allows you to bypass the navigation links when
navigating fully with the keyboard.

## Navigation

The navigation bar has two forms: a mobile and a desktop version. Both include a visual
pseudo-element to indicate which page is currently active, and additionally, a filled
version of the given icon. For screen readers, the `aria-current` attribute has been
implemented to denote the current page.

<p align="center">
  <img 
    src="./assets/design-annotated/ppw-feature-desktop-nav.png"
    alt="Desktop Navigation and Header - Annotated"
    title="Desktop Navigation and Header - Annotated">
</p>

The desktop version, specifically, is attached to the header, separated by a subtle
divider. It contains the icon and the page name. Despite the small size of the
pseudo-element, it expands to the maximum width of the link when on hover.

<p align="center">
  <img 
    src="./assets/design-annotated/ppw-feature-mobile-nav.png"
    alt="Mobile Navigation - Annotated"
    title="Mobile Navigation - Annotated">
</p>

The mobile variant navigation is fixed towards the bottom of the screen, detached from the
header. This version has the same attributes, but without the visible labels. There is
increased padding for an easier hitbox on touch screen devices.

## Focal point

<p align="center">
  <img 
    src="./assets/design-annotated/ppw-feature-focal-point.png"
    alt="Headline Title, Focal Point - Annotated"
    title="Headline Title, Focal Point - Annotated">
</p>

The focal point is the main content that the end-user is to notice when the page has
loaded. This is highlighted as it is the role and title that I've given myself.

## Link styles

<p align="center">
  <img 
    src="./assets/design-annotated/ppw-feature-link-variants.png"
    alt="Link Styled - Annotated"
    title="Link Styled - Annotated">
</p>

Link text includes multiple style variants, depending on the state. The underline text
decoration is applied permanently, as well as the pointer cursor on hover.

The hover state changes the colour subtly to the accent green, but increases the thickness
of the underline for more visual clarity. The focus effect (for keyboard users) will be
distinctly different to the cursor hover effect - an amber outline.

## Box decoration

<p align="center">
  <img 
    src="./assets/design-annotated/ppw-feature-xbk-ref.png"
    alt="Box Hero Decoration - Annotated"
    title="Box Hero Decoration - Annotated">
</p>

This small graphic in the hero section is a reference to one of my other projects - 
[Experimental Blok](https://github.com/harshjayprakash/experimental-blok). This follows
the same visual style of a series of boxes, as walls, and one odd one out. The positions
of these are randomly generated every time.

## Text variance

<p align="center">
  <img 
    src="./assets/design-annotated/ppw-feature-text-variants.png"
    alt="Text Style Variance - Annotated"
    title="Text Style Variance - Annotated">
</p>

The application includes three variants of text: the default, highlight, and faded text.

The highlighted text version is used to draw the user’s attention to certain phrases from
the regular text. This is shown in the accent green colour. This is to draw the end-user's
attention. The faded text could be seen as content that the end-user could optionally read
or skip over. This is to ensure that the user is not cognitively overloaded with
information.

All text meets the WCAG AAA standard. Decorative elements meet the AA standard as a
minimum standard.

## Project filter

<p align="center">
  <img 
    src="./assets/design-annotated/ppw-feature-filter.png"
    alt="Project Filter and Counter - Annotated"
    title="Project Filter and Counter - Annotated">
</p>

The filter is a tab-list system, navigable via the arrow keys. Similar to the navigation
bar, but without the icons. The visual underline spans the full width of the tab.

Above this is a badge displaying the number of projects shown, compared against the full
count. The phrase `Showing {x} of {y} Projects` is only shown when not all the projects
are shown. In this case, the text will say `Showing All Projects`. Screen readers will
always display the number of projects.

## Footer

<p align="center">
  <img 
    src="./assets/design-annotated/ppw-feature-footer.png"
    alt="Footer - Annotated"
    title="Footer - Annotated">
</p>

At the bottom of each page is a simple footer. The first element is always a "Back to top"
link for keyboard users. This component’s purpose is to convey information about the site,
including copyright, version, technology and the link to the source code.