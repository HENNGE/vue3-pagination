# Vue 3 Pagination

A Vue 3 component for pagination.

## Table of Contents

* [Demo](#demo)
* [Installation](#installation)
* [Getting Started](#getting-started)
  * [Import Component](#import-component)
  * [How to use](#how-to-use)
* [Props and attributes](#props-and-attributes)
* [Events](#events)
* [Slots](#slots)
* [Advanced Usage](#advanced-usage)
* [FAQ](#faq)
* [License](#license)
* [Contact](#contact)

## Demo
![Demo](https://raw.githubusercontent.com//HENNGE/vue3-pagination/master/demo-2.gif)


## Installation

Package is available on NPM: https://www.npmjs.com/package/vue3-pagination

```sh
// with npm
npm install @hennge/vue3-pagination
```

```sh
// with yarn
yarn add @hennge/vue3-pagination
```

The component is packaged mainly for use with bundlers, if you require a browser build - post an issue.


## Getting Started

### Import component
```js
import VPagination from "@hennge/vue3-pagination";
import "@hennge/vue3-pagination/dist/vue3-pagination.css";

export default {
  ...
  components: {
    VPagination
  }
  ...
}
```

With the Composition API (`<script setup>`):
```vue
<script setup lang="ts">
import { ref } from 'vue';
import VPagination from '@hennge/vue3-pagination';
import '@hennge/vue3-pagination/dist/vue3-pagination.css';

const page = ref(1);

function onPageChange(newPage: number) {
  console.log('Page changed to', newPage);
  // fetch your data here
}
</script>
```

### How to use
```vue
<template>
  <v-pagination
    v-model="page"
    :pages="10"
    :range-size="1"
    active-color="#DCEDFF"
    @update:modelValue="updateHandler"
  />
</template>
```

## Props and attributes
Main interaction with the pagination is done via `v-model` with `Number` as expected type of the value passed.

|ID|Type|Default|Description
|---|---|---|---|
|`pages`|`Number`||Total number of pages|
|`rangeSize`|`Number`|1|Number of page buttons shown either side of the current page. Only takes effect when total pages exceed the calculated minimum display threshold (`5 + rangeSize × 2`). If all pages fit within this threshold, all page numbers are shown.|
|`activeColor`| `String` |#DCEDFF|Background color of the current page|
|`hideFirstButton`| `Boolean` |false|Hide the button to go to the first page|
|`hideLastButton`| `Boolean` |false|Hide the button to go to the last page|


## Events
|ID|Output|Description|
|---|---|---|
|`update:modelValue`|`Number`|The current page has been updated|


## Slots

You can replace any of the four navigation icons with your own content using named slots. Each slot exposes an `isActive` boolean so your custom icon can reflect the enabled/disabled state.

| Slot name | Exposed | Description |
|---|---|---|
| `first-page-icon` | `{ isActive: boolean }` | Icon for the "go to first page" control |
| `prev-page-icon` | `{ isActive: boolean }` | Icon for the "go to previous page" control |
| `next-page-icon` | `{ isActive: boolean }` | Icon for the "go to next page" control |
| `last-page-icon` | `{ isActive: boolean }` | Icon for the "go to last page" control |

### Example — custom icons with active state styling

```vue
<template>
  <v-pagination v-model="page" :pages="20">
    <template #first-page-icon="{ isActive }">
      <span :style="{ opacity: isActive ? 1 : 0.3 }">⏮</span>
    </template>
    <template #prev-page-icon="{ isActive }">
      <span :style="{ opacity: isActive ? 1 : 0.3 }">◀</span>
    </template>
    <template #next-page-icon="{ isActive }">
      <span :style="{ opacity: isActive ? 1 : 0.3 }">▶</span>
    </template>
    <template #last-page-icon="{ isActive }">
      <span :style="{ opacity: isActive ? 1 : 0.3 }">⏭</span>
    </template>
  </v-pagination>
</template>
```

### Example — using a custom SVG component

```vue
<template>
  <v-pagination v-model="page" :pages="20">
    <template #prev-page-icon="{ isActive }">
      <MyCustomArrowIcon :class="isActive ? 'icon--active' : 'icon--disabled'" />
    </template>
  </v-pagination>
</template>
```

If you only override some slots, the remaining controls keep their default icons.


## Advanced Usage

### Listening to page changes (Composition API)

```vue
<script setup lang="ts">
import { ref, watch } from 'vue';
import VPagination from '@hennge/vue3-pagination';
import '@hennge/vue3-pagination/dist/vue3-pagination.css';

const page = ref(1);

// Recommended: watch the model value and react to changes
watch(page, (newPage) => {
  fetchData(newPage);
});

async function fetchData(p: number) {
  const res = await fetch(`/api/items?page=${p}`);
  // ...
}
</script>

<template>
  <v-pagination v-model="page" :pages="totalPages" />
</template>
```

You can also use `@update:modelValue` directly on the component — both approaches work identically.

### Hiding first/last buttons

```vue
<v-pagination
  v-model="page"
  :pages="10"
  :hide-first-button="true"
  :hide-last-button="true"
/>
```

### Custom active page color

```vue
<v-pagination v-model="page" :pages="10" active-color="#FF6B6B" />
```


## FAQ

**Q: Why are all page numbers shown even though I set `:range-size="2"`?**

`rangeSize` controls how many pages appear *around* the current page when the total page count is large enough to require truncation with `…` ellipsis. Truncation only kicks in when `total pages > 5 + (rangeSize × 2)`. With `rangeSize=2` this threshold is 9, so if you have 8 pages or fewer all numbers are always shown — no ellipsis needed.

---

**Q: The `@update` event doesn't fire on page click**

The event to listen for is `@update:modelValue`, not `@update`. Use `v-model` (which binds `update:modelValue` automatically) and optionally watch the ref, or listen with the full event name:

```vue
<v-pagination v-model="page" :pages="10" @update:modelValue="onPageChange" />
```

---

**Q: How do I use `v-pagination` inside a `<script setup>` component?**

Import and use it directly — no need to register in a `components` object:

```vue
<script setup>
import VPagination from '@hennge/vue3-pagination';
import '@hennge/vue3-pagination/dist/vue3-pagination.css';
import { ref } from 'vue';
const page = ref(1);
</script>

<template>
  <VPagination v-model="page" :pages="10" />
</template>
```

---

**Q: Can I skip page numbers or show only a subset?**

The component does not support arbitrary page skipping. You can control the visible window around the current page via `:range-size`. To hide certain pages entirely you would need to pre-process your page count and map the component's output value back to your logical page.

---

**Q: How do I control the width/size of page number buttons?**

Override the `.Page` CSS class in your own stylesheet after importing the component CSS. Because the component uses scoped styles, target it with a deep selector:

```css
/* In your global stylesheet or with :deep() in a scoped block */
.your-wrapper :deep(.Page) {
  width: 32px;
  height: 32px;
  font-size: 16px;
}
```


## License

[MIT](https://opensource.org/licenses/MIT)

Copyright © 2020 - Present, Julian Springaux

## Contact

* [Send me an email](mailto:julian.printemps@gmail.com)
* [Contact me through my website](https://julian-printemps.web.app/)
