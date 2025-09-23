# lab-5-accessibility

This is a project that recreates a fake website and implements accessibility features.

## Getting Started

To get started, clone this repository and run the following commands:

```bash
npm install
```
This will install the necessary dependencies for the project.

## Development

It is recommended to use the VSCode Live Server extension to run the project
locally. This will allow you to see changes in real-time as you make them. There
is no need to run a build process or refresh the page manually. Additionally,
you do not need to setup a local server to run the project.

## Testing

To run the tests for the project, run the following command:

```bash
npm test
```

## Accessibility Lab Answers

Color: The current color contrast between the green background and (almost) black text is 2.79:1. 
I changed the text to actually be black, and the background colors to `#CDE9DC`, 
which has a contrast of 16.28:1 instead.

Semantics 1: Navigating with a keyboard was weird - you end up jumping around
from the top nav bar immediately to an audio embed way down at the bottom of
the page, way up to the side bar links afterwards.
Sematics 2: Updated the html. The fun part.
Semantics 3: The `<div class="nav">` element can be changed to a `<nav>` element instead.

Images: I made the images more accessible, adding in title attributes and alt attributes.

Audio: The links to download both the MP3 and OGG versions of the audio are now on the page

Forms 1: The `aria-label` attribute will give the input a label for screen readers without needing to include a label element.
Forms 2: I added `for` attributes for the labels that should associate them with their respective inputs.

Show-Hide Button: I added a `tabindex` attribute to make it reachable via tab, and