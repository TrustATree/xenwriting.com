<template>
  <main class="game">
    <header class="topbar">
      <div>
        <p class="eyebrow">A TINY PHYSICS NIGHTMARE</p>
        <h1>GRAVITY <span>GOBLIN</span></h1>
        <p class="subtitle">The laws of physics are more like suggestions.</p>
      </div>
      <div class="level-chip">LEVEL <strong>{{ levelIndex + 1 }}</strong> / {{ levels.length }}</div>
    </header>

    <section class="hud">
      <div class="stat"><small>GRAVITY</small><strong>{{ gravityLabel }}</strong></div>
      <div class="stat"><small>SWITCHES</small><strong>{{ switches }}</strong></div>
      <div class="stat"><small>BEST</small><strong>{{ bestMoves === null ? '—' : bestMoves }}</strong></div>
      <div class="hud-actions">
        <button @click="resetLevel">↺ Reset</button>
        <button @click="openEditor">{{ editorOpen ? '✕ Close editor' : '✎ Level editor' }}</button>
        <button @click="toggleHelp">? Help</button>
      </div>
    </section>

    <section v-if="editorOpen" class="editor-panel">
      <div class="editor-heading">
        <div><span class="control-label">LEVEL WORKSHOP</span><strong>Build your own puzzle</strong></div>
        <div class="editor-actions">
          <button @click="clearCustom">Clear custom level</button>
          <button class="primary-small" @click="playCustom">▶ Test level</button>
        </div>
      </div>
      <div class="tool-row">
        <button v-for="tool in editorTools" :key="tool.id" :class="{selected: editorTool === tool.id}" @click="editorTool = tool.id">
          {{ tool.icon }} {{ tool.label }}
        </button>
      </div>
      <p class="editor-tip">Select / Resize: click an object, then drag either purple corner handle (top-left or bottom-right). Other tools place objects; Eraser removes them. Objects snap to a 10px grid.</p>
      <div class="editor-fields">
        <label>Level name <input v-model="customLevel.name" maxlength="28" /></label>
        <label>Instructions <input v-model="customLevel.description" maxlength="90" /></label>
      </div>
      <div class="code-panel">
        <div class="code-heading"><strong>LEVEL CODE VAULT</strong><small>Export a level or paste a code to import one.</small></div>
        <div class="code-actions">
          <button @click="exportLevelCode">↓ Create level code</button>
          <button class="primary-small" @click="importLevelCode">↑ Load code</button>
        </div>
        <textarea v-model="levelCode" rows="3" spellcheck="false" placeholder="Your level code appears here. Paste a code here to load a level..."></textarea>
        <p v-if="codeMessage" class="code-message">{{ codeMessage }}</p>
        <small class="code-note">Codes are obfuscated for sharing, not secure encryption. Keep a copy somewhere safe!</small>
      </div>
    </section>

    <div class="game-wrap">
      <canvas ref="canvas" width="900" height="540"
        @pointerdown="pointerDown" @pointermove="pointerMove" @pointerup="pointerUp"
        @pointercancel="pointerUp"></canvas>
      <div v-if="won" class="win-overlay">
        <div class="win-card">
          <div class="win-icon">✦</div>
          <p class="eyebrow">PUZZLE SOLVED</p>
          <h2>Physics has been defeated.</h2>
          <p>You reached the exit in <b>{{ switches }}</b> gravity switch{{ switches === 1 ? '' : 'es' }}.</p>
          <button class="primary" @click="nextLevel">{{ levelIndex === levels.length - 1 ? 'Play again' : 'Next level →' }}</button>
        </div>
      </div>
      <div v-if="showHelp" class="help-overlay" @click.self="showHelp = false">
        <div class="help-card">
          <button class="close" @click="showHelp = false">×</button>
          <p class="eyebrow">FIELD MANUAL</p>
          <h2>How to goblin</h2>
          <ul>
            <li><b>Change gravity</b> with the four arrow buttons or keyboard arrows / WASD.</li>
            <li><b>Move the ball</b> by changing gravity. Momentum carries it after each switch.</li>
            <li><b>Drag the blue crates</b> with your mouse to reposition them. They still obey physics.</li>
            <li><b>Reach the green portal</b> without touching the red spikes.</li>
            <li><b>R</b> resets the level. <b>Space</b> pauses the simulation.</li>
          </ul>
          <p class="hint">Tip: you can use walls as floors. This is a legally questionable feature of gravity.</p>
        </div>
      </div>
    </div>

    <section class="controls">
      <div class="gravity-controls">
        <span class="control-label">REDIRECT GRAVITY</span>
        <div class="direction-pad">
          <button aria-label="Gravity up" :class="{active: gravity === 'up'}" @click="setGravity('up')">↑</button>
          <div>
            <button aria-label="Gravity left" :class="{active: gravity === 'left'}" @click="setGravity('left')">←</button>
            <button aria-label="Gravity down" :class="{active: gravity === 'down'}" @click="setGravity('down')">↓</button>
            <button aria-label="Gravity right" :class="{active: gravity === 'right'}" @click="setGravity('right')">→</button>
          </div>
        </div>
      </div>
      <div class="level-info">
        <strong>{{ currentLevel.name }}</strong>
        <p>{{ currentLevel.description }}</p>
      </div>
      <div class="side-controls">
        <button @click="togglePause">{{ paused ? '▶ Resume' : 'Ⅱ Pause' }}</button>
        <button @click="resetLevel">↺ Restart</button>
      </div>
    </section>
    <footer><span>GRAVITY GOBLIN v1.2</span><span>NO GOBLINS WERE ACCELERATED IN THE MAKING OF THIS GAME</span></footer>
  </main>
