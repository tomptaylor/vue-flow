<script setup>
import { onMounted, ref } from "vue";
import { TableController } from "../controllers/table.js";
import { TableView } from "../views/table.js";

const tableContainer = ref(null);

onMounted(() => {
  // Use your renamed Controller and View
  const data = TableController.getMockData();
  const tableElement = TableView.renderTable(data);

  if (tableContainer.value) {
    tableContainer.value.appendChild(tableElement);
  }
});
</script>

<template>
  <div class="table-node">
    <div class="node-header">FLEET DISPATCH</div>
    <div ref="tableContainer" class="ui5-host"></div>
  </div>
</template>

<style scoped>
.table-node {
  background: #161b22;
  border: 1px solid #3498db;
  border-radius: 4px;
  overflow: hidden;
}
.node-header {
  background: #3498db;
  color: white;
  padding: 4px 8px;
  font-size: 10px;
  font-family: "Cyber", sans-serif;
}
.ui5-host {
  padding: 10px;
  background: #0d1117;
}
</style>
