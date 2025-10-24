<template>
  <div class="clock-container">
    <svg class="clock" viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
      <!-- Clock face background -->
      <circle cx="100" cy="100" r="98" class="clock-face" />

      <!-- Hour markers -->
      <g class="markers">
        <line
          v-for="hour in 12"
          :key="hour"
          :x1="100"
          :y1="10"
          :x2="100"
          :y2="20"
          :transform="`rotate(${hour * 30} 100 100)`"
          class="hour-marker"
        />
      </g>

      <!-- Minute markers (smaller) -->
      <g class="markers">
        <line
          v-for="minute in 60"
          :key="minute"
          v-show="minute % 5 !== 0"
          :x1="100"
          :y1="10"
          :x2="100"
          :y2="15"
          :transform="`rotate(${minute * 6} 100 100)`"
          class="minute-marker"
        />
      </g>

      <!-- Hour numbers -->
      <g class="hour-numbers">
        <text
          v-for="hour in 12"
          :key="`num-${hour}`"
          :x="100 + Math.sin((hour * 30 * Math.PI) / 180) * 69"
          :y="100 - Math.cos((hour * 30 * Math.PI) / 180) * 69 + 1"
          class="hour-number"
          text-anchor="middle"
          dominant-baseline="middle"
        >
          {{ hour }}
        </text>
      </g>

      <!-- Hour hand -->
      <line
        x1="100"
        y1="100"
        x2="100"
        y2="50"
        class="hour-hand"
        :style="{ transform: `rotate(${hourAngle}deg)`, transformOrigin: '100px 100px' }"
      />

      <!-- Minute hand -->
      <line
        x1="100"
        y1="100"
        x2="100"
        y2="30"
        class="minute-hand"
        :style="{ transform: `rotate(${minuteAngle}deg)`, transformOrigin: '100px 100px' }"
      />

      <!-- Center dot -->
      <circle cx="100" cy="100" r="6" class="center-dot" />
    </svg>
  </div>
</template>

<script setup lang="ts">
import { computed, ref, watch, onMounted, onUnmounted } from 'vue'

interface Props {
  hour?: number
  minute?: number
  second?: number
}

const props = withDefaults(defineProps<Props>(), {
  hour: undefined,
  minute: undefined,
  second: undefined,
})

// Internal time state
const currentHour = ref(0)
const currentMinute = ref(0)
const currentSecond = ref(0)

// Update internal time based on props or current time
const updateTime = () => {
  if (props.hour !== undefined && props.minute !== undefined) {
    // Use props if provided
    currentHour.value = props.hour % 12
    currentMinute.value = props.minute
    currentSecond.value = props.second ?? 0
  } else {
    // Use current time if no props
    const now = new Date()
    currentHour.value = now.getHours() % 12
    currentMinute.value = now.getMinutes()
    currentSecond.value = now.getSeconds()
  }
}

// Calculate angles for clock hands
const hourAngle = computed(() => {
  return currentHour.value * 30 + currentMinute.value * 0.5
})

const minuteAngle = computed(() => {
  return currentMinute.value * 6 + currentSecond.value * 0.0
})

// Watch for prop changes
watch(
  () => [props.hour, props.minute, props.second],
  () => {
    updateTime()
  },
  { immediate: true },
)

// Auto-update when no props provided
let intervalId: number | undefined

onMounted(() => {
  updateTime()

  // Only auto-update if no props are provided
  if (props.hour === undefined && props.minute === undefined) {
    intervalId = window.setInterval(() => {
      updateTime()
    }, 1000)
  }
})

onUnmounted(() => {
  if (intervalId) {
    clearInterval(intervalId)
  }
})
</script>

<style scoped>
.clock-container {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 2rem;
}

.clock {
  width: 100%;
  max-width: 400px;
  height: auto;
  filter: drop-shadow(0 4px 6px rgba(0, 0, 0, 0.1));
}

/* Clock face - Bauhaus inspired with clean white */
.clock-face {
  fill: #ffffff;
  stroke: #000000;
  stroke-width: 3;
}

/* Hour markers - bold and geometric */
.hour-marker {
  stroke: #000000;
  stroke-width: 3;
  stroke-linecap: square;
}

/* Minute markers - subtle */
.minute-marker {
  stroke: #cccccc;
  stroke-width: 1;
  stroke-linecap: square;
}

/* Hour numbers - bold and clear */
.hour-number {
  fill: #000000;
  font-size: 14px;
  font-weight: 700;
  font-family: 'Helvetica', 'Arial', sans-serif;
  user-select: none;
}

/* Hour hand - Bauhaus blue */
.hour-hand {
  stroke: #005b96;
  stroke-width: 5;
  stroke-linecap: square;
  transition: transform 0.5s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Minute hand - Bauhaus red */
.minute-hand {
  stroke: #d32f2f;
  stroke-width: 3;
  stroke-linecap: square;
  transition: transform 0.5s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Center dot - black accent */
.center-dot {
  fill: #000000;
}

/* Smooth transitions when props change */
.hour-hand,
.minute-hand {
  will-change: transform;
}
</style>