</template>

<script setup>
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'

const canvas = ref(null)
const levelIndex = ref(0)
const gravity = ref('down')
const switches = ref(0)
const bestMoves = ref(null)
const won = ref(false)
const paused = ref(false)
const showHelp = ref(false)
const editorOpen = ref(false)
const editorTool = ref('platform')
const levelCode = ref('')
const codeMessage = ref('')
const editorTools = [
  {id:'select', icon:'↗', label:'Select / Resize'},
  {id:'platform', icon:'▰', label:'Platform'},
  {id:'spike', icon:'▲', label:'Spikes'},
  {id:'crate', icon:'▣', label:'Crate'},
  {id:'ball', icon:'●', label:'Start'},
  {id:'goal', icon:'◎', label:'Goal'},
  {id:'erase', icon:'⌫', label:'Eraser'}
]
const customLevel = ref({
  name:'My Custom Level',
  description:'A puzzle of your own making.',
  ball:{x:100,y:440},
  goal:{x:790,y:440},
  solids:[{x:0,y:500,w:900,h:40},{x:0,y:0,w:24,h:540},{x:876,y:0,w:24,h:540}],
  crates:[],
  spikes:[]
})
let editingRect = null
let selectedEditorObject = null
let resizingEditorObject = false
let resizeStart = {x:0,y:0,w:0,h:0,ox:0,oy:0,corner:'br'}

const levels = [
  {
    name: 'The First Fall',
    description: 'A gentle introduction. Redirect gravity to roll into the exit.',
    ball: { x: 110, y: 430 }, goal: { x: 790, y: 455 },
    solids: [{x:0,y:500,w:900,h:40},{x:0,y:0,w:24,h:540},{x:876,y:0,w:24,h:540}],
    crates: [], spikes: [{x:390,y:480,w:90,h:20}]
  },
  {
    name: 'Boxed In',
    description: 'The crate is draggable. Put it to work, then take the scenic route.',
    ball: {x:105,y:445}, goal:{x:790,y:75},
    solids:[{x:0,y:500,w:900,h:40},{x:0,y:0,w:24,h:540},{x:876,y:0,w:24,h:540},{x:250,y:365,w:260,h:22},{x:620,y:180,w:220,h:22}],
    crates:[{x:330,y:310,w:58,h:58}], spikes:[{x:520,y:480,w:120,h:20}]
  },
  {
    name: 'The Long Way Up',
    description: 'Gravity points in four directions. Your brain only points in one.',
    ball:{x:110,y:440}, goal:{x:790,y:70},
    solids:[{x:0,y:500,w:900,h:40},{x:0,y:0,w:24,h:540},{x:876,y:0,w:24,h:540},{x:220,y:390,w:24,h:110},{x:220,y:390,w:300,h:22},{x:520,y:210,w:24,h:202},{x:520,y:210,w:300,h:22}],
    crates:[{x:370,y:325,w:56,h:56}], spikes:[{x:280,y:480,w:150,h:20},{x:650,y:480,w:120,h:20}]
  },
  {
    name: 'Goblin Engineering',
    description: 'A crate, a gap, and an exit. Surely nothing can go wrong.',
    ball:{x:105,y:445}, goal:{x:790,y:445},
    solids:[{x:0,y:500,w:300,h:40},{x:600,y:500,w:300,h:40},{x:0,y:0,w:24,h:540},{x:876,y:0,w:24,h:540},{x:300,y:270,w:300,h:22}],
    crates:[{x:390,y:205,w:72,h:72}], spikes:[{x:300,y:480,w:300,h:20}]
  },
  {
    name:'The Staircase',description:'A few platforms stand between you and the exit. Pick your direction carefully.',
    ball:{x:105,y:445},goal:{x:790,y:90},
    solids:[{x:0,y:500,w:900,h:40},{x:0,y:0,w:24,h:540},{x:876,y:0,w:24,h:540},{x:190,y:410,w:150,h:18},{x:390,y:320,w:150,h:18},{x:590,y:220,w:150,h:18}],
    crates:[],spikes:[{x:350,y:480,w:180,h:20}]
  },
  {
    name:'Over Under',description:'The safe route keeps changing sides. Use the walls and flip gravity.',
    ball:{x:100,y:100},goal:{x:790,y:440},
    solids:[{x:0,y:0,w:900,h:24},{x:0,y:516,w:900,h:24},{x:0,y:0,w:24,h:540},{x:876,y:0,w:24,h:540},{x:180,y:130,w:24,h:280},{x:180,y:130,w:260,h:20},{x:440,y:260,w:24,h:260},{x:440,y:260,w:250,h:20}],
    crates:[{x:300,y:190,w:54,h:54}],spikes:[{x:560,y:496,w:160,h:20}]
  },
  {
    name:'Crate Expectations',description:'One crate. Several jobs. Try not to give it a performance review.',
    ball:{x:100,y:445},goal:{x:790,y:90},
    solids:[{x:0,y:500,w:900,h:40},{x:0,y:0,w:24,h:540},{x:876,y:0,w:24,h:540},{x:250,y:390,w:170,h:18},{x:500,y:280,w:180,h:18},{x:680,y:160,w:160,h:18}],
    crates:[{x:350,y:320,w:64,h:64}],spikes:[{x:420,y:480,w:180,h:20}]
  },
  {
    name:'The Split Decision',description:'A narrow passage and a badly placed hazard. There is no single obvious route.',
    ball:{x:105,y:445},goal:{x:790,y:85},
    solids:[{x:0,y:500,w:900,h:40},{x:0,y:0,w:24,h:540},{x:876,y:0,w:24,h:540},{x:220,y:350,w:460,h:18},{x:220,y:150,w:18,h:200},{x:662,y:150,w:18,h:200},{x:680,y:150,w:150,h:18}],
    crates:[{x:420,y:285,w:58,h:58}],spikes:[{x:280,y:480,w:340,h:20}]
  },
  {
    name:'HARD: Gravity Gauntlet',description:'Hard level 1/2. Tight turns, a long climb, and hazards guarding the obvious route.',
    ball:{x:90,y:445},goal:{x:800,y:75},
    solids:[{x:0,y:500,w:900,h:40},{x:0,y:0,w:24,h:540},{x:876,y:0,w:24,h:540},{x:170,y:390,w:18,h:110},{x:170,y:390,w:210,h:18},{x:380,y:250,w:18,h:158},{x:380,y:250,w:220,h:18},{x:600,y:120,w:18,h:148},{x:600,y:120,w:230,h:18}],
    crates:[{x:270,y:330,w:48,h:48},{x:490,y:190,w:48,h:48}],spikes:[{x:230,y:480,w:420,h:20},{x:650,y:480,w:150,h:20}]
  },
  {
    name:'HARD: The Goblin’s Gambit',description:'Hard level 2/2. A maze of ledges, narrow gaps, and hazards. Earn that exit.',
    ball:{x:80,y:80},goal:{x:810,y:455},
    solids:[{x:0,y:0,w:900,h:24},{x:0,y:516,w:900,h:24},{x:0,y:0,w:24,h:540},{x:876,y:0,w:24,h:540},{x:130,y:110,w:18,h:300},{x:130,y:110,w:230,h:18},{x:360,y:110,w:18,h:250},{x:360,y:342,w:250,h:18},{x:592,y:190,w:18,h:170},{x:592,y:190,w:190,h:18},{x:760,y:190,w:18,h:230}],
    crates:[{x:220,y:180,w:52,h:52},{x:470,y:270,w:52,h:52}],spikes:[{x:150,y:496,w:190,h:20},{x:390,y:496,w:190,h:20},{x:620,y:496,w:140,h:20},{x:150,y:25,w:620,h:18}]
  }
]
const currentLevel = computed(() => levelIndex.value === levels.length ? customLevel.value : levels[levelIndex.value])
const gravityVectors = { down:{x:0,y:1}, up:{x:0,y:-1}, left:{x:-1,y:0}, right:{x:1,y:0} }
const gravityLabel = computed(() => ({down:'↓ DOWN',up:'↑ UP',left:'← LEFT',right:'→ RIGHT'}[gravity.value]))

