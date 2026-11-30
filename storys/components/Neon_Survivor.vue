
<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const canvas = ref(null)
const score = ref(0)
const best = ref(0)
const playing = ref(false)
const gameOver = ref(false)

let ctx, animation, player, enemies, keys = {}
let lastSpawn = 0
let lastTime = 0
let elapsed = 0

const WIDTH = 800
const HEIGHT = 500

function reset() {
  player = { x: 400, y: 250, r: 11, speed: 260 }
  enemies = []
  score.value = 0
  elapsed = 0
  lastSpawn = 0
  gameOver.value = false
  playing.value = true
  lastTime = performance.now()
  cancelAnimationFrame(animation)
  animation = requestAnimationFrame(loop)
}

function spawnEnemy() {
  const side = Math.floor(Math.random() * 4)
  let x = Math.random() * WIDTH
  let y = Math.random() * HEIGHT

  if (side === 0) x = -20
  if (side === 1) x = WIDTH + 20
  if (side === 2) y = -20
  if (side === 3) y = HEIGHT + 20

  enemies.push({
    x, y,
    r: 9 + Math.random() * 7,
    speed: 65 + Math.random() * 35 + elapsed * 2
  })
}

function loop(time) {
  if (!playing.value) return

  const dt = Math.min((time - lastTime) / 1000, 0.04)
  lastTime = time
  elapsed += dt
  score.value = Math.floor(elapsed * 10)

  if (time - lastSpawn > Math.max(280, 1100 - elapsed * 15)) {
    spawnEnemy()
    lastSpawn = time
  }

  update(dt)
  draw()

  animation = requestAnimationFrame(loop)
}

function update(dt) {
  let dx = 0, dy = 0

  if (keys.ArrowLeft || keys.a) dx--
  if (keys.ArrowRight || keys.d) dx++
  if (keys.ArrowUp || keys.w) dy--
  if (keys.ArrowDown || keys.s) dy++

  const length = Math.hypot(dx, dy) || 1

  player.x += dx / length * player.speed * dt
  player.y += dy / length * player.speed * dt

  player.x = Math.max(player.r, Math.min(WIDTH-player.r, player.x))
  player.y = Math.max(player.r, Math.min(HEIGHT-player.r, player.y))

  for (const enemy of enemies) {
    const vx = player.x - enemy.x
    const vy = player.y - enemy.y
    const distance = Math.hypot(vx, vy) || 1

    enemy.x += vx / distance * enemy.speed * dt
    enemy.y += vy / distance * enemy.speed * dt

    if (distance < player.r + enemy.r) {
      endGame()
      return
    }
  }
}

function draw() {
  ctx.fillStyle = '#090d18'
  ctx.fillRect(0, 0, WIDTH, HEIGHT)

  // Grid
  ctx.strokeStyle = '#17233a'
  ctx.lineWidth = 1
  for (let x = 0; x < WIDTH; x += 40) {
    ctx.beginPath()
    ctx.moveTo(x, 0)
    ctx.lineTo(x, HEIGHT)
    ctx.stroke()
  }
  for (let y = 0; y < HEIGHT; y += 40) {
    ctx.beginPath()
    ctx.moveTo(0, y)
    ctx.lineTo(WIDTH, y)
    ctx.stroke()
  }

  // Enemies
  for (const enemy of enemies) {
    ctx.shadowBlur = 18
    ctx.shadowColor = '#ff3864'
    ctx.fillStyle = '#ff3864'
    ctx.beginPath()
    ctx.arc(enemy.x, enemy.y, enemy.r, 0, Math.PI*2)
    ctx.fill()
  }

  // Player
  ctx.shadowBlur = 25
  ctx.shadowColor = '#00e5ff'
  ctx.fillStyle = '#00e5ff'
  ctx.beginPath()
  ctx.arc(player.x, player.y, player.r, 0, Math.PI*2)
  ctx.fill()

  ctx.shadowBlur = 0
}

function endGame() {
  playing.value = false
  gameOver.value = true
  best.value = Math.max(best.value, score.value)
  cancelAnimationFrame(animation)
}

function handleKey(e, down) {
  const key = e.key.toLowerCase()
  if (['arrowup','arrowdown','arrowleft','arrowright',' '].includes(key)) {
    e.preventDefault()
  }
  keys[key] = down
}

function onKeyDown(e) {
  handleKey(e, true)
}

function onKeyUp(e) {
  handleKey(e, false)
}

onMounted(() => {
  ctx = canvas.value.getContext('2d')
  window.addEventListener('keydown', onKeyDown)
  window.addEventListener('keyup', onKeyUp)
})

onUnmounted(() => {
  cancelAnimationFrame(animation)
  window.removeEventListener('keydown', onKeyDown)
  window.removeEventListener('keyup', onKeyUp)
})
</script>

<template>
  <div class="game">
    <div class="stats">
      <div>SCORE <strong>{{ score }}</strong></div>
      <div>BEST <strong>{{ best }}</strong></div>
    </div>

    <div class="arena">
      <canvas ref="canvas" :width="WIDTH" :height="HEIGHT" />

      <div v-if="!playing" class="overlay">
        <h2>{{ gameOver ? 'GAME OVER' : 'NEON SURVIVOR' }}</h2>
        <p>{{ gameOver ? `You scored ${score} points` : 'Avoid the red enemies.' }}</p>
        <button @click="reset">
          {{ gameOver ? 'TRY AGAIN' : 'START GAME' }}
        </button>
      </div>
    </div>

    <p class="instructions">
      MOVE: WASD / ARROW KEYS · AVOID THE RED DOTS
    </p>
  </div>
</template>

<style scoped>
.game {
  background: #090d18;
  color: white;
  border-radius: 14px;
  padding: 16px;
  margin: 20px 0;
  font-family: monospace;
}
.stats {
  display: flex;
  justify-content: space-between;
  padding: 8px 4px 16px;
  color: #9baac5;
}
.stats strong { color: #00e5ff; margin-left: 8px; }
.arena { position: relative; overflow: hidden; border-radius: 8px; }
canvas { display: block; width: 100%; height: auto; }
.overlay {
  position: absolute;
  inset: 0;
  background: #090d18cc;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}
.overlay h2 { color: #00e5ff; letter-spacing: 4px; }
.overlay button {
  background: #00e5ff;
  border: 0;
  padding: 12px 24px;
  border-radius: 5px;
  font-weight: bold;
  cursor: pointer;
}
.instructions {
  text-align: center;
  color: #9baac5;
  font-size: 11px;
  margin-bottom: 0;
}
</style>
