<template>
  <div class="reservation-page py-5">
    <div class="container">
      <div class="text-center mb-5">
        <h1 class="page-title">Reserve Your Table</h1>
        <p class="page-subtitle">Select your preferred spot in The Ville.</p>
      </div>

      <div class="row g-5">
        <!-- Left Column: The Interactive Floor Plan -->
        <div class="col-lg-7">
          <div class="floor-plan-container shadow-lg">
            <div class="floor-plan">
              <!-- Architectural Elements -->
              <div class="entrance-tag">ENTRANCE</div>
              <div class="bar-area">
                <span class="bar-text">THE GRILL & BAR</span>
              </div>
              <div class="kitchen-door">Kitchen</div>

              <!-- Interactive Tables -->
              <button 
                v-for="table in tables" 
                :key="table.id"
                class="restaurant-table"
                :class="{ 
                  'selected-table': selectedTable === table.id,
                  'table-round': table.type === 'round',
                  'table-rect': table.type === 'rect'
                }"
                :style="{ top: table.y + '%', left: table.x + '%' }"
                @click="selectTable(table.id)"
              >
                <span class="table-number">T{{ table.id }}</span>
                <span class="table-pax">{{ table.pax }} pax</span>
              </button>
            </div>
          </div>
          <p class="text-center mt-3 text-muted" style="font-style: italic;">
            Click on an available table on the map to begin your reservation.
          </p>
        </div>

        <!-- Right Column: The Booking Form -->
        <div class="col-lg-5">
          <div class="booking-form-card shadow-lg p-4 p-md-5">
            <h3 class="form-header mb-4">Booking Details</h3>
            
            <form @submit.prevent="submitBooking">
              <!-- Selected Table Display -->
              <div class="mb-4 text-center selected-display p-3" :class="{'has-selection': selectedTable}">
                <span v-if="!selectedTable">No Table Selected</span>
                <span v-else class="fw-bold">Table {{ selectedTable }} Selected</span>
              </div>

              <!-- Form Inputs -->
              <div class="mb-3">
                <label class="form-label">Name</label>
                <input type="text" v-model="booking.name" class="custom-input" placeholder="e.g., John Doe" required>
              </div>

              <div class="row">
                <div class="col-md-6 mb-3">
                  <label class="form-label">Number of Pax</label>
                  <select v-model="booking.pax" class="custom-input" required>
                    <option value="" disabled>Select...</option>
                    <option v-for="n in 8" :key="n" :value="n">{{ n }} Person{{ n > 1 ? 's' : '' }}</option>
                  </select>
                </div>
                <div class="col-md-6 mb-3">
                  <label class="form-label">Date</label>
                  <input type="date" v-model="booking.date" class="custom-input" required>
                </div>
              </div>

              <div class="mb-4">
                <label class="form-label">Time</label>
                <input type="time" v-model="booking.time" class="custom-input" required>
              </div>

              <button type="submit" class="btn custom-btn w-100" :disabled="!selectedTable">
                Confirm Reservation
              </button>
            </form>
          </div>
        </div>
      </div>
    </div>

    <!-- Booking Approved Popup Overlay -->
    <div v-if="showPopup" class="popup-overlay d-flex align-items-center justify-content-center">
      <div class="popup-card text-center p-5 shadow-lg">
        <h2 class="popup-title mb-3">Reservation Confirmed!</h2>
        <div class="popup-divider mb-4"></div>
        <p class="popup-text">Thank you, <strong>{{ booking.name }}</strong>.</p>
        <p class="popup-text">We have reserved <strong>Table {{ selectedTable }}</strong> for <strong>{{ booking.pax }} guests</strong>.</p>
        <p class="popup-text">We look forward to hosting you on <strong>{{ booking.date }}</strong> at <strong>{{ booking.time }}</strong>.</p>
        
        <button @click="resetBooking" class="btn custom-outline-btn mt-4">Close</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Our interactive table map data
