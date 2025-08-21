<template>
  <div class="wrap">
    <!-- PANEL LATERAL -->
    <aside class="panel">
      <header class="panel__header">
        <strong>Inspector</strong>
        <div class="muted">
          Meshes: {{ filteredCount }} / {{ meshes.length }}
        </div>
      </header>

      <div class="panel__controls">
        <input
          v-model="search"
          type="text"
          placeholder="Buscar por nombre / UUID / path"
          class="input"
        />
        <div class="btns">
          <button class="btn" @click="showAll()">Show all</button>
          <button class="btn" @click="hideAll()">Hide all</button>
          <button class="btn" :disabled="!selected" @click="isolate()">Isolate</button>
          <button class="btn" :disabled="!selected" @click="focusSelected()">Focus</button>
          <button class="btn" :disabled="!selected" @click="copyInfo()">Copy info</button>
        </div>

        <!-- Paginado -->
        <div class="pager">
          <div class="pager__row">
            <span class="muted">Page</span>
            <button class="btn" @click="goFirst()" :disabled="page<=1">«</button>
            <button class="btn" @click="goPrev()"  :disabled="page<=1">‹</button>
            <span class="muted">{{ page }} / {{ pageCount }}</span>
            <button class="btn" @click="goNext()"  :disabled="page>=pageCount">›</button>
            <button class="btn" @click="goLast()" :disabled="page>=pageCount">»</button>
          </div>
          <div class="pager__row">
            <span class="muted">Page size</span>
            <select v-model.number="pageSize" class="input">
              <option :value="5">5</option>
              <option :value="10">10</option>
              <option :value="50">50</option>
              <option :value="100">100</option>
              <option :value="200">200</option>
              <option :value="500">500</option>
              <option :value="100000">All</option>
            </select>
            <span class="muted ellipsis">
              · showing {{ startIndex+1 }}–{{ endIndex }} of {{ filteredCount }}
            </span>
          </div>
        </div>
      </div>

      <div class="list">
        <div
          v-for="m in pagedMeshes"
          :key="m.uuid"
          :class="['item', { selected: selected && selected.uuid === m.uuid, hidden: !m.visible }]"
          @click="setSelected(m)"
        >
          <div class="item__title">{{ m.name || '(no-name)' }}</div>
          <div class="item__sub">
            <code class="mono">{{ m.uuid.slice(0,8) }}</code>
            <span class="dot">•</span>
            <span class="muted ellipsis" :title="paths[m.uuid] || ''">{{ paths[m.uuid] || 'path…' }}</span>
          </div>
          <div class="item__tags">
            <span class="tag">V: {{ m.visible ? 'on' : 'off' }}</span>
            <span class="tag">G: {{ (sizes[m.uuid]?.x ?? 0).toFixed(3) }} × {{ (sizes[m.uuid]?.y ?? 0).toFixed(3) }} × {{ (sizes[m.uuid]?.z ?? 0).toFixed(3) }}</span>
          </div>
        </div>
      </div>

      <div v-if="selected" class="panel__footer">
        <div class="section">
          <div class="section__title">Seleccionado</div>
          <div class="kv"><span>name</span><code class="mono">{{ selected.name || '(no-name)' }}</code></div>
          <div class="kv ellipsis"><span>uuid</span><code class="mono">{{ selected.uuid }}</code></div>
          <div class="kv ellipsis"><span>path</span><code class="mono">{{ curPath }}</code></div>
          <div class="kv">
            <span>size</span>
            <code class="mono">{{ curSize.x.toFixed(3) }} × {{ curSize.y.toFixed(3) }} × {{ curSize.z.toFixed(3) }}</code>
          </div>
        </div>

        <div class="section">
          <div class="section__title">Transform</div>
          <div class="grid3">
            <label>X <input type="number" step="0.01" v-model.number="pos.x" @change="applyPos()" /></label>
            <label>Y <input type="number" step="0.01" v-model.number="pos.y" @change="applyPos()" /></label>
            <label>Z <input type="number" step="0.01" v-model.number="pos.z" @change="applyPos()" /></label>
          </div>
          <div class="grid3">
            <label>RX° <input type="number" step="1" v-model.number="rot.x" @change="applyRotDeg()" /></label>
            <label>RY° <input type="number" step="1" v-model.number="rot.y" @change="applyRotDeg()" /></label>
            <label>RZ° <input type="number" step="1" v-model.number="rot.z" @change="applyRotDeg()" /></label>
          </div>
          <div class="grid3">
            <label>SX <input type="number" step="0.01" v-model.number="scl.x" @change="applyScale()" /></label>
            <label>SY <input type="number" step="0.01" v-model.number="scl.y" @change="applyScale()" /></label>
            <label>SZ <input type="number" step="0.01" v-model.number="scl.z" @change="applyScale()" /></label>
          </div>

          <div class="grid3">
            <button class="btn" @click="toggleVisible()">{{ selected.visible ? 'Hide' : 'Show' }}</button>
            <button class="btn" @click="resetTransform()">Reset</button>
            <button class="btn" @click="edgesToggle = !edgesToggle">{{ edgesToggle ? 'Edges off' : 'Edges on' }}</button>
          </div>
        </div>

        <!-- SLIDER RÁPIDO (SX) — relativo y suave -->
        <div class="section">
          <div class="section__title">Slider rápido (SX)</div>
          <input
            type="range"
            min="-100"
            max="100"
            step="1"
            v-model.number="qkSlider"
            @input="applyQuickScaleX()"
          />
          <div class="muted">
            SX: {{ curScaleX.toFixed(3) }} (Δ {{ deltaPct }}%)
          </div>
        </div>
      </div>
    </aside>

    <!-- VIEWPORT -->
    <div class="viewport" ref="viewport">
      <canvas ref="canvas" />
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted, onUnmounted, watch, nextTick } from 'vue'
import * as THREE from 'three'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls'
import { TransformControls } from 'three/examples/jsm/controls/TransformControls'

