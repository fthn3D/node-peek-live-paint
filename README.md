# Node Peek Live Paint

**Live thumbnail previews for shader nodes in Blender, updating while you texture paint.**

By **fthn3d** · version 0.13.1 · Blender 4.2+

Node Peek draws a rendered thumbnail above your shader nodes, so you can see what
each node does without plugging it into the output. Previews are rendered by a
separate background Blender process, and your shader graph is never modified.

## Install

1. Download `node_peek_live_paint-0.13.1.zip` from the **Releases** page.
2. Blender → Edit → Preferences → Add-ons → **Install from Disk…** → pick the zip.
3. Enable it, then open a Shader Editor on an object with a node material.

## Features

- **Selected Nodes** (default) or **All Nodes** preview modes.
- **Hold to peek**: in Selected Nodes mode, hold **Alt+Q** over any node.
- **Big Preview** of the active node in a corner of the editor. It can be
  pinned, and Image Texture nodes show instantly without rendering.
- **Texture paint auto update**, including unsaved and packed images, with UDIM
  tile selection.
- **Unsaved image reminder** with Save / Pack All.
- Pin previews, resize them per node (25–300%), and normalize out-of-range data.
- Works inside node groups.

## Where to find the controls

- **Peek** button in the Shader Editor header.
- Sidebar (**N**) → **Node Peek** tab, with *Node Preview*, *Big Preview*,
  *Texture Paint* and *Shortcuts* sections.
- The eye button in the header turns previews on and off.

## Shortcuts

| Shortcut | Action |
|---|---|
| Alt+Q (hold) | Peek at the node under the cursor |
| Alt+E | Pie menu |
| Ctrl+Shift+P | Pin / unpin selected node previews |
| Ctrl+Alt+P | Pin / unpin the Big Preview |

Click a key in the **Shortcuts** section to change it.

## Notes

- Saving painted images is still up to you: use **Save / Pack All Painted
  Images**, then save the .blend.
- Previews use the Standard view transform, so they can differ from AgX/Filmic.
- Collapsed nodes are skipped, and only material shader trees are supported.
- If previews do not appear, check `worker.log` (its path is printed in Blender's
  console) or press **Refresh**.

## License

GPL-3.0-or-later, see [LICENSE](LICENSE). Based on Node Peek by mlstr0m,
modified by fthn3d. 
