<template>
  <input type="file" @change="loadImage"/>
  <canvas
    ref="canvasRef"
    @pointerdown="pointerDown"
    @pointermove="pointerMove"
    @pointerup="pointerUp"
  />
  <button @click="saveImage">сохранить</button>
</template>

<script lang="ts" setup>
import {ref} from "vue";

interface Crop {
  x: number,
  y: number,
  width: number,
  height: number,
}

const image = ref<HTMLImageElement | null>(null)
const canvasRef = ref<HTMLCanvasElement | null>(null)
const crop = ref<Crop | null>(null)
const startX = ref(0)
const startY = ref(0)
const isSelecting = ref(false)
const isFinishSelection = ref(false)

function loadImage(e: Event) {
  const file = (e.target as HTMLInputElement)?.files?.[0]
  if (!file) return
  const img = new Image()
  img.src = URL.createObjectURL(file)
  img.onload = () => {
    image.value = img
    const canvas = canvasRef.value
    if (!canvas) return
    canvas.width = img.width
    canvas.height = img.height
    draw()
  }
}

function draw() {
  const canvas = canvasRef.value
  const context = canvas?.getContext('2d')
  if (!image.value || !canvas) return
  context?.clearRect(0, 0, canvas?.width, canvas?.height)
  context?.drawImage(image.value, 0, 0, canvas?.width, canvas?.height)

  if (crop.value && context) {
    context.fillStyle = 'rgba(0, 0, 0, 0.5)'
    context.fillRect(0, 0, canvas.width, canvas.height)
    const {x, y, width, height} = crop.value

    context.strokeStyle = '#f00'
    context.lineWidth = 2
    context.strokeRect(x, y, width, height)

    context.drawImage(image.value, x, y, width, height, x, y, width, height)
  }
}

function pointerDown(e: PointerEvent) {
  const rect = canvasRef.value?.getBoundingClientRect()
  if (!rect) return
  if (!isFinishSelection.value) {
    isSelecting.value = true
    startX.value = e.clientX - rect?.left
    startY.value = e.clientY - rect?.top

    crop.value = {
      x: startX.value,
      y: startY.value,
      width: 0,
      height: 0
    }
  } else {
    if (!crop.value) return
    // теорема Пифагора, чтобы найти расстояние до существующего угла
    const isLeftTop = Math.sqrt(Math.pow(Math.abs((e.clientX - rect?.left) - crop.value.x), 2) +
        Math.pow(Math.abs((e.clientY - rect?.top) - crop.value.y), 2)) < 20
    if (isLeftTop) isSelecting.value = true
  }
}

function pointerUp() {
  isSelecting.value = false
  isFinishSelection.value = true
}

function pointerMove(e: PointerEvent) {
  if (!isSelecting.value) return
  const rect = canvasRef.value?.getBoundingClientRect()
  if (!rect) return

  const currentX = e.clientX - rect?.left
  const currentY = e.clientY - rect?.top

  crop.value = {
    x: Math.min(currentX, startX.value),
    y: Math.min(currentY, startY.value),
    width: Math.abs(currentX - startX.value),
    height: Math.abs(currentY - startY.value),
  }

  draw()
}

function saveImage() {
  if (!crop.value) return
  console.log(`начало: X - ${crop.value.x} Y - ${crop.value.y} | конец: X - ${crop.value.x + crop.value.width} Y - ${crop.value.y + crop.value.height}`)
}
</script>