<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/banner-dark.png">
  <img alt="near-field: cursor proximity as a CSS input" src=".github/banner-light.png">
</picture>

# near-field

Cursor proximity as a CSS input.

[Demo site](https://nearfield.thilina.dev/) · [Lab](https://nearfield.thilina.dev/lab) · [npm](https://www.npmjs.com/package/near-field)

Hover is binary. CSS has nothing between "not hovering" and "hovering", so every effect either snaps on or stays off. near-field provides the continuum: one tiny import exposes how close the pointer is to an element as CSS custom properties, and ships three pre-tuned effects built on that primitive.

- `--nf`: eased proximity, 0 far away to 1 touching the element
- `--nf-x`, `--nf-y`: unit vector from the element center toward the pointer
- Zero re-renders. The field writes styles outside React's render cycle.
- One pointer listener and one rAF loop total, no matter how many elements subscribe.
- Core is about 1.5KB min+gzip; the whole package with all three components is about 3.5KB. No dependencies.
- React optional: `near-field/vue` ships a Vue 3 composable, directives, and components, and `near-field/vanilla` ships the same primitive and effects with no framework at all.

```bash
npm install near-field
```

## The primitive

`useNearField` returns a callback ref. Attach it, and the element carries the custom properties. Your CSS decides what proximity means.

```tsx
import { useNearField } from "near-field";

function Card() {
  const ref = useNearField({ radius: 140 });
  return <div ref={ref} className="card">...</div>;
}
```

```css
.card {
  /* drift 8px toward the cursor as it approaches */
  transform: translate(
    calc(var(--nf-x) * var(--nf) * 8px),
    calc(var(--nf-y) * var(--nf) * 8px)
  );
}

.card .accent {
  /* or fade something in with proximity */
  opacity: var(--nf);
}
```

### Callback mode

For effects CSS can't express, read the raw frame instead:

```tsx
const ref = useNearField({
  radius: 200,
  onFrame: ({ proximity, vector, distance, localX, localY }) => {
    // drive a canvas, WebGL uniform, SVG filter, whatever
  },
});
```

### `useNearField(options)`

| Option     | Type                          | Default | Meaning                                              |
| ---------- | ----------------------------- | ------- | ---------------------------------------------------- |
| `radius`   | `number`                      | `140`   | Distance in px at which proximity begins             |
| `onFrame`  | `(frame: FieldFrame) => void` |         | Called on each field update                          |
| `cssVars`  | `boolean`                     | `true`  | Write `--nf`, `--nf-x`, `--nf-y` on the element      |
| `disabled` | `boolean`                     | `false` | Pause the field for this element                     |

The frame: `proximity` (eased 0..1), `distance` (px from the nearest edge, 0 inside), `vector` (unit vector from center toward the pointer), `localX` / `localY` (pointer position relative to the element), `width` / `height` (cached element size).

## Packaged components

Three effects with the feel already tuned. Pick a preset instead of turning physics knobs: `feel="gentle" | "snappy" | "instant"`.

```tsx
import { Magnetic, Tilt, Glow } from "near-field";

<Magnetic strength={0.3}>
  <button>Get started</button>
</Magnetic>

<Tilt max={6}>
  <img src="/cover.png" alt="" />
</Tilt>

<Glow color="rgba(120, 170, 255, 0.3)">
  <div className="card">...</div>
</Glow>
```

**`<Magnetic>`** pulls its content toward the cursor inside the field and springs back when it leaves. Props: `strength` (0..1, default `0.3`), `radius`, `feel`, `as`.

**`<Tilt>`** tilts toward the cursor, eased in by proximity so the tilt fades in before the pointer arrives. Props: `max` (degrees, default `6`), `perspective` (default `800`), `radius`, `feel`, `as`.

**`<Glow>`** is a soft light that tracks the cursor across the element and brightens with proximity. Props: `color`, `size` (gradient radius, default `160`), `radius`, `feel`, `respectReducedMotion`, `as`.

All three render a wrapper element (`span` for Magnetic and Glow, `div` for Tilt; change it with `as`) and pass through arbitrary HTML attributes.

## Vanilla (no React)

Everything above, with no framework. Import from `near-field/vanilla` and React never enters the bundle (about 3KB min+gzip with all three effects; the React peer dependency is optional).

```js
import { nearField, magnetic, tilt, glow } from "near-field/vanilla";

// the primitive: same options as useNearField, returns a cleanup
const stop = nearField(document.querySelector(".card"), { radius: 140 });

// the effects: attach to the element you already have, returns a cleanup
magnetic(document.querySelector(".cta"), { strength: 0.3 });
tilt(document.querySelector(".cover"), { max: 6 });
glow(document.querySelector(".card"), { color: "rgba(120, 170, 255, 0.3)" });
```

`nearField(el, options)` takes `radius`, `onFrame`, and `cssVars`, exactly like the hook. The effects take the same options as their components (minus `as`; they attach to your element instead of rendering a wrapper) and share the same field, springs, reduced-motion handling, and touch press states. Every function returns a cleanup that unregisters the element and restores its inline styles.

### No bundler

The build uses only relative imports, so a plain HTML page can load it straight from a CDN. No install, no build step:

```html
<script type="module">
  import { magnetic, glow } from "https://cdn.jsdelivr.net/npm/near-field@0.3/dist/vanilla.js";

  magnetic(document.querySelector(".cta"));
  glow(document.querySelector(".card"));
</script>
```

To keep the `near-field/vanilla` import name (or point it at a local `node_modules` copy), add an import map instead:

```html
<script type="importmap">
  { "imports": { "near-field/vanilla": "https://cdn.jsdelivr.net/npm/near-field@0.3/dist/vanilla.js" } }
</script>
```

The vanilla entry also re-exports the framework-free core (`registerElement`, `computeFrame`, `createSpring`, `springPresets`, `prefersReducedMotion`, `subscribeReducedMotion`) for building custom adapters.

## Vue

The same primitive and effects for Vue 3.3 and up. Import from `near-field/vue`; React never enters the bundle (about 4.2KB min+gzip with everything; the Vue peer dependency is optional like React's).

### The composable

`useNearField(target, options)` takes a template ref (an element or a component) and writes the same custom properties. Options can be plain values, refs, or getters and stay live without re-registering. Nothing is reactive per frame, so the component never re-renders.

```vue
<script setup>
import { ref } from "vue";
import { useNearField } from "near-field/vue";

const card = ref(null);
useNearField(card, { radius: 140 });
</script>

<template>
  <div ref="card" class="card">...</div>
</template>
```

It stops on its own when the component unmounts, follows the ref through `v-if`, and returns a `stop` function for stopping early. Options: `radius`, `onFrame`, `cssVars`, `disabled`, same as the React hook. For a reactive value, opt in through the callback: `onFrame: (f) => (proximity.value = f.proximity)`.

### Directives

Attach to an element you already have. In `<script setup>` the imports register themselves.

```vue
<script setup>
import { vNearField, vMagnetic, vTilt, vGlow } from "near-field/vue";
</script>

<template>
  <div v-near-field="{ radius: 140 }" class="card">...</div>
  <button v-magnetic="{ strength: 0.3 }">Get started</button>
  <img v-tilt="{ max: 6 }" src="/cover.png" alt="" />
  <div v-glow="{ color: 'rgba(120, 170, 255, 0.3)' }" class="card">...</div>
</template>
```

The effect directives take the same options as the vanilla functions and only restart when an option value actually changes, so an inline object is fine. `v-glow` appends its overlay to the element and puts it back if a re-render replaces the element's children.

### Components

Same names, props, and defaults as the React components, including `as`.

```vue
<script setup>
import { Magnetic, Tilt, Glow } from "near-field/vue";
</script>

<template>
  <Magnetic :strength="0.3"><button>Get started</button></Magnetic>
  <Tilt :max="6"><img src="/cover.png" alt="" /></Tilt>
  <Glow color="rgba(120, 170, 255, 0.3)"><div class="card">...</div></Glow>
</template>
```

The Vue entry also exports `usePrefersReducedMotion()` (a readonly ref) and re-exports the framework-free core, like the vanilla entry.

## Input handling, by design

- **Reduced motion**: positional effects (Magnetic, Tilt) collapse to rest under `prefers-reduced-motion`. Glow is opacity-only, so it may opt in to remain with `respectReducedMotion={false}`.
- **Touch and coarse pointers**: there is no "near" on a touchscreen, so the field never activates. The packaged components degrade to a tuned press state instead.
- **SSR-safe**: nothing touches `window` at import time. Works with React 18 and 19, Vue 3.3 and up (server rendering included), or no framework.

## How it works

One module-level pointer field: a single passive `pointermove` listener and a single shared `requestAnimationFrame` loop, shared by every subscribed element and every animating spring. Elements register on mount; distances are computed against cached rects, refreshed via `ResizeObserver` and on scroll end, never per frame. Proximity is measured from the nearest edge of the element (not the center), smoothstep-eased over the radius.

Springs are a ~30 line semi-implicit Euler integrator running at a fixed 120Hz substep, so the feel is identical across display refresh rates. No animation library dependency.

The field and spring are framework-free internally; the React layer, the Vue entry, and the vanilla entry are all thin adapters over the same core.

## Support

If near-field saved you some time, you can [buy me a coffee on Ko-fi](https://ko-fi.com/itsthilinar).

## License

MIT
