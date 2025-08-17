<template>
  <div class="tree-view" :class="{ 'tree-view--icon-only': iconOnly }" role="tree">
    <ul v-if="treeNodes.length" class="tree-view__nodes" role="group">
      <template v-for="(node, index) in treeNodes" :key="nodeAccessors.id(node) || index">
        <slot :name="`spacer-${nodeAccessors.id(node)}`">
          <div class="tree-view__spacer"></div>
        </slot>
        <li
          class="tree-view__node"
          :class="{
            'tree-view__node--selected': selectable && nodeOperations.isSelected(node),
            'tree-view__node--leaf': nodeAccessors.isLeaf(node),
            'tree-view__node--disabled': !nodeAccessors.isSelectable(node),
            'tree-view__node--expanded': nodeAccessors.isExpanded(node),
            'tree-view__node--loading': nodeAccessors.isLoading(node),
            'tree-view__node--view-only': !selectable,
          }"
          role="treeitem"
          :aria-expanded="
            nodeAccessors.hasChildren(node) ? nodeAccessors.isExpanded(node) : undefined
          "
          :aria-selected="selectable ? nodeOperations.isSelected(node) : undefined"
          :aria-disabled="!nodeAccessors.isSelectable(node)"
        >
          <template v-if="nodeAccessors.isLeaf(node)">
            <div class="tree-view__node-content" @click.stop="handleNodeClick(node, index)">
              <div class="tree-view__node-main">
                <slot name="global-icon" :node="node">
                  <slot :name="`icon-${nodeAccessors.id(node)}`" :node="node">
                    <svg-loader
                      v-if="nodeAccessors.icon(node)"
                      :name="nodeAccessors.icon(node)"
                      class="tree-view__node-icon"
                      :class="{ 'tree-view__node-icon--loading': nodeAccessors.isLoading(node) }"
                      aria-hidden="true"
                    />
                  </slot>
                </slot>

                <slot name="global-content" :node="node">
                  <slot :name="`content-${nodeAccessors.id(node)}`" :node="node">
                    <div v-if="!iconOnly" class="tree-view__node-label">
                      {{ nodeAccessors.label(node) }}
                    </div>
                  </slot>
                </slot>
              </div>

              <slot name="arrow" :node="node">
                <svg-loader
                  v-if="nodeAccessors.hasChildren(node) && !iconOnly"
                  name="arrow-right"
                  class="tree-view__node-arrow"
                  :class="{
                    'tree-view__node-arrow--loading': nodeAccessors.isLoading(node),
                    'tree-view__node-arrow--expanded': nodeAccessors.isExpanded(node),
                  }"
                  aria-hidden="true"
                />
              </slot>
            </div>
          </template>
          <template v-else>
            <slot
              name="parent-node"
              :node="node"
              :index="index"
              :handle-click="(e) => handleNodeClick(node, index, e)"
              :is-selected="nodeOperations.isSelected(node)"
              :is-expanded="nodeAccessors.isExpanded(node)"
              :is-loading="nodeAccessors.isLoading(node)"
              :is-disabled="!nodeAccessors.isSelectable(node)"
              :children="nodeAccessors.children(node)"
              :selected-nodes="selectedNodes"
              :emit="emit"
            >
              <div class="tree-view__node-content" @click.stop="handleNodeClick(node, index)">
                <div class="tree-view__node-main">
                  <slot name="global-icon" :node="node">
                    <slot :name="`icon-${nodeAccessors.id(node)}`" :node="node">
                      <svg-loader
                        v-if="nodeAccessors.icon(node)"
                        :name="nodeAccessors.icon(node)"
                        class="tree-view__node-icon"
                        :class="{ 'tree-view__node-icon--loading': nodeAccessors.isLoading(node) }"
                        aria-hidden="true"
                      />
                    </slot>
                  </slot>

                  <slot name="global-content" :node="node">
                    <slot :name="`content-${nodeAccessors.id(node)}`" :node="node">
                      <div v-if="!iconOnly" class="tree-view__node-label">
                        {{ nodeAccessors.label(node) }}
                      </div>
                    </slot>
                  </slot>
                </div>

                <slot name="arrow" :node="node">
                  <svg-loader
                    v-if="nodeAccessors.hasChildren(node) && !iconOnly"
                    name="arrow-right"
                    class="tree-view__node-arrow"
                    :class="{
                      'tree-view__node-arrow--loading': nodeAccessors.isLoading(node),
                      'tree-view__node-arrow--expanded': nodeAccessors.isExpanded(node),
                    }"
                    aria-hidden="true"
                  />
                </slot>
              </div>
            </slot>

            <slot name="children-wrapper" :node="node">
              <Transition name="dropdown">
                <div
                  v-if="nodeAccessors.isExpanded(node) && nodeAccessors.hasChildren(node)"
                  class="tree-view__children"
                  role="group"
                >
                  <slot name="indentation-space">
                    <div class="tree-view__indentation-space"></div>
                  </slot>
                  <TreeView
                    v-model="selectedNodes"
                    :disable-branch-nodes="props.disableBranchNodes"
                    :options="nodeAccessors.children(node)"
                    :always-open="props.alwaysOpen"
                    :multiple="props.multiple"
                    :accordion-mode="props.accordionMode"
                    :selectable="props.selectable"
                    :collapse-children="props.collapseChildren"
                    :selectable-parent="props.selectableParent"
                    :parent-selection-style="props.parentSelectionStyle"
                    :icon-only="props.iconOnly"
                    @node-click="(node) => emit('nodeClick', node)"
                    class="tree-view--nested"
                    @node-expand="
                      (event) => {
                        emit('nodeExpand', event)
                        if (event.node) {
                          nodeOperations.setExpanded(event.node, true)
                        }
                      }
                    "
                    @node-collapse="
                      (event) => {
                        emit('nodeCollapse', event)
                        if (event.node) {
                          nodeOperations.setExpanded(event.node, false)
                        }
                      }
                    "
                  >
                    <template v-for="(_, name) in $slots" #[name]="slotData">
                      <slot :name="name" v-bind="slotData"></slot>
                    </template>
                  </TreeView>
                </div>
              </Transition>
            </slot>
          </template>
        </li>
      </template>
    </ul>

    <slot v-else name="empty" :message="props.emptyMessage">
      <p class="tree-view__empty-message" role="status">{{ props.emptyMessage }}</p>
    </slot>
  </div>