let ctx, frame = 0, lastTime = 0, animationId = 0
let ball, crates = [], solids = [], spikes = [], goal
let dragging = null, dragOffset = {x:0,y:0}, pointer = {x:0,y:0}
let particles = []
const W = 900, H = 540

function loadLevel() {
  const l = currentLevel.value
  ball = {x:l.ball.x,y:l.ball.y,vx:0,vy:0,r:14}
  crates = l.crates.map(c => ({...c,vx:0,vy:0}))
  solids = l.solids.map(s => ({...s}))
  spikes = l.spikes.map(s => ({...s}))
  goal = {...l.goal,r:22}
  gravity.value = 'down'
  switches.value = 0
  won.value = false
  paused.value = false
  particles = []
}
function resetLevel() { loadLevel() }
function clearCustom() {
  customLevel.value = {
    name:'My Custom Level', description:'A puzzle of your own making.',
    ball:{x:100,y:440}, goal:{x:790,y:440},
    solids:[{x:0,y:500,w:900,h:40},{x:0,y:0,w:24,h:540},{x:876,y:0,w:24,h:540}],
    crates:[], spikes:[]
  }
  if (levelIndex.value === levels.length) loadLevel()
}
function playCustom() {
  if (customLevel.value.solids.length < 3) return
  levelIndex.value = levels.length
  editorOpen.value = false
  loadLevel()
}
function editorSelect(point) {
  const c = customLevel.value
  const objects = [
    ...c.crates.map(item => ({item,type:'crate'})),
    ...c.spikes.map(item => ({item,type:'spike'})),
    ...c.solids.slice(3).map(item => ({item,type:'platform'}))
  ]
  selectedEditorObject = null
  resizingEditorObject = false
  for (let i=objects.length-1;i>=0;i--) {
    const {item,type} = objects[i]
    if (point.x>=item.x-10 && point.x<=item.x+item.w+10 && point.y>=item.y-10 && point.y<=item.y+item.h+10) {
      selectedEditorObject={item,type}
      const nearBR = point.x>=item.x+item.w-18 && point.y>=item.y+item.h-18
      const nearTL = point.x<=item.x+18 && point.y<=item.y+18
      if (nearBR || nearTL) {
        resizingEditorObject=true
        resizeStart={x:point.x,y:point.y,w:item.w,h:item.h,ox:item.x,oy:item.y,corner:nearTL?'tl':'br'}
      }
      return
    }
  }
}
function editorPlace(point) {
  if (!editorOpen.value) return
  const snap = n => Math.round(n / 10) * 10
  const x = Math.max(24, Math.min(850, snap(point.x)))
  const y = Math.max(10, Math.min(490, snap(point.y)))
  const c = customLevel.value
  if (editorTool.value === 'ball') { c.ball = {x,y}; return }
  if (editorTool.value === 'goal') { c.goal = {x,y}; return }
  if (editorTool.value === 'platform') {
    const rect = {x:Math.max(24,Math.min(800,x-50)),y:Math.max(20,Math.min(500,y-8)),w:100,h:16}
    c.solids.push(rect); return
  }
  if (editorTool.value === 'spike') {
    c.spikes.push({x:Math.max(24,Math.min(800,x-40)),y:Math.max(30,Math.min(500,y)),w:80,h:18}); return
  }
  if (editorTool.value === 'crate') {
    c.crates.push({x:Math.max(24,Math.min(820,x-25)),y:Math.max(10,Math.min(480,y-25)),w:50,h:50}); return
  }
  if (editorTool.value === 'erase') {
    const hit = (r) => point.x >= r.x-5 && point.x <= r.x+r.w+5 && point.y >= r.y-5 && point.y <= r.y+r.h+5
    const si = c.spikes.findIndex(hit)
    if (si >= 0) { c.spikes.splice(si,1); return }
    const ci = c.crates.findIndex(hit)
    if (ci >= 0) { c.crates.splice(ci,1); return }
    const ri = c.solids.findIndex((r,i) => i >= 3 && hit(r))
    if (ri >= 0) c.solids.splice(ri,1)
  }
}
const LEVEL_CODE_PREFIX = 'GG1:'
const LEVEL_CODE_KEY = 'gravity-goblin-level-share-v1'
function xorBytes(bytes) {
  const key = new TextEncoder().encode(LEVEL_CODE_KEY)
  return bytes.map((byte,i) => byte ^ key[i % key.length] ^ ((i * 31) & 255))
}
function encodeLevel(level) {
  const raw = new TextEncoder().encode(JSON.stringify(level))
  const scrambled = xorBytes(raw)
  let binary = ''
  for (const byte of scrambled) binary += String.fromCharCode(byte)
  return LEVEL_CODE_PREFIX + btoa(binary)
}
function decodeLevel(code) {
  const clean = code.trim()
  if (!clean.startsWith(LEVEL_CODE_PREFIX)) throw new Error('That code does not look like a Gravity Goblin level code.')
  const binary = atob(clean.slice(LEVEL_CODE_PREFIX.length))
  const scrambled = Uint8Array.from(binary, char => char.charCodeAt(0))
  const raw = xorBytes(scrambled)
  return JSON.parse(new TextDecoder().decode(raw))
}
function validateImportedLevel(level) {
  const rect = value => value && ['x','y','w','h'].every(k => Number.isFinite(value[k])) &&
    value.x>=0 && value.y>=0 && value.w>0 && value.h>0 && value.x+value.w<=900 && value.y+value.h<=540
  if (!level || typeof level.name!=='string' || typeof level.description!=='string' ||
      !level.ball || !Number.isFinite(level.ball.x) || !Number.isFinite(level.ball.y) ||
      !level.goal || !Number.isFinite(level.goal.x) || !Number.isFinite(level.goal.y) ||
      !Array.isArray(level.solids) || level.solids.length<3 || !level.solids.every(rect) ||
      !Array.isArray(level.crates) || !level.crates.every(rect) ||
      !Array.isArray(level.spikes) || !level.spikes.every(rect)) {
    throw new Error('The code contains an invalid or damaged level.')
  }
  if (level.ball.x<24 || level.ball.x>876 || level.ball.y<14 || level.ball.y>526 ||
      level.goal.x<24 || level.goal.x>876 || level.goal.y<22 || level.goal.y>518) {
    throw new Error('The start or goal is outside the playable area.')
  }
  return {
    name:level.name.slice(0,28), description:level.description.slice(0,90),
    ball:{x:level.ball.x,y:level.ball.y}, goal:{x:level.goal.x,y:level.goal.y},
    solids:level.solids.map(r=>({...r})), crates:level.crates.map(r=>({...r})), spikes:level.spikes.map(r=>({...r}))
  }
}
function exportLevelCode() {
  try {
    levelCode.value=encodeLevel(customLevel.value)
    codeMessage.value='Level code created! Copy it and keep it somewhere safe.'
  } catch (error) {
    codeMessage.value='Could not create a code for this level.'
  }
}
function importLevelCode() {
  try {
    const imported=validateImportedLevel(decodeLevel(levelCode.value))
    customLevel.value=imported
    levelIndex.value=levels.length
    selectedEditorObject=null
    loadLevel()
    codeMessage.value='Level loaded successfully. You can edit it or test it!'
  } catch (error) {
    codeMessage.value=error.message || 'Could not read that level code.'
  }
}

