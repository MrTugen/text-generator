<template>
  <div class="generator">
    <h1>Text Generator</h1>

    <div class="controls">
      <input
        v-model="inputText"
        type="text"
        placeholder="Skriv tekst her..."
        class="text-input"
      />

      <select v-model="selectedFont" class="font-select">
        <option v-for="font in fonts" :key="font.folder" :value="font.folder">
          {{ font.label }}
        </option>
      </select>
    </div>

    <div class="spacing-controls">
      <label>
        Bokstavavstand
        <input v-model.number="letterSpacing" type="number" min="0" max="500" class="spacing-input" />
        px
      </label>
      <label>
        Mellomrom
        <input v-model.number="spaceWidth" type="number" min="0" max="500" class="spacing-input" />
        px
      </label>
    </div>

    <div class="canvas-wrapper">
      <p v-if="isLoading" class="status">Laster font…</p>
      <canvas ref="canvasRef" class="output-canvas" />
    </div>

    <button
      class="download-btn"
      :disabled="isLoading || !hasContent"
      @click="downloadCanvas"
    >
      Last ned PNG
    </button>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from 'vue'

const letterSpacing = ref(18)
const spaceWidth = ref(72)

const inputText = ref('')
const fonts = ref([])
const selectedFont = ref('')
const imageCache = ref({})
const isLoading = ref(false)
const canvasRef = ref(null)

const hasContent = computed(() => {
  return canvasRef.value && canvasRef.value.width > 1
})

async function loadFontImages(fontFolder) {
  isLoading.value = true

  const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789'.split('')

  const loadImage = (src) =>
    new Promise((resolve) => {
      const img = new Image()
      img.onload = () => resolve(img)
      img.onerror = () => resolve(null)
      img.src = src
    })

  const entries = await Promise.all(
    chars.map((char) =>
      loadImage(`/fonts/${fontFolder}/${char}.png`).then((img) => [char, img])
    )
  )

  const cache = {}
  for (const [char, img] of entries) {
    if (img !== null) cache[char] = img
  }

  imageCache.value = cache
  isLoading.value = false
}

function renderCanvas() {
  const canvas = canvasRef.value
  if (!canvas) return

  const ctx = canvas.getContext('2d')
  const text = inputText.value
  const cache = imageCache.value

  const chars = text.split('').map((c) => c.toUpperCase())
  const renderable = chars.map((c) => (c === ' ' ? 'SPACE' : cache[c] ? c : null))

  let totalWidth = 0
  let maxHeight = 0

  for (let i = 0; i < renderable.length; i++) {
    const r = renderable[i]
    if (r === 'SPACE') {
      totalWidth += spaceWidth.value
    } else if (r !== null) {
      totalWidth += cache[r].naturalWidth
      maxHeight = Math.max(maxHeight, cache[r].naturalHeight)
    }

    if (i < renderable.length - 1) {
      const curr = renderable[i]
      const next = renderable[i + 1]
      if (curr !== null && next !== null) {
        totalWidth += letterSpacing.value
      }
    }
  }

  if (totalWidth === 0 || maxHeight === 0) {
    canvas.width = 1
    canvas.height = 1
    ctx.clearRect(0, 0, 1, 1)
    return
  }

  canvas.width = totalWidth
  canvas.height = maxHeight
  ctx.clearRect(0, 0, totalWidth, maxHeight)

  let x = 0
  for (let i = 0; i < renderable.length; i++) {
    const r = renderable[i]
    if (r === 'SPACE') {
      x += spaceWidth.value
    } else if (r !== null) {
      ctx.drawImage(cache[r], x, 0)
      x += cache[r].naturalWidth
    }

    if (i < renderable.length - 1) {
      const curr = renderable[i]
      const next = renderable[i + 1]
      if (curr !== null && next !== null) {
        x += letterSpacing.value
      }
    }
  }
}

function downloadCanvas() {
  const canvas = canvasRef.value
  if (!canvas) return
  const dataURL = canvas.toDataURL('image/png')
  const anchor = document.createElement('a')
  anchor.href = dataURL
  anchor.download = (inputText.value.slice(0, 30) || 'output') + '.png'
  anchor.click()
}

watch([inputText, imageCache, letterSpacing, spaceWidth], renderCanvas)
watch(selectedFont, loadFontImages)
onMounted(async () => {
  const res = await fetch('/fonts/fonts.json')
  fonts.value = await res.json()
  if (fonts.value.length > 0) {
    selectedFont.value = fonts.value[0].folder
    await loadFontImages(selectedFont.value)
  }
})
</script>
