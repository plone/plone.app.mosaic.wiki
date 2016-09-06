# Roadmap

Make Mosaic and its dependencies part of Plone core. Do it step by step and not as one big gulp.

## Packages involved

* plone.app.tiles
* plone.app.blocks
* plone.app.drafts
* plone.app.standardtiles/with plone.app.layout changed
* plone.app.mosaic

## Overview

- Change content layout registration to FTI
    - deprecate old way to to register: https://github.com/plone/plone.app.mosaic/issues/262

- Start with plone.app.tiles, plone.app.blocks in a plip that just includes them into plone with no OOTB integration.
    - merge plone.app.blocks into plone.app.tiles
    - plone.tiles should not need to be merged
    - this can go in a 5.x release

- Plip plone.app.drafts support
    - this can go in a 5.x release

- Plip integration of plone.app.standardtiles into plone.app.layout
    - viewlets and tiles have same base classes containing the logic behind, share templates
    - provide site-, content-layouts in plone.app.layout

- Mosaic!
    - ship mosaic as an addon of Plone 5.x

- Switch to content/site layouts
    - this is a new major Plone release
    - in CMFPlone or plone.app.layout

- Provide alternative/replacement for portlet managers that is based off of tiles
  - meta tiles, a tile that renders/manages a list of tiles
  - already an implementation in castle.cms

- deprecate viewlets/portlets

- Plip mosaic as default for all types and replacement for portlet managers
    - using layouts
    - no more viewlets, portlets
    - no more default pages(root is the only exception I think)
    - no more display menu

- profit