function setGravity(dir) {
  if (won.value || gravity.value === dir) return
  gravity.value = dir
  switches.value++
}
function nextLevel() {
  levelIndex.value = (levelIndex.value + 1) % levels.length
  loadLevel()
}
function togglePause() { if (!won.value) paused.value = !paused.value }
function toggleHelp() { showHelp.value = !showHelp.value }
function openEditor() {
  editorOpen.value = !editorOpen.value
  if (editorOpen.value) {
    levelIndex.value = levels.length
    loadLevel()
  }
}

function circleRect(cx, cy, r, rect) {
  const nx = Math.max(rect.x, Math.min(cx, rect.x + rect.w))
  const ny = Math.max(rect.y, Math.min(cy, rect.y + rect.h))
  const dx = cx - nx, dy = cy - ny
  return dx*dx + dy*dy < r*r
}
function resolveCircleRect(obj, r, rect) {
  const nx = Math.max(rect.x, Math.min(obj.x, rect.x + rect.w))
  const ny = Math.max(rect.y, Math.min(obj.y, rect.y + rect.h))
  let dx = obj.x - nx, dy = obj.y - ny
  let d2 = dx*dx + dy*dy
  if (d2 >= r*r) return
  if (d2 < 0.0001) {
    const choices = [
      {d:Math.abs(obj.x-rect.x),x:-1,y:0},
      {d:Math.abs(rect.x+rect.w-obj.x),x:1,y:0},
      {d:Math.abs(obj.y-rect.y),x:0,y:-1},
      {d:Math.abs(rect.y+rect.h-obj.y),x:0,y:1}
    ].sort((a,b)=>a.d-b.d)
    dx=choices[0].x; dy=choices[0].y; d2=1
  }
  const d=Math.sqrt(d2), nxn=dx/d, nyn=dy/d
  const overlap=r-d
  obj.x += nxn*overlap
  obj.y += nyn*overlap
  const vn=obj.vx*nxn+obj.vy*nyn
  if(vn<0){obj.vx-=1.55*vn*nxn;obj.vy-=1.55*vn*nyn}
  obj.vx*=0.995; obj.vy*=0.995
}
function step(dt) {
  const g=gravityVectors[gravity.value], accel=850
  const objects=[{obj:ball,r:ball.r},...crates.map(c=>({obj:c,r:0}))]

  // Integrate the ball and crates. Crates use axis-aligned collision boxes.
  ball.vx += g.x*accel*dt; ball.vy += g.y*accel*dt
  ball.vx *= Math.pow(0.998,dt*60); ball.vy *= Math.pow(0.998,dt*60)
  ball.x += ball.vx*dt; ball.y += ball.vy*dt
  for(let i=0;i<3;i++){
    for(const s of solids) resolveCircleRect(ball,ball.r,s)
    for(const c of crates) resolveCircleRect(ball,ball.r,c)
    ball.x=Math.max(ball.r+24,Math.min(W-ball.r-24,ball.x))
    ball.y=Math.max(ball.r,Math.min(H-ball.r,ball.y))
  }
  for(const c of crates){
    c.vx+=g.x*accel*dt; c.vy+=g.y*accel*dt
    c.vx*=Math.pow(0.992,dt*60); c.vy*=Math.pow(0.992,dt*60)
    c.x+=c.vx*dt; c.y+=c.vy*dt
    for(let i=0;i<3;i++){
      for(const s of solids) resolveBox(c,s)
      c.x=Math.max(24,Math.min(W-24-c.w,c.x))
      c.y=Math.max(0,Math.min(H-c.h,c.y))
    }
  }
  // Keep ball and crate collisions lively but stable.
  for(const c of crates){
    if(circleRect(ball.x,ball.y,ball.r,c)) resolveCircleRect(ball,ball.r,c)
  }
  for(const s of spikes) if(circleRect(ball.x,ball.y,ball.r,s)){
    loadLevel(); return
  }
  const dx=ball.x-goal.x,dy=ball.y-goal.y
  if(dx*dx+dy*dy<(ball.r+goal.r-4)**2){
    won.value=true
    bestMoves.value=bestMoves.value===null?switches.value:Math.min(bestMoves.value,switches.value)
    for(let i=0;i<35;i++) particles.push({x:goal.x,y:goal.y,vx:(Math.random()-.5)*360,vy:(Math.random()-.5)*360,life:1})
  }
}
function resolveBox(c,r){
  const overlapX=Math.min(c.x+c.w-r.x,r.x+r.w-c.x)
  const overlapY=Math.min(c.y+c.h-r.y,r.y+r.h-c.y)
  if(overlapX<=0||overlapY<=0)return
  if(overlapX<overlapY){
    const sign=(c.x+c.w/2)<(r.x+r.w/2)?-1:1
    c.x+=sign*overlapX
    if(c.vx*sign<0)c.vx*=-.25
  }else{
    const sign=(c.y+c.h/2)<(r.y+r.h/2)?-1:1
    c.y+=sign*overlapY
    if(c.vy*sign<0)c.vy*=-.25
  }
  c.vx*=.995;c.vy*=.995
}

