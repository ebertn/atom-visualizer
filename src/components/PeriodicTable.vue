<template>
  <div class="periodic-table-container">
    <h2>Periodic Table</h2>
    <div class="periodic-table-grid">
      <button
        v-for="element in formattedElements"
        :key="element.number"
        :title="`${element.name} (${element.number})`"
        @click="selectElement(element)"
        class="element-tile"
        :style="getElementStyle(element)"
      >
        <span class="atomic-number">{{ element.number }}</span>
        <span class="symbol">{{ element.symbol }}</span>
        <span class="name">{{ element.name }}</span>
      </button>
       <!-- Placeholders for gaps in Period 2 & 3 -->
      <div class="placeholder" style="grid-row: 2; grid-column: 3 / span 10"></div>
      <div class="placeholder" style="grid-row: 3; grid-column: 3 / span 10"></div>
      <!-- Lanthanide/Actinide placeholders (optional, as they are in group 3) -->
      <!-- <div class="placeholder" style="grid-row: 6; grid-column: 4 / span 14">Lanthanides</div> -->
      <!-- <div class="placeholder" style="grid-row: 7; grid-column: 4 / span 14">Actinides</div> -->
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
// Removed defineEmits as it's a compiler macro now
import elementsData from '../data/elements.json';

const emit = defineEmits(['element-selected']);

// Raw data from JSON
const rawElements = ref(elementsData.elements);

// Format data for the visualizer
const formattedElements = computed(() => {
  return rawElements.value
    // Filter out elements with missing data needed for visualization/layout
    .filter(el => el.number != null && el.shells != null && el.period != null && el.group != null && el.atomic_mass != null)
    .map(el => ({
      name: el.name,
      symbol: el.symbol,
      atomicNumber: el.number,
      // Round atomic mass for neutron calculation
      massNumber: Math.round(el.atomic_mass),
      // Rename shells array
      electronsPerShell: el.shells,
      period: el.period,
      group: el.group
    }));
});

function selectElement(element) {
  console.log('Selected:', element.name);
  emit('element-selected', element);
}

// Function to determine grid position
function getElementStyle(element) {
    // Handle Lanthanides/Actinides specifically if needed for separate display
    // For now, place them in group 3
    let gridColumn = element.group;
    let gridRow = element.period;

    // Basic Lanthanide/Actinide placement within main grid (Group 3)
    // if (element.atomicNumber >= 57 && element.atomicNumber <= 71) { gridColumn = 3; gridRow = 6; }
    // if (element.atomicNumber >= 89 && element.atomicNumber <= 103) { gridColumn = 3; gridRow = 7; }
    // The data already seems to have group 3 for these, so no override needed for now

    return {
        gridColumn: gridColumn,
        gridRow: gridRow,
        // Add category-based background later? e.g., :style="{...getElementStyle(element), ...getCategoryStyle(element.category)}"
    };
}

</script>

<style scoped>
.periodic-table-container {
  border: 1px solid #ccc;
  padding: 20px;
  margin-bottom: 20px;
  background-color: #f9f9f9;
  overflow-x: auto; /* Add horizontal scroll for wide table */
}

.periodic-table-grid {
  display: inline-grid; /* Use inline-grid to allow container scrolling */
  grid-template-columns: repeat(18, minmax(60px, 1fr)); /* Slightly wider minimum */
  grid-template-rows: repeat(7, minmax(60px, 1fr));    /* 7 rows for 7 periods */
  gap: 4px; /* Slightly smaller gap */
  /* justify-content: center; /* Might not work well with inline-grid */
  /* max-width: 1000px; */
  min-width: calc(18 * 64px); /* Ensure minimum width */
  margin: 0 auto;
  padding-bottom: 10px; /* Space for scrollbar */
}

.element-tile {
  border: 1px solid #aaa;
  background-color: #fff;
  padding: 5px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: background-color 0.2s, transform 0.2s;
  min-height: 60px;
  text-align: center;
  font-size: 0.9em; /* Adjust font size for smaller tiles */
}

.element-tile:hover {
  background-color: #e0e0e0;
  transform: scale(1.05);
  z-index: 1; /* Bring hovered tile to front */
  position: relative; /* Needed for z-index */
}

.atomic-number {
  font-size: 0.7em;
  align-self: flex-start;
  margin-left: 2px;
  opacity: 0.7;
}

.symbol {
  font-size: 1.2em;
  font-weight: bold;
  margin: 2px 0;
}

.name {
  font-size: 0.65em;
  word-break: break-word;
  line-height: 1.1;
}

.placeholder {
    /* background-color: #eee; */
    /* border: 1px dashed #ccc; */
    font-size: 0.8em;
    color: #bbb;
    display: flex;
    align-items: center;
    justify-content: center;
}

</style> 