const tables = ref([
  // Round tables near the entrance
  { id: 1, type: 'round', pax: 2, x: 20, y: 75 },
  { id: 2, type: 'round', pax: 2, x: 45, y: 75 },
  { id: 3, type: 'round', pax: 2, x: 70, y: 75 },
  
  // Rectangular tables in the middle
  { id: 4, type: 'rect', pax: 4, x: 20, y: 50 },
  { id: 5, type: 'rect', pax: 4, x: 45, y: 50 },
  { id: 6, type: 'rect', pax: 4, x: 70, y: 50 },
  
  // Premium larger tables near the Bar
  { id: 7, type: 'rect', pax: 6, x: 20, y: 25 },
  { id: 8, type: 'rect', pax: 6, x: 45, y: 25 },
])

// Reactive states for the form
const selectedTable = ref(null)
const showPopup = ref(false)
const booking = ref({
  name: '',
  pax: '',
  date: '',
  time: ''
})

// Functions
const selectTable = (id) => {
  selectedTable.value = id
}

const submitBooking = () => {
  if (selectedTable.value) {
    showPopup.value = true
  } else {
    alert("Please select a table from the floor plan first.")
  }
}

const resetBooking = () => {
  showPopup.value = false
  selectedTable.value = null
  booking.value = { name: '', pax: '', date: '', time: '' }
}
</script>

<style scoped>
/* Scoped variables strictly matching your theme */
.reservation-page {
  --deep-red: #8B0000; 
  --cream: #e9d8be;
  --dark-charcoal: #222222;
  --border-color: #d1bfae; /* A slightly darker cream for borders */
  
  background-color: var(--cream);
  min-height: 100vh;
  font-family: 'Lora', serif;
  color: var(--dark-charcoal);
  padding-bottom: 4rem;
}

/* Typography */
.page-title {
  font-family: 'Great Vibes', cursive;
  font-size: 4.5rem;
  color: var(--deep-red);
  text-shadow: 1px 1px 2px rgba(0,0,0,0.1);
}

.page-subtitle {
  font-size: 1.2rem;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--dark-charcoal);
}

.form-header {
  font-family: 'Lora', serif;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 2px;
  border-bottom: 2px solid var(--deep-red);
  padding-bottom: 10px;
  display: inline-block;
}

/* =========================================
   FLOOR PLAN STYLING
========================================= */
.floor-plan-container {
  background-color: var(--dark-charcoal);
  border: 4px solid var(--deep-red);
  border-radius: 8px;
  padding: 20px;
  position: relative;
  overflow: hidden;
}

.floor-plan {
  position: relative;
  width: 100%;
  height: 500px;
  background-color: rgba(255, 255, 255, 0.03); /* Subtle texture */
  border: 2px dashed rgba(233, 216, 190, 0.2); /* Faded cream grid border */
}

/* Room Landmarks */
.entrance-tag {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  background-color: var(--cream);
  color: var(--dark-charcoal);
  padding: 5px 30px;
  font-weight: bold;
  letter-spacing: 2px;
  border-top-left-radius: 4px;
  border-top-right-radius: 4px;
}

.bar-area {
  position: absolute;
  top: 0;
  right: 0;
  width: 100%;
  height: 60px;
  background-color: #111;
  border-bottom: 3px solid var(--deep-red);
  display: flex;
  align-items: center;
  justify-content: center;
}

.bar-text {
  color: var(--cream);
  letter-spacing: 4px;
  text-transform: uppercase;
  font-size: 1.2rem;
  opacity: 0.8;
}

.kitchen-door {
  position: absolute;
  top: 80px;
  left: 0;
  writing-mode: vertical-rl;
  text-orientation: mixed;
  color: #888;
  border-right: 2px solid #888;
  padding: 10px 5px;
  letter-spacing: 2px;
  text-transform: uppercase;
  font-size: 0.8rem;
}

/* Tables */
.restaurant-table {
  position: absolute;
  background-color: var(--cream);
  border: 2px solid var(--dark-charcoal);
  box-shadow: 0 4px 6px rgba(0,0,0,0.3);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s ease;
  transform: translate(-50%, -50%); /* Centers the table on its x/y coordinates */
}