/* ---------- UI state ---------- */
const search = ref('')
const page = ref(1)
const pageSize = ref(5)

/* ---------- three.js refs ---------- */
const canvas = ref()
const viewport = ref()
let scene, camera, renderer, controls, tcontrols, raf = 0
let ro = null
let io = null

/* ---------- picking & helpers ---------- */
let raycaster = null
const pointer = new THREE.Vector2()
const meshes = reactive([])
const paths = reactive({})
const sizes = reactive({})
const selected = ref(null)
let hoverHelper = null
let selectHelper = null
let selectEdges = null
let edgesMat = null
const edgesToggle = ref(true)

/* ---------- transform UI models ---------- */
const pos = reactive({ x: 0, y: 0, z: 0 })
const rot = reactive({ x: 0, y: 0, z: 0 })
const scl = reactive({ x: 1, y: 1, z: 1 })

/* ---------- QUICK SCALE (relativo) ---------- */
const qkSlider = ref(0)       // -100 .. +100 (porcentaje relativo)
const qkBaseX  = ref(1)       // se “rebasa” al seleccionar o cambiar SX manualmente
const QUICK_SENS = 0.5        // sensibilidad (0.5 => rango aprox 0.7× .. 1.4×)
const qkMult = computed(() => Math.pow(2, (qkSlider.value / 100) * QUICK_SENS))
const curScaleX = computed(() => selected.value ? selected.value.scale.x : 0)
const deltaPct = computed(() => {
  const pct = (qkMult.value - 1) * 100
  const s = Math.round(pct)
  return (s > 0 ? '+' : '') + s
})

/* ---------- búsqueda + paginado ---------- */
function nodePath(n) {
  const names = []
  let cur = n
  while (cur) { names.unshift(cur.name || cur.type); cur = cur.parent }
  return names.join(' > ')
}
const filteredMeshes = computed(() => {
  const q = search.value.trim().toLowerCase()
  if (!q) return meshes
  return meshes.filter(m => {
    const name = (m.name || '').toLowerCase()
    const uuid = (m.uuid || '').toLowerCase()
    const path = (paths[m.uuid] || '').toLowerCase()
    return name.includes(q) || uuid.includes(q) || path.includes(q)
  })
})
const filteredCount = computed(() => filteredMeshes.value.length)
const pageCount = computed(() => Math.max(1, Math.ceil(filteredCount.value / pageSize.value)))
const startIndex = computed(() => Math.min((page.value - 1) * pageSize.value, Math.max(0, filteredCount.value - 1)))
const endIndex = computed(() => Math.min(startIndex.value + pageSize.value, filteredCount.value))
const pagedMeshes = computed(() => filteredMeshes.value.slice(startIndex.value, endIndex.value))
watch([filteredMeshes, pageSize], () => { page.value = 1 })

