<template>
  <main class="sandbox">
    <header class="topbar">
      <div>
        <p class="eyebrow">A VERY QUESTIONABLE PET SIMULATOR</p>
        <h1>THE LITTLE GUY SANDBOX</h1>
        <p class="subtitle">Feed him. Arm him. Introduce wildlife. Observe the consequences.</p>
      </div>
      <button class="reset" @click="resetGame">↻ Reset world</button>
    </header>

    <section class="layout">
      <!-- FOOD -->
      <aside class="panel">
        <h2><span>01</span> Food</h2>
        <p class="hint">Edible experiments</p>
        <button v-for="item in foodItems" :key="item.name" class="item-button" @click="giveItem(item)">
          <span class="item-icon">{{ item.icon }}</span>
          <span class="item-copy"><b>{{ item.name }}</b><small>{{ item.description }}</small></span>
          <span class="plus">+</span>
        </button>

        <h2 class="subhead"><span>02</span> Drinks</h2>
        <p class="hint">Hydration, energy, and questionable decisions</p>
        <button v-for="item in drinkItems" :key="item.name" class="item-button" @click="giveItem(item)">
          <span class="item-icon">{{ item.icon }}</span>
          <span class="item-copy"><b>{{ item.name }}</b><small>{{ item.description }}</small></span>
          <span class="plus">+</span>
        </button>
      </aside>

      <!-- GAME -->
      <section class="game-column">
        <div class="stats panel">
          <div class="stat">
            <div class="stat-label"><span>♥ Health</span><b>{{ Math.round(player.health) }}/150</b></div>
            <div class="meter"><i class="health-fill" :style="{ width: pct(player.health) + '%' }"></i></div>
          </div>
          <div class="stat">
            <div class="stat-label"><span>⚡ Energy</span><b>{{ Math.round(player.energy) }}/150</b></div>
            <div class="meter"><i class="energy-fill" :style="{ width: pct(player.energy) + '%' }"></i></div>
          </div>
          <div class="stat">
            <div class="stat-label"><span>💧 Hydration</span><b>{{ Math.round(player.hydration) }}/150</b></div>
            <div class="meter"><i class="water-fill" :style="{ width: pct(player.hydration) + '%' }"></i></div>
          </div>
        </div>

        <div class="arena-wrap">
          <div class="arena-heading">
            <span><i class="live-dot"></i> LIVE SIMULATION</span>
            <span>DAY {{ day }} · {{ clock }}</span>
          </div>
          <svg class="arena" viewBox="0 0 760 470" role="img" aria-label="Sandbox game arena">
            <defs>
              <pattern id="grass" width="38" height="38" patternUnits="userSpaceOnUse">
                <path d="M4 30l3-5m15 0l2-4m8 15l3-5" stroke="#b7d8a0" stroke-width="1.4" opacity=".45"/>
              </pattern>
              <filter id="shadow"><feDropShadow dx="0" dy="3" stdDeviation="3" flood-opacity=".18"/></filter>
            </defs>
            <rect width="760" height="470" rx="18" fill="#dcebd2"/>
            <rect width="760" height="470" rx="18" fill="url(#grass)"/>
            <path d="M0 360 Q180 330 330 365 T760 345 V470 H0Z" fill="#c8dfb9" opacity=".55"/>
            <g opacity=".55" fill="#91b97e">
              <circle cx="60" cy="72" r="17"/><circle cx="690" cy="95" r="23"/><circle cx="640" cy="390" r="15"/>
              <circle cx="130" cy="405" r="12"/><circle cx="390" cy="52" r="10"/>
            </g>
            <g v-for="enemy in enemies" :key="enemy.id" :transform="`translate(${enemy.x} ${enemy.y})`" filter="url(#shadow)">
              <g v-if="enemy.type === 'Human'">
                <circle cy="-23" r="12" fill="#e9b88f" stroke="#805b48" stroke-width="2"/>
                <path d="M-13-9 Q0-17 13-9 L16 20 L-16 20Z" fill="#6688b7" stroke="#3e587a" stroke-width="2"/>
                <path d="M-7 20L-10 38M7 20L10 38" stroke="#4a4c5c" stroke-width="6" stroke-linecap="round"/>
              </g>
              <g v-else-if="enemy.type === 'Wolf'">
                <path d="M-25-3L-31-20L-15-13Q0-24 19-10L30-4L23 10L-20 12Z" fill="#8a8179" stroke="#514c49" stroke-width="2"/>
                <path d="M-22-12L-25-27L-10-17M12-14L21-27L24-10" fill="#8a8179" stroke="#514c49" stroke-width="2"/>
                <circle cx="17" cy="-5" r="2.5" fill="#f6df75"/><path d="M-16 10L-20 23M12 10L16 23" stroke="#514c49" stroke-width="5" stroke-linecap="round"/>
              </g>
              <g v-else-if="enemy.type === 'Hitman'">
                <circle cy="-23" r="12" fill="#d9aa83" stroke="#58483f" stroke-width="2"/>
                <path d="M-13-10L13-10L17 21L-17 21Z" fill="#353c4c" stroke="#202632" stroke-width="2"/>
                <path d="M-7 21L-10 39M7 21L10 39" stroke="#292d37" stroke-width="6" stroke-linecap="round"/>
                <path d="M10-3L30 0" stroke="#242a35" stroke-width="5" stroke-linecap="round"/>
              </g>
              <g v-else>
                <circle r="25" fill="#fff0a8" stroke="#e1a83b" stroke-width="3"/>
                <path d="M0-38L7-18L27-27L17-7L39 0L17 7L27 27L7 18L0 39L-7 18L-27 27L-17 7L-39 0L-17-7L-27-27L-7-18Z" fill="#ffe17b" opacity=".75"/>
                <circle r="8" fill="#fff"/>
              </g>
              <text y="53" text-anchor="middle" font-size="12" font-weight="700" fill="#33413a">{{ enemy.type }}</text>
              <rect x="-23" y="59" width="46" height="5" rx="3" fill="#ffffff" opacity=".7"/>
              <rect x="-23" y="59" :width="46 * enemy.hp / enemy.maxHp" height="5" rx="3" fill="#e56b62"/>
            </g>

            <g :transform="`translate(${player.x} ${player.y})`" filter="url(#shadow)">
              <ellipse cy="35" rx="22" ry="7" fill="#78936d" opacity=".3"/>
              <g v-if="player.weapon === 'Sword'">
                <path d="M17-6L38-31L43-27L22 0Z" fill="#dce7ee" stroke="#667a8a" stroke-width="2"/>
                <path d="M15-2L24 6" stroke="#805d43" stroke-width="5" stroke-linecap="round"/>
              </g>
              <g v-else-if="player.weapon === 'Gun'">
                <path d="M13-7L37-7L37 0L13 0Z" fill="#4c5361" stroke="#252b35" stroke-width="2"/>
                <path d="M20 0L25 10L30 10L29 0" fill="#4c5361"/>
              </g>
              <g v-else-if="player.weapon === 'Wand'">
                <path d="M17 2L39-27" stroke="#704b9c" stroke-width="6" stroke-linecap="round"/>
                <circle cx="41" cy="-30" r="7" fill="#c6a5ff" stroke="#7950ad" stroke-width="2"/>
              </g>
              <g v-else-if="player.weapon === 'Mace'">
                <path d="M17 2L38-23" stroke="#775b43" stroke-width="5" stroke-linecap="round"/>
                <path d="M38-23L31-34L44-40L51-27L44-16Z" fill="#8b929d" stroke="#555e6b" stroke-width="2"/>
              </g>
              <circle cy="-20" r="15" :fill="player.health < 45 ? '#9cbd79' : '#f0c39c'" stroke="#785d4c" stroke-width="2"/>
              <path d="M-15-23Q-8-43 9-35Q16-31 14-19Q3-29-15-23Z" fill="#59463e"/>
              <circle cx="-5" cy="-19" r="2" fill="#34343a"/><circle cx="6" cy="-19" r="2" fill="#34343a"/>
              <path d="M-4-11Q1-8 6-11" fill="none" stroke="#9d655b" stroke-width="1.5" stroke-linecap="round"/>
              <path d="M-14-3Q0-11 14-3L17 23L-17 23Z" :fill="player.health < 45 ? '#8bb46d' : '#e3a45f'" stroke="#805c40" stroke-width="2"/>
              <path d="M-9 23L-11 39M9 23L11 39" stroke="#48536a" stroke-width="7" stroke-linecap="round"/>
              <path d="M-15 1L-24 14M15 1L24 14" stroke="#e9b58d" stroke-width="6" stroke-linecap="round"/>
              <g v-if="player.stunned"><path d="M-30-51L-18-57L-8-49L2-60L12-51L24-56" fill="none" stroke="#8d66bd" stroke-width="3"/><text y="-63" text-anchor="middle" font-size="15">💫</text></g>
              <g v-if="player.sick"><text y="-54" text-anchor="middle" font-size="16">🤢</text></g>
            </g>
            <g v-for="fx in effects" :key="fx.id">
              <circle :cx="fx.x" :cy="fx.y" :r="fx.r" fill="none" :stroke="fx.color" stroke-width="4" opacity=".75"/>
            </g>
            <g v-for="enemy in enemies.filter(e => e.type === 'Divine Being')" :key="`fire-${enemy.id}`">
              <g v-for="(fireball, index) in (enemy.fireballs || [])" :key="index">
                <circle :cx="fireball.x" :cy="fireball.y" r="13" fill="#ff7948" stroke="#c94d35" stroke-width="2"/>
                <circle :cx="fireball.x-3" :cy="fireball.y-4" r="5" fill="#ffe49a"/>
              </g>
            </g>
            <g v-if="divineActive" transform="translate(380 235)">
              <circle r="95" fill="none" stroke="#f5c75e" stroke-dasharray="7 8" stroke-width="2" opacity=".6"/>
              <text y="-110" text-anchor="middle" fill="#8a5c17" font-size="13" font-weight="800">DIVINE EVENT · WASD TO MOVE</text>
            </g>
          </svg>
          <div class="arena-footer">
            <span>Equipped: <b>{{ player.weapon || 'Nothing' }}</b></span>
            <span>{{ statusText }}</span>
            <span>Enemies: <b>{{ enemies.length }}</b></span>
          </div>
        </div>

        <div class="controls panel">
          <div>
            <b>Movement</b>
            <small>Normally aimless. During a Divine Event, use WASD.</small>
          </div>
          <div class="key-row"><kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd></div>
          <button class="pause" @click="paused = !paused">{{ paused ? '▶ Resume' : 'Ⅱ Pause' }}</button>
        </div>
        <div class="log panel">
          <div class="log-title">WORLD LOG <button @click="log = []">Clear</button></div>
          <p v-for="(entry, index) in log.slice(0, 5)" :key="index"><span>›</span> {{ entry }}</p>
        </div>
      </section>

      <!-- WEAPONS -->
      <aside class="panel">
        <h2><span>03</span> Weapons</h2>
        <p class="hint">He equips these automatically</p>
        <button v-for="item in weaponItems" :key="item.name" class="item-button" @click="equip(item.name)">
          <span class="item-icon">{{ item.icon }}</span>
          <span class="item-copy"><b>{{ item.name }}</b><small>{{ item.description }}</small></span>
          <span class="plus">↗</span>
        </button>
        <div class="equipped-note" v-if="player.weapon">Currently holding <b>{{ player.weapon }}</b></div>

        <h2 class="subhead"><span>04</span> Enemies</h2>
        <p class="hint">Populate the little ecosystem</p>
        <button v-for="item in enemyItems" :key="item.name" class="item-button" @click="spawnEnemy(item.name)">
          <span class="item-icon">{{ item.icon }}</span>
          <span class="item-copy"><b>{{ item.name }}</b><small>{{ item.description }}</small></span>
          <span class="plus">+</span>
        </button>
        <button class="divine-button" @click="spawnDivine">✦ Summon Divine Being</button>
      </aside>
    </section>
    <footer>Sandbox prototype · All characters are tiny SVG models · Keep an eye on the little guy.</footer>
  </main>
