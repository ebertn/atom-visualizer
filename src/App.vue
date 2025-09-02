<script setup>
import { ref } from 'vue';
import PeriodicTable from './components/PeriodicTable.vue';
import AtomVisualizer from './components/AtomVisualizer.vue';
import elementsData from './data/elements.json';

// Find Gold (atomic number 79) for default view
const goldRaw = elementsData.elements.find(el => el.number === 79);
const defaultElement = goldRaw ? {
    name: goldRaw.name,
    symbol: goldRaw.symbol,
    atomicNumber: goldRaw.number,
    massNumber: Math.round(goldRaw.atomic_mass),
    electronsPerShell: goldRaw.shells,
    period: goldRaw.period,
    group: goldRaw.group
} : null;

const selectedElement = ref(defaultElement);
const isDrawerOpen = ref(false); // State for drawer visibility

function handleElementSelect(element) {
  selectedElement.value = element;
  isDrawerOpen.value = false; // Close drawer on selection
}

function toggleDrawer() {
  isDrawerOpen.value = !isDrawerOpen.value;
}

</script>

<template>
  <div id="app-container">
    <!-- Main Visualizer Area -->
    <AtomVisualizer :selected-element="selectedElement" class="atom-visualizer-main" />

    <!-- Panel Toggle Button -->
    <button @click="toggleDrawer" class="panel-toggle-btn" title="Select Element">
      &#9776; <!-- Hamburger icon -->
    </button>

    <!-- Floating Panel for Periodic Table -->
    <transition name="fade">
      <div v-if="isDrawerOpen" class="floating-panel">
        <div class="panel-content">
            <PeriodicTable @element-selected="handleElementSelect" />
        </div>
      </div>
    </transition>

    <!-- No Mask Needed -->

  </div>
</template>

<style>
/* Global Reset & Fullscreen Base */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html,
body,
#app { /* Target the element Vue mounts to */
  height: 100%;
  width: 100%;
  overflow: hidden; /* Prevent scrollbars on body */
  font-family: sans-serif; /* Simple default font */
}
</style>

<style scoped>
#app-container {
  position: relative; /* Needed for absolute/fixed children positioning */
  width: 100%;
  height: 100%;
  background-color: #000; /* Default background if visualizer doesn't cover */
  overflow: hidden; /* Prevent accidental scrollbars */
}

.atom-visualizer-main {
  width: 100%;
  height: 100%;
  position: absolute; /* Take up full space */
  top: 0;
  left: 0;
  /* Ensure AtomVisualizer itself has no conflicting background/borders */
}

/* Panel Toggle Button */
.panel-toggle-btn {
  position: fixed;
  top: 20px;
  /* Move button to top-left */
  left: 20px;
  right: auto; /* Remove right positioning */
  z-index: 1002; /* Above panel */
  background-color: rgba(255, 255, 255, 0.8);
  border: 1px solid #ccc;
  border-radius: 4px;
  padding: 8px 12px;
  cursor: pointer;
  font-size: 20px; /* Adjust icon size */
  line-height: 1;
}

.panel-toggle-btn:hover {
    background-color: rgba(255, 255, 255, 1);
}


/* Floating Panel Styles */
.floating-panel {
  position: fixed;
  top: 60px; /* Adjust top position after removing header */
  left: 20px;
  width: auto; /* Let content determine width */
  max-width: 90vw; /* Prevent excessive width */
  max-height: calc(100vh - 70px); /* Adjust max-height */
  background-color: transparent;
  z-index: 1001; /* Below button */
  display: flex;
  flex-direction: column;
  overflow: hidden; /* Clip content */
}

.panel-content {
    overflow-y: auto; /* Allow scrolling for periodic table */
    padding: 5px;
    flex-grow: 1;
}

/* Fade Transition */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* Remove scaling previously applied to periodic table */
:deep(.periodic-table-container) {
    transform: none;
    transform-origin: initial;
    margin-bottom: 0;
    border: none;
    background-color: transparent; /* Ensure this is transparent */
    padding: 0;
}
/* Adjust grid within drawer if needed */
:deep(.periodic-table-grid) {
    grid-template-columns: repeat(18, minmax(45px, 1fr)); /* Smaller tiles for drawer */
    grid-template-rows: repeat(7, minmax(45px, 1fr));
    gap: 2px;
    min-width: auto; /* Remove min-width */
}
:deep(.element-tile) {
    min-height: 45px;
    font-size: 0.7em;
}
:deep(.element-tile .symbol) {
    font-size: 1em;
}
:deep(.element-tile .name) {
    font-size: 0.55em;
}

</style>