/* ---------- debug & helpers ---------- */
function dumpAllMeshes(root) {
  const rows = []
  root.traverse(o => { if (o.isMesh) rows.push({ type: o.type, name: o.name || '(no-name)', path: nodePath(o), uuid: o.uuid }) })
}
function measureAndCache(mesh) {
  const box = new THREE.Box3().setFromObject(mesh)
  const size = new THREE.Vector3(); box.getSize(size)
  sizes[mesh.uuid] = size
  paths[mesh.uuid] = nodePath(mesh)
}
function getRect(el) { return el?.getBoundingClientRect?.() ?? { width: 0, height: 0 } }
async function waitForNonZeroSize(el, maxFrames = 60) {
  let i = 0
  while (i++ < maxFrames) {
    const r = getRect(el)
    if (r.width > 0 && r.height > 0) return
    await new Promise(r => requestAnimationFrame(r))
  }
}

/* ---------- encuadre robusto ---------- */
let fitRoot = null
const FIT_OFFSET = 1.35
let lastAspect = null
function fitCameraToObject(obj, { offset = FIT_OFFSET, theta = -Math.PI/4, phi = Math.PI/3, keepDir = false } = {}) {
  if (!obj || !camera || !controls) return
  const box = new THREE.Box3().setFromObject(obj)
  const size = box.getSize(new THREE.Vector3())
  const center = box.getCenter(new THREE.Vector3())

  const halfFovY = THREE.MathUtils.degToRad(camera.fov * 0.5)
  const distForHeight = (size.y / 2) / Math.tan(halfFovY)
  const distForWidth  = (size.x / 2) / (Math.tan(halfFovY) * camera.aspect)
  const distance = offset * Math.max(distForHeight, distForWidth)

  let newPos = new THREE.Vector3()
  if (keepDir) {
    const dir = new THREE.Vector3()
    camera.getWorldDirection(dir)
    newPos.copy(center).addScaledVector(dir, -distance)
  } else {
    const spherical = new THREE.Spherical(distance, phi, theta)
    const offsetVec = new THREE.Vector3().setFromSpherical(spherical)
    newPos.copy(center).add(offsetVec)
  }

  camera.position.copy(newPos)
  camera.near = Math.max(distance / 1000, 0.01)
  camera.far  = Math.max(distance * 100, 2000)
  camera.updateProjectionMatrix()

  controls.target.copy(center)
  controls.minDistance = distance * 0.01
  controls.maxDistance = distance * 10
  controls.update()
}

/* ---------- scene lifecycle ---------- */
function resize() {
  if (!renderer || !camera) return
  const el = viewport.value || canvas.value
  if (!el) return
  const rect = getRect(el)
  const w = Math.max(1, Math.floor(rect.width))
  const h = Math.max(1, Math.floor(rect.height))
  if (!h) { requestAnimationFrame(resize); return }
  renderer.setSize(w, h, false)

  const newAspect = w / h
  const aspectChanged = lastAspect === null || Math.abs(newAspect - lastAspect) > 0.01
  camera.aspect = newAspect
  camera.updateProjectionMatrix()
  if (aspectChanged && fitRoot) fitCameraToObject(fitRoot, { keepDir: false })
  lastAspect = newAspect
}

