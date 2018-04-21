[Mathigon](https://mathigon.org) is a mathematics education platform that uses interactive content together with machine learning to make learning more engaging and effective. This repository contains all the content, code and media asset for the different chapters.

## Chapter Structure

Every chapter consists of a few different components:

* `content.md` contains the source code and metadata for every chapter. It is written in a [custom extension](content.md) of [Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).
* `functions.js` contains all chapter-specific JavaScript code.
* `styles.less` contains all chapter-specific styles, in [LESS](http://lesscss.org/) format.
* `hints.yaml` (optional) contains any messages that can be sent by Mathigon's virtual personal tutor.
* `concepts.yaml` (optional) contains parts of Mathigon's internal knowledge tree for this topic.

The [shared folder](tree/master/content/shared) contains biographies, glossary and assets used by multiple chapters.

Every chapter is divided into multiple steps, each with a unique ID. These IDs are used as function names in `functions.js` when exporting the setup code for every section.