<script setup>
import { onMounted, ref } from "vue";
import { TableController } from "../controllers/table.js";
import { TableView } from "../views/table.js";

// Import UI5 components
import "@ui5/webcomponents/dist/Button.js";
import "@ui5/webcomponents/dist/Dialog.js";
import "@ui5/webcomponents-icons/dist/settings.js";

const tableContainer = ref(null);
const settingsDialog = ref(null); // We only need a ref for the dialog
const isSettingsOpen = ref(false);

const openSettings = async () => {
  await customElements.whenDefined("ui5-dialog");
  const dialog =
    settingsDialog.value?.$el ||
    settingsDialog.value ||
    document.querySelector("#settingsDialog");

  if (dialog) {
    if (typeof dialog.show === "function") {
      dialog.show();
    } else {
      // Use attribute fallback without logging an error to the console
      dialog.setAttribute("open", "");
    }
    isSettingsOpen.value = true;
  }
};

const closeSettings = () => {
  const dialog =
    settingsDialog.value?.$el ||
    settingsDialog.value ||
    document.querySelector("#settingsDialog");

  if (dialog) {
    if (typeof dialog.close === "function") {
      dialog.close();
    } else {
      dialog.removeAttribute("open");
    }
    isSettingsOpen.value = false; // Now this will work because it's defined above
  }
};

onMounted(() => {
  const data = TableController.getMockData();
  const tableElement = TableView.renderTable(data);

  if (tableContainer.value) {
    tableContainer.value.appendChild(tableElement);
  }
});
</script>

<template>
  <div class="table-node">
    <div class="node-header">
      <span>FLEET DISPATCH</span>
      <!-- 2. Use @click instead of addEventListener -->
      <ui5-button
        icon="settings"
        design="Transparent"
        @click="openSettings"
      ></ui5-button>
    </div>

    <div ref="tableContainer" class="ui5-host"></div>

    <!-- 3. The Dialog uses the ref -->
    <ui5-dialog ref="settingsDialog" header-text="Table Configuration">
      <div style="padding: 1rem">
        <p>Configure Faker paths or Table filters here.</p>
      </div>
      <div slot="footer">
        <ui5-button @click="closeSettings">Close</ui5-button>
      </div>
    </ui5-dialog>
  </div>
</template>

<style scoped>
/* Your existing styles... */
.table-node {
  background: #161b22;
  border: 1px solid #3498db;
  border-radius: 4px;
  overflow: hidden;
  min-width: 400px; /* Give it some space */
}
.node-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #3498db;
  color: white;
  padding: 4px 8px;
  font-size: 10px;
}
.ui5-host {
  padding: 10px;
  background: #0d1117;
}
</style>
