<script setup>
import { ref, reactive, onMounted, computed } from 'vue'

// Primitive refs for input fields
const newItem = ref('')
const newQuantity = ref(1)

// Reactive object for inventory state
const inventory = reactive({
  items: [],
})

// Computed total count (sum of all quantities)
const totalCount = computed(() => 
  inventory.items.reduce((sum, item) => sum + item.quantity, 0)
)

// Add item to inventory
const addItem = () => {
  if (newItem.value.trim() && newQuantity.value > 0) {
    inventory.items.push({
      id: Date.now(),
      name: newItem.value.trim(),
      quantity: newQuantity.value,
      createdAt: new Date().toLocaleTimeString()
    })
    newItem.value = '' // Reset input using .value
    newQuantity.value = 1 // Reset quantity
  }
}

// Remove item from inventory
const removeItem = (id) => {
  inventory.items = inventory.items.filter(item => item.id !== id)
}

// Increment quantity
const incrementQuantity = (id) => {
  const item = inventory.items.find(item => item.id === id)
  if (item) {
    item.quantity++
  }
}

// Decrement quantity
const decrementQuantity = (id) => {
  const item = inventory.items.find(item => item.id === id)
  if (item && item.quantity > 1) {
    item.quantity--
  }
}

// Simulate API fetch in onMounted
onMounted(() => {
  // Simulated API data fetch
  const initialItems = [
    { id: 1, name: 'Laptop', quantity: 5, createdAt: '10:00:00 AM' },
    { id: 2, name: 'Mouse', quantity: 12, createdAt: '10:05:00 AM' },
    { id: 3, name: 'Keyboard', quantity: 8, createdAt: '10:10:00 AM' }
  ]
  
  inventory.items = initialItems
})

// Handle Enter key press
const handleKeyup = (event) => {
  if (event.key === 'Enter') {
    addItem()
  }
}
</script>

<template>
  <div class="min-vh-100 bg-dark-grid py-5">
    <!-- Animated Grid Background -->
    <div class="grid-background"></div>

    <!-- Header -->
    <div class="container position-relative">
      <div class="text-center mb-5">
        <h1 class="display-4 fw-bold text-white mb-2">
          INVENTORY TRACKER
        </h1>
        <p class="lead text-white-50">Manage your items without page refreshes</p>
      </div>

      <!-- Main Card -->
      <div class="row">
        <div class="col-md-8 offset-md-2">
          <div class="card shadow-lg border-0 card-dark">
            <div class="card-body p-4">
              <!-- Input Section -->
              <div class="mb-4">
                <div class="input-group mb-3">
                  <input
                    v-model="newItem"
                    @keyup="handleKeyup"
                    type="text"
                    placeholder="Item name..."
                    class="form-control form-control-lg input-dark"
                  />
                </div>
                <div class="input-group">
                  <span class="input-group-text input-group-dark">quantity</span>
                  <input
                    v-model.number="newQuantity"
                    @keyup="handleKeyup"
                    type="number"
                    min="1"
                    placeholder="1"
                    class="form-control input-dark"
                  />
                  <button
                    @click="addItem"
                    class="btn btn-primary px-4"
                  >
                    <i class="bi bi-plus-lg"></i> ADD
                  </button>
                </div>
              </div>

              <!-- Stats Badge -->
              <div class="d-flex justify-content-center mb-4 gap-5">
                <span class="badge bg-primary fs-6 px-3 py-2 text-white">
                  {{ totalCount }} TOTAL
                </span>
                <span class="badge bg-primary fs-6 px-3 py-2 text-white">
                  {{ inventory.items.length }} UNIQUE
                </span>
              </div>

              <!-- Items List -->
              <div class="list-group list-group-dark">
                <transition-group name="list" tag="div" class="w-100">
                  <div
                    v-for="item in inventory.items"
                    :key="item.id"
                    class="list-group-item list-group-item-dark item-card"
                  >
                    <div class="row align-items-center">
                      <div class="col-md-6">
                        <h6 class="mb-1 fw-bold text-white">{{ item.name }}</h6>
                        <small class="text-info">Added: {{ item.createdAt }}</small>
                      </div>
                      <div class="col-md-6">
                        <div class="d-flex justify-content-end align-items-center gap-2">
                          <!-- Quantity Controls -->
                          <div class="quantity-control">
                            <button
                              @click="decrementQuantity(item.id)"
                              class="btn btn-sm btn-outline-secondary qty-btn"
                            >
                              −
                            </button>
                            <span class="qty-display">{{ item.quantity }}</span>
                            <button
                              @click="incrementQuantity(item.id)"
                              class="btn btn-sm btn-outline-secondary qty-btn"
                            >
                              +
                            </button>
                          </div>
                          <!-- Remove Button -->
                          <button
                            @click="removeItem(item.id)"
                            class="btn btn-sm btn-outline-danger"
                          >
                            ✕
                          </button>
                        </div>
                      </div>
                    </div>
                  </div>
                </transition-group>

                <!-- Empty State -->
                <div
                  v-if="inventory.items.length === 0"
                  class="list-group-item list-group-item-dark text-center text-muted py-5"
                >
                  <p class="mb-0">No items yet. Add one to get started!</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Dark Grid Background */
