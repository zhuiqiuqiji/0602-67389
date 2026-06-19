<template>
  <div class="game-container">
    <canvas ref="gameCanvas" class="game-canvas"></canvas>

    <!-- 开始界面 -->
    <div v-if="gameState === 'start'" class="overlay start-screen">
      <div class="menu-box">
        <h1 class="game-title">🎯 滚铁环</h1>
        <p class="game-subtitle">传统民俗游戏</p>
        <div class="instructions">
          <h3>操作说明</h3>
          <ul>
            <li><span class="key">↑</span> / <span class="key">W</span> 加速推动</li>
            <li><span class="key">↓</span> / <span class="key">S</span> 减速</li>
            <li><span class="key">←</span> / <span class="key">A</span> 向左转</li>
            <li><span class="key">→</span> / <span class="key">D</span> 向右转</li>
            <li><span class="key">空格</span> 铁钩发力推</li>
          </ul>
          <p class="tip">💡 保持铁环平衡，穿越障碍物，最快到达终点！</p>
        </div>
        <button class="start-btn" @click="startGame">开始游戏</button>
      </div>
    </div>

    <!-- 游戏HUD -->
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
    </div>

    <!-- 进度条 -->
    <div v-if="gameState === 'playing'" class="progress-bar-container">
      <div class="progress-fill" :style="{ width: (progress * 100) + '%' }"></div>
      <div class="progress-markers">
        <span v-for="i in 5" :key="i" class="marker" :style="{ left: (i * 20) + '%' }">🚩</span>
      </div>
    </div>

    <!-- 结束界面 -->
    <div v-if="gameState === 'end'" class="overlay end-screen">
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
          <div class="score-row">
            <span>🏁 完成进度</span>
            <span>{{ Math.floor(scoreResult.progress * 100) }}%</span>
          </div>
          <div class="score-row total">
            <span>🏆 总评分</span>
            <span class="total-score">{{ scoreResult.totalScore }}</span>
          </div>
          <div class="score-rank">
            评级: <span :class="'rank ' + scoreResult.rank">{{ scoreResult.rankText }}</span>
          </div>
        </div>
        <button class="start-btn" @click="restartGame">再玩一次</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'

// ========== 游戏状态 ==========
const gameState = ref('start') // start, playing, end
const gameCanvas = ref(null)
let ctx = null
let animationId = null
let lastTime = 0

// ========== HUD状态 ==========
const elapsedTime = ref(0)
const progress = ref(0)
const balance = ref(50) // 0-100, 50是完美平衡
const speed = ref(0)

const balancePercent = computed(() => {
  return 100 - Math.abs(balance.value - 50) * 2
})

const balanceColor = computed(() => {
  const p = balancePercent.value
  if (p > 70) return '#4CAF50'
  if (p > 40) return '#FF9800'
  return '#F44336'
})

// ========== 游戏结果 ==========
const scoreResult = ref({
  win: false,
  time: 0,
  stability: 0,
  progress: 0,
  totalScore: 0,
  rank: 'C',
  rankText: '加油'
})

// ========== 画布尺寸 ==========
let canvasWidth = 0
let canvasHeight = 0

// ========== 游戏常量 ==========
const TRACK_LENGTH = 3000
const TRACK_WIDTH = 120
const HOOP_RADIUS = 35
const GRAVITY = 0.5
const BALANCE_RECOVERY = 0.3
const MAX_SPEED = 8
const ACCELERATION = 0.15
const FRICTION = 0.02
const TURN_SPEED = 0.03

// ========== 游戏对象 ==========
let hoop = null
let hook = null
let track = null
let obstacles = []
let trees = []
let particles = []
let keys = {}

// ========== 稳定性统计 ==========
let stabilitySum = 0
let stabilityWeight = 0

// ========== 碰撞常量（赛道抽象距离单位） ==========
const HOOP_COLLISION_DIST = 30
const OBSTACLE_COLLISION_LATERAL = 18

// ========== 工具函数 ==========
function formatTime(ms) {
  const seconds = Math.floor(ms / 1000)
  const minutes = Math.floor(seconds / 60)
  const secs = seconds % 60
  const msecs = Math.floor((ms % 1000) / 10)
  return `${String(minutes).padStart(2, '0')}:${String(secs).padStart(2, '0')}.${String(msecs).padStart(2, '0')}`
}

function lerp(a, b, t) {
  return a + (b - a) * t
}

function clamp(v, min, max) {
  return Math.max(min, Math.min(max, v))
}

// ========== 初始化游戏 ==========
function initGame() {
  // 初始化铁环
  hoop = {
    x: 200,
    y: 0,
    distance: 0,
    lateralOffset: 0,
    angle: 0,
    rotation: 0,
    tilt: 0,
    velocity: 0,
    angularVelocity: 0
  }

  // 初始化铁钩
  hook = {
    angle: 0,
    power: 0,
    isPushing: false,
    pushTimer: 0
  }

  // 初始化赛道（包含弯道）
  track = generateTrack()

  // 初始化障碍物
  obstacles = generateObstacles()

  // 初始化路边树木
  trees = generateTrees()

  particles = []

  elapsedTime.value = 0
  progress.value = 0
  balance.value = 50
  speed.value = 0
  stabilitySum = 0
  stabilityWeight = 0
}