.restaurant-table:hover {
  transform: translate(-50%, -50%) scale(1.1);
  box-shadow: 0 6px 12px rgba(0,0,0,0.5);
}

.table-round {
  width: 70px;
  height: 70px;
  border-radius: 50%;
}

.table-rect {
  width: 90px;
  height: 70px;
  border-radius: 8px;
}

.table-number {
  font-weight: bold;
  font-size: 1.1rem;
  color: var(--dark-charcoal);
}

.table-pax {
  font-size: 0.7rem;
  color: #555;
}

/* Selected State */
.selected-table {
  background-color: var(--deep-red) !important;
  border-color: var(--cream) !important;
  transform: translate(-50%, -50%) scale(1.15) !important;
  z-index: 10;
}

.selected-table .table-number,
.selected-table .table-pax {
  color: var(--cream);
}

/* =========================================
   FORM STYLING
========================================= */
.booking-form-card {
  background-color: var(--cream);
  border: 1px solid var(--border-color);
  border-top: 6px solid var(--deep-red);
  border-radius: 8px;
}

.selected-display {
  background-color: rgba(34, 34, 34, 0.05);
  border: 1px dashed var(--dark-charcoal);
  color: var(--dark-charcoal);
  border-radius: 4px;
  transition: all 0.3s ease;
}

.selected-display.has-selection {
  background-color: var(--deep-red);
  color: var(--cream);
  border: 1px solid var(--deep-red);
}

.form-label {
  font-weight: 600;
  text-transform: uppercase;
  font-size: 0.85rem;
  letter-spacing: 1px;
}

.custom-input {
  width: 100%;
  padding: 12px;
  background-color: transparent;
  border: 1px solid var(--dark-charcoal);
  color: var(--dark-charcoal);
  border-radius: 0;
  font-family: 'Lora', serif;
  transition: border-color 0.3s ease;
}

.custom-input:focus {
  outline: none;
  border-color: var(--deep-red);
  box-shadow: 0 0 0 2px rgba(139, 0, 0, 0.2);
}

/* Button */
.custom-btn {
  background-color: var(--deep-red);
  color: var(--cream);
  border: 2px solid var(--deep-red);
  border-radius: 0; 
  padding: 15px;
  text-transform: uppercase;
  font-weight: bold;
  letter-spacing: 2px;
  transition: all 0.3s ease;
  font-family: 'Lora', serif;
}

.custom-btn:hover:not(:disabled) {
  background-color: var(--dark-charcoal);
  border-color: var(--dark-charcoal);
  color: var(--cream);
}

.custom-btn:disabled {
  background-color: #999;
  border-color: #999;
  cursor: not-allowed;
  opacity: 0.7;
}

/* =========================================
   POPUP OVERLAY
========================================= */
.popup-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background-color: rgba(34, 34, 34, 0.85); /* Dark charcoal transparent */
  backdrop-filter: blur(5px);
  z-index: 9999;
}

.popup-card {
  background-color: var(--cream);
  border: 2px solid var(--deep-red);
  border-radius: 8px;
  max-width: 500px;
  width: 90%;
  animation: slideDown 0.4s ease-out;
}

.popup-title {
  font-family: 'Great Vibes', cursive;
  font-size: 3.5rem;
  color: var(--deep-red);
}

.popup-divider {
  height: 2px;
  background-color: var(--dark-charcoal);
  width: 50px;
  margin: 0 auto;
}

.popup-text {
  font-size: 1.2rem;
  margin-bottom: 0.5rem;
}

.custom-outline-btn {
  color: var(--dark-charcoal);
  border: 2px solid var(--dark-charcoal);
  border-radius: 0;
  padding: 10px 30px;
  text-transform: uppercase;
  font-weight: bold;
  letter-spacing: 1px;
  background: transparent;
  transition: all 0.3s ease;
}

.custom-outline-btn:hover {
  background-color: var(--dark-charcoal);
  color: var(--cream);
}

/* Simple animation for popup */
@keyframes slideDown {
  from { transform: translateY(-50px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}
</style>