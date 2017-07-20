[Mathigon](https://mathigon.org) is a mathematics education platform that uses interactive content together with machine learning to make learning more engaging and effective. This repository contains all the content, code and media asset for the different chapters.

## Structure

Every chapter is in a separate top-level directory that contains a few different components:

* `content.md`, a [Markdown](content.md) file that contains the text and HTML of the chapter;
* `functions.js`, chapter-specific code that is required by the chapter;
* `styles.less`, chapter-specific styles in LESS format;
* `glossary.json`, a JSON file that contains all glossary items specific to this chapter. These can be referenced from within `content.md`.

Chapters can also contain many additional images, media and SVG files as required.

In addition to this documentation, please look at some of the existing chapters for guidance how to structure and format each of those files.


## Shared

Content that is required by multiple chapters should be placed in the `shared/` folder. This mostly includes the text and images for biographies.