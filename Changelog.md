_Changelog of in-dev version is [available here](https://github.com/Vinc3r/Polycount/blob/master/changelog-dev.md#in-development-changelog)._

## [2021.06.15](https://github.com/Vinc3r/Polycount/releases/tag/2021.06.15)

- Fix compatibility with 2.93 LTS

## [v2020.10.27](https://github.com/Vinc3r/Polycount/releases/tag/v2020.10.27)

- New: addon have now [Preferences](https://github.com/Vinc3r/Polycount/wiki/Documentation#preferences)
  - Some stats (Verts, Tris or Area) can be disabled
  - Large numbers can be trimed
- New: [fast options](https://github.com/Vinc3r/Polycount/wiki/Documentation#scene-panel) (next to Only selected checkbox)
  - Ability to select nGons objects
- Documentation moved from Readme to [Wiki](https://github.com/Vinc3r/Polycount/wiki)

## [v2020.03.23](https://github.com/Vinc3r/Polycount/releases/tag/v2020.03.23)

- Total is now shown on top of the list
- Vertex count is now more accurate

## [v2019.11.28](https://github.com/Vinc3r/Polycount/releases/tag/v2019.11.28)

- vertex buffer limit fixed (65 535 in place of 65 536, [testfile](https://github.com/Vinc3r/BlenderScripts/blob/master/_testFiles_/16b-mesh-vertex-buffer-limitation.glb) to play with [sandbox](https://sandbox.babylonjs.com/)) 
- an arrow show the current sorting way
- fix active button doing mess in sort
- deleting an object no longer thrown an error
- calculation can now be made even in edit mode
- user can choose if polycount is made in selection or whole scene
- resfresh button no longer put mess in sort
- versioning now use date
- clicking on object name not only make it active but select it also if not

## [v1.1.0](https://github.com/Vinc3r/Polycount/releases/tag/v1.1.0)

- huge performance gain: polycount is now refreshed only by user interaction, not anymore on each interface draw

## [v1.0.0](https://github.com/Vinc3r/Polycount/releases/tag/v1.0.0)

- ability to sort by name/verts/tri/area
- when passing out 16b mesh vertex buffer, `*` is shown near verts count
