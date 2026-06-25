# p-tree

**[Industry · Part Software Group · 2024]**

A recursive Vue 3 tree-view component built for production use. Supports single/multi-select, accordion mode, icon-only layout, loading states, and deeply nested trees with full keyboard accessibility.

## Features

- Single and multiple selection modes
- Accordion mode — only one branch open at a time
- Parent-node selection with all-leaves toggle
- Icon-only layout for sidebar navigation
- Per-node loading, disabled, and expanded states
- Animated expand/collapse transitions
- WAI-ARIA compliant (`role="tree"`, `aria-expanded`, `aria-selected`)
- Fully customizable via slots and CSS custom properties

## Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `options` | `Array` | required | Tree data array |
| `modelValue` | `Array` | `[]` | Selected nodes (v-model) |
| `multiple` | `Boolean` | `false` | Allow multi-select |
| `selectable` | `Boolean` | `true` | Enable selection |
| `accordionMode` | `Boolean` | `false` | Only one branch open at a time |
| `selectableParent` | `Boolean` | `false` | Allow parent node selection |
| `parentSelectionStyle` | `Boolean` | `false` | Highlight parent when all children selected |
| `collapseChildren` | `Boolean` | `false` | Collapse children on parent collapse |
| `alwaysOpen` | `Boolean` | `false` | Keep all branches expanded |
| `iconOnly` | `Boolean` | `false` | Compact icon-only layout |
| `disableBranchNodes` | `Boolean` | `false` | Prevent selecting branch nodes |
| `isExpanded` | `Boolean` | `true` | Default expansion state |
| `emptyMessage` | `String` | `'موردی یافت نشد.'` | Empty state message |

## Events

| Event | Payload | Description |
|-------|---------|-------------|
| `update:modelValue` | `Array` | Selected node list changed |
| `nodeClick` | `{ node, index }` | Node clicked |
| `nodeExpand` | `{ node, index }` | Node expanded |
| `nodeCollapse` | `{ node, index }` | Node collapsed |

## Node Data Shape

```js
{
  id: 1,
  label: 'Documents',
  icon: 'folder',
  isExpanded: true,
  disabled: false,
  loading: false,
  selectable: true,
  children: [
    { id: 2, label: 'Resume.pdf', icon: 'file' }
  ]
}
```

## Basic Usage

```vue
<template>
  <TreeView v-model="selected" :options="tree" multiple />
</template>

<script setup>
import TreeView from './src/App.vue'

const selected = ref([])
const tree = ref([
  {
    id: 1,
    label: 'Root',
    children: [
      { id: 2, label: 'Child A' },
      { id: 3, label: 'Child B' }
    ]
  }
])
</script>
```

## Setup

```bash
pnpm install
pnpm dev
pnpm test:unit
```

## Stack

- Vue 3 (Composition API, `<script setup>`)
- Vite 6
- Vitest
- SCSS with CSS custom properties for theming
