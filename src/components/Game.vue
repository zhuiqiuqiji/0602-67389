<template>
  <div class="game-container">
    <canvas ref="gameCanvas" class="game-canvas"></canvas>

    <!-- ========== 主菜单 ========== -->
    <div v-if="gameState === 'menu'" class="overlay">
      <div class="menu-box main-menu">
        <h1 class="game-title">🎯 滚铁环</h1>
        <p class="game-subtitle">传统民俗游戏</p>
        <div class="menu-actions">
          <button class="menu-btn primary" @click="goToSelect('race')">🏁 竞速模式</button>
          <button class="menu-btn secondary" @click="goToSelect('trick')">🎪 技巧模式</button>
          <button class="menu-btn accent" @click="goToOnline">🌐 在线比赛</button>
        </div>
        <div class="menu-footer">
          <span class="key-hint">选择模式开始游戏</span>
        </div>
      </div>
    </div>

    <!-- ========== 选择界面 ========== -->
    <div v-if="gameState === 'select'" class="overlay">
      <div class="menu-box select-menu">
        <h2 class="select-title">{{ gameMode === 'race' ? '🏁 竞速模式' : gameMode === 'trick' ? '🎪 技巧模式' : '🌐 在线比赛' }}</h2>

        <div class="select-section">
          <h3>选择铁环</h3>
          <div class="card-row">
            <div v-for="(h, idx) in hoopTypes" :key="idx" class="card" :class="{ selected: selectedHoop === idx }" @click="selectedHoop = idx">
              <div class="card-icon">{{ h.icon }}</div>
              <div class="card-name">{{ h.name }}</div>
              <div class="card-stats">
                <span>⚡{{ h.stats.speed }}</span>
                <span>⚖️{{ h.stats.balance }}</span>
                <span>🛡️{{ h.stats.defense }}</span>
              </div>
            </div>
          </div>
        </div>

        <div class="select-section">
          <h3>铁环外观</h3>
          <div class="color-row">
            <div v-for="(c, idx) in hoopColors" :key="idx" class="color-swatch" :class="{ selected: selectedColor === idx }" :style="{ background: c.main }" @click="selectedColor = idx"></div>
          </div>
          <div class="pattern-row">
            <div v-for="(p, idx) in hoopPatterns" :key="idx" class="pattern-btn" :class="{ selected: selectedPattern === idx }" @click="selectedPattern = idx">{{ p.name }}</div>
          </div>
        </div>

        <div class="select-section">
          <h3>选择地图</h3>
          <div class="card-row">
            <div v-for="(m, idx) in mapTypes" :key="idx" class="card" :class="{ selected: selectedMap === idx }" @click="selectedMap = idx">
              <div class="card-icon">{{ m.icon }}</div>
              <div class="card-name">{{ m.name }}</div>
              <div class="card-desc">{{ m.desc }}</div>
            </div>
          </div>
        </div>

        <div class="select-section" v-if="gameMode !== 'online'">
          <h3>AI 对手</h3>
          <div class="ai-row">
            <div v-for="(ai, idx) in aiLevels" :key="idx" class="ai-btn" :class="{ selected: selectedAI === idx }" @click="selectedAI = idx">{{ ai.name }}</div>
          </div>
        </div>

        <div class="select-actions">
          <button class="menu-btn back" @click="gameState = 'menu'">返回</button>
          <button class="menu-btn primary" @click="startGame">开始游戏</button>
        </div>
      </div>
    </div>

    <!-- ========== 游戏HUD ========== -->
    <div v-if="gameState === 'playing'" class="hud">
      <div class="hud-item">
        <span class="hud-label">⏱️ 时间</span>
        <span class="hud-value">{{ formatTime(elapsedTime) }}</span>
      </div>
      <div class="hud-item">
        <span class="hud-label">🏁 进度</span>
        <span class="hud-value">{{ Math.floor(progress * 100) }}%</span>
      </div>
      <div class="hud-item balance-bar">
        <span class="hud-label">⚖️ 平衡</span>
        <div class="balance-container">
          <div class="balance-fill" :style="{ width: balancePercent + '%', background: balanceColor }"></div>
        </div>
      </div>
      <div class="hud-item">
        <span class="hud-label">🚀 速度</span>
        <span class="hud-value">{{ Math.floor(speed * 10) }}</span>
      </div>
      <div class="hud-item" v-if="gameMode === 'trick'">
        <span class="hud-label">🎪 技巧</span>
        <span class="hud-value">{{ trickScore }}</span>
      </div>
      <div class="hud-item" v-if="selectedAI > 0 || gameMode === 'online'">
        <span class="hud-label">📊 排名</span>
        <span class="hud-value">{{ currentRank }}</span>
      </div>
    </div>

    <div v-if="gameState === 'playing' && (selectedAI > 0 || gameMode === 'online')" class="minimap">
      <canvas ref="minimapCanvas" class="minimap-canvas" width="140" height="140"></canvas>
    </div>

    <div v-if="gameState === 'playing'" class="progress-bar-container">
      <div class="progress-fill" :style="{ width: (progress * 100) + '%' }"></div>
      <div class="progress-markers">
        <span v-for="i in 5" :key="i" class="marker" :style="{ left: (i * 20) + '%' }">🚩</span>
      </div>
    </div>

    <div v-if="gameState === 'playing' && gameMode === 'trick' && activeTrickZone" class="trick-zone-hint">
      <span class="trick-icon">🎪</span> {{ activeTrickZone.name }} — 按 <span class="key">空格</span> 完成技巧！
    </div>

    <!-- ========== 在线大厅 ========== -->
    <div v-if="gameState === 'online-lobby'" class="overlay">
      <div class="menu-box lobby-menu">
        <h2 class="select-title">🌐 在线比赛</h2>

        <div class="lobby-conn" v-if="onlineStatus === 'connecting'">
          <div class="spinner"></div>
          <p class="conn-text">正在连接服务器...</p>
        </div>

        <template v-else>
          <div class="lobby-header">
            <div class="lobby-room"><span class="dot green"></span> 房间 {{ onlineRoomId }}</div>
            <div class="lobby-status-tag" :class="onlineStatus">
              {{ onlineStatus === 'matching' ? '匹配中...' : onlineStatus === 'ready' ? '匹配完成' : onlineStatus === 'all-ready' ? '即将开始！' : onlineStatus }}
            </div>
          </div>

          <div class="lobby-player-list">
            <div class="lobby-me">
              <span class="player-avatar">🎮</span>
              <span class="player-name me-name">你</span>
              <span class="player-ready" :class="{ ready: true }">✅ 就绪</span>
            </div>
            <transition-group name="slide-in">
              <div v-for="(p, idx) in onlinePlayers" :key="p.name + idx" class="lobby-player-row">
                <span class="player-avatar">{{ p.avatar }}</span>
                <span class="player-name">{{ p.name }}</span>
                <span class="player-ping">{{ p.ping }}ms</span>
                <span class="player-ready" :class="{ ready: p.ready }">{{ p.ready ? '✅' : '⏳' }}</span>
              </div>
            </transition-group>
            <div v-if="onlineStatus === 'matching'" class="lobby-waiting">
              <div class="spinner small"></div> 等待更多玩家加入...
            </div>
          </div>

          <div class="select-section" style="margin-top:16px">
            <h3>选择铁环</h3>
            <div class="card-row">
              <div v-for="(h, idx) in hoopTypes" :key="idx" class="card" :class="{ selected: selectedHoop === idx }" @click="selectedHoop = idx">
                <div class="card-icon">{{ h.icon }}</div>
                <div class="card-name">{{ h.name }}</div>
              </div>
            </div>
          </div>

          <div class="select-section">
            <h3>铁环外观</h3>
            <div class="color-row">
              <div v-for="(c, idx) in hoopColors" :key="idx" class="color-swatch" :class="{ selected: selectedColor === idx }" :style="{ background: c.main }" @click="selectedColor = idx"></div>
            </div>
          </div>

          <div class="select-section">
            <h3>选择地图</h3>
            <div class="card-row">
              <div v-for="(m, idx) in mapTypes" :key="idx" class="card" :class="{ selected: selectedMap === idx }" @click="selectedMap = idx">
                <div class="card-icon">{{ m.icon }}</div>
                <div class="card-name">{{ m.name }}</div>
              </div>
            </div>
          </div>

          <div class="lobby-actions">
            <button class="menu-btn back" @click="gameState = 'menu'">离开</button>
            <button class="menu-btn primary" :disabled="onlineStatus === 'matching' || onlineStatus === 'connecting'" @click="toggleLobbyReady">
              {{ lobbyReady ? '✅ 已就绪' : '🎯 准备就绪' }}
            </button>
          </div>
        </template>
      </div>
    </div>

    <!-- ========== 倒计时 ========== -->
    <div v-if="gameState === 'countdown'" class="countdown-overlay">
      <div class="countdown-number">{{ Math.ceil(onlineCountdown / 1000) }}</div>
      <div class="countdown-label">{{ Math.ceil(onlineCountdown / 1000) > 0 ? '准备！' : '出发！' }}</div>
    </div>

    <!-- ========== 结束界面 ========== -->
    <div v-if="gameState === 'end'" class="overlay">
      <div class="menu-box">
        <h2 class="result-title">{{ scoreResult.win ? '🎉 恭喜完赛！' : '😢 铁环倒下了...' }}</h2>
        <div class="score-details">
          <div class="score-row">
            <span>⏱️ 完成时间</span>
            <span>{{ formatTime(scoreResult.time) }}</span>
          </div>
          <div class="score-row">
            <span>⚖️ 稳定性</span>
            <span>{{ scoreResult.stability }}%</span>
          </div>
          <div class="score-row" v-if="gameMode === 'trick'">
            <span>🎪 技巧分</span>
            <span>{{ scoreResult.trickPoints }}</span>
          </div>
          <div class="score-row" v-if="selectedAI > 0 || gameMode === 'online'">
            <span>📊 排名</span>
            <span>{{ scoreResult.rank }} / {{ scoreResult.totalRacers }}</span>
          </div>
          <div class="score-row">
            <span>🏁 完成进度</span>
            <span>{{ Math.floor(scoreResult.progress * 100) }}%</span>
          </div>
          <div class="score-row total">
            <span>🏆 总评分</span>
            <span class="total-score">{{ scoreResult.totalScore }}</span>
          </div>
          <div class="score-rank">
            评级: <span :class="'rank ' + scoreResult.grade">{{ scoreResult.gradeText }}</span>
          </div>
        </div>
        <div class="end-actions">
          <button class="menu-btn primary" @click="restartGame">再玩一次</button>
          <button class="menu-btn back" @click="gameState = 'menu'">返回菜单</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'