</template>

<script setup>
import { ref, computed, watch, nextTick, onBeforeUnmount, onMounted, defineExpose } from 'vue'

// =========================================
// Types & Interfaces
// =========================================
/**
 * @typedef {Object} TreeNode
 * @property {string|number} id - Unique identifier for the node
 * @property {string} label - Display text for the node
 * @property {string} [icon] - Optional icon name
 * @property {boolean} [isExpanded] - Current expansion state
 * @property {boolean} [disabled] - Whether the node is disabled
 * @property {TreeNode[]} [children] - Child nodes
 * @property {boolean} [loading] - Loading state for the node
 */

// =========================================
// Component Configuration
// =========================================
const props = defineProps({
  options: {
    type: Array,
    required: true,
    validator: (value) => Array.isArray(value) && value.every((node) => typeof node === 'object'),
  },
  isExpanded: { type: Boolean, default: true },
  multiple: { type: Boolean, default: false },
  emptyMessage: { type: String, default: 'موردی یافت نشد.' },
  modelValue: { type: Array, default: () => [], validator: (value) => Array.isArray(value) },
  accordionMode: { type: Boolean, default: false },
  selectable: { type: Boolean, default: true },
  collapseChildren: { type: Boolean, default: false },
  selectableParent: { type: Boolean, default: false },
  parentSelectionStyle: { type: Boolean, default: false },
  iconOnly: { type: Boolean, default: false },
  disableBranchNodes: { type: Boolean, default: false },
  alwaysOpen: { type: Boolean, default: false },
})

const emit = defineEmits([
  'nodeClick',
  'update:modelValue',
  'nodeSelect',
  'nodeDeselect',
  'nodeExpand',
  'nodeCollapse',
])

