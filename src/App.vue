<script setup>
import { ref } from 'vue'
import GameCanvas from './components/GameCanvas.vue'
import ControlPanel from './components/ControlPanel.vue'
import ScorePanel from './components/ScorePanel.vue'

const thrust = ref({ x: 0, y: 0 })
const gameState = ref('playing')
const lastResult = ref(null)
const stats = ref({ speed: 0, distance: 0, vx: 0, vy: 0 })
const bestScore = ref(0)
const attempts = ref(0)
const successCount = ref(0)

const gameCanvasRef = ref(null)

function handleThrustChange(val) {
  thrust.value = val
}

function handleUpdateStats(val) {
  stats.value = val
}

function handleDocked(result) {
  gameState.value = 'docked'
  lastResult.value = result
  attempts.value++
  successCount.value++
  if (result.score > bestScore.value) {
    bestScore.value = result.score
  }
}

function handleCrashed(result) {
  gameState.value = 'crashed'
  lastResult.value = result
  attempts.value++
}

function handleRestart() {
  gameState.value = 'playing'
  lastResult.value = null
}
</script>

<template>
  <div class="app-container">
    <ScorePanel
      :gameState="gameState"
      :lastResult="lastResult"
      :bestScore="bestScore"
      :attempts="attempts"
      :successCount="successCount"
      @restart="handleRestart"
    />

    <div class="canvas-wrapper">
      <GameCanvas
        ref="gameCanvasRef"
        :thrust="thrust"
        :gameState="gameState"
        @docked="handleDocked"
        @crashed="handleCrashed"
        @update-stats="handleUpdateStats"
      />
    </div>

    <ControlPanel
      :stats="stats"
      @thrust-change="handleThrustChange"
      @reset="handleRestart"
    />
  </div>
</template>

<style scoped>
.app-container {
  min-height: 100vh;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 24px;
  padding: 24px;
  box-sizing: border-box;
  flex-wrap: wrap;
}

.canvas-wrapper {
  flex-shrink: 0;
}

@media (max-width: 1400px) {
  .app-container {
    flex-direction: column;
    gap: 16px;
    padding: 16px;
  }
}
</style>