const gameState = ref('menu')
const gameMode = ref('race')
const gameCanvas = ref(null)
const minimapCanvas = ref(null)
let ctx = null
let animationId = null
let lastTime = 0

const selectedHoop = ref(0)
const selectedColor = ref(0)
const selectedPattern = ref(0)
const selectedMap = ref(0)
const selectedAI = ref(0)

const hoopTypes = [
  { name: '轻巧竹环', icon: '🎋', radius: 28, mass: 0.6, inertia: 0.7, gyroFactor: 0.6, friction: 0.025, maxSpeed: 10, accel: 0.18, turnRate: 0.04, stats: { speed: 9, balance: 4, defense: 3 } },
  { name: '标准铁环', icon: '⚙️', radius: 35, mass: 1.0, inertia: 1.0, gyroFactor: 1.0, friction: 0.02, maxSpeed: 8, accel: 0.15, turnRate: 0.03, stats: { speed: 6, balance: 6, defense: 6 } },
  { name: '重型钢环', icon: '🛡️', radius: 42, mass: 1.6, inertia: 1.5, gyroFactor: 1.6, friction: 0.015, maxSpeed: 6, accel: 0.10, turnRate: 0.02, stats: { speed: 3, balance: 9, defense: 9 } }
]

const hoopColors = [
  { name: '银白', main: '#C0C0C0', gradient: ['#E0E0E0', '#9E9E9E', '#616161', '#BDBDBD'] },
  { name: '赤金', main: '#FFD700', gradient: ['#FFE082', '#FFD700', '#FFA000', '#FFE082'] },
  { name: '朱红', main: '#E53935', gradient: ['#EF5350', '#E53935', '#B71C1C', '#EF5350'] },
  { name: '翠绿', main: '#43A047', gradient: ['#66BB6A', '#43A047', '#2E7D32', '#66BB6A'] },
  { name: '湛蓝', main: '#1E88E5', gradient: ['#42A5F5', '#1E88E5', '#1565C0', '#42A5F5'] },
  { name: '墨紫', main: '#8E24AA', gradient: ['#AB47BC', '#8E24AA', '#6A1B9A', '#AB47BC'] }
]

const hoopPatterns = [
  { name: '素面', id: 'plain' },
  { name: '条纹', id: 'stripes' },
  { name: '星芒', id: 'star' },
  { name: '焰纹', id: 'flame' }
]

const mapTypes = [
  {
    name: '乡村小路', icon: '🌾', desc: '弯道平缓，适合新手',
    trackLength: 3000, trackWidth: 130, curveIntensity: 1.0, obstacleCount: 8,
    skyColors: ['#87CEEB', '#B0E0E6', '#98D8C8'],
    mountainColors: ['#6B8E7A', '#527360'],
    groundColor: '#7CB342', groundDetail: 'rgba(104,159,56,0.3)',
    roadColors: ['#D4A574', '#C99868'], edgeColor: 'rgba(139,90,43,0.5)',
    treeColors: ['#2E7D32', '#388E3C', '#43A047'],
    sceneryType: 'village'
  },
  {
    name: '城市公园', icon: '🏙️', desc: '急弯多，考验操控',
    trackLength: 3500, trackWidth: 110, curveIntensity: 1.6, obstacleCount: 15,
    skyColors: ['#90CAF9', '#BBDEFB', '#C8E6C9'],
    mountainColors: ['#78909C', '#607D8B'],
    groundColor: '#66BB6A', groundDetail: 'rgba(56,142,60,0.3)',
    roadColors: ['#B0BEC5', '#90A4AE'], edgeColor: 'rgba(69,90,100,0.5)',
    treeColors: ['#1B5E20', '#2E7D32', '#388E3C'],
    sceneryType: 'park'
  },
  {
    name: '障碍赛道', icon: '🌋', desc: '障碍密集，极限挑战',
    trackLength: 4000, trackWidth: 100, curveIntensity: 2.0, obstacleCount: 25,
    skyColors: ['#FF8A65', '#FFAB91', '#FFE0B2'],
    mountainColors: ['#795548', '#5D4037'],
    groundColor: '#A1887F', groundDetail: 'rgba(121,85,72,0.3)',
    roadColors: ['#8D6E63', '#795548'], edgeColor: 'rgba(62,39,35,0.5)',
    treeColors: ['#33691E', '#558B2F', '#689F38'],
    sceneryType: 'extreme'
  }
]

const aiLevels = [
  { name: '无', skill: 0 },
  { name: '🟢 新手', skill: 0.4 },
  { name: '🟡 中等', skill: 0.65 },
  { name: '🔴 高手', skill: 0.9 }
]

const HOOP_COLLISION_DIST = 30
const OBSTACLE_COLLISION_LATERAL = 18

const onlinePlayers = ref([])
const onlineRoomId = ref('')
const onlineStatus = ref('idle')
const onlineCountdown = ref(0)
const lobbyReady = ref(false)

const elapsedTime = ref(0)
const progress = ref(0)
const balance = ref(50)
const speed = ref(0)
const trickScore = ref(0)
const currentRank = ref(1)

const balancePercent = computed(() => 100 - Math.abs(balance.value - 50) * 2)
const balanceColor = computed(() => {
  const p = balancePercent.value
  if (p > 70) return '#4CAF50'
  if (p > 40) return '#FF9800'
  return '#F44336'
})

const scoreResult = ref({
  win: false, time: 0, stability: 0, progress: 0,
  totalScore: 0, grade: 'C', gradeText: '加油',
  trickPoints: 0, rank: 1, totalRacers: 1
})

let canvasWidth = 0
let canvasHeight = 0
let hoop = null
let hook = null
let track = null
let obstacles = []
let sceneryItems = []
let particles = []
let trickZones = []
let activeTrickZone = null
let aiRacers = []
let keys = {}
let stabilitySum = 0
let stabilityWeight = 0
let trickCombo = 0
let lastTrickTime = 0

function formatTime(ms) {
  const s = Math.floor(ms / 1000)
  const m = Math.floor(s / 60)
  const sec = s % 60
  const ms2 = Math.floor((ms % 1000) / 10)
  return `${String(m).padStart(2, '0')}:${String(sec).padStart(2, '0')}.${String(ms2).padStart(2, '0')}`
}
function lerp(a, b, t) { return a + (b - a) * t }
function clamp(v, mn, mx) { return Math.max(mn, Math.min(mx, v)) }
function getHoop() { return hoopTypes[selectedHoop.value] }
function getMap() { return mapTypes[selectedMap.value] }
function getColor() { return hoopColors[selectedColor.value] }