// =========================================
// State Management
// =========================================
const treeNodes = ref([])
const selectedNodes = computed({
  get: () => (Array.isArray(props.modelValue) ? props.modelValue : []),
  set: (value) => emit('update:modelValue', value),
})

// =========================================
// Node Property Accessors
// =========================================
const nodeAccessors = {
  // Basic Properties
  id: (node) => node.id,
  label: (node) => node.label,
  icon: (node) => node.icon,

  // State Properties
  isExpanded: (node) => node.isExpanded ?? props.isExpanded,
  isDisabled: (node) => node.disabled ?? false,
  isLoading: (node) => node.loading || false,

  // Collection Properties
  children: (node) => node.children || [],
  hasChildren: (node) => nodeAccessors.children(node)?.length > 0,
  isLeaf: (node) => !nodeAccessors.hasChildren(node),

  // Computed Properties
  isSelectable: (node) => {
    if (node.selectable !== undefined) {
      return node.selectable
    }
    return !nodeAccessors.isDisabled(node) && !nodeAccessors.isLoading(node) && props.selectable
  },
  isMultiple: (node) => node.multiple ?? props.multiple,
  isAccordionMode: (node) => node.accordionMode ?? props.accordionMode,
  isCollapseChildren: (node) => node.collapseChildren ?? props.collapseChildren,
  isSelectableParent: (node) => node.selectableParent ?? props.selectableParent,
  isParentSelectionStyle: (node) => node.parentSelectionStyle ?? props.parentSelectionStyle,
  isIconOnly: (node) => node.iconOnly ?? props.iconOnly,
}

// =========================================
// Node State Management
// =========================================
const nodeOperations = {
  setExpanded: (node, value) => {
    node.isExpanded = value
  },

  setDisabled: (node, value) => {
    node.disabled = value
  },

  setLoading: (node, value) => {
    node.loading = value
  },

  toggleExpanded: (node) => {
    const currentState = nodeAccessors.isExpanded(node)
    nodeOperations.setExpanded(node, !currentState)
  },

  isSelected: (node) => {
    if (!Array.isArray(props.modelValue)) return false

    const isParentNode = nodeAccessors.hasChildren(node)
    if (isParentNode) {
      return props.parentSelectionStyle && treeNavigation.hasSelectedChildren(node)
    }

    return selectedNodes.value.some((selected) => selected?.id === nodeAccessors.id(node))
  },
}

// =========================================
// Tree Navigation
// =========================================
const treeNavigation = {
  findNodeById: (nodes, targetId) => {
    for (const node of nodes) {
      if (nodeAccessors.id(node) === targetId) return node

      if (!nodeAccessors.hasChildren(node)) continue

      const found = treeNavigation.findNodeById(nodeAccessors.children(node), targetId)
      if (found) return found
    }
    return null
  },

  findNode: (nodes, callback) => {
    for (const node of nodes) {
      if (callback(node)) return node

      if (!nodeAccessors.hasChildren(node)) continue

      const found = treeNavigation.findNode(nodeAccessors.children(node), callback)
      if (found) return found
    }
    return null
  },

  findParentNodes: (nodes, targetId, parents = []) => {
    for (const node of nodes) {
      if (!nodeAccessors.hasChildren(node)) continue

      const hasTargetChild = nodeAccessors
        .children(node)
        .some((child) => nodeAccessors.id(child) === targetId)

      if (hasTargetChild) {
        return [...parents, node]
      }

      const found = treeNavigation.findParentNodes(nodeAccessors.children(node), targetId, [
        ...parents,
        node,
      ])

      if (found.length) return found
    }
    return []
  },

  getAllLeafNodes: (node) => {
    if (!nodeAccessors.hasChildren(node)) return [node]

    const leafNodes = []
    const processNode = (currentNode) => {
      if (!nodeAccessors.hasChildren(currentNode)) {
        leafNodes.push(currentNode)
        return
      }

      nodeAccessors.children(currentNode).forEach(processNode)
    }

    processNode(node)
    return leafNodes
  },

  hasSelectedChildren: (node) => {
    if (!nodeAccessors.hasChildren(node)) return false

    const leafNodes = treeNavigation.getAllLeafNodes(node)
    return leafNodes.every((leaf) =>
      selectedNodes.value.some((selected) => selected.id === nodeAccessors.id(leaf))
    )
  },

  isParentOfSelected: (node) => {
    if (!nodeAccessors.hasChildren(node)) return false

    return nodeAccessors
      .children(node)
      .some((child) => nodeOperations.isSelected(child) || treeNavigation.isParentOfSelected(child))
  },
}