function generateTrack() {
  const waypoints = []
  const segments = 30
  for (let i = 0; i <= segments; i++) {
    const t = i / segments
    const dist = t * TRACK_LENGTH
    const curve = Math.sin(t * Math.PI * 3) * 150 + Math.sin(t * Math.PI * 7) * 50
    waypoints.push({
      distance: dist,
      centerX: curve,
      width: TRACK_WIDTH
    })
  }
  return waypoints
}

function generateObstacles() {
  const obs = []
  const count = 12
  for (let i = 0; i < count; i++) {
    const dist = 300 + (i / count) * (TRACK_LENGTH - 500) + (Math.random() - 0.5) * 150
    const lateral = (Math.random() - 0.5) * 60
    const type = Math.random() > 0.5 ? 'stone' : 'cone'
    obs.push({
      distance: dist,
      lateral: lateral,
      type: type,
      size: type === 'stone' ? 25 : 20,
      hit: false
    })
  }
  return obs
}

function generateTrees() {
  const t = []
  for (let i = 0; i < 80; i++) {
    const dist = i * (TRACK_LENGTH / 80) + Math.random() * 30
    const side = Math.random() > 0.5 ? 1 : -1
    const offset = (TRACK_WIDTH / 2 + 40 + Math.random() * 60) * side
    t.push({
      distance: dist,
      lateral: offset,
      size: 30 + Math.random() * 25,
      type: Math.floor(Math.random() * 3)
    })
  }
  return t
}

// ========== 获取赛道信息 ==========
function getTrackAtDistance(dist) {
  const t = clamp(dist / TRACK_LENGTH, 0, 1) * (track.length - 1)
  const idx = Math.floor(t)
  const frac = t - idx
  const a = track[idx]
  const b = track[Math.min(idx + 1, track.length - 1)]
  return {
    centerX: lerp(a.centerX, b.centerX, frac),
    width: lerp(a.width, b.width, frac)
  }
}

// ========== 输入处理 ==========
function handleKeyDown(e) {
  keys[e.code] = true
  if (e.code === 'Space') {
    e.preventDefault()
    hook.isPushing = true
    hook.pushTimer = 15
  }
}

function handleKeyUp(e) {
  keys[e.code] = false
}

// ========== 物理更新 ==========
function updatePhysics(dt) {
  const deltaTime = dt / 16.67

  // 玩家输入
  let accelerate = 0
  let turn = 0

  if (keys['ArrowUp'] || keys['KeyW']) accelerate += 1
  if (keys['ArrowDown'] || keys['KeyS']) accelerate -= 0.5
  if (keys['ArrowLeft'] || keys['KeyA']) turn -= 1
  if (keys['ArrowRight'] || keys['KeyD']) turn += 1

  // 铁钩推力
  if (hook.pushTimer > 0) {
    hook.pushTimer -= deltaTime
    accelerate += 2
    hook.power = hook.pushTimer / 15
  } else {
    hook.power = 0
    hook.isPushing = false
  }

  // 速度更新
  hoop.velocity += accelerate * ACCELERATION * deltaTime
  hoop.velocity -= FRICTION * deltaTime
  hoop.velocity = clamp(hoop.velocity, 0, MAX_SPEED)

  // 转向更新（速度越快转向越灵敏，但越容易失去平衡）
  const turnAmount = turn * TURN_SPEED * (0.5 + hoop.velocity / MAX_SPEED * 0.5)
  hoop.angularVelocity = turnAmount * deltaTime
  hoop.lateralOffset += turn * 0.8 * deltaTime
  hoop.lateralOffset = clamp(hoop.lateralOffset, -80, 80)

  // 位置更新
  hoop.distance += hoop.velocity * deltaTime
  hoop.rotation += hoop.velocity * 3 * deltaTime
  hoop.angle += hoop.angularVelocity

  // 平衡系统
  const trackInfo = getTrackAtDistance(hoop.distance)
  const trackCenterOffset = hoop.lateralOffset - trackInfo.centerX * 0.3

  // 失去平衡的因素（balance偏离50的方向：<50向左倒，>50向右倒，统一用正的"失衡程度"）
  let balanceChange = 0
  const imbalanceForce = Math.abs(trackCenterOffset) * 0.02 * deltaTime
  const turnForce = Math.abs(hoop.angularVelocity) * 3 * deltaTime
  const speedForce = (hoop.velocity / MAX_SPEED) * 0.05 * deltaTime

  // 出界/转向/速度高 → 向"失衡方向"推（根据当前tilt方向或随机推向0或100）
  const currentDirection = balance.value < 50 ? -1 : 1
  balanceChange -= (imbalanceForce + turnForce + speedForce) * currentDirection

  // 速度太慢也会倒（陀螺效应），方向随机推向最近的极端
  if (hoop.velocity < 1) {
    const slowForce = (1 - hoop.velocity) * 0.3 * deltaTime
    balanceChange -= slowForce * currentDirection
  }

  // 铁钩推的时候：扶正效果，把 balance 拉回 50
  if (hook.power > 0) {
    const distanceToCenter = 50 - balance.value
    balanceChange += distanceToCenter * hook.power * 0.08 * deltaTime
  }

  // 自然恢复（全程有效，恢复力增强）：把 balance 拉回 50
  const distanceToCenter = 50 - balance.value
  balanceChange += distanceToCenter * 0.02 * deltaTime

  balance.value = clamp(balance.value + balanceChange, 0, 100)

  // 统计稳定性（时间加权累计 balancePercent）
  const currentBalancePercent = 100 - Math.abs(balance.value - 50) * 2
  stabilitySum += currentBalancePercent * dt
  stabilityWeight += dt

  // 铁环倾斜度（影响视觉）
  hoop.tilt = (balance.value - 50) / 50

  // 更新HUD
  progress.value = clamp(hoop.distance / TRACK_LENGTH, 0, 1)
  speed.value = hoop.velocity

  // 碰撞检测 - 障碍物
  checkObstacleCollision()

  // 检测是否出界
  if (Math.abs(trackCenterOffset) > TRACK_WIDTH / 2 - 10) {
    balance.value -= 2 * deltaTime
    if (particles.length < 30 && Math.random() > 0.7) {
      particles.push(createDustParticle())
    }
  }

  // 更新粒子
  updateParticles(deltaTime)

  // 铁环倒下
  if (balance.value <= 0 || balance.value >= 100) {
    endGame(false)
    return
  }

  // 到达终点
  if (hoop.distance >= TRACK_LENGTH) {
    endGame(true)
  }
}