function goToSelect(mode) { gameMode.value = mode; gameState.value = 'select' }
function goToOnline() {
  gameMode.value = 'online'
  onlineStatus.value = 'connecting'
  lobbyReady.value = false
  onlinePlayers.value = []
  gameState.value = 'online-lobby'
  onlineRoomId.value = ''

  const connTimer = setTimeout(() => {
    onlineStatus.value = 'connected'
    const seed = Date.now().toString(36).toUpperCase().slice(-6)
    onlineRoomId.value = 'ROOM-' + seed
    onlineStatus.value = 'matching'
    const onlinePool = [
      { name: '小明', avatar: '😎', basePing: 20 },
      { name: '铁环侠', avatar: '🤠', basePing: 35 },
      { name: '风中少年', avatar: '🧑‍🦱', basePing: 25 },
      { name: '追风者', avatar: '🏃', basePing: 50 },
      { name: '老司机', avatar: '🦊', basePing: 45 },
      { name: '小飞侠', avatar: '�', basePing: 30 },
      { name: '青衫客', avatar: '�', basePing: 60 },
      { name: '赤兔', avatar: '�', basePing: 28 }
    ]
    const targetCount = 3 + Math.floor(Math.random() * 3)
    const shuffled = onlinePool.sort(() => Math.random() - 0.5).slice(0, targetCount)
    let added = 0
    const addInterval = setInterval(() => {
      if (added >= shuffled.length) {
        clearInterval(addInterval)
        onlineStatus.value = 'ready'
        return
      }
      const p = shuffled[added]
      onlinePlayers.value.push({
        ...p,
        ping: p.basePing + Math.floor(Math.random() * 30),
        ready: Math.random() > 0.3,
        joined: true
      })
      added++
    }, 600 + Math.random() * 500)
  }, 1500)
}
function toggleLobbyReady() {
  lobbyReady.value = !lobbyReady.value
  if (lobbyReady.value) {
    onlineStatus.value = 'all-ready'
    setTimeout(() => {
      if (gameState.value === 'online-lobby') {
        startGame()
      }
    }, 2000)
  } else {
    onlineStatus.value = 'ready'
  }
}

function generateTrack() {
  const map = getMap()
  const waypoints = []
  const segments = 40
  for (let i = 0; i <= segments; i++) {
    const t = i / segments
    const dist = t * map.trackLength
    const ci = map.curveIntensity
    const curve = Math.sin(t * Math.PI * 3) * 150 * ci + Math.sin(t * Math.PI * 7) * 50 * ci + Math.cos(t * Math.PI * 5) * 30 * ci
    waypoints.push({ distance: dist, centerX: curve, width: map.trackWidth })
  }
  return waypoints
}

function generateObstacles() {
  const map = getMap()
  const obs = []
  for (let i = 0; i < map.obstacleCount; i++) {
    const dist = 300 + (i / map.obstacleCount) * (map.trackLength - 500) + (Math.random() - 0.5) * 150
    const lateral = (Math.random() - 0.5) * (map.trackWidth * 0.5)
    const type = Math.random() > 0.5 ? 'stone' : 'cone'
    obs.push({ distance: dist, lateral, type, size: type === 'stone' ? 25 : 20, hit: false })
  }
  return obs
}

function generateScenery() {
  const map = getMap()
  const items = []
  const count = map.sceneryType === 'park' ? 100 : map.sceneryType === 'extreme' ? 40 : 80
  for (let i = 0; i < count; i++) {
    const dist = i * (map.trackLength / count) + Math.random() * 30
    const side = Math.random() > 0.5 ? 1 : -1
    const offset = (map.trackWidth / 2 + 40 + Math.random() * 60) * side
    let type
    if (map.sceneryType === 'park') type = Math.random() > 0.4 ? 'tree' : (Math.random() > 0.5 ? 'bench' : 'lamp')
    else if (map.sceneryType === 'extreme') type = Math.random() > 0.6 ? 'rock' : 'cactus'
    else type = Math.random() > 0.3 ? 'tree' : 'bush'
    items.push({ distance: dist, lateral: offset, size: 25 + Math.random() * 25, type, variant: Math.floor(Math.random() * 3) })
  }
  return items
}

function generateTrickZones() {
  if (gameMode.value !== 'trick') return []
  const map = getMap()
  const names = ['急转弯漂移', '窄道穿针', '飞跃跳台', '环形绕圈', '蛇形走位', '极限闪避']
  const zones = []
  for (let i = 0; i < 6; i++) {
    zones.push({ distance: 400 + (i / 6) * (map.trackLength - 800), name: names[i], width: 80, completed: false, points: 100 + i * 50 })
  }
  return zones
}

function generateAIRacers() {
  const aiSkill = aiLevels[selectedAI.value].skill
  if (aiSkill === 0 && gameMode.value !== 'online') return []
  const names = gameMode.value === 'online' ? onlinePlayers.value.map(p => p.name) : ['AI-小白', 'AI-老王']
  const count = gameMode.value === 'online' ? Math.min(names.length, 4) : (selectedAI.value > 0 ? 2 : 0)
  const racers = []
  for (let i = 0; i < count; i++) {
    racers.push({
      name: names[i % names.length],
      distance: 0, lateralOffset: 0, angle: 0, rotation: 0, tilt: 0,
      velocity: 0, angularVelocity: 0,
      balance: 50,
      skill: gameMode.value === 'online' ? 0.5 + Math.random() * 0.4 : aiSkill,
      finished: false, finishTime: 0, dead: false,
      hook: { power: 0, isPushing: false, pushTimer: 0 },
      color: hoopColors[(i + 1) % hoopColors.length]
    })
  }
  return racers
}

function getTrackAtDistance(dist) {
  const map = getMap()
  const t = clamp(dist / map.trackLength, 0, 1) * (track.length - 1)
  const idx = Math.floor(t)
  const frac = t - idx
  const a = track[idx]
  const b = track[Math.min(idx + 1, track.length - 1)]
  return { centerX: lerp(a.centerX, b.centerX, frac), width: lerp(a.width, b.width, frac) }
}

function initGame() {
  hoop = { distance: 0, lateralOffset: 0, angle: 0, rotation: 0, tilt: 0, velocity: 0, angularVelocity: 0 }
  hook = { angle: 0, power: 0, isPushing: false, pushTimer: 0 }
  track = generateTrack()
  obstacles = generateObstacles()
  sceneryItems = generateScenery()
  trickZones = generateTrickZones()
  aiRacers = generateAIRacers()
  particles = []
  activeTrickZone = null
  trickCombo = 0
  lastTrickTime = 0
  stabilitySum = 0
  stabilityWeight = 0
  elapsedTime.value = 0
  progress.value = 0
  balance.value = 50
  speed.value = 0
  trickScore.value = 0
  currentRank.value = 1
}

function handleKeyDown(e) {
  keys[e.code] = true
  if (e.code === 'Space') {
    e.preventDefault()
    if (!hook.isPushing) {
      hook.isPushing = true
      hook.pushTimer = 15
      if (gameMode.value === 'trick' && activeTrickZone && !activeTrickZone.completed) {
        activeTrickZone.completed = true
        const now = Date.now()
        trickCombo = (now - lastTrickTime < 3000) ? trickCombo + 1 : 1
        lastTrickTime = now
        trickScore.value += activeTrickZone.points * trickCombo
        for (let i = 0; i < 15; i++) {
          particles.push({
            x: (Math.random() - 0.5) * 80, y: -30 - Math.random() * 40,
            vx: (Math.random() - 0.5) * 4, vy: -Math.random() * 4 - 1,
            life: 50, maxLife: 50, size: 4 + Math.random() * 4, type: 'trick', color: '#FFD700'
          })
        }
      }
    }
  }
}
function handleKeyUp(e) { keys[e.code] = false }

