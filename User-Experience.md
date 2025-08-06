## Skip to Main Content

<p align="center">
  <img 
    src="./assets/design-annotated/skip-nav.png" 
    alt="">
</p>

The first link within each page is the "skip to main content". Visually hidden, until the
first tab key is pressed. This link for bypassing the navigation links when navigating
fully with the keyboard.

## Navigation

The navigation bar has two forms: a mobile and a desktop version. Both include a visual
pseudo-element to indicate which page is currently active. Additionally, a coloured and
filled version of the given icon. For screen readers, the `aria-current` attribute has
been implemented denoting the current page.

<p align="center">
  <img 
    src="./assets/design-annotated/header-nav.png"
    alt="">
</p>

The desktop version, specifically, is attached to the header. This is separated by the
subtle divider. It contains the icon and the page name. Even though, the pseudo-element
is small, it expands to the maximum width of the link on hover.

<p align="center">
  <img 
    src="./assets/design-annotated/mobile-nav.png"
    alt="">
</p>

The mobile variant navigation is fixed towards the bottom of the screen, dettached from
the header. This version has the same attributes, but without the visible labels. There is
increased padding for an easier hitbox on touch screen devices.

## Focal Point

<p align="center">
  <img 
    src="./assets/design-annotated/highlight-focal.png"
    alt="">
</p>

The focal point is main content the end-user is drawn to, when the page has loaded. This
is highlighted as it is the role and title that I've given myself. It should be the
first thing the end-user notices.

## Link Styles

<p align="center">
  <img 
    src="./assets/design-annotated/link.png"
    alt="">
</p>

The linkable text includes multiple style, dependant on the state. The standard state for
clickable content is that it must include the underline text decoration and have the
pointer cursor on hover. 

The hover state changes the colour subtly to the accent green, but increases the thickness
of the underline for more visual clarity. For users that use the tab-key, will have a
different distinct style of an amber coloured outline; this stands out from the rest on
purpose.

## Reference to Experimental Blok

<p align="center">
  <img 
    src="./assets/design-annotated/xbk-reference.png"
    alt="">
</p>

This small graphic in the hero section is a reference to one of my other projects -
[Experimental Blok](https://github.com/harshjayprakash/experimental-blok). This follows
the same visual style of a series of boxes as walls, and one odd one out. The positions
of these are randomly generated every time.

## Text Variance

<p align="center">
  <img 
    src="./assets/design-annotated/text-variants.png"
    alt="">
</p>

The application includes three variants of text: the standard, highlight, and 
faded text.

The highlight version of the text is used to have certain phrases stand-out from the
regular text. This is shown in the accent green colour. This is to draw the end-user's
attention. The faded text could be seen as content that the end-user could optionally read
or skip over. This is to ensure that the user is not cognitively overloaded with
information.

All text meets the WCAG AAA standard. Decorative elements meets the AA standard as a
minimum standard.

## Project Filter

<p align="center">
  <img 
    src="./assets/design-annotated/project-filter.png"
    alt="">
</p>

The project filter system includes a series of tabs, controllable via the keyboard
arrow-keys. This design is similar to the navigation bar, but without the icons.
Additionally, the visual pseudo-element spans the full width of the button.

Above this is a badge displaying the number of projects shown, compared against the full
count. The phrases of `Showing {x} of {y} Projects` is only shown when not all the
projects are shown. In this case, the text will say `Showing All Projects`.

## Footer

<p align="center">
  <img 
    src="./assets/design-annotated/footer.png"
    alt="">
</p>

At the bottom of each page is a simple footer. The first element is always a "Back to top"
link for keyboard users. Below this, shows information about the site such as copyright,
version, technology and link to the source code.