function checkObstacleCollision() {
  for (const obs of obstacles) {
    if (obs.hit) continue
    const distDiff = Math.abs(obs.distance - hoop.distance)
    const lateralDiff = Math.abs(obs.lateral - hoop.lateralOffset)
    if (distDiff < HOOP_COLLISION_DIST && lateralDiff < OBSTACLE_COLLISION_LATERAL) {
      obs.hit = true
      // 撞击使铁环向远离50的方向倾斜（加剧当前倾斜方向）
      const pushDirection = balance.value < 50 ? -1 : 1
      balance.value = clamp(balance.value + pushDirection * 20, 0, 100)
      hoop.velocity *= 0.6
      for (let i = 0; i < 10; i++) {
        particles.push(createHitParticle(obs))
      }
    }
  }
}

function createDustParticle() {
  return {
    x: 0,
    y: 0,
    vx: (Math.random() - 0.5) * 3,
    vy: -Math.random() * 2,
    life: 30,
    maxLife: 30,
    size: 3 + Math.random() * 4,
    type: 'dust'
  }
}

function createHitParticle(obs) {
  return {
    x: obs.lateral,
    y: -10,
    z: obs.distance - hoop.distance,
    vx: (Math.random() - 0.5) * 6,
    vy: -Math.random() * 5 - 2,
    vz: (Math.random() - 0.5) * 4,
    life: 40,
    maxLife: 40,
    size: 4 + Math.random() * 5,
    type: 'hit',
    color: obs.type === 'stone' ? '#8B7355' : '#FF6B35'
  }
}

function updateParticles(dt) {
  for (let i = particles.length - 1; i >= 0; i--) {
    const p = particles[i]
    p.vy += GRAVITY * 0.3 * dt
    p.x += p.vx * dt
    p.y += p.vy * dt
    if (p.vz !== undefined) p.z += p.vz * dt
    p.life -= dt
    if (p.life <= 0) {
      particles.splice(i, 1)
    }
  }
}

// ========== 渲染 ==========
function render() {
  if (!ctx) return

  ctx.clearRect(0, 0, canvasWidth, canvasHeight)

  // 相机位置
  const cameraDistance = hoop.distance

  // 1. 绘制天空
  drawSky()

  // 2. 绘制远山
  drawMountains(cameraDistance)

  // 3. 绘制地面和赛道（伪3D透视）
  drawGround(cameraDistance)

  // 4. 绘制赛道（近距离）
  drawTrack(cameraDistance)

  // 5. 绘制树木
  drawTrees(cameraDistance)

  // 6. 绘制障碍物
  drawObstacles(cameraDistance)

  // 7. 绘制铁环和铁钩
  drawHoopAndHook()

  // 8. 绘制粒子
  drawParticles()
}