function updatePhysics(dt) {
  const deltaTime = dt / 16.67
  const hp = getHoop()
  const map = getMap()

  let accelerate = 0, turn = 0
  if (keys['ArrowUp'] || keys['KeyW']) accelerate += 1
  if (keys['ArrowDown'] || keys['KeyS']) accelerate -= 0.5
  if (keys['ArrowLeft'] || keys['KeyA']) turn -= 1
  if (keys['ArrowRight'] || keys['KeyD']) turn += 1

  if (hook.pushTimer > 0) {
    hook.pushTimer -= deltaTime
    accelerate += 2 * hp.mass
    hook.power = hook.pushTimer / 15
  } else {
    hook.power = 0
    hook.isPushing = false
  }

  hoop.velocity += accelerate * (hp.accel / hp.inertia) * deltaTime
  hoop.velocity -= hp.friction * hp.mass * deltaTime
  hoop.velocity *= (1 - 0.001 * (1 / hp.inertia) * deltaTime)
  hoop.velocity = clamp(hoop.velocity, 0, hp.maxSpeed)

  const turnAmount = turn * hp.turnRate * (0.5 + hoop.velocity / hp.maxSpeed * 0.5)
  hoop.angularVelocity = turnAmount * deltaTime
  hoop.lateralOffset += turn * 0.8 * (1 / hp.mass * 0.5 + 0.5) * deltaTime
  hoop.lateralOffset = clamp(hoop.lateralOffset, -(map.trackWidth * 0.7), map.trackWidth * 0.7)

  hoop.distance += hoop.velocity * deltaTime
  hoop.rotation += hoop.velocity * (3 / hp.radius * 35) * deltaTime
  hoop.angle += hoop.angularVelocity

  const trackInfo = getTrackAtDistance(hoop.distance)
  const trackCenterOffset = hoop.lateralOffset - trackInfo.centerX * 0.3

  let balanceChange = 0
  const currentDirection = balance.value < 50 ? -1 : 1
  const imbalanceForce = Math.abs(trackCenterOffset) * 0.02 * deltaTime
  const turnForce = Math.abs(hoop.angularVelocity) * 3 * deltaTime
  balanceChange -= (imbalanceForce + turnForce) * currentDirection

  const gyroBonus = (hoop.velocity / hp.maxSpeed) * 0.03 * hp.gyroFactor * deltaTime
  const distToCenter = 50 - balance.value
  balanceChange += distToCenter * gyroBonus

  if (hoop.velocity < 1) {
    const slowForce = (1 - hoop.velocity) * 0.3 * (1 / hp.gyroFactor) * deltaTime
    balanceChange -= slowForce * currentDirection
  }

  if (hook.power > 0) {
    balanceChange += distToCenter * hook.power * 0.08 * deltaTime
  }

  balanceChange += distToCenter * 0.02 * deltaTime

  balance.value = clamp(balance.value + balanceChange, 0, 100)

  const bp = 100 - Math.abs(balance.value - 50) * 2
  stabilitySum += bp * dt
  stabilityWeight += dt

  hoop.tilt = (balance.value - 50) / 50
  progress.value = clamp(hoop.distance / map.trackLength, 0, 1)
  speed.value = hoop.velocity

  const collisionDist = HOOP_COLLISION_DIST
  const collisionLateral = OBSTACLE_COLLISION_LATERAL
  for (const obs of obstacles) {
    if (obs.hit) continue
    const dd = Math.abs(obs.distance - hoop.distance)
    const ld = Math.abs(obs.lateral - hoop.lateralOffset)
    if (dd < collisionDist && ld < collisionLateral + obs.size * 0.1) {
      obs.hit = true
      const pushDir = balance.value < 50 ? -1 : 1
      const impact = 20 * (1 / hp.gyroFactor * 0.5 + 0.5)
      balance.value = clamp(balance.value + pushDir * impact, 0, 100)
      hoop.velocity *= 0.6
      for (let i = 0; i < 10; i++) {
        particles.push({
          x: obs.lateral, y: -10, vx: (Math.random() - 0.5) * 6, vy: -Math.random() * 5 - 2,
          life: 40, maxLife: 40, size: 4 + Math.random() * 5, type: 'hit',
          color: obs.type === 'stone' ? '#8B7355' : '#FF6B35'
        })
      }
    }
  }

  if (Math.abs(trackCenterOffset) > map.trackWidth / 2 - 10) {
    balance.value -= 2 * deltaTime
    if (particles.length < 30 && Math.random() > 0.7) {
      particles.push({ x: 0, y: 0, vx: (Math.random() - 0.5) * 3, vy: -Math.random() * 2, life: 30, maxLife: 30, size: 3 + Math.random() * 4, type: 'dust' })
    }
  }

  activeTrickZone = null
  if (gameMode.value === 'trick') {
    for (const z of trickZones) {
      if (z.completed) continue
      if (Math.abs(hoop.distance - z.distance) < z.width / 2) { activeTrickZone = z; break }
    }
  }

  for (const ai of aiRacers) {
    if (ai.finished || ai.dead) continue
    const aiHp = getHoop()
    const aiMap = getMap()
    const ti = getTrackAtDistance(ai.distance)

    let accelerate = 0, turn = 0

    const diffToCenter = ti.centerX * 0.3 - ai.lateralOffset
    const targetTurn = clamp(diffToCenter / 60, -1, 1)
    turn = targetTurn * (0.6 + ai.skill * 0.4)

    accelerate = (0.6 + ai.skill * 0.4)

    if (Math.abs(ai.balance - 50) > 35) accelerate = -0.3

    if (ai.hook.pushTimer > 0) {
      ai.hook.pushTimer -= dt / 16.67
      accelerate += 2 * aiHp.mass
      ai.hook.power = ai.hook.pushTimer / 15
    } else {
      ai.hook.power = 0
      ai.hook.isPushing = false
    }
    if (Math.random() < ai.skill * 0.015 && !ai.hook.isPushing && ai.velocity > 1.5) {
      ai.hook.isPushing = true
      ai.hook.pushTimer = 15
    }

    ai.velocity += accelerate * (aiHp.accel / aiHp.inertia) * dt / 16.67
    ai.velocity -= aiHp.friction * aiHp.mass * dt / 16.67
    ai.velocity *= (1 - 0.001 * (1 / aiHp.inertia) * dt / 16.67)
    ai.velocity = clamp(ai.velocity, 0, aiHp.maxSpeed)

    const turnAmount = turn * aiHp.turnRate * (0.5 + ai.velocity / aiHp.maxSpeed * 0.5)
    ai.angularVelocity = turnAmount * dt / 16.67
    ai.lateralOffset += turn * 0.8 * (1 / aiHp.mass * 0.5 + 0.5) * dt / 16.67
    ai.lateralOffset = clamp(ai.lateralOffset, -(aiMap.trackWidth * 0.7), aiMap.trackWidth * 0.7)

    ai.distance += ai.velocity * dt / 16.67
    ai.rotation += ai.velocity * (3 / aiHp.radius * 35) * dt / 16.67
    ai.angle += ai.angularVelocity

    const aiTrackCenterOffset = ai.lateralOffset - ti.centerX * 0.3
    let aiBalanceChange = 0
    const aiCurDir = ai.balance < 50 ? -1 : 1
    const aiImbalanceForce = Math.abs(aiTrackCenterOffset) * 0.02 * dt / 16.67
    const aiTurnForce = Math.abs(ai.angularVelocity) * 3 * dt / 16.67
    aiBalanceChange -= (aiImbalanceForce + aiTurnForce) * aiCurDir

    const aiGyroBonus = (ai.velocity / aiHp.maxSpeed) * 0.03 * aiHp.gyroFactor * dt / 16.67
    const aiDistToCenter = 50 - ai.balance
    aiBalanceChange += aiDistToCenter * aiGyroBonus

    if (ai.velocity < 1) {
      const aiSlowForce = (1 - ai.velocity) * 0.3 * (1 / aiHp.gyroFactor) * dt / 16.67
      aiBalanceChange -= aiSlowForce * aiCurDir
    }
    if (ai.hook.power > 0) {
      aiBalanceChange += aiDistToCenter * ai.hook.power * 0.08 * dt / 16.67
    }
    aiBalanceChange += aiDistToCenter * 0.02 * dt / 16.67

    ai.balance = clamp(ai.balance + aiBalanceChange, 0, 100)
    ai.tilt = (ai.balance - 50) / 50

    if (ai.balance <= 0 || ai.balance >= 100) { ai.dead = true; continue }

    for (const obs of obstacles) {
      if (obs.hit) continue
      const dd = Math.abs(obs.distance - ai.distance)
      const ld = Math.abs(obs.lateral - ai.lateralOffset)
      if (dd < HOOP_COLLISION_DIST && ld < OBSTACLE_COLLISION_LATERAL + obs.size * 0.1) {
        obs.hit = true
        const pushDir = ai.balance < 50 ? -1 : 1
        ai.balance = clamp(ai.balance + pushDir * 20 * (1 / aiHp.gyroFactor * 0.5 + 0.5), 0, 100)
        ai.velocity *= 0.6
      }
    }

    if (Math.abs(aiTrackCenterOffset) > aiMap.trackWidth / 2 - 10) {
      ai.balance -= 2 * dt / 16.67
    }

    if (ai.distance >= aiMap.trackLength) { ai.finished = true; ai.finishTime = elapsedTime.value }
  }

  for (let i = particles.length - 1; i >= 0; i--) {
    const p = particles[i]
    if (p.vy !== undefined) p.vy += 0.15 * deltaTime
    p.x += (p.vx || 0) * deltaTime
    p.y += (p.vy || 0) * deltaTime
    p.life -= deltaTime
    if (p.life <= 0) particles.splice(i, 1)
  }

  let rank = 1
  for (const ai of aiRacers) { if (ai.distance > hoop.distance) rank++ }
  currentRank.value = rank

  if (balance.value <= 0 || balance.value >= 100) { endGame(false); return }
  if (hoop.distance >= map.trackLength) { endGame(true) }
}

function render() {
  if (!ctx) return
  ctx.clearRect(0, 0, canvasWidth, canvasHeight)
  const map = getMap()
  const cd = hoop.distance
  drawSky(map)
  drawMountains(cd, map)
  drawGround(cd, map)
  drawTrackR(cd, map)
  drawTrickZonesGfx(cd)
  drawSceneryGfx(cd, map)
  drawObstaclesGfx(cd, map)
  drawAIRacersGfx(cd)
  drawHoopAndHook()
  drawParticlesGfx()
  drawMinimap()
}