</template>

<script setup>
import { computed, onMounted, onUnmounted, reactive, ref } from 'vue'

const MAX = 150
const clamp = (n) => Math.max(0, Math.min(MAX, n))
const pct = (n) => Math.max(0, Math.min(100, n / MAX * 100))
const player = reactive({ x: 380, y: 235, health: 150, energy: 150, hydration: 150, weapon: '', stunned: false, sick: false, sickTimer: 0, sickPause: 0, weaponCooldown: 0, reload: 0, gunShots: 0, facing: 1 })
const enemies = ref([])
const effects = ref([])
const log = ref(['The little guy has entered the sandbox.', 'He is currently unsupervised.'])
const paused = ref(false)
const divineActive = ref(false)
const day = ref(1)
const elapsed = ref(0)
const clock = computed(() => `${String(Math.floor(elapsed.value / 60) % 24).padStart(2, '0')}:${String(Math.floor(elapsed.value) % 60).padStart(2, '0')}`)
const statusText = computed(() => player.stunned ? 'Temporarily immobilised' : player.sick ? 'Feeling unwell' : divineActive.value ? 'Divine threat detected' : 'Wandering peacefully')
let timer
let enemyId = 0
let fxId = 0
let last = 0
let walkAngle = 0
let walkTarget = { x: 380, y: 235 }
const foodItems = [
  { name: 'Chicken', icon: '🍗', description: '+20 energy', health: 0, energy: 20, hydration: 0 },
  { name: 'Steak', icon: '🥩', description: '+27 energy', health: 0, energy: 27, hydration: 0 },
  { name: 'Apple', icon: '🍎', description: '+22 health', health: 22, energy: 0, hydration: 0 },
  { name: 'Chips', icon: '🍟', description: '−10 health · +55 energy', health: -10, energy: 55, hydration: 0 },
  { name: 'Cake', icon: '🍰', description: '−18 health · +75 energy', health: -18, energy: 75, hydration: 0 },
]
const drinkItems = [
  { name: 'Water', icon: '💧', description: '+8 health · +8 energy · +65 hydration', health: 8, energy: 8, hydration: 65 },
  { name: 'Beer / Alcohol', icon: '🍺', description: '−12 health · +65 energy', health: -12, energy: 65, hydration: 0 },
  { name: 'Juice', icon: '🧃', description: '−5 health · +85 energy · +12 hydration', health: -5, energy: 85, hydration: 12 },
  { name: 'Glue', icon: '🫙', description: 'Stops movement for 20 seconds', special: 'stun' },
]
const weaponItems = [
  { name: 'Sword', icon: '⚔️', description: 'Melee · 1s cooldown' },
  { name: 'Gun', icon: '🔫', description: 'Long range · 6 shots, then 5s reload' },
  { name: 'Wand', icon: '🪄', description: 'Infinite range · area damage · 5s cooldown' },
  { name: 'Mace', icon: '🔨', description: 'Wide swing · 2s cooldown · 20% self-hit risk' },
]
const enemyItems = [
  { name: 'Human', icon: '🧍', description: 'Wanders around; flees if you are armed' },
  { name: 'Wolf', icon: '🐺', description: 'Chases and attacks for 10 health' },
  { name: 'Hitman', icon: '🕴️', description: 'Three 10% hits, then a 4s reload' },
]
function say(message) { log.value.unshift(message); log.value = log.value.slice(0, 30) }
function giveItem(item) {
  if (item.special === 'stun') { player.stunned = true; say('Glue applied. Movement disabled for 20 seconds.'); setTimeout(() => { player.stunned = false; say('The little guy can move again.'); }, 20000); return }
  player.health = clamp(player.health + (item.health || 0))
  player.energy = clamp(player.energy + (item.energy || 0))
  player.hydration = clamp(player.hydration + (item.hydration || 0))
  say(`${item.name}: ${formatDelta(item.health, 'health')}${item.energy ? `, ${formatDelta(item.energy, 'energy')}` : ''}${item.hydration ? `, ${formatDelta(item.hydration, 'hydration')}` : ''}.`)
}
function formatDelta(n, label) { return `${n > 0 ? '+' : ''}${n} ${label}` }
function equip(name) { player.weapon = name; player.weaponCooldown = 0; player.reload = 0; player.gunShots = 0; say(`Equipped ${name}. The little guy looks dangerously prepared.`) }
function spawnEnemy(type) {
  if (type === 'Divine Being') return spawnDivine()
  const angle = Math.random() * Math.PI * 2
  const distance = 170 + Math.random() * 90
  enemies.value.push({ id: ++enemyId, type, x: clampX(player.x + Math.cos(angle) * distance), y: clampY(player.y + Math.sin(angle) * distance), hp: 100, maxHp: 100, attackTimer: 0, reload: 0, shots: 0, wander: Math.random() * 6 })
  say(`${type} spawned into the world.`)
}
function spawnDivine() {
  if (divineActive.value) { say('A Divine Being is already here. One cosmic problem at a time.'); return }
  divineActive.value = true
  enemies.value.push({ id: ++enemyId, type: 'Divine Being', x: 380, y: 235, hp: 1000, maxHp: 1000, attackTimer: 2.5, fireballs: [] })
  say('A Divine Being has appeared. WASD control enabled. It takes 10 hits to defeat.')
}
function clampX(x) { return Math.max(35, Math.min(725, x)) }
function clampY(y) { return Math.max(45, Math.min(425, y)) }
function distance(a, b) { return Math.hypot(a.x - b.x, a.y - b.y) }
function addEffect(x, y, color = '#f4d06f', r = 28) {
  const id = ++fxId; effects.value.push({ id, x, y, color, r }); setTimeout(() => { effects.value = effects.value.filter(e => e.id !== id) }, 350)
}
function damageEnemy(enemy, amount) {
  enemy.hp -= amount; addEffect(enemy.x, enemy.y, '#f4d06f', 23)
  if (enemy.hp <= 0) {
    enemies.value = enemies.value.filter(e => e.id !== enemy.id)
    say(`${enemy.type} defeated.`)
    if (enemy.type === 'Divine Being') { divineActive.value = false; say('The Divine Being has been defeated. WASD control disabled.') }
  }
}
function autoAttack(dt) {
  if (!player.weapon || player.stunned) return
  player.weaponCooldown = Math.max(0, player.weaponCooldown - dt)
  player.reload = Math.max(0, player.reload - dt)
  const targets = enemies.value.filter(e => e.type !== 'Divine Being' || true)
  if (player.weapon === 'Gun' && player.reload > 0) return
  if (player.weaponCooldown > 0) return
  let range = player.weapon === 'Sword' ? 58 : player.weapon === 'Mace' ? 70 : player.weapon === 'Gun' ? 430 : Infinity
  const target = targets.filter(e => distance(player, e) <= range).sort((a,b) => distance(player,a)-distance(player,b))[0]
  if (!target) return
  if (player.weapon === 'Wand') {
    targets.filter(e => distance(player, e) <= 190).forEach(e => damageEnemy(e, 100))
    addEffect(player.x, player.y, '#b18aff', 190); player.weaponCooldown = 5
  } else if (player.weapon === 'Mace') {
    targets.filter(e => distance(player, e) <= 95).forEach(e => damageEnemy(e, 40))
    addEffect(player.x, player.y, '#d6a85b', 95)
    if (Math.random() < .2) { player.health = clamp(player.health - 45); player.weaponCooldown = 6; say('Mace self-hit! Health −30%. Ouch.'); }
    else player.weaponCooldown = 2
  } else if (player.weapon === 'Sword') {
    damageEnemy(target, 100); player.weaponCooldown = 1
  } else {
    damageEnemy(target, 35); player.gunShots++
    if (player.gunShots >= 6) { player.gunShots = 0; player.reload = 5; say('Gun reloading for 5 seconds.'); }
    else player.weaponCooldown = 1
  }
}
function update(dt) {
  if (paused.value) return
  elapsed.value += dt
  if (elapsed.value > day.value * 300) day.value++
  player.energy = clamp(player.energy - dt * .16)
  player.hydration = clamp(player.hydration - dt * .22)
  // Speed scales multiplicatively with both energy and hydration percentages.
  const speed = 82 * (player.hydration / MAX) * (player.energy / MAX)
  if (player.health < 45) {
    player.sickTimer += dt
    if (player.sickTimer >= 30 && !player.sick) { player.sick = true; player.sickPause = 5; player.sickTimer = 0; say('Feeling sick: taking a 5-second breather.'); }
  } else { player.sickTimer = 0; player.sick = false }
  if (player.sick) { player.sickPause -= dt; if (player.sickPause <= 0) { player.sick = false; player.sickTimer = 0 } }
  if (!divineActive.value && !player.stunned && !player.sick) {
    walkAngle += dt * .7
    if (Math.hypot(player.x - walkTarget.x, player.y - walkTarget.y) < 15 || Math.random() < .006) walkTarget = { x: 50 + Math.random() * 660, y: 65 + Math.random() * 340 }
    const dx = walkTarget.x - player.x, dy = walkTarget.y - player.y, len = Math.hypot(dx, dy) || 1
    player.x = clampX(player.x + dx / len * speed * dt)
    player.y = clampY(player.y + dy / len * speed * dt)
  }
  for (const e of [...enemies.value]) {
    if (e.type === 'Human') {
      const d = distance(player, e)
      if (player.weapon && d < 190) { e.x = clampX(e.x + (e.x-player.x)/(d||1) * 24 * dt); e.y = clampY(e.y + (e.y-player.y)/(d||1) * 24 * dt) }
      else { e.wander += dt; e.x = clampX(e.x + Math.sin(e.wander)*8*dt); e.y = clampY(e.y + Math.cos(e.wander*.7)*8*dt) }
    } else if (e.type === 'Wolf') {
      const d = distance(player, e) || 1
      if (d > 27) { e.x = clampX(e.x + (player.x-e.x)/d * 48 * dt); e.y = clampY(e.y + (player.y-e.y)/d * 48 * dt) }
      else { e.attackTimer -= dt; if (e.attackTimer <= 0) { player.health = clamp(player.health - 15); e.attackTimer = 1.5; say('Wolf attack! Health −10%.'); } }
    } else if (e.type === 'Hitman') {
      e.reload = Math.max(0, e.reload - dt); e.attackTimer -= dt
      if (e.reload <= 0 && e.attackTimer <= 0) {
        player.health = clamp(player.health - 15); e.shots++; e.attackTimer = .5
        say('Hitman shot! Health −10%.')
        if (e.shots >= 3) { e.shots = 0; e.reload = 4; e.attackTimer = 4; say('Hitman reloading for 4 seconds.'); }
      } else if (e.reload > 0) {
        const d = distance(player, e) || 1
        e.x = clampX(e.x + (player.x-e.x)/d * 12 * dt); e.y = clampY(e.y + (player.y-e.y)/d * 12 * dt)
      }
    } else if (e.type === 'Divine Being') {
      e.attackTimer -= dt
      if (e.attackTimer <= 0) {
        const angle = Math.atan2(player.y-e.y, player.x-e.x)
        e.fireballs = e.fireballs || []
        e.fireballs.push({ x: e.x, y: e.y, vx: Math.cos(angle)*105, vy: Math.sin(angle)*105, life: 5 })
        e.attackTimer = 2.5; say('The Divine Being launched a fireball.')
      }
      e.fireballs = (e.fireballs || []).filter(f => {
        f.x += f.vx*dt; f.y += f.vy*dt; f.life -= dt
        if (Math.hypot(f.x-player.x, f.y-player.y) < 24) { player.health = clamp(player.health - 142.5); addEffect(player.x,player.y,'#ff704f',42); say('Divine fireball hit! Health −95%.'); return false }
        return f.life > 0 && f.x > 0 && f.x < 760 && f.y > 0 && f.y < 470
      })
    }
  }
  autoAttack(dt)
}
function frame(now) { const dt = Math.min(.05, (now-last)/1000 || 0); last = now; update(dt); timer = requestAnimationFrame(frame) }
function keydown(e) {
  const key = e.key.toLowerCase()
  if (!['w','a','s','d'].includes(key)) return
  if (divineActive.value && !player.stunned && !player.sick) {
    e.preventDefault()
    const speed = 150 * (player.hydration/MAX) * (player.energy/MAX)
    if (key === 'w') player.y = clampY(player.y-speed*.035)
    if (key === 's') player.y = clampY(player.y+speed*.035)
    if (key === 'a') player.x = clampX(player.x-speed*.035)
    if (key === 'd') player.x = clampX(player.x+speed*.035)
  }
}
function resetGame() {
  Object.assign(player, { x:380, y:235, health:150, energy:150, hydration:150, weapon:'', stunned:false, sick:false, sickTimer:0, sickPause:0, weaponCooldown:0, reload:0, gunShots:0 })
  enemies.value = []; effects.value = []; divineActive.value = false; elapsed.value = 0; day.value = 1
  log.value = ['World reset. The little guy is back to square one.']
}
onMounted(() => { window.addEventListener('keydown', keydown); last = performance.now(); timer = requestAnimationFrame(frame) })
onUnmounted(() => { window.removeEventListener('keydown', keydown); cancelAnimationFrame(timer) })
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Nunito:wght@400;600;700;800;900&display=swap');
*{box-sizing:border-box}
.sandbox{min-height:100vh;background:#f1f3ef;color:#27332d;padding:28px;font-family:'Nunito',sans-serif}
.topbar{max-width:1600px;margin:0 auto 22px;display:flex;justify-content:space-between;align-items:center;gap:20px}
.eyebrow{font:500 10px 'DM Mono',monospace;letter-spacing:2px;color:#78927d;margin:0 0 6px}
h1{font-size:clamp(24px,3vw,39px);letter-spacing:-1.5px;margin:0;font-weight:900}
.subtitle{margin:4px 0 0;color:#748078;font-size:13px}
.reset,.pause{border:1px solid #d9dfd7;background:#fff;border-radius:10px;padding:11px 15px;font:800 12px 'Nunito';color:#39483d;cursor:pointer}
.layout{max-width:1600px;margin:auto;display:grid;grid-template-columns:minmax(220px, .85fr) minmax(460px, 1.8fr) minmax(220px, .85fr);gap:15px;align-items:start}
.panel{background:#fff;border:1px solid #e3e8e0;border-radius:15px;padding:15px;box-shadow:0 5px 20px #30452c08}
h2{font-size:15px;margin:0 0 2px;font-weight:900;letter-spacing:-.2px}
h2 span{font:500 10px 'DM Mono';color:#9aaa9c;margin-right:6px}
.hint{font-size:11px;color:#89938b;margin:0 0 12px}
.item-button{width:100%;display:flex;align-items:center;text-align:left;gap:10px;border:1px solid #edf0eb;background:#fbfcfa;border-radius:10px;padding:9px;margin:6px 0;cursor:pointer;color:#27332d;transition:.15s}
.item-button:hover{border-color:#a9c5a6;background:#f3f8f0;transform:translateY(-1px)}
.item-icon{font-size:23px;width:30px;text-align:center;flex:none}
.item-copy{display:flex;flex-direction:column;gap:1px;min-width:0;flex:1}
.item-copy b{font-size:12px}.item-copy small{font-size:10px;color:#879188;line-height:1.25}
.plus{font:500 17px 'DM Mono';color:#91a28f}
.subhead{border-top:1px solid #edf0eb;padding-top:17px;margin-top:18px}
.game-column{display:flex;flex-direction:column;gap:12px;min-width:0}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:15px;padding:13px 16px}
.stat-label{display:flex;justify-content:space-between;gap:5px;font-size:11px;margin-bottom:7px}.stat-label b{font:500 10px 'DM Mono';color:#59685d}
.meter{height:8px;background:#edf0eb;border-radius:8px;overflow:hidden}.meter i{height:100%;display:block;border-radius:8px;transition:width .2s}
.health-fill{background:#e47c75}.energy-fill{background:#e6b95d}.water-fill{background:#6caed0}
.arena-wrap{border:1px solid #dce5d8;border-radius:17px;background:#fff;padding:10px;box-shadow:0 8px 25px #30452c0b}
.arena-heading,.arena-footer{display:flex;justify-content:space-between;gap:8px;padding:5px 8px;color:#849087;font:500 9px 'DM Mono';letter-spacing:.5px}
.live-dot{display:inline-block;width:7px;height:7px;background:#77b67d;border-radius:50%;margin-right:5px;box-shadow:0 0 0 3px #77b67d22}
.arena{width:100%;height:auto;display:block;border-radius:12px}
.arena-footer{font-size:10px;letter-spacing:0}.arena-footer b{color:#465a49}
.controls{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:12px 15px}
.controls>div:first-child{display:flex;flex-direction:column;gap:2px}.controls b{font-size:12px}.controls small{font-size:10px;color:#89938b}
.key-row{display:flex;gap:4px}kbd{background:#f3f5f1;border:1px solid #dfe5dc;border-bottom-width:3px;border-radius:5px;padding:4px 7px;font:600 10px 'DM Mono'}
.log{padding:12px 15px}.log-title{display:flex;justify-content:space-between;font:500 10px 'DM Mono';letter-spacing:1px;color:#718076}.log-title button{border:0;background:none;color:#9aa59b;cursor:pointer;font:inherit}
.log p{font-size:11px;margin:7px 0 0;color:#6f7c72}.log p span{color:#9db79a;font-weight:900}
.equipped-note{background:#f3f7f0;border-radius:8px;padding:9px;margin-top:10px;font-size:11px;color:#708070}.equipped-note b{color:#3c5c3f}
.divine-button{width:100%;border:0;border-radius:10px;background:#45375f;color:#fff;padding:12px;margin-top:10px;font:800 11px 'Nunito';cursor:pointer}.divine-button:hover{background:#5b477b}
footer{max-width:1600px;margin:20px auto 0;text-align:center;color:#a0aaa0;font:10px 'DM Mono'}
@media(max-width:1050px){.layout{grid-template-columns:1fr 1.6fr}.layout>aside:last-child{grid-column:1/-1;display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:0 14px}.layout>aside:last-child h2,.layout>aside:last-child p{grid-column:1/-1}.layout>aside:last-child .subhead{grid-column:1/-1}}
@media(max-width:720px){.sandbox{padding:14px}.topbar{align-items:flex-start}.layout{grid-template-columns:1fr}.layout>aside:last-child{grid-column:auto;display:block}.stats{gap:8px;padding:11px}.stat-label{font-size:10px;flex-direction:column;gap:2px}.controls{flex-wrap:wrap}.arena-footer{font-size:8px}}
</style>