function drawSky() {
  const skyGradient = ctx.createLinearGradient(0, 0, 0, canvasHeight * 0.6)
  skyGradient.addColorStop(0, '#87CEEB')
  skyGradient.addColorStop(0.5, '#B0E0E6')
  skyGradient.addColorStop(1, '#98D8C8')
  ctx.fillStyle = skyGradient
  ctx.fillRect(0, 0, canvasWidth, canvasHeight * 0.6)

  // 云朵
  ctx.fillStyle = 'rgba(255, 255, 255, 0.8)'
  const cloudOffset = (hoop.distance * 0.02) % 400
  for (let i = 0; i < 5; i++) {
    const cx = ((i * 300 + 100 - cloudOffset) % (canvasWidth + 400)) - 200
    const cy = 50 + (i % 3) * 40
    drawCloud(cx, cy, 40 + (i % 2) * 20)
  }
}

function drawCloud(x, y, size) {
  ctx.beginPath()
  ctx.arc(x, y, size * 0.5, 0, Math.PI * 2)
  ctx.arc(x + size * 0.4, y - size * 0.2, size * 0.4, 0, Math.PI * 2)
  ctx.arc(x + size * 0.8, y, size * 0.45, 0, Math.PI * 2)
  ctx.arc(x + size * 0.4, y + size * 0.1, size * 0.35, 0, Math.PI * 2)
  ctx.fill()
}

function drawMountains(cameraDistance) {
  ctx.fillStyle = '#6B8E7A'
  const mountainOffset = (cameraDistance * 0.05) % 300
  ctx.beginPath()
  ctx.moveTo(0, canvasHeight * 0.5)
  for (let x = 0; x <= canvasWidth; x += 50) {
    const px = x + mountainOffset
    const h = 100 + Math.sin(px * 0.01) * 50 + Math.sin(px * 0.023) * 30
    ctx.lineTo(x, canvasHeight * 0.5 - h)
  }
  ctx.lineTo(canvasWidth, canvasHeight * 0.5)
  ctx.closePath()
  ctx.fill()

  ctx.fillStyle = '#527360'
  const mountainOffset2 = (cameraDistance * 0.08) % 200
  ctx.beginPath()
  ctx.moveTo(0, canvasHeight * 0.55)
  for (let x = 0; x <= canvasWidth; x += 40) {
    const px = x + mountainOffset2
    const h = 60 + Math.sin(px * 0.015) * 30 + Math.sin(px * 0.03) * 20
    ctx.lineTo(x, canvasHeight * 0.55 - h)
  }
  ctx.lineTo(canvasWidth, canvasHeight * 0.55)
  ctx.closePath()
  ctx.fill()
}

function drawGround(cameraDistance) {
  const horizon = canvasHeight * 0.55
  ctx.fillStyle = '#7CB342'
  ctx.fillRect(0, horizon, canvasWidth, canvasHeight - horizon)

  // 草地纹理
  ctx.strokeStyle = 'rgba(104, 159, 56, 0.3)'
  ctx.lineWidth = 1
  const grassOffset = (cameraDistance * 0.3) % 30
  for (let z = 0; z < 20; z++) {
    const t = z / 20
    const y = horizon + t * (canvasHeight - horizon)
    const spread = t * 400 + 50
    for (let x = 0; x < 30; x++) {
      const gx = ((x * 47 + grassOffset + z * 13) % (spread * 2)) - spread + canvasWidth / 2
      ctx.beginPath()
      ctx.moveTo(gx, y)
      ctx.lineTo(gx + 2, y - 3 - t * 5)
      ctx.stroke()
    }
  }
}