onMounted(async () => {
  await nextTick()
  await waitForNonZeroSize(viewport.value || document.body)

  scene = new THREE.Scene()
  scene.background = new THREE.Color(0x0f1115)

  camera = new THREE.PerspectiveCamera(70, 1, 0.1, 2000)
  camera.position.set(0, 2, 8)

  renderer = new THREE.WebGLRenderer({ canvas: canvas.value, antialias: true })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.outputColorSpace = THREE.SRGBColorSpace
  renderer.toneMapping = THREE.ACESFilmicToneMapping

  resize()

  scene.add(new THREE.HemisphereLight(0xffffff, 0x444444, 0.7))
  const dir = new THREE.DirectionalLight(0xffffff, 1); dir.position.set(5,10,7); scene.add(dir)
  scene.add(new THREE.GridHelper(15, 10))

  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true

  edgesMat = new THREE.LineBasicMaterial()
  hoverHelper = new THREE.BoxHelper(undefined, 0xffff00)
  selectHelper = new THREE.BoxHelper(undefined, 0x00ff00)
  hoverHelper.visible = false
  selectHelper.visible = false
  scene.add(hoverHelper, selectHelper)

  tcontrols = new TransformControls(camera, renderer.domElement)
  tcontrols.addEventListener('dragging-changed', e => {
    controls.enabled = !e.value
    if (selected.value) selectHelper?.setFromObject(selected.value)
  })
  const tcHelper = tcontrols.getHelper ? tcontrols.getHelper() : null
  if (tcHelper) { scene.add(tcHelper); tcontrols._helperRef = tcHelper } else { try { scene.add(tcontrols) } catch {} }
  window.addEventListener('keydown', onKey)

  raycaster = new THREE.Raycaster()
  const dom = renderer.domElement
  dom.addEventListener('pointermove', onPointerMove)
  dom.addEventListener('click', onClick)

  if (window.ResizeObserver) { ro = new ResizeObserver(() => resize()); if (viewport.value) ro.observe(viewport.value) }
  if ('IntersectionObserver' in window) {
    io = new IntersectionObserver((entries) => { if (entries.some(e => e.isIntersecting)) { resize(); renderer.render(scene, camera) } })
    if (viewport.value) io.observe(viewport.value)
  }

  const loader = new GLTFLoader()
  loader.load('/pergola_v2.glb', (gltf) => {
    scene.add(gltf.scene)
    dumpAllMeshes(gltf.scene)

    const tmp = []
    gltf.scene.traverse(o => { if (o.isMesh) { tmp.push(o); measureAndCache(o) } })
    meshes.splice(0, meshes.length, ...tmp)

    fitRoot = gltf.scene
    fitCameraToObject(fitRoot, { theta: -Math.PI/4, phi: Math.PI/3, offset: 1.35, keepDir: false })

    resize()
    renderer.compile(scene, camera)
    renderer.render(scene, camera)
  }, undefined, (err) => { console.error('Error cargando GLB:', err) })

  function animate() {
    raf = requestAnimationFrame(animate)
    controls.update()
    if (hoverHelper?.visible) hoverHelper.update()
    if (selectHelper?.visible && selected.value) {
      selectHelper.setFromObject(selected.value)
      measureAndCache(selected.value)
    }
    renderer.render(scene, camera)
  }
  animate()

  window.addEventListener('resize', resize)
})

onUnmounted(() => {
  cancelAnimationFrame(raf)
  window.removeEventListener('resize', resize)
  window.removeEventListener('keydown', onKey)
  const dom = renderer?.domElement
  dom?.removeEventListener('pointermove', onPointerMove)
  dom?.removeEventListener('click', onClick)
  ro?.disconnect()
  io?.disconnect()
  if (tcontrols?._helperRef) scene.remove(tcontrols._helperRef)
  controls?.dispose()
  tcontrols?.dispose()
  renderer?.dispose()
})

/* ---------- picking ---------- */
function getIntersections(clientX, clientY) {
  if (!renderer || !camera) return []
  const rect = renderer.domElement.getBoundingClientRect()
  pointer.x = ((clientX - rect.left) / rect.width) * 2 - 1
  pointer.y = -((clientY - rect.top) / rect.height) * 2 + 1
  raycaster.setFromCamera(pointer, camera)
  return raycaster.intersectObjects(meshes, true)
}
function onPointerMove(e) {
  if (!hoverHelper) return
  if (tcontrols?.dragging) return
  const hits = getIntersections(e.clientX, e.clientY)
  hoverHelper.visible = hits.length > 0
  if (hoverHelper.visible) hoverHelper.setFromObject(hits[0].object)
}
function onClick(e) {
  const hits = getIntersections(e.clientX, e.clientY)
  if (hits.length > 0) setSelected(hits[0].object)
}