function drawSky(map) {
  const g = ctx.createLinearGradient(0, 0, 0, canvasHeight * 0.6)
  g.addColorStop(0, map.skyColors[0]); g.addColorStop(0.5, map.skyColors[1]); g.addColorStop(1, map.skyColors[2])
  ctx.fillStyle = g; ctx.fillRect(0, 0, canvasWidth, canvasHeight * 0.6)
  ctx.fillStyle = 'rgba(255,255,255,0.8)'
  const co = (hoop.distance * 0.02) % 400
  for (let i = 0; i < 5; i++) {
    const cx = ((i * 300 + 100 - co) % (canvasWidth + 400)) - 200
    ctx.beginPath()
    ctx.arc(cx, 50 + (i % 3) * 40, 20, 0, Math.PI * 2)
    ctx.arc(cx + 16, 50 + (i % 3) * 40 - 8, 16, 0, Math.PI * 2)
    ctx.arc(cx + 32, 50 + (i % 3) * 40, 18, 0, Math.PI * 2)
    ctx.fill()
  }
}

function drawMountains(cd, map) {
  ctx.fillStyle = map.mountainColors[0]
  const mo1 = (cd * 0.05) % 300
  ctx.beginPath(); ctx.moveTo(0, canvasHeight * 0.5)
  for (let x = 0; x <= canvasWidth; x += 50) ctx.lineTo(x, canvasHeight * 0.5 - (100 + Math.sin((x + mo1) * 0.01) * 50 + Math.sin((x + mo1) * 0.023) * 30))
  ctx.lineTo(canvasWidth, canvasHeight * 0.5); ctx.closePath(); ctx.fill()
  ctx.fillStyle = map.mountainColors[1]
  const mo2 = (cd * 0.08) % 200
  ctx.beginPath(); ctx.moveTo(0, canvasHeight * 0.55)
  for (let x = 0; x <= canvasWidth; x += 40) ctx.lineTo(x, canvasHeight * 0.55 - (60 + Math.sin((x + mo2) * 0.015) * 30 + Math.sin((x + mo2) * 0.03) * 20))
  ctx.lineTo(canvasWidth, canvasHeight * 0.55); ctx.closePath(); ctx.fill()
}

function drawGround(cd, map) {
  const h = canvasHeight * 0.55
  ctx.fillStyle = map.groundColor; ctx.fillRect(0, h, canvasWidth, canvasHeight - h)
  ctx.strokeStyle = map.groundDetail; ctx.lineWidth = 1
  const go = (cd * 0.3) % 30
  for (let z = 0; z < 15; z++) {
    const t = z / 15, y = h + t * (canvasHeight - h), sp = t * 400 + 50
    for (let x = 0; x < 20; x++) {
      const gx = ((x * 47 + go + z * 13) % (sp * 2)) - sp + canvasWidth / 2
      ctx.beginPath(); ctx.moveTo(gx, y); ctx.lineTo(gx + 2, y - 3 - t * 5); ctx.stroke()
    }
  }
}

function drawTrackR(cd, map) {
  const h = canvasHeight * 0.55, cx = canvasWidth / 2, segs = 30
  for (let i = segs; i >= 0; i--) {
    const t1 = i / segs, t2 = (i + 1) / segs
    const tr1 = getTrackAtDistance(cd + t1 * 500), tr2 = getTrackAtDistance(cd + t2 * 500)
    const s1 = 1 / (1 + t1 * 5), s2 = 1 / (1 + t2 * 5)
    const y1 = h + t1 * (canvasHeight - h), y2 = h + t2 * (canvasHeight - h)
    const ls = 1.5
    const ho1 = hoop.lateralOffset * s1 * ls, ho2 = hoop.lateralOffset * s2 * ls
    const tco1 = (tr1.centerX - hoop.lateralOffset) * s1 * ls, tco2 = (tr2.centerX - hoop.lateralOffset) * s2 * ls
    const hw1 = tr1.width * s1 * ls, hw2 = tr2.width * s2 * ls
    const l1 = cx + tco1 - hw1 + ho1, r1 = cx + tco1 + hw1 + ho1
    const l2 = cx + tco2 - hw2 + ho2, r2 = cx + tco2 + hw2 + ho2
    ctx.fillStyle = i % 2 === 0 ? map.roadColors[0] : map.roadColors[1]
    ctx.beginPath(); ctx.moveTo(l1, y1); ctx.lineTo(r1, y1); ctx.lineTo(r2, y2); ctx.lineTo(l2, y2); ctx.closePath(); ctx.fill()
    if (i % 3 === 0) {
      ctx.strokeStyle = map.edgeColor; ctx.lineWidth = 2 * s1
      ctx.beginPath(); ctx.moveTo(l1, y1); ctx.lineTo(l2, y2); ctx.stroke()
      ctx.beginPath(); ctx.moveTo(r1, y1); ctx.lineTo(r2, y2); ctx.stroke()
    }
  }
  if (map.trackLength - cd < 500 && map.trackLength - cd > 0) {
    const et = (map.trackLength - cd) / 500, es = 1 / (1 + et * 5)
    const ey = h + et * (canvasHeight - h)
    const te = getTrackAtDistance(map.trackLength)
    const tco = (te.centerX - hoop.lateralOffset) * es * 1.5, hw = te.width * es * 1.5
    for (let i = 0; i < 8; i++) {
      const fx = cx + tco - hw + (i / 7) * hw * 2
      ctx.fillStyle = i % 2 === 0 ? '#FFFFFF' : '#FF0000'
      ctx.fillRect(fx - 5 * es, ey - 60 * es, 10 * es, 60 * es)
    }
  }
}

function drawTrickZonesGfx(cd) {
  if (gameMode.value !== 'trick') return
  const h = canvasHeight * 0.55, cx = canvasWidth / 2
  for (const z of trickZones) {
    const rd = z.distance - cd; if (rd < -20 || rd > 500) continue
    const t = rd / 500, s = 1 / (1 + t * 5), y = h + t * (canvasHeight - h)
    const ti = getTrackAtDistance(z.distance)
    const tco = (ti.centerX - hoop.lateralOffset) * s * 1.5, hw = ti.width * s * 1.5
    const x1 = cx + tco - hw + hoop.lateralOffset * s * 1.5, x2 = cx + tco + hw + hoop.lateralOffset * s * 1.5
    ctx.fillStyle = z.completed ? 'rgba(76,175,80,0.3)' : 'rgba(255,193,7,0.3)'
    ctx.fillRect(x1, y - 10 * s, x2 - x1, 20 * s)
    if (!z.completed && s > 0.15) {
      ctx.fillStyle = '#FFC107'; ctx.font = `${Math.max(10, 14 * s)}px sans-serif`; ctx.textAlign = 'center'
      ctx.fillText(z.name, (x1 + x2) / 2, y - 15 * s)
    }
  }
}

function drawSceneryGfx(cd, map) {
  const h = canvasHeight * 0.55, cx = canvasWidth / 2
  const sorted = [...sceneryItems].filter(s => { const rd = s.distance - cd; return rd > -20 && rd < 500 }).sort((a, b) => b.distance - a.distance)
  for (const item of sorted) {
    const rd = item.distance - cd; if (rd < 0) continue
    const t = rd / 500, s = 1 / (1 + t * 5), y = h + t * (canvasHeight - h)
    const ti = getTrackAtDistance(item.distance)
    const tco = (ti.centerX - hoop.lateralOffset) * s * 1.5
    const x = cx + tco + item.lateral * s * 1.5 + hoop.lateralOffset * s * 1.5
    if (x < -100 || x > canvasWidth + 100) continue
    const sz = item.size * s
    if (item.type === 'tree') {
      ctx.fillStyle = '#5D4037'; ctx.fillRect(x - sz * 0.08, y - sz * 1.2, sz * 0.16, sz * 1.2)
      ctx.fillStyle = map.treeColors[item.variant]
      ctx.beginPath(); ctx.arc(x, y - sz * 1.5, sz * 0.7, 0, Math.PI * 2); ctx.fill()
      ctx.beginPath(); ctx.arc(x - sz * 0.3, y - sz * 1.3, sz * 0.45, 0, Math.PI * 2); ctx.fill()
      ctx.beginPath(); ctx.arc(x + sz * 0.3, y - sz * 1.3, sz * 0.45, 0, Math.PI * 2); ctx.fill()
    } else if (item.type === 'bush') {
      ctx.fillStyle = '#689F38'; ctx.beginPath(); ctx.ellipse(x, y - sz * 0.3, sz * 0.6, sz * 0.4, 0, 0, Math.PI * 2); ctx.fill()
    } else if (item.type === 'bench') {
      ctx.fillStyle = '#795548'; ctx.fillRect(x - sz * 0.4, y - sz * 0.3, sz * 0.8, sz * 0.1)
      ctx.fillRect(x - sz * 0.35, y - sz * 0.3, sz * 0.06, sz * 0.3); ctx.fillRect(x + sz * 0.3, y - sz * 0.3, sz * 0.06, sz * 0.3)
    } else if (item.type === 'lamp') {
      ctx.strokeStyle = '#607D8B'; ctx.lineWidth = 2; ctx.beginPath(); ctx.moveTo(x, y); ctx.lineTo(x, y - sz * 1.5); ctx.stroke()
      ctx.fillStyle = '#FFF9C4'; ctx.beginPath(); ctx.arc(x, y - sz * 1.5, sz * 0.15, 0, Math.PI * 2); ctx.fill()
    } else if (item.type === 'rock') {
      ctx.fillStyle = '#8D6E63'; ctx.beginPath(); ctx.ellipse(x, y - sz * 0.2, sz * 0.5, sz * 0.35, 0.2, 0, Math.PI * 2); ctx.fill()
    } else if (item.type === 'cactus') {
      ctx.fillStyle = '#558B2F'
      ctx.fillRect(x - sz * 0.08, y - sz * 1.5, sz * 0.16, sz * 1.5)
      ctx.fillRect(x + sz * 0.08, y - sz * 1.2, sz * 0.3, sz * 0.12)
      ctx.fillRect(x + sz * 0.3, y - sz * 1.4, sz * 0.12, sz * 0.32)
    }
  }
}