function drawTrack(cameraDistance) {
  const horizon = canvasHeight * 0.55
  const centerX = canvasWidth / 2

  // 透视绘制赛道
  const segments = 30
  for (let i = segments; i >= 0; i--) {
    const t1 = i / segments
    const t2 = (i + 1) / segments
    const dist1 = cameraDistance + t1 * 500
    const dist2 = cameraDistance + t2 * 500

    const track1 = getTrackAtDistance(dist1)
    const track2 = getTrackAtDistance(dist2)

    const scale1 = 1 / (1 + t1 * 5)
    const scale2 = 1 / (1 + t2 * 5)

    const y1 = horizon + t1 * (canvasHeight - horizon)
    const y2 = horizon + t2 * (canvasHeight - horizon)

    const lateralScale = 1.5
    const hoopOffset1 = hoop.lateralOffset * scale1 * lateralScale
    const hoopOffset2 = hoop.lateralOffset * scale2 * lateralScale

    const trackCenterOffset1 = (track1.centerX - hoop.lateralOffset) * scale1 * lateralScale
    const trackCenterOffset2 = (track2.centerX - hoop.lateralOffset) * scale2 * lateralScale

    const halfWidth1 = track1.width * scale1 * lateralScale
    const halfWidth2 = track2.width * scale2 * lateralScale

    const left1 = centerX + trackCenterOffset1 - halfWidth1 + hoopOffset1
    const right1 = centerX + trackCenterOffset1 + halfWidth1 + hoopOffset1
    const left2 = centerX + trackCenterOffset2 - halfWidth2 + hoopOffset2
    const right2 = centerX + trackCenterOffset2 + halfWidth2 + hoopOffset2

    // 赛道主体
    const roadColor = i % 2 === 0 ? '#D4A574' : '#C99868'
    ctx.fillStyle = roadColor
    ctx.beginPath()
    ctx.moveTo(left1, y1)
    ctx.lineTo(right1, y1)
    ctx.lineTo(right2, y2)
    ctx.lineTo(left2, y2)
    ctx.closePath()
    ctx.fill()

    // 赛道边缘线
    if (i % 3 === 0) {
      ctx.strokeStyle = 'rgba(139, 90, 43, 0.5)'
      ctx.lineWidth = 2 * scale1
      ctx.beginPath()
      ctx.moveTo(left1, y1)
      ctx.lineTo(left2, y2)
      ctx.stroke()
      ctx.beginPath()
      ctx.moveTo(right1, y1)
      ctx.lineTo(right2, y2)
      ctx.stroke()
    }
  }

  // 终点线
  if (TRACK_LENGTH - cameraDistance < 500 && TRACK_LENGTH - cameraDistance > 0) {
    const endT = (TRACK_LENGTH - cameraDistance) / 500
    const endScale = 1 / (1 + endT * 5)
    const endY = horizon + endT * (canvasHeight - horizon)
    const trackEnd = getTrackAtDistance(TRACK_LENGTH)
    const trackCenterOffset = (trackEnd.centerX - hoop.lateralOffset) * endScale * 1.5
    const halfWidth = trackEnd.width * endScale * 1.5

    // 终点旗
    for (let i = 0; i < 8; i++) {
      const cx = centerX + trackCenterOffset - halfWidth + (i / 7) * halfWidth * 2
      const flagColor = i % 2 === 0 ? '#FFFFFF' : '#FF0000'
      ctx.fillStyle = flagColor
      ctx.fillRect(cx - 5 * endScale, endY - 60 * endScale, 10 * endScale, 60 * endScale)
    }
  }
}

function drawTrees(cameraDistance) {
  const horizon = canvasHeight * 0.55
  const centerX = canvasWidth / 2

  const sortedTrees = [...trees].filter(t => {
    const relDist = t.distance - cameraDistance
    return relDist > -20 && relDist < 500
  }).sort((a, b) => b.distance - a.distance)

  for (const tree of sortedTrees) {
    const relDist = tree.distance - cameraDistance
    if (relDist < 0) continue
    const t = relDist / 500
    const scale = 1 / (1 + t * 5)
    const y = horizon + t * (canvasHeight - horizon)

    const lateralScale = 1.5
    const trackInfo = getTrackAtDistance(tree.distance)
    const trackCenterOffset = (trackInfo.centerX - hoop.lateralOffset) * scale * lateralScale
    const x = centerX + trackCenterOffset + tree.lateral * scale * lateralScale + hoop.lateralOffset * scale * lateralScale

    if (x < -100 || x > canvasWidth + 100) continue

    const s = tree.size * scale

    // 树干
    ctx.fillStyle = '#5D4037'
    ctx.fillRect(x - s * 0.1, y - s * 1.2, s * 0.2, s * 1.2)

    // 树冠
    const foliageColors = ['#2E7D32', '#388E3C', '#43A047']
    ctx.fillStyle = foliageColors[tree.type]
    ctx.beginPath()
    ctx.arc(x, y - s * 1.5, s * 0.7, 0, Math.PI * 2)
    ctx.fill()
    ctx.beginPath()
    ctx.arc(x - s * 0.3, y - s * 1.3, s * 0.45, 0, Math.PI * 2)
    ctx.fill()
    ctx.beginPath()
    ctx.arc(x + s * 0.3, y - s * 1.3, s * 0.45, 0, Math.PI * 2)
    ctx.fill()
  }
}

