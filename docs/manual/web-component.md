# In your own web page

`bimble-renderer` is a web component, a custom HTML tag, that shows a building model in 3D in your
page. The user turns the model and clicks an element, and your code gets an event with the
element's GlobalId, name, IFC class, storey and material.

You convert the IFC file once, before, to a `.bimbleview` file. The component reads that file with
JavaScript and WebGL2. It loads no WebAssembly and has no dependency. Its one file is about 12 kB
gzipped.

## A running example

Drag to turn the model. Click an element: the label is the page's own code, fed by the `pick` event.

<iframe src="../../demo/web-component.html" title="bimble-renderer: a running example" loading="lazy"
  style="width: 100%; height: 420px; border: 1px solid #8884; border-radius: 4px;"></iframe>

The example is one HTML file of 50 lines: [open it alone](../../demo/web-component.html), and read
[its source](https://github.com/guilbep/bimble-docs/blob/main/docs/demo/web-component.html). The model is
the demo concrete frame, 72 elements, in a `.bimbleview` file of 3,439 bytes.

It is a viewer for a page of yours. For the whole program in a browser, see [In a browser](browser.md).

## 1. Install

You need Node.js and a project with a `package.json`.

```
npm install bimble-renderer
```

## 2. Convert the IFC file

```
npx bimble-convert building.ifc building.bimbleview
```

The command prints one line, for example:

```text
convert: bytes 68059 out_bytes 3439 ms 12 elements 72 shapes 1 triangles 864 openings uncut
```

Put `building.bimbleview` where your site serves static files. Convert again when the IFC changes.

!!! note "Openings"
    This converter draws walls and slabs without their openings cut, and its line ends with
    `openings uncut`. A file from **File → Share for viewing…** or from `bimble pack`
    ([Share for viewing](viewing.md#share-for-viewing)) has the openings cut, and the component
    reads it too.

## 3. Write the tag

```html
<script type="module">
  import "bimble-renderer";
</script>

<bimble-renderer src="building.bimbleview" style="height: 60vh"></bimble-renderer>
```

- The import needs a bundler, for example Vite. Without one, give the script the path of the file:
  `<script type="module" src="node_modules/bimble-renderer/dist/bimble-renderer.js"></script>`.
- Write the closing tag. `<bimble-renderer />` does not work in HTML.
- The viewer is a block that fills its width and is 400 px high. Size it with CSS. It follows every
  change of size.
- If the file is on another site, that site must allow your page (CORS).

## 4. React to a click

```html
<script type="module">
  const viewer = document.querySelector("bimble-renderer");
  viewer.addEventListener("pick", (e) => {
    // e.detail.globalId is null for a click on empty space.
    console.log(e.detail.globalId, e.detail.element?.ifcClass, e.detail.element?.name);
  });
</script>
```

A tooltip that stays on its element while the user turns the model:

```js
const tip = document.querySelector("#tip");
let shown = null;
viewer.addEventListener("pick", (e) => {
  shown = e.detail.globalId;
  tip.textContent = e.detail.element ? `${e.detail.element.ifcClass} ${e.detail.element.name}` : "";
  place();
});
viewer.addEventListener("camera-change", place);
function place() {
  const at = shown && viewer.project(shown);
  tip.hidden = !at?.visible;
  if (at) tip.style.transform = `translate(${at.x}px, ${at.y}px)`;
}
```

`#tip` is an element of yours, positioned at the top left corner of the viewer.

## Mouse, touch and keys

| Input | Action |
|---|---|
| Drag | Turn about the point under the pointer |
| Shift + drag, or right or middle button | Pan |
| Wheel, or pinch | Zoom about the pointer |
| Click | Select (Ctrl or Shift: add or remove) |
| Double click | Fit the element |
| One finger, two fingers | Turn, pan and pinch |
| Arrow keys, `+`, `-`, `F`, `Escape` | Turn, zoom, fit, clear the selection |

The wheel zooms only after a click in the viewer, so that the page scrolls past it. The attribute
`wheel="always"` changes that, and `wheel="none"` switches the wheel off.

## Events

The data is in `event.detail`.

| Event | When | `detail` |
|---|---|---|
| `load` | The file is drawn | `elements`, `triangles`, `bytes`, `ms` |
| `error` | The file did not load | `message` |
| `progress` | Bytes arrived | `loaded`, `total` |
| `pick` | A click. Call `preventDefault()` to keep the selection as it is. | `globalId`, `element`, `x`, `y`, `clientX`, `clientY`, `point` |
| `hover` | The element under the pointer changed | As `pick`, without `point` |
| `camera-change` | The camera moved | `yaw`, `pitch`, `distance`, `target` |

## Methods and properties

| Member | Use |
|---|---|
| `elements` | All elements: `globalId`, `name`, `ifcClass`, `storey`, `material`, `family` |
| `element(globalId)` | One element, or null |
| `selection` | The selected GlobalIds |
| `select(ids)` | Select a GlobalId, a list, or null for none |
| `hide(ids)`, `show(ids?)`, `isolate(ids)` | Hide, show again, show only these |
| `fit(ids?)` | Frame these elements, or the whole model |
| `camera` | Read or set `{ yaw, pitch, distance, target }` (radians, mm) |
| `project(globalIdOrPoint)` | `{ x, y, visible }` in CSS px from the viewer's corner |
| `screenshot()` | A promise of a PNG `Blob` |

TypeScript declarations come with the package.

## Colours

```css
bimble-renderer {
  --bimble-background: #f7f7f5;
  --bimble-edge: #1a1a1c;
  --bimble-selection: #d7acb6;
}
```

## Limits of this version

- The component reads one file whole before the first picture. It is not measured on a very large model.
- It does not read property sets. The element data is the name, the IFC class, the storey and the material.
- It has no section box, no measuring and no plans. The Bimble program has them.

The package is on [npm](https://www.npmjs.com/package/bimble-renderer). The file format is specified in
[docs/spec/bimbleview.md](https://github.com/guilbep/bimble/blob/main/docs/spec/bimbleview.md).