function drawObstaclesGfx(cd, map) {
  const h = canvasHeight * 0.55, cx = canvasWidth / 2
  const sorted = [...obstacles].filter(o => { const rd = o.distance - cd; return rd > -20 && rd < 500 && !o.hit }).sort((a, b) => b.distance - a.distance)
  for (const obs of sorted) {
    const rd = obs.distance - cd; if (rd < 0) continue
    const t = rd / 500, s = 1 / (1 + t * 5), y = h + t * (canvasHeight - h), ls = 1.5
    const ti = getTrackAtDistance(obs.distance)
    const tco = (ti.centerX - hoop.lateralOffset) * s * ls
    const x = cx + tco + obs.lateral * s * ls + hoop.lateralOffset * s * ls
    const sz = obs.size * s * 1.5
    if (obs.type === 'stone') {
      ctx.fillStyle = '#8B7355'; ctx.beginPath(); ctx.ellipse(x, y - sz * 0.4, sz * 0.8, sz * 0.5, 0, 0, Math.PI * 2); ctx.fill()
    } else {
      ctx.fillStyle = '#FF6B35'; ctx.beginPath(); ctx.moveTo(x, y - sz * 1.8); ctx.lineTo(x - sz * 0.5, y); ctx.lineTo(x + sz * 0.5, y); ctx.closePath(); ctx.fill()
      ctx.fillStyle = '#FFF'; ctx.fillRect(x - sz * 0.35, y - sz * 0.8, sz * 0.7, sz * 0.15)
    }
  }
}

function drawAIRacersGfx(cd) {
  const h = canvasHeight * 0.55, cx = canvasWidth / 2
  for (const ai of aiRacers) {
    const rd = ai.distance - cd; if (rd < -50 || rd > 500) continue
    const t = clamp(rd / 500, 0, 1), s = 1 / (1 + t * 5), y = h + t * (canvasHeight - h)
    const ti = getTrackAtDistance(ai.distance)
    const tco = (ti.centerX - hoop.lateralOffset) * s * 1.5
    const x = cx + tco + ai.lateralOffset * s * 1.5 + hoop.lateralOffset * s * 1.5
    const r = 20 * s; if (r < 3) continue
    ctx.strokeStyle = '#E53935'; ctx.lineWidth = Math.max(2, 4 * s)
    ctx.beginPath(); ctx.ellipse(x, y - r, r, r * 0.5, 0, 0, Math.PI * 2); ctx.stroke()
    if (s > 0.15) {
      ctx.fillStyle = '#E53935'; ctx.font = `${Math.max(8, 11 * s)}px sans-serif`; ctx.textAlign = 'center'
      ctx.fillText(ai.name, x, y - r * 2 - 5)
    }
  }
}

function drawHoopAndHook() {
  const hp = getHoop(), color = getColor(), pattern = hoopPatterns[selectedPattern.value]
  const cx = canvasWidth / 2, baseY = canvasHeight * 0.85, R = hp.radius
  ctx.save(); ctx.translate(cx, baseY)
  const tiltAngle = hoop.tilt * 0.4
  const wobble = Math.sin(Date.now() * 0.01) * Math.abs(hoop.tilt) * 3

  const hookPower = hook.power
  const by = -R * 0.5 + 20, bx = -R * 0.6 - hookPower * 10
  ctx.save(); ctx.rotate(tiltAngle * 0.5)
  ctx.strokeStyle = '#424242'; ctx.lineWidth = 5; ctx.lineCap = 'round'
  ctx.beginPath(); ctx.moveTo(bx - 80, by + 100); ctx.lineTo(bx, by); ctx.stroke()
  ctx.fillStyle = '#795548'; ctx.beginPath(); ctx.arc(bx - 80, by + 100, 10, 0, Math.PI * 2); ctx.fill()
  ctx.strokeStyle = '#616161'; ctx.lineWidth = 5
  ctx.beginPath(); ctx.arc(bx + 10, by + 5, 15, Math.PI * 0.3, Math.PI * 1.3); ctx.stroke()
  if (hookPower > 0.1) {
    ctx.strokeStyle = `rgba(255,193,7,${hookPower})`; ctx.lineWidth = 3
    for (let i = 0; i < 3; i++) { ctx.beginPath(); ctx.moveTo(bx - 5 - i * 8, by - 5); ctx.lineTo(bx - 20 - i * 8, by + 5); ctx.stroke() }
  }
  ctx.restore()

  ctx.fillStyle = 'rgba(0,0,0,0.3)'; ctx.beginPath(); ctx.ellipse(0, 5, R * 0.9, 8, 0, 0, Math.PI * 2); ctx.fill()

  ctx.save(); ctx.rotate(tiltAngle); ctx.translate(wobble, 0)
  const scaleY = 0.3 + Math.abs(Math.cos(tiltAngle)) * 0.7

  const rg = ctx.createLinearGradient(-R, -R, R, R)
  rg.addColorStop(0, color.gradient[0]); rg.addColorStop(0.3, color.gradient[1])
  rg.addColorStop(0.7, color.gradient[2]); rg.addColorStop(1, color.gradient[3])
  ctx.strokeStyle = rg; ctx.lineWidth = 6
  ctx.beginPath(); ctx.ellipse(0, -R, R, R * scaleY, 0, 0, Math.PI * 2); ctx.stroke()

  ctx.strokeStyle = color.gradient[2]; ctx.lineWidth = 2
  ctx.beginPath(); ctx.ellipse(0, -R, R - 4, (R - 4) * scaleY, 0, 0, Math.PI * 2); ctx.stroke()

  if (pattern.id === 'stripes') {
    ctx.strokeStyle = 'rgba(255,255,255,0.3)'; ctx.lineWidth = 2
    for (let i = 0; i < 8; i++) {
      const a = i * Math.PI / 4
      ctx.beginPath()
      ctx.moveTo(Math.cos(a) * R * 0.6, Math.sin(a) * R * 0.6 * scaleY - R)
      ctx.lineTo(Math.cos(a) * R * 0.95, Math.sin(a) * R * 0.95 * scaleY - R)
      ctx.stroke()
    }
  } else if (pattern.id === 'star') {
    ctx.strokeStyle = 'rgba(255,255,255,0.35)'; ctx.lineWidth = 2
    for (let i = 0; i < 6; i++) {
      const a = hoop.rotation + i * Math.PI / 3
      ctx.beginPath()
      ctx.moveTo(Math.cos(a) * R * 0.2, Math.sin(a) * R * 0.2 * scaleY - R)
      ctx.lineTo(Math.cos(a) * R * 0.9, Math.sin(a) * R * 0.9 * scaleY - R)
      ctx.stroke()
    }
  } else if (pattern.id === 'flame') {
    ctx.strokeStyle = 'rgba(255,100,0,0.4)'; ctx.lineWidth = 3
    for (let i = 0; i < 5; i++) {
      const a = hoop.rotation + i * Math.PI * 2 / 5
      const bx2 = Math.cos(a) * R * 0.5, by2 = Math.sin(a) * R * 0.5 * scaleY - R
      ctx.beginPath(); ctx.moveTo(bx2, by2)
      ctx.quadraticCurveTo(bx2 + Math.cos(a) * R * 0.3, by2 - 8, Math.cos(a) * R * 0.9, Math.sin(a) * R * 0.9 * scaleY - R)
      ctx.stroke()
    }
  }

  ctx.strokeStyle = 'rgba(255,255,255,0.4)'; ctx.lineWidth = 2
  const sc = pattern.id === 'star' ? 6 : 4
  for (let i = 0; i < sc; i++) {
    const a = hoop.rotation + (i * Math.PI * 2) / sc
    const sx = Math.cos(a) * (R - 8), sy = Math.sin(a) * (R - 8) * scaleY - R
    const ex = Math.cos(a + Math.PI) * (R - 8), ey = Math.sin(a + Math.PI) * (R - 8) * scaleY - R
    ctx.beginPath(); ctx.moveTo(sx, sy); ctx.lineTo(ex, ey); ctx.stroke()
  }

  ctx.strokeStyle = 'rgba(255,255,255,0.6)'; ctx.lineWidth = 3
  ctx.beginPath(); ctx.ellipse(0, -R, R - 2, R * scaleY - 2, -0.3, Math.PI * 0.8, Math.PI * 1.1); ctx.stroke()

  ctx.restore(); ctx.restore()
}

