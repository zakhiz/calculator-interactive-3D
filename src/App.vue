<template>
  <div>
    <label>
      Scale X
 <input type="range" min="0.5" max="5" step="0.1" v-model.number="scaleValue" />
<input type="range" min="0.5" max="5" step="0.1" v-model.number="scaleValue1" />
<b>{{ scaleValue.toFixed(1) }}</b>
<b>{{ scaleValue1.toFixed(1) }}</b>
    </label>
    <canvas ref="canvas" style="width: 100%; height: 1000px" />
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, watch, nextTick } from 'vue'
import * as THREE from 'three'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls'

const canvas = ref()
const scaleValue = ref(1)
const scaleValue1 = ref(1)

let scene, camera, renderer, controls
let targetPart = null
let targetPart1 = null
let helper = null
let helper1 = null
let raf = 0

// ===== Helpers de debug =====
function nodePath(n) {
  const names = []
  let cur = n
  while (cur) { names.unshift(cur.name || cur.type); cur = cur.parent }
  return names.join(' > ')
}
function findByNameLike(root, term) {
  const hits = []
  root.traverse(n => {
    if (n.name && n.name.toLowerCase().includes(term.toLowerCase())) hits.push(n)
  })
  return hits
}
function dumpTree(root, onlyContaining = null) {
  const rows = []
  root.traverse(n => {
    if (!onlyContaining || (n.name && n.name.includes(onlyContaining))) {
      rows.push({ type: n.type, name: n.name || '(no-name)', path: nodePath(n) })
    }
  })
  console.table(rows)
}
// ============================

function resize() {
  if (!renderer || !camera || !canvas.value) return
  const w = canvas.value.clientWidth
  const h = canvas.value.clientHeight
  renderer.setSize(w, h, false)
  camera.aspect = w / h
  camera.updateProjectionMatrix()
}

onMounted(async () => {
  await nextTick()
  scene = new THREE.Scene()
  scene.background = new THREE.Color(0x0f1115)

  camera = new THREE.PerspectiveCamera(75, 1, 0.1, 1000)
  camera.position.set(0, 2, 8)

  renderer = new THREE.WebGLRenderer({ canvas: canvas.value, antialias: true })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  resize()

  const light = new THREE.DirectionalLight(0xffffff, 1)
  light.position.set(5, 10, 7)
  scene.add(light)
  scene.add(new THREE.HemisphereLight(0xffffff, 0x444444, 0.7))
  scene.add(new THREE.GridHelper(20, 20))

  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true

  const loader = new GLTFLoader()
  loader.load('/pergola_v2.glb', (gltf) => {
    scene.add(gltf.scene)

    // 👉 volcá nodos que contengan “ESM” en la consola
    dumpTree(gltf.scene, 'ESM')

    // intento 1: nombre exacto
    targetPart = gltf.scene.getObjectByName('ESM-310.003')
    targetPart1 = gltf.scene.getObjectByName('ESM-310.006')
    // intento 2: búsqueda aproximada
    if (!targetPart) {
      const hits = findByNameLike(gltf.scene, 'ESM-310.003')
      const hitsLoose = findByNameLike(gltf.scene, 'ESM-310')
      console.log('hits ~ESM-310.003:', hits.map(h => ({ name: h.name, type: h.type, path: nodePath(h) })))
      console.log('hits ~ESM-310:', hitsLoose.map(h => ({ name: h.name, type: h.type, path: nodePath(h) })))
      targetPart = hits[0] || hitsLoose[0] || null
    }
    if (!targetPart1) {
      const hits = findByNameLike(gltf.scene, 'ESM-310.006')
      const hitsLoose = findByNameLike(gltf.scene, 'ESM-310-01:1.002')
      console.log('hits ~ESM-310.003:', hits.map(h => ({ name: h.name, type: h.type, path: nodePath(h) })))
      console.log('hits ~ESM-310:', hitsLoose.map(h => ({ name: h.name, type: h.type, path: nodePath(h) })))
      targetPart1 = hits[0] || hitsLoose[0] || null
    }

    if (targetPart1 && targetPart1.type === 'Group') {
      const meshChild = targetPart1.children.find(c => c.isMesh)
      if (meshChild) targetPart1 = meshChild
    }
    // si el match fue un Group y la malla real está adentro
    if (targetPart && targetPart.type === 'Group') {
      const meshChild = targetPart.children.find(c => c.isMesh)
      if (meshChild) targetPart = meshChild
    }
   if (targetPart) {
      console.log('USANDO:', { name: targetPart.name, type: targetPart.type, path: nodePath(targetPart) })
      helper = new THREE.BoxHelper(targetPart, 0x00ff00)
      scene.add(helper)
    } else {
      console.warn('No se encontró la pieza. Revisá la tabla de dumpTree() y los logs de hits.')
    }
    if (targetPart1) {
      console.log('USANDO:', { name: targetPart1.name, type: targetPart1.type, path: nodePath(targetPart1) })
      helper1 = new THREE.BoxHelper(targetPart1, 0x00ff00)
      scene.add(helper1)
    } else {
      console.warn('No se encontró la pieza. Revisá la tabla de dumpTree() y los logs de hits.')
    }

    // encuadre de cámara al modelo completo
    const box = new THREE.Box3().setFromObject(gltf.scene)
    const center = new THREE.Vector3(); box.getCenter(center)
    const size = new THREE.Vector3(); box.getSize(size)
    const maxDim = Math.max(size.x, size.y, size.z)
    const fov = camera.fov * (Math.PI / 180)
    let cameraZ = Math.abs(maxDim / 2 / Math.tan(fov / 2)) * 2.5
    camera.position.set(center.x, center.y, cameraZ)
    camera.lookAt(center)
    controls.target.copy(center)
    controls.update()
  })

  function animate() {
    raf = requestAnimationFrame(animate)
    controls.update()
    if (helper && targetPart) helper.update()
    if (helper1 && targetPart1) helper1.update()
    renderer.render(scene, camera)
  }
  animate()

  window.addEventListener('resize', resize)
})

onUnmounted(() => {
  cancelAnimationFrame(raf)
  window.removeEventListener('resize', resize)
  controls?.dispose()
  renderer?.dispose()
})

watch([scaleValue, scaleValue1], ([x, y]) => {
  if (targetPart)  targetPart.scale.set(x, 1, 1)
  if (targetPart1) targetPart1.scale.set(y, 1, 1)
}, { immediate: true })
</script>
