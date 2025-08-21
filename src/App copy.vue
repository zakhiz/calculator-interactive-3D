<template>
  <div>
    <v-col cols="12">
      <input cols="6" type="range" min="1" max="10" step="0.1" v-model="scaleValueViga" />
      <input cols="6" type="range" min="0" max="41" step="0.024" v-model="scaleValueColumna" />
    </v-col>
    
    <canvas ref="canvas" style="width: 100%; height: 500px" />
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'
import * as THREE from 'three'
import  {GLTFLoader} from 'three/examples/jsm/loaders/GLTFLoader'
import {OrbitControls} from 'three/examples/jsm/controls/OrbitControls'

const canvas = ref()
const scaleValueViga = ref(1)
const scaleValueColumna = ref(0)
let targetPart = null
let vigaFrontal, vigaPosterior, columnaFrontal0,  columnaFrontal1, columnaPosterior0, columnaPosterior1


onMounted(() => {
  const scene = new THREE.Scene()
  const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000)
  const renderer = new THREE.WebGLRenderer({ canvas: canvas.value, antialias: true })
  renderer.setSize(window.innerWidth, window.innerHeight)

  const light = new THREE.DirectionalLight(0xffffff)
  light.position.set(1, 75, 75).normalize()
  scene.add(light)
  const gridHelper = new THREE.GridHelper(20, 20)
  scene.add(gridHelper)


  const loader = new GLTFLoader()
  loader.load('/pergola_v2.glb', (gltf) => {
    scene.add(gltf.scene)
     gltf.scene.traverse((child) => {
    if (child.isMesh) {
      child.material = new THREE.MeshStandardMaterial({ color: 0xff0000 });
      // Si querés un material más brillante:
      // child.material = new THREE.MeshPhongMaterial({ color: 0xff0000 });
    }
  });
      const box = new THREE.Box3().setFromObject(gltf.scene)
  const center = new THREE.Vector3()
  box.getCenter(center)
  const size = new THREE.Vector3()
  box.getSize(size)

  // Definir una distancia adecuada
  const maxDim = Math.max(size.x, size.y, size.z)
  const fov = camera.fov * (Math.PI / 180)
  let cameraZ = Math.abs(maxDim / 2 / Math.tan(fov / 2))
  cameraZ *= 2.5 // un poco más lejos para encuadrar todo

  camera.position.set(center.x, center.y, cameraZ)
  camera.lookAt(center)
  controls.target.copy(center)
  controls.update()
    vigaFrontal = gltf.scene.getObjectByName('viga_frontal')
    vigaPosterior = gltf.scene.getObjectByName('viga_posterior')
    columnaFrontal0 = gltf.scene.getObjectByName('columna_frontal_0')
    columnaFrontal1 = gltf.scene.getObjectByName('columna_frontal_1')
    columnaPosterior0 = gltf.scene.getObjectByName('columna_posterior_0')
    columnaPosterior1 = gltf.scene.getObjectByName('columna_posterior_1')
    if (vigaFrontal || vigaPosterior) {
    const vigaGroup = new THREE.Group()
    const vigaGroup2 = new THREE.Group()
    const columnGroup0 = new THREE.Group()
    const column0Group1 = new THREE.Group()
    vigaGroup.add(vigaFrontal)
    vigaGroup2.add(vigaPosterior)
    columnGroup0.add(columnaFrontal0)
    columnGroup0.add(columnaFrontal1)
    gltf.scene.remove(vigaFrontal)
    gltf.scene.remove(vigaPosterior)
    gltf.scene.remove(columnaFrontal0)
    gltf.scene.remove(columnaFrontal1)
    scene.add(vigaGroup)
    scene.add(vigaGroup2)
    scene.add(columnGroup0)
    scene.add(columnaPosterior0)
    
    vigaFrontal = vigaGroup
    vigaPosterior = vigaGroup2

    columnaFrontal0 = columnGroup0
    columnaFrontal1 = column0Group1
  }
  })
  const controls = new OrbitControls(camera, renderer.domElement)

  

  camera.position.z = 5

  const animate = () => {
    
    requestAnimationFrame(animate)
    renderer.render(scene, camera)
    controls.update();
  }

  animate()
})

watch(scaleValueViga, (newVal) => {
    if (vigaFrontal && vigaPosterior && columnaFrontal0 && columnaFrontal1 && columnaPosterior0 && columnaPosterior1) {
      vigaFrontal.scale.set(1, 1, newVal)
      vigaPosterior.scale.set(1, 1, newVal)
      columnaFrontal0.scale.set(1, 1, newVal)
      columnaFrontal1.scale.set(1, 1, newVal)
    }
})
watch(scaleValueColumna, (newVal) => {
  console.log(newVal);
})
</script>