function drawObstacles(cameraDistance) {
  const horizon = canvasHeight * 0.55
  const centerX = canvasWidth / 2

  const sortedObs = [...obstacles].filter(o => {
    const relDist = o.distance - cameraDistance
    return relDist > -20 && relDist < 500 && !o.hit
  }).sort((a, b) => b.distance - a.distance)

  for (const obs of sortedObs) {
    const relDist = obs.distance - cameraDistance
    if (relDist < 0) continue
    const t = relDist / 500
    const scale = 1 / (1 + t * 5)
    const y = horizon + t * (canvasHeight - horizon)

    const lateralScale = 1.5
    const trackInfo = getTrackAtDistance(obs.distance)
    const trackCenterOffset = (trackInfo.centerX - hoop.lateralOffset) * scale * lateralScale
    const x = centerX + trackCenterOffset + obs.lateral * scale * lateralScale + hoop.lateralOffset * scale * lateralScale

    const s = obs.size * scale * 1.5

    if (obs.type === 'stone') {
      // 石头
      ctx.fillStyle = '#8B7355'
      ctx.beginPath()
      ctx.ellipse(x, y - s * 0.4, s * 0.8, s * 0.5, 0, 0, Math.PI * 2)
      ctx.fill()
      ctx.fillStyle = '#A0896B'
      ctx.beginPath()
      ctx.ellipse(x - s * 0.2, y - s * 0.6, s * 0.3, s * 0.2, 0, 0, Math.PI * 2)
      ctx.fill()
    } else {
      // 路障锥
      ctx.fillStyle = '#FF6B35'
      ctx.beginPath()
      ctx.moveTo(x, y - s * 1.8)
      ctx.lineTo(x - s * 0.5, y)
      ctx.lineTo(x + s * 0.5, y)
      ctx.closePath()
      ctx.fill()
      // 白色条纹
      ctx.fillStyle = '#FFFFFF'
      ctx.fillRect(x - s * 0.35, y - s * 0.8, s * 0.7, s * 0.15)
      ctx.fillRect(x - s * 0.25, y - s * 1.2, s * 0.5, s * 0.12)
    }
  }
}

function drawHoopAndHook() {
  const centerX = canvasWidth / 2
  const baseY = canvasHeight * 0.85

  ctx.save()
  ctx.translate(centerX, baseY)

  const tiltAngle = hoop.tilt * 0.4
  const wobble = Math.sin(Date.now() * 0.01) * Math.abs(hoop.tilt) * 3

  // 铁钩 (在铁环后面)
  drawHook(tiltAngle)

  // 铁环阴影
  ctx.fillStyle = 'rgba(0, 0, 0, 0.3)'
  ctx.beginPath()
  ctx.ellipse(0, 5, HOOP_RADIUS * 0.9, 8, 0, 0, Math.PI * 2)
  ctx.fill()

  // 铁环主体
  ctx.save()
  ctx.rotate(tiltAngle)
  ctx.translate(wobble, 0)

  // 绘制椭圆铁环（透视效果）
  const scaleY = 0.3 + Math.abs(Math.cos(tiltAngle)) * 0.7

  // 铁环外圈（金属质感）
  const ringGradient = ctx.createLinearGradient(-HOOP_RADIUS, -HOOP_RADIUS, HOOP_RADIUS, HOOP_RADIUS)
  ringGradient.addColorStop(0, '#E0E0E0')
  ringGradient.addColorStop(0.3, '#9E9E9E')
  ringGradient.addColorStop(0.7, '#616161')
  ringGradient.addColorStop(1, '#BDBDBD')

  ctx.strokeStyle = ringGradient
  ctx.lineWidth = 6
  ctx.beginPath()
  ctx.ellipse(0, -HOOP_RADIUS, HOOP_RADIUS, HOOP_RADIUS * scaleY, 0, 0, Math.PI * 2)
  ctx.stroke()

  // 内圈
  ctx.strokeStyle = '#757575'
  ctx.lineWidth = 2
  ctx.beginPath()
  ctx.ellipse(0, -HOOP_RADIUS, HOOP_RADIUS - 4, (HOOP_RADIUS - 4) * scaleY, 0, 0, Math.PI * 2)
  ctx.stroke()

  // 铁环滚动纹理
  ctx.strokeStyle = 'rgba(255, 255, 255, 0.4)'
  ctx.lineWidth = 2
  const spokeCount = 4
  for (let i = 0; i < spokeCount; i++) {
    const angle = hoop.rotation + (i * Math.PI * 2) / spokeCount
    const sx = Math.cos(angle) * (HOOP_RADIUS - 8)
    const sy = Math.sin(angle) * (HOOP_RADIUS - 8) * scaleY - HOOP_RADIUS
    const ex = Math.cos(angle + Math.PI) * (HOOP_RADIUS - 8)
    const ey = Math.sin(angle + Math.PI) * (HOOP_RADIUS - 8) * scaleY - HOOP_RADIUS
    ctx.beginPath()
    ctx.moveTo(sx, sy)
    ctx.lineTo(ex, ey)
    ctx.stroke()
  }

  // 高光
  ctx.strokeStyle = 'rgba(255, 255, 255, 0.6)'
  ctx.lineWidth = 3
  ctx.beginPath()
  ctx.ellipse(0, -HOOP_RADIUS, HOOP_RADIUS - 2, HOOP_RADIUS * scaleY - 2, -0.3, Math.PI * 0.8, Math.PI * 1.1)
  ctx.stroke()

  ctx.restore()

  ctx.restore()
}

