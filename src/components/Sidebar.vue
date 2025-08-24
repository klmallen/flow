<script setup>
import { ref } from 'vue'

// A list of images for our component library
const imageList = ref([
  { url: 'https://img.alicdn.com/tfs/TB1_5Y.FFXXXXa5XpXXXXXXXXXX-48-48.png', alt: 'Server' },
  { url: 'https://img.alicdn.com/tfs/TB1x_ELFpXXXXc_XXXXXXXXXXXX-48-48.png', alt: 'Database' },
  { url: 'https://img.alicdn.com/tfs/TB1e76oFFXXXXa_XpXXXXXXXXXX-48-48.png', alt: 'Firewall' },
])

const onDragStart = (event, nodeInfo) => {
  if (event.dataTransfer) {
    // Pass the node type and image URL as a stringified JSON object
    event.dataTransfer.setData('application/vueflow', JSON.stringify(nodeInfo))
    event.dataTransfer.effectAllowed = 'move'
  }
}
</script>

<template>
  <div class="sidebar">
    <div class="description">将图片拖拽到画布上</div>
    <div class="image-library">
      <div v-for="image in imageList" :key="image.url" class="image-item">
        <img
          :src="image.url"
          :alt="image.alt"
          :draggable="true"
          @dragstart="onDragStart($event, { type: 'imageNode', url: image.url })"
        />
        <span>{{ image.alt }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.sidebar {
  padding: 15px;
}

.description {
  margin-bottom: 20px;
  color: #777;
  font-size: 0.9em;
}

.image-library {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 15px;
}

.image-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 10px;
  cursor: grab;
  transition: background-color 0.2s, box-shadow 0.2s;
}

.image-item:hover {
  background: #f0f0f0;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.image-item:active {
  cursor: grabbing;
}

.image-item img {
  width: 48px;
  height: 48px;
  margin-bottom: 8px;
}

.image-item span {
  font-size: 0.8em;
  color: #333;
}
</style>