/* ---------- selection & edges ---------- */
function setSelected(m) {
  selected.value = m
  selectHelper.visible = true
  selectHelper.setFromObject(m)
  attachEdges(m)
  tcontrols?.attach?.(m)
  syncUIFromMesh()
  console.log('SELECTED:', { name: m.name || '(no-name)', uuid: m.uuid, path: nodePath(m) })
}
function attachEdges(mesh) {
  if (selectEdges) {
    if (selectEdges.parent) selectEdges.parent.remove(selectEdges)
    selectEdges.geometry?.dispose?.()
    selectEdges = null
  }
  if (!edgesToggle.value) return
  if (!mesh || !mesh.geometry) return
  const geom = new THREE.EdgesGeometry(mesh.geometry, 1)
  selectEdges = new THREE.LineSegments(geom, edgesMat)
  mesh.add(selectEdges)
}
watch(edgesToggle, () => { if (selected.value) attachEdges(selected.value) })

/* ---------- panel actions ---------- */
function showAll() { meshes.forEach(m => (m.visible = true)) }
function hideAll() { meshes.forEach(m => (m.visible = false)); if (selected.value) selected.value.visible = true }
function isolate() { if (!selected.value) return; meshes.forEach(m => (m.visible = m === selected.value)) }
function focusSelected() {
  if (!selected.value) return
  fitCameraToObject(selected.value, { theta: -Math.PI/4, phi: Math.PI/3, offset: 1.6, keepDir: false })
  fitRoot = selected.value
}
async function copyInfo() {
  if (!selected.value) return
  const info = {
    name: selected.value.name || '(no-name)',
    uuid: selected.value.uuid,
    path: nodePath(selected.value),
    size: curSize.value,
    position: selected.value.position,
    rotationDeg: {
      x: THREE.MathUtils.radToDeg(selected.value.rotation.x),
      y: THREE.MathUtils.radToDeg(selected.value.rotation.y),
      z: THREE.MathUtils.radToDeg(selected.value.rotation.z),
    },
    scale: selected.value.scale
  }
  try { await navigator.clipboard.writeText(JSON.stringify(info, null, 2)); console.log('Copiado al portapapeles ✅') }
  catch (e) { console.warn('No se pudo copiar', e) }
}
function toggleVisible() { if (!selected.value) return; selected.value.visible = !selected.value.visible }

/* ---------- transform bindings ---------- */
const curPath = computed(() => selected.value ? nodePath(selected.value) : '')
const curSize = computed(() => {
  if (!selected.value) return new THREE.Vector3(0,0,0)
  const box = new THREE.Box3().setFromObject(selected.value)
  const v = new THREE.Vector3(); box.getSize(v); return v
})

function rebaseQuick() {
  if (!selected.value) return
  qkBaseX.value = selected.value.scale.x
  qkSlider.value = 0
}
function syncUIFromMesh() {
  if (!selected.value) return
  const m = selected.value
  pos.x = m.position.x; pos.y = m.position.y; pos.z = m.position.z
  rot.x = THREE.MathUtils.radToDeg(m.rotation.x)
  rot.y = THREE.MathUtils.radToDeg(m.rotation.y)
  rot.z = THREE.MathUtils.radToDeg(m.rotation.z)
  scl.x = m.scale.x; scl.y = m.scale.y; scl.z = m.scale.z
  rebaseQuick()
}
function applyPos() { if (!selected.value) return; selected.value.position.set(Number(pos.x)||0, Number(pos.y)||0, Number(pos.z)||0) }
function applyRotDeg() {
  if (!selected.value) return
  selected.value.rotation.set(
    THREE.MathUtils.degToRad(Number(rot.x)||0),
    THREE.MathUtils.degToRad(Number(rot.y)||0),
    THREE.MathUtils.degToRad(Number(rot.z)||0)
  )
}
function applyScale() {
  if (!selected.value) return
  selected.value.scale.set(Number(scl.x)||1, Number(scl.y)||1, Number(scl.z)||1)
  rebaseQuick()
}
function applyQuickScaleX() {
  if (!selected.value) return
  const y = selected.value.scale.y
  const z = selected.value.scale.z
  const newX = Math.max(0.0001, qkBaseX.value * qkMult.value) // nunca 0 o negativo
  selected.value.scale.set(newX, y, z)
  scl.x = newX
}
function resetTransform() {
  if (!selected.value) return
  selected.value.position.set(0, 0, 0)
  selected.value.rotation.set(0, 0, 0)
  selected.value.scale.set(1, 1, 1)
  syncUIFromMesh()
}