function drawHook(tiltAngle) {
  const hookPower = hook.power
  const hookBaseY = -HOOP_RADIUS * 0.5 + 20
  const hookBaseX = -HOOP_RADIUS * 0.6 - hookPower * 10

  ctx.save()
  ctx.rotate(tiltAngle * 0.5)

  // 铁钩杆
  ctx.strokeStyle = '#424242'
  ctx.lineWidth = 5
  ctx.lineCap = 'round'
  ctx.beginPath()
  ctx.moveTo(hookBaseX - 80, hookBaseY + 100)
  ctx.lineTo(hookBaseX, hookBaseY)
  ctx.stroke()

  // 手柄
  ctx.fillStyle = '#795548'
  ctx.beginPath()
  ctx.arc(hookBaseX - 80, hookBaseY + 100, 10, 0, Math.PI * 2)
  ctx.fill()

  // 铁钩部分（U形）
  ctx.strokeStyle = '#616161'
  ctx.lineWidth = 5
  ctx.beginPath()
  ctx.arc(hookBaseX + 10, hookBaseY + 5, 15, Math.PI * 0.3, Math.PI * 1.3)
  ctx.stroke()

  // 推力特效
  if (hookPower > 0.1) {
    ctx.strokeStyle = `rgba(255, 193, 7, ${hookPower})`
    ctx.lineWidth = 3
    for (let i = 0; i < 3; i++) {
      const offset = i * 8
      ctx.beginPath()
      ctx.moveTo(hookBaseX - 5 - offset, hookBaseY - 5)
      ctx.lineTo(hookBaseX - 20 - offset, hookBaseY + 5)
      ctx.stroke()
    }
  }

  ctx.restore()
}

function drawParticles() {
  const centerX = canvasWidth / 2
  const baseY = canvasHeight * 0.85

  for (const p of particles) {
    const alpha = p.life / p.maxLife
    if (p.type === 'dust') {
      ctx.fillStyle = `rgba(180, 150, 100, ${alpha * 0.6})`
      ctx.beginPath()
      ctx.arc(centerX + p.x, baseY + p.y, p.size, 0, Math.PI * 2)
      ctx.fill()
    } else if (p.type === 'hit') {
      ctx.fillStyle = p.color
      ctx.globalAlpha = alpha
      ctx.beginPath()
      ctx.arc(centerX + p.x, baseY + p.y - HOOP_RADIUS, p.size, 0, Math.PI * 2)
      ctx.fill()
      ctx.globalAlpha = 1
    }
  }
}

// ========== 游戏循环 ==========
function gameLoop(timestamp) {
  if (gameState.value !== 'playing') return

  if (!lastTime) lastTime = timestamp
  const dt = Math.min(timestamp - lastTime, 50)
  lastTime = timestamp

  elapsedTime.value += dt

  updatePhysics(dt)
  render()

  animationId = requestAnimationFrame(gameLoop)
}

// ========== 游戏控制 ==========
function startGame() {
  initGame()
  gameState.value = 'playing'
  lastTime = 0
  animationId = requestAnimationFrame(gameLoop)
}

function endGame(win) {
  if (gameState.value !== 'playing') return
  gameState.value = 'end'
  if (animationId) {
    cancelAnimationFrame(animationId)
    animationId = null
  }

  // 计算分数
  const time = elapsedTime.value
  const stabilityScore = stabilityWeight > 0 ? Math.floor(stabilitySum / stabilityWeight) : 0
  const progressScore = win ? 100 : Math.floor(progress.value * 100)

  let timeScore
  if (win) {
    const timeSeconds = time / 1000
    if (timeSeconds < 60) timeScore = 100
    else if (timeSeconds < 90) timeScore = 85
    else if (timeSeconds < 120) timeScore = 70
    else timeScore = 55
  } else {
    timeScore = Math.floor(progress.value * 50)
  }

  const totalScore = Math.floor(timeScore * 0.4 + stabilityScore * 0.3 + progressScore * 0.3)

  let rank, rankText
  if (totalScore >= 90) { rank = 'S'; rankText = '完美！' }
  else if (totalScore >= 80) { rank = 'A'; rankText = '优秀！' }
  else if (totalScore >= 70) { rank = 'B'; rankText = '良好' }
  else if (totalScore >= 60) { rank = 'C'; rankText = '及格' }
  else { rank = 'D'; rankText = '再接再厉' }

  scoreResult.value = {
    win,
    time,
    stability: stabilityScore,
    progress: progress.value,
    totalScore,
    rank,
    rankText
  }
}

function restartGame() {
  startGame()
}

// ========== 画布尺寸 ==========
function resizeCanvas() {
  if (!gameCanvas.value) return
  canvasWidth = window.innerWidth
  canvasHeight = window.innerHeight
  gameCanvas.value.width = canvasWidth
  gameCanvas.value.height = canvasHeight
}

// ========== 生命周期 ==========
onMounted(() => {
  resizeCanvas()
  ctx = gameCanvas.value.getContext('2d')
  window.addEventListener('resize', resizeCanvas)
  window.addEventListener('keydown', handleKeyDown)
  window.addEventListener('keyup', handleKeyUp)

  // 初始渲染一帧
  initGame()
  render()
})

onUnmounted(() => {
  window.removeEventListener('resize', resizeCanvas)
  window.removeEventListener('keydown', handleKeyDown)
  window.removeEventListener('keyup', handleKeyUp)
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
})
</script>