// =========================================
// Tree State Management
// =========================================
const treeState = {
  setExpanded: (node, value) => nodeOperations.setExpanded(node, value),
  isExpanded: (node) => nodeAccessors.isExpanded(node),
  hasChildren: (node) => nodeAccessors.hasChildren(node),
  isSelected: (node) => nodeOperations.isSelected(node),

  traverseNodes: (nodes, callback) => {
    nodes.forEach((node) => {
      callback(node)
      if (treeState.hasChildren(node)) {
        treeState.traverseNodes(nodeAccessors.children(node), callback)
      }
    })
  },

  collapseChildren: (node) => {
    if (!treeState.hasChildren(node)) return

    nodeAccessors.children(node).forEach((child) => {
      treeState.setExpanded(child, false)
      treeState.collapseChildren(child)
    })
  },

  closeOtherParentNodes: (nodes, currentNode) => {
    nodes.forEach((node) => {
      if (node === currentNode || !treeState.hasChildren(node)) return

      treeState.setExpanded(node, false)
      treeState.closeOtherParentNodes(nodeAccessors.children(node), currentNode)
    })
  },

  expandParentsOfSelected: (nodes) => {
    const hasSelectedChild = (node) => {
      if (!treeState.hasChildren(node)) return false

      return nodeAccessors
        .children(node)
        .some((child) => treeState.isSelected(child) || hasSelectedChild(child))
    }

    treeState.traverseNodes(nodes, (node) => {
      if (!treeState.hasChildren(node)) return

      const shouldExpand = props.selectableParent
        ? hasSelectedChild(node)
        : nodeAccessors.children(node).some((child) => treeState.isSelected(child))

      if (shouldExpand) {
        treeState.setExpanded(node, true)
        // Recursively expand parent nodes
        const parentNodes = treeNavigation.findParentNodes(nodes, nodeAccessors.id(node))
        parentNodes.forEach((parent) => treeState.setExpanded(parent, true))
      }
    })
  },

  collapseNonSelectedParents: (nodes) => {
    const hasSelectedChild = (node) => {
      if (!treeState.hasChildren(node)) return false

      return nodeAccessors
        .children(node)
        .some((child) => treeState.isSelected(child) || hasSelectedChild(child))
    }

    treeState.traverseNodes(nodes, (node) => {
      if (!treeState.hasChildren(node)) return

      const shouldCollapse = props.selectableParent
        ? !hasSelectedChild(node)
        : !nodeAccessors.children(node).some((child) => treeState.isSelected(child))

      if (shouldCollapse && node.isExpanded !== true) {
        treeState.setExpanded(node, false)
      }
    })
  },

  initializeNodeState: (node) => {
    if (node.isExpanded === true) {
      treeState.setExpanded(node, true)
      return
    }

    if (node.isExpanded === false) {
      treeState.setExpanded(node, false)
      return
    }

    if (nodeAccessors.isExpanded(node) && treeState.hasChildren(node)) {
      treeState.setExpanded(node, true)
    }
  },

  setInitialExpandedState: (nodes) => {
    nodes.forEach((node) => {
      if (node.isExpanded === true) {
        treeState.setExpanded(node, true)
        if (nodeAccessors.hasChildren(node)) {
          treeState.setInitialExpandedState(nodeAccessors.children(node))
        }
      } else if (node.isExpanded === false) {
        treeState.setExpanded(node, false)
      } else if (props.alwaysOpen && treeState.hasChildren(node)) {
        treeState.setExpanded(node, true)
        treeState.setInitialExpandedState(nodeAccessors.children(node))
      }
    })
    treeState.expandParentsOfSelected(nodes)
  },

  updateExpandedState: (nodes) => {
    treeState.expandParentsOfSelected(nodes)
    treeState.collapseNonSelectedParents(nodes)
  },
}