function draw() {
  if(!ctx)return
  ctx.clearRect(0,0,W,H)
  // Background grid
  ctx.fillStyle='#101522';ctx.fillRect(0,0,W,H)
  ctx.strokeStyle='rgba(155,180,220,.07)';ctx.lineWidth=1
  for(let x=24;x<W;x+=30){ctx.beginPath();ctx.moveTo(x,0);ctx.lineTo(x,H);ctx.stroke()}
  for(let y=0;y<H;y+=30){ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(W,y);ctx.stroke()}
  // Edge glow
  ctx.strokeStyle='rgba(127,149,255,.35)';ctx.lineWidth=2;ctx.strokeRect(1,1,W-2,H-2)

  // Goal portal
  ctx.save();ctx.translate(goal.x,goal.y);ctx.rotate(frame*.012)
  ctx.shadowBlur=24;ctx.shadowColor='#69f0ae';ctx.strokeStyle='#69f0ae';ctx.lineWidth=5
  ctx.beginPath();ctx.ellipse(0,0,goal.r,goal.r*1.45,0,0,Math.PI*2);ctx.stroke()
  ctx.shadowBlur=0;ctx.strokeStyle='rgba(105,240,174,.4)';ctx.lineWidth=2
  ctx.beginPath();ctx.ellipse(0,0,goal.r*.55,goal.r,0,0,Math.PI*2);ctx.stroke();ctx.restore()

  for(const s of solids){
    ctx.fillStyle='#38445c';ctx.fillRect(s.x,s.y,s.w,s.h)
    ctx.fillStyle='#62718e';ctx.fillRect(s.x,s.y,s.w,4)
    ctx.fillStyle='rgba(255,255,255,.05)';ctx.fillRect(s.x,s.y+4,s.w,3)
  }
  for(const s of spikes){
    ctx.fillStyle='#ff5574';ctx.fillRect(s.x,s.y,s.w,s.h)
    const n=Math.max(1,Math.floor(s.w/18));ctx.fillStyle='#ff9aab'
    for(let i=0;i<n;i++){const x=s.x+i*s.w/n;ctx.beginPath();ctx.moveTo(x,s.y);ctx.lineTo(x+s.w/n/2,s.y-13);ctx.lineTo(x+s.w/n,s.y);ctx.fill()}
  }
  for(const c of crates){
    ctx.fillStyle='#55a9ff';ctx.shadowBlur=12;ctx.shadowColor='rgba(85,169,255,.35)'
    ctx.fillRect(c.x,c.y,c.w,c.h);ctx.shadowBlur=0
    ctx.strokeStyle='#b8ddff';ctx.lineWidth=2;ctx.strokeRect(c.x+5,c.y+5,c.w-10,c.h-10)
    ctx.beginPath();ctx.moveTo(c.x+12,c.y+12);ctx.lineTo(c.x+c.w-12,c.y+c.h-12);ctx.moveTo(c.x+c.w-12,c.y+12);ctx.lineTo(c.x+12,c.y+c.h-12);ctx.stroke()
  }
  // Editor mode marker
  if (editorOpen.value) {
    ctx.fillStyle='rgba(168,139,255,.9)'
    ctx.font='12px monospace'
    ctx.fillText('EDITOR MODE  •  '+editorTool.value.toUpperCase(),34,50)
  }

  // Selected editor object and its draggable resize handle.
  if(editorOpen.value && selectedEditorObject) {
    const r=selectedEditorObject.item
    ctx.save()
    ctx.strokeStyle='#c5a8ff';ctx.lineWidth=2;ctx.setLineDash([6,4])
    ctx.strokeRect(r.x-3,r.y-3,r.w+6,r.h+6)
    ctx.setLineDash([]);ctx.fillStyle='#c5a8ff'
    ctx.fillRect(r.x+r.w-8,r.y+r.h-8,16,16)
    ctx.fillRect(r.x-8,r.y-8,16,16)
    ctx.strokeStyle='#211a32';ctx.lineWidth=2
    ctx.beginPath();ctx.moveTo(r.x+r.w-4,r.y+r.h+3);ctx.lineTo(r.x+r.w+3,r.y+r.h-4)
    ctx.moveTo(r.x-4,r.y+3);ctx.lineTo(r.x+3,r.y-4);ctx.stroke()
    ctx.restore()
  }

  // Ball
  const grad=ctx.createRadialGradient(ball.x-5,ball.y-6,2,ball.x,ball.y,ball.r)
  grad.addColorStop(0,'#fff7c2');grad.addColorStop(.35,'#ffd166');grad.addColorStop(1,'#ed8b28')
  ctx.fillStyle=grad;ctx.shadowBlur=18;ctx.shadowColor='rgba(255,209,102,.5)'
  ctx.beginPath();ctx.arc(ball.x,ball.y,ball.r,0,Math.PI*2);ctx.fill();ctx.shadowBlur=0
  ctx.strokeStyle='#fff1b8';ctx.lineWidth=2;ctx.stroke()

  // Gravity indicator
  const g=gravityVectors[gravity.value]
  ctx.save();ctx.translate(835,55);ctx.strokeStyle='#a8b4d0';ctx.fillStyle='#a8b4d0';ctx.lineWidth=3
  ctx.beginPath();ctx.arc(0,0,23,0,Math.PI*2);ctx.stroke()
  ctx.beginPath();ctx.moveTo(-g.x*11,-g.y*11);ctx.lineTo(g.x*11,g.y*11);ctx.stroke()
  ctx.beginPath();ctx.moveTo(g.x*11,g.y*11);ctx.lineTo(g.x*4-g.y*6,g.y*4+g.x*6);ctx.lineTo(g.x*4+g.y*6,g.y*4-g.x*6);ctx.closePath();ctx.fill()
  ctx.restore()

  for(const p of particles){
    ctx.globalAlpha=Math.max(0,p.life);ctx.fillStyle='#69f0ae';ctx.fillRect(p.x,p.y,4,4);ctx.globalAlpha=1
  }
  ctx.fillStyle='rgba(210,220,245,.55)';ctx.font='12px monospace'
  ctx.fillText('DRAG BLUE CRATES',34,28)
}
function loop(now){
  const dt=Math.min((now-lastTime)/1000||0,0.025);lastTime=now;frame++
  if(!paused.value&&!won.value){step(dt);particles=particles.filter(p=>p.life>0);for(const p of particles){p.x+=p.vx*dt;p.y+=p.vy*dt;p.life-=dt}}
  draw()
  animationId=requestAnimationFrame(loop)
}
function canvasPoint(e){
  const rect=canvas.value.getBoundingClientRect()
  return {x:(e.clientX-rect.left)*W/rect.width,y:(e.clientY-rect.top)*H/rect.height}
}
function pointerDown(e){
  const p=canvasPoint(e);pointer=p
  if (editorOpen.value) {
    if (editorTool.value==='select') {
      editorSelect(p)
      if (selectedEditorObject) canvas.value.setPointerCapture(e.pointerId)
    } else {
      editorPlace(p)
      loadLevel()
    }
    return
  }
  for(let i=crates.length-1;i>=0;i--){const c=crates[i];if(p.x>=c.x&&p.x<=c.x+c.w&&p.y>=c.y&&p.y<=c.y+c.h){dragging=c;dragOffset={x:p.x-c.x,y:p.y-c.y};canvas.value.setPointerCapture(e.pointerId);break}}
}
function pointerMove(e){
  const p=canvasPoint(e)
  if(editorOpen.value && selectedEditorObject && resizingEditorObject) {
    const item=selectedEditorObject.item
    const snap=n=>Math.round(n/10)*10
    if (resizeStart.corner==='tl') {
      const right=resizeStart.ox+resizeStart.w
      const bottom=resizeStart.oy+resizeStart.h
      const nx=Math.max(24,Math.min(right-20,snap(resizeStart.ox+p.x-resizeStart.x)))
      const ny=Math.max(10,Math.min(bottom-16,snap(resizeStart.oy+p.y-resizeStart.y)))
      item.x=nx;item.y=ny;item.w=right-nx;item.h=bottom-ny
    } else {
      item.w=Math.max(20,Math.min(850-item.x,snap(resizeStart.w+p.x-resizeStart.x)))
      item.h=Math.max(16,Math.min(500-item.y,snap(resizeStart.h+p.y-resizeStart.y)))
    }
    loadLevel()
    return
  }
  if(!dragging)return
  dragging.x=p.x-dragOffset.x;dragging.y=p.y-dragOffset.y;dragging.vx=0;dragging.vy=0
}
function pointerUp(){
  if(editorOpen.value && selectedEditorObject && resizingEditorObject) loadLevel()
  resizingEditorObject=false
  dragging=null
}
function onKey(e){
  if(['ArrowUp','ArrowDown','ArrowLeft','ArrowRight',' '].includes(e.key))e.preventDefault()
  const k=e.key.toLowerCase()
  if(k==='arrowup'||k==='w')setGravity('up')
  if(k==='arrowdown'||k==='s')setGravity('down')
  if(k==='arrowleft'||k==='a')setGravity('left')
  if(k==='arrowright'||k==='d')setGravity('right')
  if(k==='r')resetLevel()
  if(k===' ')togglePause()
  if(k==='h')toggleHelp()
}
onMounted(()=>{
  ctx=canvas.value.getContext('2d')
  loadLevel()
  window.addEventListener('keydown',onKey)
  animationId=requestAnimationFrame(loop)
})
onUnmounted(()=>{
  cancelAnimationFrame(animationId)
  window.removeEventListener('keydown',onKey)
})
watch(levelIndex,loadLevel)
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Space+Grotesk:wght@400;500;600;700&display=swap');
*{box-sizing:border-box}
.game{max-width:1040px;margin:0 auto;padding:28px 22px 18px;color:#edf1ff;font-family:'Space Grotesk',sans-serif;background:#0b0f18;min-height:100vh}
.topbar{display:flex;justify-content:space-between;align-items:center;gap:16px;margin-bottom:22px}
.eyebrow,.stat small,.control-label,footer,.level-chip{font-family:'DM Mono',monospace;letter-spacing:.12em}
.eyebrow{font-size:10px;color:#8d9ab9;margin:0 0 7px}
h1{font-size:clamp(28px,5vw,44px);letter-spacing:-.055em;line-height:1;margin:0;font-weight:700}
h1 span{color:#a88bff}
.subtitle{margin:8px 0 0;color:#8d9ab9;font-size:13px}
.level-chip{font-size:11px;color:#a7b1ca;border:1px solid #303950;padding:10px 13px;border-radius:8px;white-space:nowrap}
.level-chip strong{color:#fff;font-size:15px;margin-left:7px}
.hud{display:flex;align-items:center;gap:24px;padding:13px 16px;background:#151c2b;border:1px solid #29334a;border-radius:12px;margin-bottom:12px}
.stat{display:flex;flex-direction:column;gap:4px;min-width:76px}.stat small{font-size:9px;color:#8492b2}.stat strong{font-family:'DM Mono';font-size:14px}
.hud-actions{margin-left:auto;display:flex;gap:8px}
button{font:600 12px 'Space Grotesk';color:#dce4ff;background:#222c40;border:1px solid #394762;border-radius:7px;padding:9px 13px;cursor:pointer;transition:.15s}
button:hover{background:#303d57;border-color:#7c8fb8}button:active{transform:translateY(1px)}
.game-wrap{position:relative;border:1px solid #303b55;border-radius:12px;overflow:hidden;background:#101522;box-shadow:0 18px 50px #0005}
canvas{display:block;width:100%;height:auto;touch-action:none}
.editor-panel{margin:12px 0;padding:15px 17px;background:#171d2e;border:1px solid #66558e;border-radius:12px}
.editor-heading{display:flex;justify-content:space-between;align-items:center;gap:12px}
.editor-heading>div:first-child{display:flex;flex-direction:column;gap:5px}.editor-heading strong{font-size:16px}
.editor-actions,.tool-row{display:flex;gap:7px;flex-wrap:wrap}.tool-row{margin-top:13px}
.tool-row button.selected{background:#a88bff;color:#171323;border-color:#d0c2ff}
.primary-small{background:#a88bff;color:#171323;border-color:#c4b2ff}
.editor-tip{font-size:11px;color:#9ba8c4;margin:10px 0}
.editor-fields{display:flex;gap:12px;flex-wrap:wrap}
.editor-fields label{display:flex;flex-direction:column;gap:5px;flex:1;min-width:180px;color:#9ba8c4;font-size:10px;font-family:'DM Mono'}
.editor-fields input{background:#0e1421;border:1px solid #394762;border-radius:6px;padding:8px;color:#edf1ff;font:12px 'Space Grotesk';min-width:0}
.controls{display:flex;align-items:center;gap:28px;margin-top:14px;padding:15px 17px;background:#151c2b;border:1px solid #29334a;border-radius:12px}
.gravity-controls{min-width:150px}.control-label{display:block;font-size:9px;color:#8492b2;margin-bottom:9px}
.direction-pad{display:flex;flex-direction:column;align-items:center;gap:4px}.direction-pad>div{display:flex;gap:4px}
.direction-pad button{width:35px;height:31px;padding:0;font-size:17px}.direction-pad button.active{background:#a88bff;color:#171323;border-color:#c7b6ff}
.level-info{flex:1;border-left:1px solid #303950;padding-left:25px}.level-info strong{font-size:15px}.level-info p{font-size:12px;color:#9ba8c4;margin:5px 0 0;line-height:1.45}
.side-controls{display:flex;flex-direction:column;gap:7px}
footer{display:flex;justify-content:space-between;gap:12px;color:#56617a;font-size:9px;margin-top:16px}
.win-overlay,.help-overlay{position:absolute;inset:0;display:grid;place-items:center;background:rgba(7,10,18,.76);backdrop-filter:blur(5px);padding:20px}
.win-card,.help-card{position:relative;width:min(430px,100%);padding:30px;background:#192235;border:1px solid #53617e;border-radius:15px;box-shadow:0 20px 70px #0009}
.win-card{text-align:center}.win-icon{font-size:38px;color:#69f0ae;margin-bottom:10px}.win-card h2,.help-card h2{font-size:25px;line-height:1.1;margin:0 0 10px}.win-card p:not(.eyebrow){font-size:13px;color:#aeb9d2;line-height:1.5}.primary{background:#a88bff;color:#171323;border-color:#c4b2ff;padding:11px 18px;margin-top:12px}
.help-card ul{padding-left:19px;color:#bac5dc;font-size:13px;line-height:1.7}.help-card li{margin:8px 0}.hint{padding:11px;background:#242e43;border-radius:8px;color:#d1c4ff;font-size:12px;line-height:1.5}.close{position:absolute;right:15px;top:15px;font-size:20px;padding:2px 9px}
@media(max-width:650px){.editor-heading{align-items:flex-start;flex-direction:column}.editor-fields{flex-direction:column}.game{padding:18px 10px}.hud{gap:12px;padding:10px}.stat{min-width:58px}.stat strong{font-size:11px}.controls{gap:14px;flex-wrap:wrap}.level-info{padding-left:14px}.side-controls{flex-direction:row;margin-left:auto}footer{font-size:8px}.topbar{align-items:flex-start}.level-chip{padding:8px}}

.code-panel{margin-top:14px;padding:13px;border:1px solid #35415a;border-radius:12px;background:#121a2a;display:grid;gap:9px}
.code-heading{display:flex;flex-wrap:wrap;align-items:baseline;gap:10px}
.code-heading strong{font-size:12px;letter-spacing:.12em;color:#c5a8ff}
.code-heading small,.code-note{color:#8997b4;font-size:11px}
.code-actions{display:flex;gap:8px;flex-wrap:wrap}
.code-panel textarea{width:100%;resize:vertical;box-sizing:border-box;background:#0b111d;color:#dce5fa;border:1px solid #3a4965;border-radius:8px;padding:10px;font:12px/1.5 monospace}
.code-message{margin:0;color:#b9e6cb;font-size:12px}

</style>
