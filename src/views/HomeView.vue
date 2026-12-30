<template>
  <div class="min-h-screen bg-slate-900 p-3 pb-16 sm:px-5 sm:pt-5">
    <main class="mx-auto max-w-6xl">
      <section aria-label="Configuración de pantalla">
        <header class="mb-4 flex items-start gap-3">
          <Logo class="logo h-auto w-18 shrink-0" aria-hidden="true" />
          <div>
            <h1 class="text-xl font-bold leading-tight text-white">
              Pantallas de estaciones de tren
            </h1>
            <p class="mt-1 text-sm leading-snug text-slate-400">
              Configura una pantalla y abre el enlace oficial de ADIF
            </p>
          </div>
        </header>

        <div class="grid items-start gap-5 lg:grid-cols-[3fr_2fr]">
          <div class="min-w-0 rounded-xl border border-slate-700 bg-slate-800 p-4">
            <nav class="mb-4 flex flex-wrap gap-2 text-sm text-white" aria-label="Pantallas">
              <button
                v-for="(cell, i) in cells"
                :key="cell.id"
                type="button"
                :aria-pressed="active === i"
                @click="active = i"
                class="cursor-pointer rounded-md bg-slate-700 px-3 py-2 aria-pressed:bg-light-green aria-pressed:text-dark-blue"
              >
                Pantalla {{ letter(i) }}
              </button>
              <button
                v-if="cells.length < maxCells"
                type="button"
                class="cursor-pointer px-2 py-2 text-light-green hover:underline"
                @click="duplicate"
              >
                + Duplicar
              </button>
              <button
                v-if="cells.length > 1"
                type="button"
                class="cursor-pointer px-2 py-2 text-orange-300 hover:underline"
                @click="removeActive"
              >
                Eliminar {{ letter(active) }}
              </button>
            </nav>
            <div :key="current.id">
              <StationFinder
                class="mb-4"
                v-model="formData.estacion"
                @station-selected="handleStationSelected"
                @station-cleared="handleStationCleared"
              />

              <StationInfo
                class="mb-4"
                :selected-station="selectedStation"
                :adif-data="adifData"
                :adif-status="adifStatus"
              />

              <StationForm
                :form-data="formData"
                :selected-station="selectedStation"
                :adif-data="adifData"
                @form-change="formData = $event"
              />
            </div>
          </div>
          <aside class="min-w-0 space-y-3 lg:sticky lg:top-5">
            <UrlSharing :url="generatedUrl" :disabled="!selectedStation" />
            <p class="hidden text-sm text-slate-300 lg:block">
              Cada pantalla se abre por separado en info.adif.es.
            </p>
          </aside>
        </div>
        <footer class="mt-4 space-y-4 px-3 pb-6 text-center text-slate-400">
          <p class="mx-auto max-w-[34ch] text-xs leading-relaxed">
            Proyecto educativo sin afiliación con ADIF. La marca y los datos pertenecen a ADIF.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-x-3 gap-y-2 text-sm">
            <div class="flex items-center justify-center gap-2">
              <MonitorIcon class="shrink-0" aria-hidden="true" />
              <span>por</span>
              <a
                href="https://x.com/mariomnts"
                target="_blank"
                class="hover:text-white transition-colors"
                rel="noopener noreferrer"
                >Mario Montes</a
              >
              <span>editado por</span>
              <a href="https://github.com/LumitoLuma" target="_blank" rel="noopener noreferrer"
                class="hover:text-white">Lumito</a>
            </div>
            <span aria-hidden="true">•</span>
            <div class="flex items-center">
              <a
                href="https://github.com/LumitoLuma/pantallas-estaciones"
                target="_blank"
                class="hover:text-white transition-colors"
                >Código en GitHub</a
              >
            </div>
          </div>
          <FeedbackLink />
        </footer>
      </section>
    </main>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import { maxCells, letter, readMulti } from '../utils/multiview'
import { subscribe } from '../utils/stationHub'
import { normalizeBoardData } from '../utils/normalizeTrain'
import FeedbackLink from '../components/FeedbackLink.vue'
import Logo from '../components/icons/Logo.vue'
import MonitorIcon from '../components/icons/MonitorIcon.vue'
import StationFinder from '../components/StationFinder.vue'
import StationInfo from '../components/StationInfo.vue'
import StationForm from '../components/StationForm.vue'
import UrlSharing from '../components/UrlSharing.vue'
import {
  generateUrl,
  parseUrlParamsToFormData,
} from '../utils/format'
import { Stations } from '../constants'