// =========================================
// Selection Strategies
// =========================================
const selectionStrategies = {
  single: {
    select: (node, selected) => {
      if (nodeAccessors.hasChildren(node)) {
        const leafNodes = treeNavigation.getAllLeafNodes(node)
        const hasSelectedLeaf = leafNodes.some((leaf) =>
          selected.some((s) => s.id === nodeAccessors.id(leaf))
        )

        // In single mode, we don't allow deselection
        return hasSelectedLeaf ? selected : leafNodes
      }

      // In single mode, we don't allow deselection
      return selected.some((s) => s.id === nodeAccessors.id(node)) ? selected : [node]
    },
  },

  multiple: {
    select: (node, selected) => {
      if (nodeAccessors.hasChildren(node)) {
        const leafNodes = treeNavigation.getAllLeafNodes(node)
        const hasSelectedLeaf = leafNodes.some((leaf) =>
          selected.some((s) => s.id === nodeAccessors.id(leaf))
        )

        if (hasSelectedLeaf) {
          // Remove all leaf nodes from selection
          return selected.filter((s) => !leafNodes.some((leaf) => leaf.id === s.id))
        } else {
          // Add all leaf nodes to selection
          return [...selected, ...leafNodes]
        }
      }

      const isSelected = selected.some((s) => s.id === nodeAccessors.id(node))
      if (isSelected) {
        // Remove the node from selection
        return selected.filter((n) => n.id !== nodeAccessors.id(node))
      } else {
        // Add the node to selection
        return [...selected, node]
      }
    },
  },
}

// =========================================
// Node Actions
// =========================================
const nodeActions = {
  select: (node) => {
    if (!props.selectable) return

    const strategy = props.multiple ? selectionStrategies.multiple : selectionStrategies.single
    selectedNodes.value = strategy.select(node, props.modelValue || [])
  },

  expand: (node, index) => {
    nodeOperations.setExpanded(node, true)
    emitExpansionEvents(node, index)
  },

  toggle: (node, index) => {
    const wasExpanded = nodeAccessors.isExpanded(node)

    if (props.accordionMode && !wasExpanded) {
      treeState.closeOtherParentNodes(treeNodes.value, node)
    }

    nodeOperations.toggleExpanded(node)

    if (!nodeAccessors.isExpanded(node) && props.collapseChildren) {
      treeState.collapseChildren(node)
    }

    emitExpansionEvents(node, index)
  },
}

// =========================================
// Event Handlers
// =========================================
const handleNodeClick = async (node, index) => {
  if (!nodeAccessors.isSelectable(node)) return

  const clickedNode = treeNodes.value[index]
  const isParentNode = nodeAccessors.hasChildren(clickedNode)

  isParentNode ? handleParentNodeClick(clickedNode, index) : handleLeafNodeClick(clickedNode, index)
}

const handleParentNodeClick = (node, index) => {
  if (!nodeAccessors.isSelectableParent(node)) {
    nodeActions.toggle(node, index)
    return
  }

  const strategy = nodeAccessors.isMultiple(node)
    ? selectionStrategies.multiple
    : selectionStrategies.single
  selectedNodes.value = strategy.select(node, selectedNodes.value)

  if (treeNavigation.hasSelectedChildren(node)) {
    nodeOperations.setExpanded(node, true)
    return
  }

  if (!nodeAccessors.isExpanded(node)) {
    nodeOperations.toggleExpanded(node)
  }

  emitExpansionEvents(node, index)
}