function drawParticlesGfx() {
  const cx = canvasWidth / 2, by = canvasHeight * 0.85
  for (const p of particles) {
    const a = p.life / p.maxLife
    if (p.type === 'dust') {
      ctx.fillStyle = `rgba(180,150,100,${a * 0.6})`; ctx.beginPath(); ctx.arc(cx + p.x, by + p.y, p.size, 0, Math.PI * 2); ctx.fill()
    } else if (p.type === 'hit') {
      ctx.fillStyle = p.color; ctx.globalAlpha = a; ctx.beginPath(); ctx.arc(cx + p.x, by + p.y - getHoop().radius, p.size, 0, Math.PI * 2); ctx.fill(); ctx.globalAlpha = 1
    } else if (p.type === 'trick') {
      ctx.fillStyle = p.color; ctx.globalAlpha = a; ctx.beginPath(); ctx.arc(cx + p.x, by + p.y - 30, p.size, 0, Math.PI * 2); ctx.fill(); ctx.globalAlpha = 1
    }
  }
}

function drawMinimap() {
  if (!minimapCanvas.value || aiRacers.length === 0) return
  const mc = minimapCanvas.value.getContext('2d')
  const mw = 140, mh = 140
  mc.clearRect(0, 0, mw, mh)
  const map = getMap()
  mc.fillStyle = 'rgba(0,0,0,0.5)'; mc.fillRect(0, 0, mw, mh)
  mc.strokeStyle = 'rgba(255,255,255,0.4)'; mc.lineWidth = 3; mc.beginPath()
  for (let i = 0; i < track.length; i++) {
    const x = (track[i].centerX / 200 + 0.5) * mw, y = (1 - track[i].distance / map.trackLength) * mh
    if (i === 0) mc.moveTo(x, y); else mc.lineTo(x, y)
  }
  mc.stroke()
  const pt = getTrackAtDistance(hoop.distance)
  mc.fillStyle = '#4CAF50'; mc.beginPath(); mc.arc((pt.centerX / 200 + 0.5) * mw, (1 - hoop.distance / map.trackLength) * mh, 4, 0, Math.PI * 2); mc.fill()
  for (const ai of aiRacers) {
    const at = getTrackAtDistance(ai.distance)
    mc.fillStyle = '#E53935'; mc.beginPath(); mc.arc((at.centerX / 200 + 0.5) * mw, (1 - ai.distance / map.trackLength) * mh, 3, 0, Math.PI * 2); mc.fill()
  }
}

function gameLoop(timestamp) {
  if (gameState.value !== 'playing' && gameState.value !== 'countdown') return
  if (!lastTime) lastTime = timestamp
  const dt = Math.min(timestamp - lastTime, 50)
  lastTime = timestamp
  if (gameState.value === 'countdown') {
    onlineCountdown.value -= dt
    if (onlineCountdown.value <= 0) {
      gameState.value = 'playing'
    }
    render()
  } else {
    elapsedTime.value += dt
    updatePhysics(dt)
    render()
  }
  animationId = requestAnimationFrame(gameLoop)
}

function startGame() {
  initGame()
  if (gameMode.value === 'online') {
    onlineCountdown.value = 3000
    gameState.value = 'countdown'
  } else {
    gameState.value = 'playing'
  }
  lastTime = 0
  if (animationId) cancelAnimationFrame(animationId)
  animationId = requestAnimationFrame(gameLoop)
}

function endGame(win) {
  if (gameState.value !== 'playing') return
  gameState.value = 'end'
  if (animationId) { cancelAnimationFrame(animationId); animationId = null }
  const map = getMap()
  const time = elapsedTime.value
  const stabilityScore = stabilityWeight > 0 ? Math.floor(stabilitySum / stabilityWeight) : 0
  const progressScore = win ? 100 : Math.floor(progress.value * 100)
  let timeScore
  if (win) {
    const ts = time / 1000
    if (ts < 60) timeScore = 100; else if (ts < 90) timeScore = 85; else if (ts < 120) timeScore = 70; else timeScore = 55
  } else { timeScore = Math.floor(progress.value * 50) }
  let totalScore
  if (gameMode.value === 'trick') {
    totalScore = Math.floor(timeScore * 0.2 + stabilityScore * 0.2 + progressScore * 0.2 + trickScore.value * 0.4)
  } else {
    totalScore = Math.floor(timeScore * 0.4 + stabilityScore * 0.3 + progressScore * 0.3)
  }
  if (currentRank.value === 1 && aiRacers.length > 0) totalScore = Math.min(100, totalScore + 10)
  if (currentRank.value > 2 && aiRacers.length > 2) totalScore = Math.max(0, totalScore - 5)
  let grade, gradeText
  if (totalScore >= 90) { grade = 'S'; gradeText = '完美！' }
  else if (totalScore >= 80) { grade = 'A'; gradeText = '优秀！' }
  else if (totalScore >= 70) { grade = 'B'; gradeText = '良好' }
  else if (totalScore >= 60) { grade = 'C'; gradeText = '及格' }
  else { grade = 'D'; gradeText = '再接再厉' }
  scoreResult.value = { win, time, stability: stabilityScore, progress: progress.value, totalScore, grade, gradeText, trickPoints: trickScore.value, rank: currentRank.value, totalRacers: aiRacers.length + 1 }
}

function restartGame() { startGame() }

function resizeCanvas() {
  if (!gameCanvas.value) return
  canvasWidth = window.innerWidth; canvasHeight = window.innerHeight
  gameCanvas.value.width = canvasWidth; gameCanvas.value.height = canvasHeight
}

onMounted(() => {
  resizeCanvas()
  ctx = gameCanvas.value.getContext('2d')
  window.addEventListener('resize', resizeCanvas)
  window.addEventListener('keydown', handleKeyDown)
  window.addEventListener('keyup', handleKeyUp)
  initGame()
  render()
})

onUnmounted(() => {
  window.removeEventListener('resize', resizeCanvas)
  window.removeEventListener('keydown', handleKeyDown)
  window.removeEventListener('keyup', handleKeyUp)
  if (animationId) cancelAnimationFrame(animationId)
})
</script>

