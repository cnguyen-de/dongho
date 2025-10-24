<script setup lang="ts">
import { ref, watch } from 'vue'
import AnalogClock from './AnalogClock.vue'

const customHour = ref(10)
const customMinute = ref(10)
const customSecond = ref(30)

// Validate hour input (0-23)
watch(customHour, (newValue) => {
  if (newValue > 23) {
    customHour.value = 23
  } else if (newValue < 0 || isNaN(newValue)) {
    customHour.value = 0
  }
})

// Validate minute input (0-59)
watch(customMinute, (newValue) => {
  if (newValue > 59) {
    customMinute.value = 59
  } else if (newValue < 0 || isNaN(newValue)) {
    customMinute.value = 0
  }
})

// Select all content on focus
const selectAll = (event: Event) => {
  const input = event.target as HTMLInputElement
  input.select()
}
</script>

<template>
  <div class="app">
    <div class="clock-section">
      <AnalogClock :hour="customHour" :minute="customMinute" :second="customSecond" />

      <div class="input-controls">
        <div class="input-group">
          <label for="hour-input">Giờ:</label>
          <input
            id="hour-input"
            type="number"
            v-model.number="customHour"
            min="0"
            max="23"
            @focus="selectAll"
          />
        </div>
        <div class="input-group">
          <label for="minute-input">Phút:</label>
          <input
            id="minute-input"
            type="number"
            v-model.number="customMinute"
            min="0"
            max="59"
            @focus="selectAll"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
  font-family: 'Helvetica', 'Arial', sans-serif;
}

h1 {
  text-align: center;
  color: #000000;
  font-weight: 700;
  margin-bottom: 2rem;
  font-size: 2.5rem;
}

h2 {
  text-align: center;
  color: #333333;
  font-weight: 500;
  margin-bottom: 1rem;
  font-size: 1.5rem;
}

.clock-section {
  margin-bottom: 3rem;
  padding-bottom: 2rem;
  background: #f5f5f5;
  border-radius: 8px;
}

.input-controls {
  display: flex;
  justify-content: center;
  gap: 2px;
  margin-top: 2rem;
  flex-wrap: wrap;
}

.input-group {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
}

.input-group label {
  font-weight: 600;
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: #000000;
}

.input-group input {
  width: 100px;
  padding: 0.75rem;
  font-size: 1.25rem;
  font-weight: 600;
  text-align: center;
  border: 2px solid #000000;
  background: #ffffff;
  color: #000000;
  outline: none;
  transition: all 0.2s;
}

.input-group input:focus {
  border-color: #005b96;
  box-shadow: 0 0 0 3px rgba(0, 91, 150, 0.1);
}

.input-group input::-webkit-inner-spin-button,
.input-group input::-webkit-outer-spin-button {
  opacity: 1;
}

.controls {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-top: 1rem;
  flex-wrap: wrap;
}

button {
  padding: 0.75rem 1.5rem;
  font-size: 1rem;
  font-weight: 600;
  border: 2px solid #000000;
  background: #ffffff;
  color: #000000;
  cursor: pointer;
  transition: all 0.2s;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

button:hover {
  background: #000000;
  color: #ffffff;
}

button:active {
  transform: scale(0.95);
}
</style>
