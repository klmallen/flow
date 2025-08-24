<script setup>
import { Handle, Position } from '@vue-flow/core'
import { NodeResizer } from '@vue-flow/node-resizer'

import '@vue-flow/node-resizer/dist/style.css'

defineProps({
  data: {
    type: Object,
    required: true,
  },
})
</script>

<template>
  <div class="image-node">
    <NodeResizer :min-width="80" :min-height="80" />
    <img :src="data.url" alt="Node Image" class="nodrag" draggable="false" />
    <div v-if="data.label" class="node-label">{{ data.label }}</div>
    <Handle type="source" :position="Position.Right" />
    <Handle type="target" :position="Position.Left" />
  </div>
</template>

<style scoped>
.image-node {
  border: 2px solid #10b981;
  border-radius: 8px;
  background-color: #fff;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: center;
  text-align: center;
  overflow: hidden;
  width: 100%;
  height: 100%;
}

.image-node img,
.node-label {
  pointer-events: none;
}

.image-node img {
  flex-grow: 1;
  width: 100%;
  height: 100%;
  object-fit: contain;
  min-height: 0;
}

.node-label {
  padding: 5px;
  font-size: 12px;
  color: #333;
  width: 100%;
  box-sizing: border-box;
}
</style>

