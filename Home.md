# Express News Style Guide v1.0.0

## Overview

The goal of this style guide is to provide a flexible framework for all Data Team graphic projects. As well as acting as a reference through this wiki, the style guide repo provides hierarchal style files that can be installed via NPM and utilized as a boilerplate styling framework for your projects.

Inspiration is pulled liberally from the [SF Chronicle](https://github.com/sfchronicle/newsapp-template) and [Texas Tribune](https://github.com/texastribune/newsapps-graphic-kit) news app templates.

This repo comes with versioning and is installable via [npm](https://www.npmjs.com/).

## Installing the style files

```sh
npm install --save-dev newsapps-styles
```

## Utilizing the style files

The style files are written in SCSS — a Sass syntax that builds on the existing CSS syntax. If you're unfamiliar with Sass or SCSS, read this [guide](http://sass-lang.com/guide) to catch up on the basics.

On its first iteration, the style files are broken into two folders – `base` and `theme`. Currently `theme` contains just one file, `graphic.scss`, which operates as a boilerplate that can be used with c3 and graphicBuilder graphics. Learn more about how `base` is structured here.

If installing via NPM, you can access the style files in your project's `.scss` files like this:
```css
@import 'node_modules/newsapps-styles/init-base';
@import 'node_modules/newsapps-styles/theme/graphic';
```