<style scoped>
.game-container { width: 100%; height: 100%; position: relative; overflow: hidden; }
.game-canvas { display: block; width: 100%; height: 100%; }
.overlay { position: absolute; top: 0; left: 0; width: 100%; height: 100%; display: flex; justify-content: center; align-items: center; background: rgba(0,0,0,0.55); backdrop-filter: blur(5px); z-index: 100; }
.menu-box { background: linear-gradient(145deg, #ffffff, #f0f0f0); border-radius: 24px; padding: 35px 45px; box-shadow: 0 20px 60px rgba(0,0,0,0.3); text-align: center; max-width: 600px; width: 92%; max-height: 90vh; overflow-y: auto; }
.main-menu { max-width: 440px; }
.game-title { font-size: 52px; background: linear-gradient(135deg, #FF6B35, #FFC107); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; margin-bottom: 8px; }
.game-subtitle { font-size: 18px; color: #888; margin-bottom: 30px; }
.menu-actions { display: flex; flex-direction: column; gap: 14px; }
.menu-btn { border: none; padding: 14px 36px; font-size: 18px; font-weight: bold; border-radius: 50px; cursor: pointer; transition: all 0.3s ease; }
.menu-btn.primary { background: linear-gradient(135deg, #FF6B35, #FF8A50); color: white; box-shadow: 0 6px 20px rgba(255,107,53,0.4); }
.menu-btn.secondary { background: linear-gradient(135deg, #43A047, #66BB6A); color: white; box-shadow: 0 6px 20px rgba(67,160,71,0.4); }
.menu-btn.accent { background: linear-gradient(135deg, #1E88E5, #42A5F5); color: white; box-shadow: 0 6px 20px rgba(30,136,229,0.4); }
.menu-btn.back { background: #e0e0e0; color: #555; }
.menu-btn.small { padding: 10px 24px; font-size: 15px; }
.menu-btn:hover { transform: translateY(-2px); }
.menu-btn:active { transform: translateY(0); }
.menu-footer { margin-top: 18px; }
.key-hint { font-size: 13px; color: #aaa; }
.select-menu { max-width: 620px; }
.select-title { font-size: 26px; color: #333; margin-bottom: 20px; }
.select-section { text-align: left; margin-bottom: 18px; }
.select-section h3 { font-size: 16px; color: #555; margin-bottom: 10px; border-left: 3px solid #FF6B35; padding-left: 10px; }
.card-row { display: flex; gap: 12px; flex-wrap: wrap; }
.card { flex: 1; min-width: 120px; background: #f8f9fa; border: 2px solid #e0e0e0; border-radius: 14px; padding: 14px 10px; cursor: pointer; transition: all 0.2s; text-align: center; }
.card:hover { border-color: #FF8A50; }
.card.selected { border-color: #FF6B35; background: #FFF3E0; box-shadow: 0 0 0 2px rgba(255,107,53,0.3); }
.card-icon { font-size: 32px; margin-bottom: 6px; }
.card-name { font-size: 14px; font-weight: bold; color: #333; margin-bottom: 4px; }
.card-stats { display: flex; justify-content: center; gap: 8px; font-size: 12px; color: #888; }
.card-desc { font-size: 12px; color: #888; }
.color-row { display: flex; gap: 10px; margin-bottom: 10px; }
.color-swatch { width: 36px; height: 36px; border-radius: 50%; cursor: pointer; border: 3px solid transparent; transition: all 0.2s; }
.color-swatch:hover { transform: scale(1.1); }
.color-swatch.selected { border-color: #333; box-shadow: 0 0 0 2px rgba(0,0,0,0.2); }
.pattern-row { display: flex; gap: 8px; }
.pattern-btn { padding: 6px 16px; border: 2px solid #e0e0e0; border-radius: 20px; background: #f8f9fa; cursor: pointer; font-size: 13px; transition: all 0.2s; }
.pattern-btn:hover { border-color: #FF8A50; }
.pattern-btn.selected { border-color: #FF6B35; background: #FFF3E0; }
.ai-row { display: flex; gap: 8px; }
.ai-btn { padding: 8px 18px; border: 2px solid #e0e0e0; border-radius: 20px; background: #f8f9fa; cursor: pointer; font-size: 14px; transition: all 0.2s; }
.ai-btn:hover { border-color: #FF8A50; }
.ai-btn.selected { border-color: #FF6B35; background: #FFF3E0; }
.lobby-box { background: #f0f4f8; border-radius: 14px; padding: 18px; text-align: left; }
.lobby-status { display: flex; align-items: center; gap: 8px; margin-bottom: 12px; font-size: 14px; color: #4CAF50; font-weight: bold; }
.dot { width: 10px; height: 10px; border-radius: 50%; display: inline-block; }
.dot.green { background: #4CAF50; animation: pulse 1.5s infinite; }
@keyframes pulse { 0%,100% { opacity: 1; } 50% { opacity: 0.4; } }
.lobby-players { display: flex; flex-direction: column; gap: 6px; margin-bottom: 8px; }
.lobby-player { display: flex; align-items: center; gap: 8px; font-size: 14px; color: #555; }
.player-avatar { font-size: 20px; }
.player-name { flex: 1; }
.player-ping { font-size: 12px; color: #999; }
.select-actions { display: flex; gap: 12px; justify-content: center; margin-top: 10px; }
.hud { position: absolute; top: 20px; left: 20px; display: flex; gap: 14px; z-index: 50; flex-wrap: wrap; }
.hud-item { background: rgba(255,255,255,0.95); backdrop-filter: blur(10px); padding: 10px 16px; border-radius: 14px; box-shadow: 0 4px 15px rgba(0,0,0,0.15); display: flex; flex-direction: column; gap: 4px; }
.hud-label { font-size: 12px; color: #888; }
.hud-value { font-size: 20px; font-weight: bold; color: #333; font-family: 'Consolas', monospace; }
.balance-bar { min-width: 160px; }
.balance-container { width: 100%; height: 12px; background: #e0e0e0; border-radius: 6px; overflow: hidden; margin-top: 4px; }
.balance-fill { height: 100%; border-radius: 6px; transition: width 0.1s ease, background 0.2s ease; }
.progress-bar-container { position: absolute; bottom: 30px; left: 50%; transform: translateX(-50%); width: 80%; max-width: 800px; z-index: 50; }
.progress-fill { height: 14px; background: linear-gradient(90deg, #4CAF50, #8BC34A, #CDDC39); border-radius: 7px; box-shadow: 0 2px 10px rgba(76,175,80,0.4); transition: width 0.2s ease; }
.progress-bar-container::before { content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 14px; background: rgba(255,255,255,0.3); border-radius: 7px; z-index: -1; }
.progress-markers { position: absolute; top: -30px; left: 0; width: 100%; height: 30px; }
.marker { position: absolute; transform: translateX(-50%); font-size: 20px; }
.minimap { position: absolute; top: 20px; right: 20px; z-index: 50; border-radius: 12px; overflow: hidden; box-shadow: 0 4px 15px rgba(0,0,0,0.3); }
.minimap-canvas { display: block; }
.trick-zone-hint { position: absolute; bottom: 70px; left: 50%; transform: translateX(-50%); background: rgba(255,193,7,0.9); color: #333; padding: 10px 24px; border-radius: 30px; font-size: 16px; font-weight: bold; z-index: 50; animation: bounce 0.6s infinite alternate; white-space: nowrap; }
@keyframes bounce { from { transform: translateX(-50%) translateY(0); } to { transform: translateX(-50%) translateY(-8px); } }
.trick-zone-hint .key { display: inline-block; background: white; border-radius: 6px; padding: 1px 8px; font-family: monospace; font-size: 14px; border: 1px solid #ccc; }
.result-title { font-size: 32px; color: #333; margin-bottom: 25px; }
.score-details { background: #f8f9fa; border-radius: 16px; padding: 25px; margin-bottom: 30px; }
.score-row { display: flex; justify-content: space-between; padding: 10px 0; border-bottom: 1px solid #e0e0e0; color: #555; font-size: 15px; }
.score-row:last-of-type { border-bottom: none; }
.score-row.total { margin-top: 10px; padding-top: 15px; border-top: 2px solid #FFC107; border-bottom: none; font-size: 18px; font-weight: bold; color: #333; }
.total-score { font-size: 28px; background: linear-gradient(135deg, #FF6B35, #FFC107); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
.score-rank { margin-top: 15px; font-size: 18px; color: #666; }
.rank { font-size: 32px; font-weight: bold; margin-left: 10px; }
.rank.S { color: #FFD700; }
.rank.A { color: #FF6B35; }
.rank.B { color: #4CAF50; }
.rank.C { color: #2196F3; }
.rank.D { color: #9E9E9E; }
.end-actions { display: flex; gap: 12px; justify-content: center; }
.lobby-menu { max-height: 90vh; overflow-y: auto; }
.lobby-conn { display: flex; flex-direction: column; align-items: center; padding: 60px 0; gap: 20px; }
.conn-text { font-size: 18px; color: #666; }
.spinner { width: 48px; height: 48px; border: 4px solid #e0e0e0; border-top-color: #4CAF50; border-radius: 50%; animation: spin 0.8s linear infinite; }
.spinner.small { width: 20px; height: 20px; border-width: 2px; display: inline-block; vertical-align: middle; }
@keyframes spin { to { transform: rotate(360deg); } }
.lobby-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px; padding: 0 4px; }
.lobby-room { font-size: 14px; color: #4CAF50; font-weight: bold; display: flex; align-items: center; gap: 6px; }
.lobby-status-tag { font-size: 12px; padding: 4px 12px; border-radius: 20px; font-weight: bold; }
.lobby-status-tag.matching { background: #FFF3E0; color: #E65100; }
.lobby-status-tag.ready { background: #E8F5E9; color: #2E7D32; }
.lobby-status-tag.all-ready { background: #E3F2FD; color: #1565C0; animation: pulse 0.8s infinite alternate; }
.lobby-player-list { background: #f8f9fa; border-radius: 12px; padding: 12px; margin-bottom: 8px; }
.lobby-me { display: flex; align-items: center; gap: 8px; padding: 8px 10px; background: #E3F2FD; border-radius: 8px; margin-bottom: 6px; }
.me-name { font-weight: bold; color: #1565C0; }
.lobby-player-row { display: flex; align-items: center; gap: 8px; padding: 7px 10px; border-bottom: 1px solid #eee; font-size: 14px; color: #555; }
.lobby-player-row:last-child { border-bottom: none; }
.player-ready { font-size: 13px; color: #9E9E9E; margin-left: auto; }
.player-ready.ready { color: #4CAF50; }
.lobby-waiting { text-align: center; padding: 10px; font-size: 13px; color: #999; }
.lobby-actions { display: flex; gap: 12px; justify-content: center; margin-top: 16px; }
.slide-in-enter-active { transition: all 0.4s ease-out; }
.slide-in-enter-from { opacity: 0; transform: translateX(-20px); }
.countdown-overlay { position: absolute; top: 0; left: 0; right: 0; bottom: 0; display: flex; flex-direction: column; justify-content: center; align-items: center; background: rgba(0,0,0,0.5); z-index: 100; pointer-events: none; }
.countdown-number { font-size: 120px; font-weight: 900; color: #fff; text-shadow: 0 4px 20px rgba(0,0,0,0.5); animation: countdown-pop 0.3s ease-out; line-height: 1; }
.countdown-label { font-size: 28px; color: #FFD700; font-weight: bold; margin-top: 10px; text-shadow: 0 2px 10px rgba(0,0,0,0.4); }
@keyframes countdown-pop { from { transform: scale(1.5); opacity: 0; } to { transform: scale(1); opacity: 1; } }
</style>