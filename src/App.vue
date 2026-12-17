<script setup>
import { onBeforeUnmount, ref } from 'vue'
import { elements, periods } from './elements.js'

const ATOM_RADIUS = 26
const DRAG_THRESHOLD = 6

const stageRef = ref(null)
const atoms = ref([])
const paletteDrag = ref(null)
const stageActive = ref(false)
let nextId = 1

function clamp(value, min, max) {
  return Math.min(Math.max(value, min), max)
}

function atomWord(count) {
  const mod10 = count % 10
  const mod100 = count % 100
  if (mod10 === 1 && mod100 !== 11) return 'атом'
  if (mod10 >= 2 && mod10 <= 4 && (mod100 < 12 || mod100 > 14)) return 'атома'
  return 'атомов'
}

function addAtom(element, point = null) {
  const stage = stageRef.value
  const width = stage?.clientWidth ?? 600
  const height = stage?.clientHeight ?? 400

  let x
  let y

  if (point) {
    x = clamp(point.x, ATOM_RADIUS, width - ATOM_RADIUS)
    y = clamp(point.y, ATOM_RADIUS, height - ATOM_RADIUS)
  } else {
    const spread = 120
    x = clamp(width / 2 + (Math.random() - 0.5) * spread, ATOM_RADIUS, width - ATOM_RADIUS)
    y = clamp(height / 2 + (Math.random() - 0.5) * spread, ATOM_RADIUS, height - ATOM_RADIUS)
  }

  atoms.value.push({
    id: nextId++,
    ...element,
    x,
    y,
  })
}

function removeAtom(id) {
  atoms.value = atoms.value.filter((atom) => atom.id !== id)
}

function clearStage() {
  atoms.value = []
}

let palettePointer = null

function isInsideStage(clientX, clientY) {
  const rect = stageRef.value?.getBoundingClientRect()
  if (!rect) return false
  return clientX >= rect.left && clientX <= rect.right && clientY >= rect.top && clientY <= rect.bottom
}

function onPalettePointerDown(event, element) {
  if (event.button !== 0) return

  palettePointer = {
    element,
    startX: event.clientX,
    startY: event.clientY,
    pointerId: event.pointerId,
    moved: false,
  }

  window.addEventListener('pointermove', onPalettePointerMove)
  window.addEventListener('pointerup', onPalettePointerUp)
  window.addEventListener('pointercancel', cancelPaletteDrag)
}

function onPalettePointerMove(event) {
  if (!palettePointer || event.pointerId !== palettePointer.pointerId) return

  const dx = event.clientX - palettePointer.startX
  const dy = event.clientY - palettePointer.startY

  if (!palettePointer.moved) {
    if (Math.hypot(dx, dy) < DRAG_THRESHOLD) return
    palettePointer.moved = true
    paletteDrag.value = {
      element: palettePointer.element,
      x: event.clientX,
      y: event.clientY,
    }
    document.body.classList.add('select-none')
  }

  event.preventDefault()

  paletteDrag.value.x = event.clientX
  paletteDrag.value.y = event.clientY
  stageActive.value = isInsideStage(event.clientX, event.clientY)
}

function finishPaletteDrag(event, cancelled = false) {
  if (!palettePointer) return

  const pointer = palettePointer
  const wasMoved = pointer.moved

  clearPaletteDrag()

  if (cancelled) return

  if (!wasMoved) {
    addAtom(pointer.element)
    return
  }

  if (isInsideStage(event.clientX, event.clientY)) {
    const rect = stageRef.value.getBoundingClientRect()
    addAtom(pointer.element, {
      x: event.clientX - rect.left,
      y: event.clientY - rect.top,
    })
  }
}

function onPalettePointerUp(event) {
  if (!palettePointer || event.pointerId !== palettePointer.pointerId) return
  finishPaletteDrag(event)
}

function cancelPaletteDrag() {
  finishPaletteDrag(null, true)
}

function clearPaletteDrag() {
  palettePointer = null
  paletteDrag.value = null
  stageActive.value = false
  document.body.classList.remove('select-none')
  window.removeEventListener('pointermove', onPalettePointerMove)
  window.removeEventListener('pointerup', onPalettePointerUp)
  window.removeEventListener('pointercancel', cancelPaletteDrag)
}