const handleLeafNodeClick = (node, index) => {
  if (!nodeAccessors.isSelectable(node)) {
    emit('nodeClick', { node, index })
    return
  }

  const strategy = nodeAccessors.isMultiple(node)
    ? selectionStrategies.multiple
    : selectionStrategies.single
  selectedNodes.value = strategy.select(node, selectedNodes.value)

  if (!nodeAccessors.isSelectableParent(node)) {
    const parentNodes = treeNavigation.findParentNodes(treeNodes.value, nodeAccessors.id(node))
    if (parentNodes.length > 0) {
      const directParent = parentNodes[parentNodes.length - 1]
      nodeOperations.setExpanded(directParent, true)
      emitExpansionEvents(directParent, index)
    }
  }

  emit('nodeClick', { node, index })
}

const emitExpansionEvents = (node, index) => {
  const eventName = nodeAccessors.isExpanded(node) ? 'nodeExpand' : 'nodeCollapse'
  emit(eventName, { node, index })
}

// =========================================
// Watchers
// =========================================
watch(
  () => props.modelValue,
  (newValue) => {
    if (Array.isArray(newValue) && treeNodes.value) {
      nextTick(() => {
        if (props.selectableParent) {
          treeState.updateExpandedState(treeNodes.value)
        }
      })
    }
  },
  { immediate: true, deep: true }
)

watch(
  () => props.options,
  (newNodes) => {
    treeNodes.value = newNodes
    if (treeNodes.value) {
      nextTick(() => {
        treeState.setInitialExpandedState(treeNodes.value)
        if (Array.isArray(props.modelValue) && props.modelValue.length) {
          treeState.updateExpandedState(treeNodes.value)
        }
      })
    }
  },
  { immediate: true }
)

// =========================================
// Lifecycle Hooks
// =========================================
onMounted(() => {
  if (treeNodes.value) {
    // First set initial expanded state
    treeState.setInitialExpandedState(treeNodes.value)

    // Then ensure all selected nodes and their parents are expanded
    if (Array.isArray(props.modelValue) && props.modelValue.length) {
      nextTick(() => {
        // Force expand all parents of selected nodes
        props.modelValue.forEach((selectedNode) => {
          const parentNodes = treeNavigation.findParentNodes(treeNodes.value, selectedNode.id)
          parentNodes.forEach((parent) => treeState.setExpanded(parent, true))
        })
        treeState.expandParentsOfSelected(treeNodes.value)
      })
    }
  }
})

onBeforeUnmount(() => {
  treeNodes.value.forEach((node) => {
    if (!nodeAccessors.isSelectable(node)) {
      nodeOperations.setExpanded(node, false)
    }
  })
})

// =========================================
// Public API
// =========================================
const getNodeData = (node) => ({
  node,
  selectedNodes: selectedNodes.value,
})

// Expose treeNavigation for external use
defineExpose({
  treeNavigation,
})
</script>

<style lang="scss" scoped>
:root {
  /* Node Properties */
  --tree-node-padding: #{space(2)};
  --tree-node-border-radius: #{shape(xl)};
  --tree-node-transition-duration: 0.2s;
  --tree-node-transition-timing: ease;
  --tree-node-icon-size: 20px;
  --tree-node-content-padding: #{space(1)} #{space(2)};
  --tree-node-content-gap: #{space(3)};
  --tree-node-nested-padding: #{space()};
  --tree-node-nested-label-padding: #{space(4)};
  --tree-indentation-width: #{space(5)};
  --tree-leaf-gap: #{space(1)};
  --tree-spacer-height: #{space(3)};
  --tree-node-width: 100%;
  --tree-node-icon-only-width: 48px;

  /* Colors */
  --tree-background: #{color(surface)};
  --tree-text: #{color(on-surface)};
  --tree-selected-bg: #{color(primary-container)};
  --tree-selected-text: #{color(on-primary-container)};
  --tree-hover-bg: #{color(surface-variant)};
  --tree-hover-text: #{color(on-surface-variant)};
  --tree-disabled-opacity: 0.6;

  /* Transitions */
  --tree-dropdown-duration: 0.4s;
  --tree-dropdown-timing: cubic-bezier(0.4, 0, 0.2, 1);
  --tree-dropdown-max-height: 1000px;
}

