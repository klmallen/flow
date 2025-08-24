<script setup>
import { ref, computed } from 'vue'
import { VueFlow, useVueFlow } from '@vue-flow/core'
import { Background } from '@vue-flow/background'
import { initialEdges, initialNodes } from './initial-elements.js'
import ImageNode from './components/ImageNode.vue'
import Sidebar from './components/Sidebar.vue'
import CustomConnectionLine from './components/CustomConnectionLine.vue'

const nodes = ref(initialNodes)
const edges = ref(initialEdges)

const { addNodes, project, onConnect, addEdges, getSelectedElements } = useVueFlow()

// This computed property will dynamically return the single selected element, or null.
const selectedElement = computed(() => {
  const selected = getSelectedElements.value
  return selected.length === 1 ? selected[0] : null
})

onConnect((connection) => {
  addEdges([{
    ...connection,
    animated: true,
    label: 'New Edge',
    style: { stroke: '#6F3381' },
  }])
})

let id = 0

const onDragOver = (event) => {
  event.preventDefault()
  if (event.dataTransfer) {
    event.dataTransfer.dropEffect = 'move'
  }
}

const onDrop = (event) => {
  const nodeInfoString = event.dataTransfer?.getData('application/vueflow')
  if (!nodeInfoString) return

  const nodeInfo = JSON.parse(nodeInfoString)
  const { x, y } = project({ x: event.clientX, y: event.clientY - 40 })

  const newNode = {
    id: `node-${id++}`,
    type: nodeInfo.type,
    position: { x, y },
    data: { url: nodeInfo.url, label: 'New Image' }, // Add default label
  }

  addNodes([newNode])
}
</script>

<template>
  <a-layout id="app-layout">
    <a-layout-sider width="250" theme="light" class="sider-panel">
      <Sidebar />
    </a-layout-sider>

    <a-layout-content id="canvas-container">
      <VueFlow :nodes="nodes" :edges="edges" fit-view-on-init :delete-key-code="['Backspace', 'Delete']" @dragover="onDragOver" @drop="onDrop">
        <template #node-imageNode="props">
          <ImageNode :data="props.data" />
        </template>

        <template #connection-line="props">
          <CustomConnectionLine :source-x="props.sourceX" :source-y="props.sourceY" :target-x="props.targetX" :target-y="props.targetY" />
        </template>

        <Background />
      </VueFlow>
    </a-layout-content>

    <a-layout-sider v-if="selectedElement" width="300" theme="light" class="sider-panel">
      <div class="panel-content">
        <!-- Node Properties Panel -->
        <div v-if="selectedElement.type === 'imageNode'">
          <h3>图片节点属性</h3>
          <a-form layout="vertical">
            <a-form-item label="节点 ID">
              <a-input :value="selectedElement.id" disabled />
            </a-form-item>
            <a-form-item label="节点标签">
              <a-input v-model:value="selectedElement.data.label" />
            </a-form-item>
            <a-form-item label="图片 URL">
              <a-input v-model:value="selectedElement.data.url" />
            </a-form-item>
          </a-form>
        </div>

        <!-- Edge Properties Panel -->
        <div v-else>
          <h3>连线属性</h3>
          <a-form layout="vertical">
            <a-form-item label="连线 ID">
              <a-input :value="selectedElement.id" disabled />
            </a-form-item>
            <a-form-item label="连线标签">
              <a-input v-model:value="selectedElement.label" />
            </a-form-item>
            <a-form-item label="连线颜色">
              <a-input v-model:value="selectedElement.style.stroke" />
            </a-form-item>
            <a-form-item label="动画效果">
              <a-switch v-model:checked="selectedElement.animated" />
            </a-form-item>
          </a-form>
        </div>
      </div>
    </a-layout-sider>
  </a-layout>
</template>

<style>
#app-layout, #canvas-container {
  height: 100vh;
}

#canvas-container {
  display: flex;
  flex-direction: column;
}

#canvas-container .vue-flow {
  flex-grow: 1;
  height: 100%;
}

.sider-panel {
  border-right: 1px solid #eee;
}

.sider-panel[data-v-sider-collapsed="false"] + .ant-layout-content {
  border-left: 1px solid #eee;
}

.panel-content {
  padding: 15px;
}

.panel-content h3 {
  font-weight: bold;
  margin-bottom: 15px;
}
</style>