// Form data
const initialForm = {
  interfaz: 'departures',
  stationCode: '',
  traffic: [],
  languages: [],
  showHeader: true,
  showAccess: true,
  showPlatform: true,
  showProduct: true,
  showNumber: true,
  countdown: true,
  showStops: true,
  showAllTrains: false,
  alphabeticalStations: [],
  alphabeticalStationNames: '',
  alphabeticalNetwork: '',
  alphabeticalStartStation: '',
  alphabeticalPage: 1,
  platformFilter: [], // Default none
  productFilter: [], // Changed from productFilter
  companyFilter: [], // Changed from companyFilter
  subtitle: 'station-name',
  subtitleParam: '',
  platformLocations: [],
  platformLocationRight: [],
  platformLocationLeft: [],
  platformLocationForwardLeft: [],
  platformLocationForwardRight: [],
  displayNumber: '',
  platformMode: 'platform',
  platformTrigger: 'next',
  showComposition: true,
  showObservation: true,
  platformArrangement: 'ascending',
  showPlatformSign: true,
  showPlatformPreview: true,
  showAlerts: true,
  showClosedCheckIn: true,
  showAlightingOnly: true,
  sectorizationMode: 'first_and_last',
  fontSize: 0,
  customFilter: [], // Línea de cercanías filter
  stopFilter: [], // Estaciones con parada filter
}

let nextId = 0
function makeCell(form) {
  const station = Stations.find((s) => s.code === form.stationCode)
  return {
    id: nextId++,
    form: { ...initialForm, ...form, estacion: station?.name || '' },
    station,
  }
}

const active = ref(0)
const cells = ref([makeCell(initialForm)])
const current = computed(() => cells.value[active.value])
function field(key) {
  return computed({
    get: () => current.value[key],
    set: (value) => {
      current.value[key] = value
    },
  })
}
const formData = field('form')
const selectedStation = field('station')

function duplicate() {
  const copy = makeCell(JSON.parse(JSON.stringify(formData.value)))
  cells.value.splice(active.value + 1, 0, copy)
  active.value++
}

function removeActive() {
  cells.value.splice(active.value, 1)
  active.value = Math.min(active.value, cells.value.length - 1)
}

function loadQuery() {
  const params = new URLSearchParams(window.location.search)
  const shared = readMulti(params)
  if (shared) {
    cells.value = shared.forms.map(makeCell)
    return
  }
  if (!params.has('station')) return
  const station = Stations.find((item) => item.code === params.get('station'))
  if (!station) return
  formData.value = {
    ...formData.value,
    ...parseUrlParamsToFormData(params),
    estacion: station.name,
  }
  selectedStation.value = station
}
loadQuery()

// Station handlers
const handleStationSelected = (station) => {
  selectedStation.value = station
  formData.value.stationCode = station.code
}

const handleStationCleared = () => {
  selectedStation.value = null
  formData.value.stationCode = ''
}

const generatedUrl = computed(() => generateUrl(formData.value, selectedStation.value))

// Only the active editor needs live data for its station details and filters.
const adifData = ref(null)
const adifStatus = ref(null)
watch(
  () => formData.value.stationCode,
  (code, _, onCleanup) => {
    adifData.value = null
    adifStatus.value = null
    if (!code) return

    const timeout = setTimeout(() => {
      if (!adifStatus.value) adifStatus.value = 'no-data'
    }, 8000)
    const unsubscribe = subscribe(
      code,
      (raw) => {
        adifData.value = normalizeBoardData(JSON.parse(raw))
        adifStatus.value = 'connected'
        clearTimeout(timeout)
      },
      (status) => { adifStatus.value = status },
    )
    onCleanup(() => {
      clearTimeout(timeout)
      unsubscribe?.()
    })
  },
  { immediate: true },
)
</script>

<style scoped>
.logo {
  stroke: var(--color-light-green);
  color: var(--color-light-green);
  fill: none;
}
</style>