let drag = null

function startDrag(event, atom) {
  if (event.button !== 0) return
  event.preventDefault()

  const stage = stageRef.value
  const rect = stage.getBoundingClientRect()

  drag = {
    atom,
    offsetX: event.clientX - rect.left - atom.x,
    offsetY: event.clientY - rect.top - atom.y,
  }

  window.addEventListener('pointermove', onDrag)
  window.addEventListener('pointerup', stopDrag)
}

function onDrag(event) {
  if (!drag) return
  const stage = stageRef.value
  const rect = stage.getBoundingClientRect()

  drag.atom.x = clamp(
    event.clientX - rect.left - drag.offsetX,
    ATOM_RADIUS,
    rect.width - ATOM_RADIUS,
  )
  drag.atom.y = clamp(
    event.clientY - rect.top - drag.offsetY,
    ATOM_RADIUS,
    rect.height - ATOM_RADIUS,
  )
}

function stopDrag() {
  drag = null
  window.removeEventListener('pointermove', onDrag)
  window.removeEventListener('pointerup', stopDrag)
}

onBeforeUnmount(() => {
  stopDrag()
  clearPaletteDrag()
})
</script>

<template>
  <div class="flex h-screen flex-col overflow-hidden bg-black text-zinc-100">
    <header class="shrink-0 border-b border-zinc-900/70 bg-black/80 backdrop-blur">
      <div class="flex h-14 w-full items-center justify-between px-4 sm:px-6">
        <div class="flex items-center gap-3">
          <span
            class="flex h-8 w-8 items-center justify-center rounded-full border border-zinc-400/50 bg-zinc-500/10 text-sm font-bold text-zinc-300">
            ⚛
          </span>
          <div>
            <h1 class="text-base font-semibold tracking-wide text-zinc-100 sm:text-lg">
              Химическая песочница
            </h1>
            <p class="hidden text-xs text-zinc-400/80 sm:block">
              Перетаскивайте элементы на холст
            </p>
          </div>
        </div>

        <button type="button"
          class="rounded-lg border border-zinc-800 bg-zinc-950 px-3 py-1.5 text-xs font-medium text-zinc-200 transition hover:border-zinc-600 hover:bg-zinc-900 disabled:cursor-not-allowed disabled:opacity-40"
          :disabled="atoms.length === 0" @click="clearStage">
          Очистить холст
        </button>
      </div>
    </header>

    <div class="flex min-h-0 flex-1 flex-col lg:flex-row">
      <aside
        class="max-h-[42vh] shrink-0 overflow-y-auto border-b border-zinc-900/50 bg-zinc-900/70 lg:max-h-none lg:w-80 lg:overflow-y-auto lg:border-b-0 lg:border-r">
        <div class="p-4 sm:p-5">
          <h2 class="text-lg font-semibold uppercase tracking-[0.2em] text-zinc-400">
            Элементы
          </h2>

          <div class="mt-4 space-y-4">
            <div v-for="period in periods" :key="period">
              <h3 class="mb-2 text-[11px] font-medium uppercase tracking-wider text-zinc-500">
                {{ period }} период
              </h3>
              <div class="grid grid-cols-2 gap-2 sm:grid-cols-3 lg:grid-cols-2">
                <button v-for="element in elements.filter((el) => el.period === period)" :key="element.number"
                  type="button"
                  class="group flex touch-none items-center gap-2.5 rounded-xl border border-zinc-900/60 bg-zinc-950/40 p-2 text-left transition hover:border-zinc-600/80 hover:bg-zinc-900/50 active:scale-[0.98]"
                  :class="paletteDrag?.element.number === element.number ? 'border-zinc-500/80 bg-zinc-900/60 opacity-60' : ''"
                  :title="`Перетащите ${element.name} на холст или нажмите, чтобы добавить`"
                  @pointerdown="onPalettePointerDown($event, element)">
                  <span
                    class="flex h-9 w-9 shrink-0 items-center justify-center rounded-full text-xs font-bold text-zinc-950 shadow-sm transition group-hover:scale-105"
                    :style="{
                      backgroundColor: element.color,
                      boxShadow: `0 0 12px ${element.color}33`,
                    }">
                    {{ element.symbol }}
                  </span>
                  <span class="min-w-0">
                    <span class="block truncate text-xs font-medium text-zinc-100">
                      {{ element.name }}
                    </span>
                    <span class="block text-[10px] text-zinc-500">
                      Z = {{ element.number }}
                    </span>
                  </span>
                </button>
              </div>
            </div>
          </div>
        </div>
      </aside>

      <main class="relative min-h-0 flex-1">
        <div ref="stageRef" class="absolute inset-0 overflow-hidden bg-black transition-colors duration-150"
          :class="stageActive ? 'bg-zinc-800/25 ring-2 ring-inset ring-zinc-400/60' : ''" @dblclick.self="clearStage">
          <div class="pointer-events-none absolute inset-0 opacity-40" style="
              background-image:
                linear-gradient(to right, rgb(63 63 70 / 0.5) 1px, transparent 1px),
                linear-gradient(to bottom, rgb(63 63 70 / 0.5) 1px, transparent 1px);
              background-size: 32px 32px;
            "></div>

          <div
            class="pointer-events-none absolute inset-x-0 top-0 z-20 flex items-start justify-between gap-3 p-3 text-xs text-zinc-400 sm:p-4">
            <span class="rounded-lg border border-zinc-900/70 bg-zinc-950/70 px-3 py-1.5 backdrop-blur">
              На холсте:
              <span class="font-medium text-zinc-300">{{ atoms.length }}</span>
              {{ atomWord(atoms.length) }}
            </span>
          </div>

          <div v-if="atoms.length === 0"
            class="pointer-events-none absolute inset-0 flex flex-col items-center justify-center px-6 text-center">
            <p class="mt-4 text-sm font-medium text-zinc-300">
              Холст пуст
            </p>
            <p class="mt-1 max-w-xs text-xs leading-relaxed text-zinc-500">
              Перетащите элемент из каталога сюда или просто нажмите на него
            </p>
          </div>

          <button v-for="atom in atoms" :key="atom.id" type="button"
            class="atom absolute flex cursor-grab items-center justify-center rounded-full font-bold text-zinc-950 select-none active:cursor-grabbing"
            :style="{
              width: `${ATOM_RADIUS * 2}px`,
              height: `${ATOM_RADIUS * 2}px`,
              left: `${atom.x - ATOM_RADIUS}px`,
              top: `${atom.y - ATOM_RADIUS}px`,
              backgroundColor: atom.color,
              boxShadow: `0 0 0 3px ${atom.color}30, 0 0 22px ${atom.color}45`,
            }" :title="`${atom.name} (${atom.symbol}) — перетащите или дважды кликните для удаления`"
            @pointerdown="startDrag($event, atom)" @dblclick.stop="removeAtom(atom.id)">
            <span class="pointer-events-none text-sm">{{ atom.symbol }}</span>
          </button>
        </div>
      </main>
    </div>

    <Teleport to="body">
      <div v-if="paletteDrag"
        class="drag-ghost pointer-events-none fixed z-50 flex items-center justify-center rounded-full text-sm font-bold text-zinc-950"
        :style="{
          width: `${ATOM_RADIUS * 2}px`,
          height: `${ATOM_RADIUS * 2}px`,
          left: `${paletteDrag.x}px`,
          top: `${paletteDrag.y}px`,
          backgroundColor: paletteDrag.element.color,
          boxShadow: `0 0 0 4px ${paletteDrag.element.color}35, 0 0 28px ${paletteDrag.element.color}60`,
        }">
        {{ paletteDrag.element.symbol }}
      </div>
    </Teleport>
  </div>
</template>

<style scoped>
.atom {
  touch-action: none;
  transition: box-shadow 0.15s ease;
  animation: atom-appear 0.18s ease-out;
}

.drag-ghost {
  transform: translate(-50%, -50%);
  opacity: 0.9;
}

@keyframes atom-appear {
  from {
    opacity: 0;
    transform: scale(0.7);
  }

  to {
    opacity: 1;
    transform: scale(1);
  }
}
</style>