<style scoped>
.game-container {
  width: 100%;
  height: 100%;
  position: relative;
  overflow: hidden;
}

.game-canvas {
  display: block;
  width: 100%;
  height: 100%;
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  background: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(5px);
  z-index: 100;
}

.menu-box {
  background: linear-gradient(145deg, #ffffff, #f0f0f0);
  border-radius: 24px;
  padding: 40px 50px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  text-align: center;
  max-width: 500px;
  width: 90%;
}

.game-title {
  font-size: 52px;
  background: linear-gradient(135deg, #FF6B35, #FFC107);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 8px;
}

.game-subtitle {
  font-size: 18px;
  color: #888;
  margin-bottom: 30px;
}

.instructions {
  text-align: left;
  background: #f8f9fa;
  border-radius: 16px;
  padding: 20px 25px;
  margin-bottom: 30px;
}

.instructions h3 {
  color: #333;
  margin-bottom: 15px;
  font-size: 18px;
}

.instructions ul {
  list-style: none;
  padding: 0;
}

.instructions li {
  padding: 6px 0;
  color: #555;
  font-size: 14px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.key {
  display: inline-block;
  background: linear-gradient(145deg, #ffffff, #e0e0e0);
  border: 1px solid #ccc;
  border-radius: 6px;
  padding: 2px 10px;
  font-family: monospace;
  font-size: 13px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  min-width: 24px;
  text-align: center;
}

.tip {
  margin-top: 15px;
  padding: 10px;
  background: #FFF8E1;
  border-radius: 8px;
  color: #F57C00;
  font-size: 13px;
}

.start-btn {
  background: linear-gradient(135deg, #FF6B35, #FF8A50);
  color: white;
  border: none;
  padding: 16px 50px;
  font-size: 20px;
  font-weight: bold;
  border-radius: 50px;
  cursor: pointer;
  box-shadow: 0 6px 20px rgba(255, 107, 53, 0.4);
  transition: all 0.3s ease;
}

.start-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(255, 107, 53, 0.5);
}

.start-btn:active {
  transform: translateY(0);
}

.hud {
  position: absolute;
  top: 20px;
  left: 20px;
  display: flex;
  gap: 20px;
  z-index: 50;
}

.hud-item {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  padding: 12px 20px;
  border-radius: 14px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.15);
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.hud-label {
  font-size: 12px;
  color: #888;
}

.hud-value {
  font-size: 22px;
  font-weight: bold;
  color: #333;
  font-family: 'Consolas', monospace;
}

.balance-bar {
  min-width: 180px;
}

.balance-container {
  width: 100%;
  height: 12px;
  background: #e0e0e0;
  border-radius: 6px;
  overflow: hidden;
  margin-top: 4px;
}

.balance-fill {
  height: 100%;
  border-radius: 6px;
  transition: width 0.1s ease, background 0.2s ease;
}

.progress-bar-container {
  position: absolute;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  width: 80%;
  max-width: 800px;
  z-index: 50;
}

.progress-fill {
  height: 14px;
  background: linear-gradient(90deg, #4CAF50, #8BC34A, #CDDC39);
  border-radius: 7px;
  box-shadow: 0 2px 10px rgba(76, 175, 80, 0.4);
  transition: width 0.2s ease;
}

.progress-bar-container::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 14px;
  background: rgba(255, 255, 255, 0.3);
  border-radius: 7px;
  z-index: -1;
}

.progress-markers {
  position: absolute;
  top: -30px;
  left: 0;
  width: 100%;
  height: 30px;
}

.marker {
  position: absolute;
  transform: translateX(-50%);
  font-size: 20px;
}

.result-title {
  font-size: 32px;
  color: #333;
  margin-bottom: 25px;
}

.score-details {
  background: #f8f9fa;
  border-radius: 16px;
  padding: 25px;
  margin-bottom: 30px;
}

.score-row {
  display: flex;
  justify-content: space-between;
  padding: 10px 0;
  border-bottom: 1px solid #e0e0e0;
  color: #555;
  font-size: 15px;
}

.score-row:last-of-type {
  border-bottom: none;
}

.score-row.total {
  margin-top: 10px;
  padding-top: 15px;
  border-top: 2px solid #FFC107;
  border-bottom: none;
  font-size: 18px;
  font-weight: bold;
  color: #333;
}

.total-score {
  font-size: 28px;
  background: linear-gradient(135deg, #FF6B35, #FFC107);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.score-rank {
  margin-top: 15px;
  font-size: 18px;
  color: #666;
}

.rank {
  font-size: 32px;
  font-weight: bold;
  margin-left: 10px;
}

.rank.S { color: #FFD700; }
.rank.A { color: #FF6B35; }
.rank.B { color: #4CAF50; }
.rank.C { color: #2196F3; }
.rank.D { color: #9E9E9E; }
</style>
