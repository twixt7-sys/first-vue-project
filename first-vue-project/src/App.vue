<script setup>
import { ref, reactive, onMounted } from 'vue'

// Primitive ref for input field
const newItem = ref('')

// Reactive object for inventory state
const inventory = reactive({
  items: [],
  totalCount: 0
})

// Add item to inventory
const addItem = () => {
  if (newItem.value.trim()) {
    inventory.items.push({
      id: Date.now(),
      name: newItem.value.trim(),
      createdAt: new Date().toLocaleTimeString()
    })
    inventory.totalCount = inventory.items.length
    newItem.value = '' // Reset input using .value
  }
}

// Remove item from inventory
const removeItem = (id) => {
  inventory.items = inventory.items.filter(item => item.id !== id)
  inventory.totalCount = inventory.items.length
}

// Simulate API fetch in onMounted
onMounted(() => {
  // Simulated API data fetch
  const initialItems = [
    { id: 1, name: 'Laptop', createdAt: '10:00:00 AM' },
    { id: 2, name: 'Mouse', createdAt: '10:05:00 AM' },
    { id: 3, name: 'Keyboard', createdAt: '10:10:00 AM' }
  ]
  
  inventory.items = initialItems
  inventory.totalCount = initialItems.length
})

// Handle Enter key press
const handleKeyup = (event) => {
  if (event.key === 'Enter') {
    addItem()
  }
}
</script>

<template>
  <div class="app-container">
    <header class="header">
      <h1>📦 Inventory Tracker</h1>
      <p class="subtitle">Manage your items without page refreshes</p>
    </header>

    <main class="content">
      <!-- Input Section -->
      <div class="input-section">
        <input
          v-model="newItem"
          @keyup="handleKeyup"
          type="text"
          placeholder="Add new item..."
          class="input-field"
        />
        <button @click="addItem" class="btn-add">ADD</button>
      </div>

      <!-- Stats -->
      <div class="stats">
        <span class="stat-badge">{{ inventory.totalCount }} Items</span>
      </div>

      <!-- Items List -->
      <div class="items-list">
        <transition-group name="list" tag="div">
          <div
            v-for="item in inventory.items"
            :key="item.id"
            class="item-card"
          >
            <div class="item-content">
              <h3 class="item-name">{{ item.name }}</h3>
              <p class="item-time">Added: {{ item.createdAt }}</p>
            </div>
            <button
              @click="removeItem(item.id)"
              class="btn-remove"
            >
              ✕
            </button>
          </div>
        </transition-group>

        <div v-if="inventory.items.length === 0" class="empty-state">
          <p>No items yet. Add one to get started!</p>
        </div>
      </div>
    </main>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.app-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
}

.header {
  text-align: center;
  color: white;
  margin-bottom: 40px;
}

.header h1 {
  font-size: 2.5rem;
  margin: 0;
  font-weight: 700;
}

.subtitle {
  font-size: 1rem;
  margin: 8px 0 0 0;
  opacity: 0.9;
}

.content {
  max-width: 600px;
  margin: 0 auto;
}

.input-section {
  display: flex;
  gap: 12px;
  margin-bottom: 30px;
}

.input-field {
  flex: 1;
  padding: 12px 16px;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  outline: none;
  transition: box-shadow 0.2s;
}

.input-field:focus {
  box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.3);
}

.btn-add {
  padding: 12px 24px;
  background: #fff;
  color: #667eea;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.btn-add:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}

.btn-add:active {
  transform: translateY(0);
}

.stats {
  display: flex;
  justify-content: center;
  margin-bottom: 24px;
}

.stat-badge {
  background: rgba(255, 255, 255, 0.2);
  color: white;
  padding: 8px 16px;
  border-radius: 20px;
  font-weight: 600;
  font-size: 0.9rem;
}

.items-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.item-card {
  background: white;
  padding: 16px;
  border-radius: 8px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s, box-shadow 0.2s;
}

.item-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
}

.item-content {
  flex: 1;
}

.item-name {
  margin: 0;
  font-size: 1.1rem;
  color: #333;
  font-weight: 600;
}

.item-time {
  margin: 4px 0 0 0;
  font-size: 0.85rem;
  color: #999;
}

.btn-remove {
  background: #ff6b6b;
  color: white;
  border: none;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 1.1rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s, transform 0.2s;
}

.btn-remove:hover {
  background: #ff5252;
  transform: scale(1.1);
}

.empty-state {
  text-align: center;
  padding: 40px 20px;
  color: rgba(255, 255, 255, 0.7);
  font-size: 1.1rem;
}

/* Vue Transitions */
.list-enter-active,
.list-leave-active {
  transition: all 0.3s ease;
}

.list-enter-from {
  opacity: 0;
  transform: translateX(-30px);
}

.list-leave-to {
  opacity: 0;
  transform: translateX(30px);
}

.list-move {
  transition: transform 0.3s ease;
}
</style>
