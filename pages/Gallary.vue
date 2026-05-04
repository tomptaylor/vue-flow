<script setup>
import { ref, markRaw } from "vue";
import { VueFlow } from "@vue-flow/core";
import "@vue-flow/core/dist/style.css";
import "@vue-flow/core/dist/theme-default.css";
import TableNode from "../components/TableNode.vue";

// Map your "Tableview" widget to a node type
const nodeTypes = {
  tableWidget: markRaw(TableNode),
};

const nodes = ref([
  {
    id: "1",
    type: "tableWidget",
    position: { x: 50, y: 50 },
    // No data needed here since the component handles its own controller
  },
]);
</script>

<template>
  <div style="width: 100vw; height: 100vh">
    <VueFlow :nodes="nodes" :node-types="nodeTypes" :fit-view-on-init="true" />
  </div>
</template>

<style>
/* Reset and Fullscreen */
body,
html,
#app {
  margin: 0;
  height: 100%;
  overflow: hidden;
  background: #0d1117;
}

.canvas-wrapper {
  width: 100vw;
  height: 100vh;
}

.vue-flow__container {
  background-color: #0d1117;
}
</style>