/* ---------- keyboard ---------- */
function onKey(e) {
  if (!tcontrols) return
  const k = e.key.toLowerCase()
  if (k === 'g') tcontrols.setMode('translate')
  if (k === 'r') tcontrols.setMode('rotate')
  if (k === 's') tcontrols.setMode('scale')
}

/* ---------- pager actions ---------- */
function goFirst(){ page.value = 1 }
function goPrev(){ page.value = Math.max(1, page.value - 1) }
function goNext(){ page.value = Math.min(pageCount.value, page.value + 1) }
function goLast(){ page.value = pageCount.value }
</script>

<style scoped>
.wrap { 
  display: grid; 
  grid-template-columns: 360px 1fr; 
  grid-template-rows: 1fr; 
  height: 100vh; 
  min-height: 0; 
}
.panel { background: #0c0e13; color: #e8e8e8; display: flex; flex-direction: column; border-right: 1px solid #1b1f2a; }
.panel__header { padding: 12px; border-bottom: 1px solid #1b1f2a; display: flex; justify-content: space-between; align-items: baseline; }
.panel__controls { padding: 10px; border-bottom: 1px solid #1b1f2a; display: grid; gap: 8px; }
.input { width: 100%; padding: 8px 10px; background: #141824; color: #e8e8e8; border: 1px solid #242a3a; border-radius: 8px; outline: none; }
.btns { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; }
.btn { background: #1a2130; border: 1px solid #2c344a; color: #e8e8e8; padding: 6px 8px; border-radius: 8px; cursor: pointer; }
.btn:disabled { opacity: 0.5; cursor: not-allowed; }
.pager { display: grid; gap: 6px; }
.pager__row { display: flex; align-items: center; gap: 6px; }
.list { overflow: auto; flex: 1; padding: 6px; }
.item { padding: 8px; border-radius: 10px; border: 1px solid transparent; cursor: pointer; margin-bottom: 6px; }
.item:hover { background: #121623; border-color: #2a3247; }
.item.selected { background: #0f1a2e; border-color: #3753a6; }
.item.hidden { opacity: 0.6; }
.item__title { font-weight: 600; margin-bottom: 2px; }
.item__sub { font-size: 12px; display: flex; align-items: center; gap: 6px; }
.item__tags { margin-top: 4px; display: flex; gap: 6px; flex-wrap: wrap; }
.tag { font-size: 11px; padding: 2px 6px; background: #1c2232; border: 1px solid #2f3b57; border-radius: 999px; }
.mono { font-family: ui-monospace, SFMono-Regular, Menlo, monospace; }
.muted { color: #a9b1c3; font-size: 12px; }
.dot { color: #4b546a }
.ellipsis { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; max-width: 100%; display: inline-block; vertical-align: bottom; }
.panel__footer { border-top: 1px solid #1b1f2a; padding: 10px; }
.section { margin-top: 8px; }
.section__title { font-weight: 600; margin-bottom: 6px; }
.kv { display: grid; grid-template-columns: 60px 1fr; align-items: center; gap: 6px; margin: 4px 0; }
.grid3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; }
.grid3 label { display: grid; gap: 4px; font-size: 12px; color: #a9b1c3 }
.grid3 input { width: 100%; padding: 6px; border-radius: 8px; background: #141824; border: 1px solid #242a3a; color: #e8e8e8; }

.viewport { position: relative; height: 100%; min-height: 0; }
.viewport canvas { width: 100%; height: 100%; display: block; }
</style>
