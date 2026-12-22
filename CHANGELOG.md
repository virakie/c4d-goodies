# Change Log

**1.5.0** _(23.12.2026)_
- Library: search covers the whole category, a Recent collection, click the star to favourite, full name on hover, Ctrl+wheel resizes thumbnails. **Folders...** can also remove a folder from the library.
- Library: offers to switch the scene to Redshift when it isn't the render engine. An unplugged drive no longer empties the library.
- Library: materials are no longer dragged out of the panel. Click one to put it on the selected objects.
- Library: smoother scrolling, going back to a collection is instant, and nothing runs while the panel is a hidden tab.
- Eyeballer: **Snapshot** (or S) freezes the current frame as the reference for before / after. Drop an image on the panel to use it as the reference. Pasted references survive a restart.
- Eyeballer: stops capturing while its tab is hidden, and only recalculates when the image changes. One unreadable image can no longer freeze the panel.
- Render Regions: the frame is only drawn in views that look through the render camera. Esc cancels Frame Range.
- PuzzleMatte: Build is one undo step, AOVs included.
- Image As Plane: colours match the image instead of being brightened by lights, and transparent images become cut-outs (Redshift).
- Localize Textures: a second run no longer overwrites the backup of the original scene.
- Removed Timelapse.

**1.4.1** _(16.12.2026)_
- Library: materials build again in Cinema 4D 2027, which refused to set up a material before it was in the scene.
- Ease: more exact key timing, clearer messages when a curve or selection can't be used, locked layers are skipped, and it asks before replacing or deleting a preset.
- Eyeballer and Library: docked panels can be made much shorter. Eyeballer scrolls when it runs out of room.
- Removed Tune.

**1.4.0** _(01.10.2026)_
- Eyeballer: a tonal balance meter (Shadow / Mid / Light) above the Brightness and Light & Shadow views, with targets under Options > Balance target: 60/30/10, Low-key, High contrast, Spotlight, Moody even, Mid-key and High-key. The tip names the tone that is furthest off and what to change in the lighting.
- Eyeballer: finds the render inside the Redshift RenderView reliably, including dark-grey and black backgrounds.
- Eyeballer: says why when the engine fails to start (Help > Open engine log), remembers scope height and Adjustments, and keeps menus and floating windows over the viewport out of the analysis.

**1.3.0** _(27.09.2026)_
- Added Ease: a curve editor for keyframe easing. Bezier, Custom (multi-point), Bounce, Elastic and Steps tabs, a speed graph, live preview, Apply / Copy / Paste Reversed on the selected keys, and a preset library with profiles (import / export).

**1.2.0** _(27.09.2026)_
- Added Library: one browser for materials (built as OpenPBR), HDRIs, imperfections, light maps, gobos, bokeh, IES and LUTs. It replaces HDRI; the HDRI command still opens it.
- Eyeballer: views and scopes survive docking and tabbing.

**1.1.0** _(27.09.2026)_
- Added Eyeballer and Timelapse.
- Render Regions: Fit to Selection follows the camera's current position.

**1.0.0** _(27.09.2026)_
- First public release: Axis, Snap to Floor, Solo, Camera Toggle, Render Regions, Rename, Icon Color, Image As Plane, HDRI, PuzzleMatte, Localize Textures.