// Mixins
@mixin node-state($bg-color, $text-color) {
  background-color: var($bg-color);
  border-radius: var(--tree-node-border-radius);

  .tree-view__node-label,
  .tree-view__node-arrow,
  .tree-view__node-icon {
    color: var($text-color);
  }
}

@mixin flex-center {
  @include flex(row, wrap, center, unset);
}

.tree-view {
  width: 100%;
  padding: var(--tree-padding, space(2)) 0;
  display: flex;
  flex-direction: column;

  &__nodes {
    @include flex(column, nowrap, unset, unset);
    list-style: none;
    padding: 0;
    margin: 0;
  }

  &__spacer {
    height: var(--tree-spacer-height, space(1.5));
  }

  &__node {
    width: 100%;
    padding: var(--tree-node-padding, space(1)) 0;
    transition: all var(--tree-transition-duration, 0.2s) var(--tree-transition-timing, ease);
    border-radius: var(--tree-border-radius, shape(large));
    position: relative;
    overflow: hidden;
    @include flex(column, nowrap, unset, unset);

    &--disabled {
      cursor: not-allowed;
      opacity: var(--tree-disabled-opacity, 0.6);
      pointer-events: none;
    }

    &--loading {
      cursor: wait;

      .tree-view__node-arrow,
      .tree-view__node-icon {
        animation: spin 1s linear infinite;
      }
    }

    &--view-only {
      cursor: default;

      .tree-view__node-label,
      .tree-view__node-arrow,
      .tree-view__node-icon {
        color: var(--tree-text, color(on-surface));
      }
    }

    &--selected {
      background-color: var(--tree-selected-bg, color(primary-container));

      .tree-view__node-label,
      .tree-view__node-arrow,
      .tree-view__node-icon {
        color: var(--tree-selected-text, color(on-primary-container));
      }

      &:hover {
        background-color: var(--tree-selected-bg, color(primary-container));
        opacity: 0.9;
      }

      &:active {
        background-color: var(--tree-selected-bg, color(primary-container));
        opacity: 0.8;
      }
    }

    &-main {
      @include flex(row, nowrap, center, flex-start);
      gap: var(--tree-content-gap, space(3));
      flex: 1;
      transition: all var(--tree-transition-duration, 0.2s) var(--tree-transition-timing, ease);
    }
  }

  &__node-content {
    gap: var(--tree-content-gap, space(3));
    cursor: pointer;
    color: var(--tree-text, color(on-surface));
    padding: var(--tree-content-padding, space(1) space(2));
    @include flex(row, nowrap, center, space-between);
    @include typography(body-medium);
    width: 100%;
    position: relative;
    z-index: 1;
    transition: all var(--tree-transition-duration, 0.2s) var(--tree-transition-timing, ease);
    border-radius: var(--tree-node-border-radius);
  }

  .tree-view__node--leaf:not(.tree-view__node--selected) {
    &:hover {
      background-color: var(--tree-hover-bg, color(surface-variant));

      .tree-view__node-label,
      .tree-view__node-arrow,
      .tree-view__node-icon {
        color: var(--tree-hover-text, color(on-surface-variant));
      }
    }

    &:active {
      background-color: var(--tree-hover-bg, color(surface-variant));
      opacity: 0.8;
    }
  }

  &__node-label {
    transition: color var(--tree-transition-duration, 0.2s) var(--tree-transition-timing, ease),
      transform var(--tree-transition-duration, 0.2s) var(--tree-transition-timing, ease);
  }

  &__node-arrow {
    width: var(--tree-icon-size, 20px);
    color: var(--tree-text, color(on-surface));
    transition: transform var(--tree-transition-duration, 0.2s) var(--tree-transition-timing, ease),
      color var(--tree-transition-duration, 0.2s) var(--tree-transition-timing, ease);
    @include flex(column, nowrap, center, center);
    flex-shrink: 0;
    margin-right: var(--tree-node-content-padding, space(2));
    transform: rotate(0deg);

    &--expanded {
      transform: rotate(90deg);
    }

    &--loading {
      animation: spin 1s linear infinite;
    }
  }

  &__node-icon {
    width: var(--tree-icon-size, 20px);
    height: var(--tree-icon-size, 20px);
    color: var(--tree-text, color(on-surface));
    transition: color var(--tree-transition-duration, 0.2s) var(--tree-transition-timing, ease),
      transform var(--tree-transition-duration, 0.2s) var(--tree-transition-timing, ease);

    &--loading {
      animation: spin 1s linear infinite;
    }
  }

  &__node-loading {
    width: var(--tree-icon-size, 20px);
    height: var(--tree-icon-size, 20px);
    color: var(--tree-text, color(on-surface));
    margin-right: var(--tree-content-gap, space(3));
  }

  &__node-actions {
    margin-right: auto;
    display: flex;
    align-items: center;
    gap: var(--tree-content-gap, space(3));
  }

  &__children {
    display: flex;
    flex-direction: row;
    align-items: stretch;
    overflow: hidden;
    padding: 0;
    width: 100%;
  }

  &__indentation-space {
    width: var(--tree-indentation-width, #{space(5)});
    flex: 0 0 auto;
    align-self: stretch;
    background-color: transparent;
  }

  &--nested {
    &.tree-view {
      padding: 0;
      flex: 1;
      min-width: 0;

      .tree-view__node {
        padding: var(--tree-nested-padding, #{space()});
        margin-bottom: var(--tree-leaf-gap, #{space(1)});

        &-content {
          @include typography(body-medium);
        }

        &-label {
          padding-right: var(--tree-nested-label-padding, 0);
          position: relative;
        }

        .tree-view__node-arrow {
          transform: rotate(0deg);

          &--expanded {
            transform: rotate(90deg);
          }
        }
      }
    }

    .tree-view__nodes {
      gap: 0;
    }
  }

  &__empty-message {
    color: var(--tree-text, color(on-surface));
    text-align: center;
    padding: var(--tree-padding, space(2));
    @include typography(body-large);
    font-style: italic;
    opacity: 0.7;
  }

  &--icon-only {
    width: var(--tree-node-icon-only-width);
    margin: 0 auto;

    .tree-view__node {
      width: 100%;
      padding: var(--tree-node-padding, space(1)) 0;

      &-content {
        justify-content: center;
        padding: var(--tree-content-padding, space(2));
        width: var(--tree-node-icon-only-width);
      }

      &-icon {
        margin: 0;
        width: var(--tree-icon-size, 24px);
        height: var(--tree-icon-size, 24px);
      }
    }

    .tree-view__indentation-space {
      width: var(--tree-indentation-width, #{space(3)});
    }

    &.tree-view--nested {
      width: 100%;

      .tree-view__node {
        padding: var(--tree-nested-padding, #{space(0.5)});
      }
    }

    .tree-view__children {
      width: 100%;
    }
  }

  &__dropdown-trigger {
    cursor: pointer;
    padding: space(1);
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: shape(small);
    transition: background-color 0.2s ease;

    &:hover {
      background-color: var(--tree-hover-bg, color(surface-variant));
    }
  }

  &__dropdown-content {
    background-color: var(--tree-background, color(surface));
    border-radius: var(--tree-node-border-radius);
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
    padding: space(2);
    min-width: 200px;
    max-width: 400px;
    max-height: 400px;
    overflow-y: auto;
  }

  &--dropdown {
    width: 100%;
    padding: 0;

    .tree-view__node {
      padding: space(1) space(2);
      margin: 0;
      border-radius: shape(small);

      &:hover {
        background-color: var(--tree-hover-bg, color(surface-variant));
      }
    }
  }
}

// Dropdown transitions
.dropdown {
  &-enter-active,
  &-leave-active {
    transition: all var(--tree-dropdown-duration, 0.4s)
      var(--tree-dropdown-timing, cubic-bezier(0.4, 0, 0.2, 1));
    max-height: var(--tree-dropdown-max-height, 1000px);
  }

  &-enter-from,
  &-leave-to {
    max-height: 0;
    opacity: 0;
    transform: translateY(-5px);
  }
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}
</style>