.bg-dark-grid {
  position: relative;
  background: #0a0e27;
  overflow: hidden;
}

.grid-background {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image:
    linear-gradient(rgba(30, 144, 255, 0.1) 1px, transparent 1px),
    linear-gradient(90deg, rgba(30, 144, 255, 0.1) 1px, transparent 1px);
  background-size: 50px 50px;
  pointer-events: none;
  z-index: 0;
  animation: gridFloat 20s linear infinite;
}

@keyframes gridFloat {
  0% {
    transform: translate(0, 0);
  }
  100% {
    transform: translate(50px, 50px);
  }
}

.grid-background::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: radial-gradient(circle at 20% 50%, rgba(30, 144, 255, 0.1) 0%, transparent 50%),
              radial-gradient(circle at 80% 80%, rgba(0, 255, 200, 0.05) 0%, transparent 50%);
  pointer-events: none;
}

/* Dark Theme Styling */
.card-dark {
  background: rgba(20, 30, 60, 0.8) !important;
  backdrop-filter: blur(10px);
  border-radius: 12px;
  border: 1px solid rgba(30, 144, 255, 0.2) !important;
}

.input-dark {
  background-color: rgba(255, 255, 255, 0.05) !important;
  border: 1px solid rgba(30, 144, 255, 0.3) !important;
  color: #fff !important;
}

.input-dark::placeholder {
  color: rgba(255, 255, 255, 0.5) !important;
}

.input-dark:focus {
  background-color: rgba(255, 255, 255, 0.08) !important;
  border-color: #1e90ff !important;
  box-shadow: 0 0 0 0.25rem rgba(30, 144, 255, 0.25) !important;
  color: #fff !important;
}

.list-group-dark {
  background: transparent;
}

.list-group-item-dark {
  background-color: rgba(255, 255, 255, 0.03) !important;
  border: 1px solid rgba(30, 144, 255, 0.15) !important;
  color: #fff;
}

.list-group-item-dark:hover {
  background-color: rgba(30, 144, 255, 0.1) !important;
  border-color: rgba(30, 144, 255, 0.3) !important;
}

/* Form Controls */
.form-control:focus,
.form-control-lg:focus {
  border-color: #1e90ff;
  box-shadow: 0 0 0 0.25rem rgba(30, 144, 255, 0.25);
}

.btn-primary {
  background-color: #1e90ff;
  border-color: #1e90ff;
}

.btn-primary:hover {
  background-color: #0d7fe8;
  border-color: #0d7fe8;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(30, 144, 255, 0.4);
}

.btn-primary:active {
  transform: translateY(0);
}

.btn-outline-danger:hover {
  transform: scale(1.05);
}

/* Item Card Styling */
.item-card {
  border: none !important;
  border-bottom: 1px solid rgba(30, 144, 255, 0.1) !important;
  transition: all 0.3s ease;
}

.item-card:last-child {
  border-bottom: none !important;
}

.item-card:hover {
  background-color: rgba(30, 144, 255, 0.15) !important;
  transform: translateX(4px);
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

.badge {
  border-radius: 50px;
  letter-spacing: 0.5px;
  font-weight: 600;
}

.position-relative {
  position: relative;
  z-index: 1;
}

/* Quantity Controls */
.quantity-control {
  display: flex;
  align-items: center;
  gap: 8px;
  background-color: rgba(30, 144, 255, 0.1);
  padding: 4px 8px;
  border-radius: 6px;
  border: 1px solid rgba(30, 144, 255, 0.3);
}

.qty-btn {
  min-width: 32px;
  padding: 4px 8px !important;
  font-weight: bold;
  color: #1e90ff !important;
  border-color: #1e90ff !important;
  transition: all 0.2s ease;
}

.qty-btn:hover {
  background-color: rgba(30, 144, 255, 0.2) !important;
  transform: scale(1.1);
}

.qty-display {
  min-width: 30px;
  text-align: center;
  font-weight: bold;
  color: #00d9ff;
  font-size: 1rem;
}

.input-group-dark {
  background-color: rgba(255, 255, 255, 0.05) !important;
  border: 1px solid rgba(30, 144, 255, 0.3) !important;
  color: rgba(255, 255, 255, 0.7) !important;
}

@media (max-width: 768px) {
  .display-4 {
    font-size: 2rem;
  }
  
  .grid-background {
    background-size: 40px 40px;
  }

  .row {
    flex-direction: column;
  }

  .quantity-control {
    justify-content: center;
  }
}
</style>
