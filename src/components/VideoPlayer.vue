<template>
  <div
    ref="playerWrapper"
    :class="[
      isPseudoFullscreen
        ? 'fixed inset-0 z-[9999] bg-black flex flex-col justify-center items-center w-screen h-screen'
        : 'relative w-full aspect-video bg-black rounded-3xl overflow-hidden border border-white/10 shadow-2xl select-none'
    ]"
    @mousemove="showControlsTemporarily"
    @touchstart="showControlsTemporarily"
  >
    <!-- Верхняя плавающая панель (название + кнопки Telegram WebApp) -->
    <div
      :class="[
        'absolute top-3 left-3 right-3 z-30 flex items-center justify-between gap-2 transition-opacity duration-200',
        controlsVisible || !isPlaying || isIframe ? 'opacity-100' : 'opacity-0 pointer-events-none'
      ]"
    >
      <div class="px-3 py-1.5 rounded-xl bg-black/60 backdrop-blur-md border border-white/10 text-white text-xs font-medium truncate max-w-[65%]" v-if="title">
        {{ title }}<span v-if="isSeries" class="text-zinc-400"> · С{{ season }} Э{{ episode }}</span>
      </div>
      <div v-else></div>

      <div class="flex items-center gap-2">
        <!-- Псевдо-фуллскрин для Telegram WebApp -->
        <button
          type="button"
          @click.stop="togglePseudoFullscreen"
          class="p-2 rounded-xl bg-black/60 backdrop-blur-md border border-white/20 text-white hover:bg-white/20 transition-all shadow-lg"
          :title="isPseudoFullscreen ? 'Свернуть' : 'Развернуть на весь экран'"
        >
          <svg v-if="!isPseudoFullscreen" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 8V4m0 0h4M4 4l5 5m11-5h-4m4 0v4m0-4l-5 5M4 16v4m0 0h4m-4 0l5-5m11 5l-5-5m5 5v-4m0 4h-4" />
          </svg>
          <svg v-else class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>

        <!-- Открыть во внешнем браузере -->
        <button
          type="button"
          @click.stop="openInExternalBrowser"
          class="p-2 rounded-xl bg-black/60 backdrop-blur-md border border-white/20 text-white hover:bg-white/20 transition-all shadow-lg text-xs flex items-center gap-1"
          title="Открыть в браузере"
        >
          <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Спиннер загрузки / буферизации -->
    <div
      v-if="(isLoading || isBuffering) && !hasError"
      class="absolute inset-0 flex items-center justify-center bg-zinc-950/60 z-20 pointer-events-none"
    >
      <div class="w-9 h-9 border-2 border-rose-500 border-t-transparent rounded-full animate-spin"></div>
    </div>

    <!-- Сообщение об ошибке -->
    <div
      v-if="hasError"
      class="absolute inset-0 flex flex-col items-center justify-center gap-2 z-20 bg-zinc-950/90 text-zinc-400 text-xs px-4 text-center"
    >
      <span>Не удалось загрузить видеопоток</span>
      <button type="button" @click="setupVideo" class="mt-2 px-3 py-1.5 bg-white/10 hover:bg-white/20 text-white rounded-xl">
        Повторить попытку
      </button>
    </div>

    <!-- 1. Резервный Iframe (delivembd / kodik) -->
    <iframe
      v-if="resolvedUrl && isIframe"
      :key="'iframe_' + streamKey"
      :src="embedUrl"
      class="w-full h-full border-0 relative z-10"
      allow="autoplay *; fullscreen *; picture-in-picture *; encrypted-media *; gyroscope *; accelerometer *"
      allowfullscreen="true"
      webkitallowfullscreen="true"
      mozallowfullscreen="true"
      frameborder="0"
      @load="isLoading = false"
    ></iframe>

    <!-- 2. Кастомный HTML5 / HLS плеер (.mp4 / .m3u8 / VK) -->
    <template v-else-if="resolvedUrl">
      <video
        ref="videoEl"
        :key="'video_' + streamKey"
        class="w-full h-full object-contain relative z-10 bg-black"
        :poster="poster || undefined"
        playsinline
        webkit-playsinline
        preload="metadata"
        @click="togglePlay"
        @loadedmetadata="onLoadedMetadata"
        @canplay="isLoading = false; isBuffering = false"
        @loadeddata="isLoading = false"
        @timeupdate="onTimeUpdate"
        @play="isPlaying = true"
        @pause="isPlaying = false; controlsVisible = true"
        @ended="isPlaying = false; controlsVisible = true"
        @waiting="isBuffering = true"
        @playing="isBuffering = false; isLoading = false"
        @error="onError"
      ></video>

      <!-- Центральная кнопка Play при паузе -->
      <button
        v-if="!isPlaying && !isLoading && !isBuffering && !hasError"
        type="button"
        @click.stop="togglePlay"
        class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 z-20 w-14 h-14 rounded-full bg-rose-500/90 hover:bg-rose-500 text-white flex items-center justify-center shadow-2xl backdrop-blur-sm transition-transform active:scale-90"
        aria-label="Воспроизвести"
      >
        <svg class="w-6 h-6 ml-0.5" fill="currentColor" viewBox="0 0 24 24">
          <path d="M8 5v14l11-7z" />
        </svg>
      </button>

      <!-- Нижняя панель управления кастомного плеера -->
      <div
        :class="[
          'absolute left-0 right-0 bottom-0 z-20 px-3 pb-3 pt-8 bg-gradient-to-t from-black/90 via-black/60 to-transparent transition-opacity duration-200',
          controlsVisible || !isPlaying ? 'opacity-100' : 'opacity-0 pointer-events-none'
        ]"
        @click.stop
      >
        <!-- Полоса прогресса -->
        <div class="py-2 cursor-pointer group" @click="seekByClick">
          <div class="relative h-1.5 bg-white/20 rounded-full overflow-visible">
            <div
              class="absolute top-0 left-0 h-full bg-white/35 rounded-full"
              :style="{ width: bufferedPercent + '%' }"
            ></div>
            <div
              class="relative h-full bg-rose-500 rounded-full"
              :style="{ width: progressPercent + '%' }"
            >
              <span class="absolute -right-1.5 -top-1 w-3.5 h-3.5 rounded-full bg-white shadow"></span>
            </div>
          </div>
        </div>

        <!-- Кнопки управления -->
        <div class="flex items-center justify-between gap-2 mt-1">
          <div class="flex items-center gap-1.5">
            <button
              type="button"
              @click="togglePlay"
              class="px-2.5 py-1.5 rounded-xl bg-white/10 hover:bg-white/20 text-white text-xs font-semibold transition"
            >
              {{ isPlaying ? '❚❚' : '▶' }}
            </button>
            <button
              type="button"
              @click="skip(-10)"
              class="px-2 py-1.5 rounded-xl bg-white/10 hover:bg-white/20 text-white text-xs font-medium transition"
            >
              -10с
            </button>
            <button
              type="button"
              @click="skip(10)"
              class="px-2 py-1.5 rounded-xl bg-white/10 hover:bg-white/20 text-white text-xs font-medium transition"
            >
              +10с
            </button>
            <span class="text-[11px] text-zinc-300 tabular-nums ml-1">
              {{ formatTime(currentTime) }} / {{ formatTime(duration) }}
            </span>
          </div>

          <div class="flex items-center gap-1.5">
            <button
              type="button"
              @click="cycleSpeed"
              class="px-2 py-1.5 rounded-xl bg-white/10 hover:bg-white/20 text-white text-xs font-semibold transition"
            >
              {{ playbackRate }}x
            </button>
            <button
              type="button"
              @click="toggleMute"
              class="px-2 py-1.5 rounded-xl bg-white/10 hover:bg-white/20 text-white text-xs transition"
            >
              {{ isMuted ? '🔇' : '🔊' }}
            </button>
          </div>
        </div>
      </div>
    </template>

    <!-- Заглушка при отсутствии URL -->
    <div v-else class="absolute inset-0 flex items-center justify-center text-zinc-500 text-xs">
      Видео недоступно
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onBeforeUnmount, nextTick } from 'vue'
import Hls from 'hls.js'

const props = defineProps({
  videoUrl: { type: String, default: '' },
  src: { type: String, default: '' },
  poster: { type: String, default: '' },
  title: { type: String, default: '' },
  season: { type: Number, default: 1 },
  episode: { type: Number, default: 1 },
  translation: { type: String, default: '' },
  isSeries: { type: Boolean, default: false }
})

defineEmits(['close'])

const videoEl = ref(null)
const playerWrapper = ref(null)
const isLoading = ref(true)
const isBuffering = ref(false)
const hasError = ref(false)
const isPseudoFullscreen = ref(false)

const resolvedUrl = ref('')
const isIframe = ref(true)

const isPlaying = ref(false)
const isMuted = ref(false)
const currentTime = ref(0)
const duration = ref(0)
const bufferedPercent = ref(0)
const playbackRate = ref(1)
const controlsVisible = ref(true)

let hls = null
let hideTimer = null
let mediaRecoveries = 0

const rawUrl = computed(() => (props.videoUrl || props.src || '').trim())

const progressPercent = computed(() =>
  duration.value ? Math.min(100, (currentTime.value / duration.value) * 100) : 0
)

const streamKey = computed(() =>
  `${resolvedUrl.value}_s${props.season}_e${props.episode}_t${props.translation}`
)

const embedUrl = computed(() => {
  const target = resolvedUrl.value || rawUrl.value
  try {
    const u = new URL(target, location.href)
    if (props.isSeries) {
      u.searchParams.set('season', String(props.season))
      u.searchParams.set('episode', String(props.episode))
    }
    if (props.translation) u.searchParams.set('translation', props.translation)
    return u.toString()
  } catch {
    return target
  }
})

const safeDecode = (link) => {
  try {
    return decodeURIComponent(link)
  } catch {
    return link
  }
}

const isHlsUrl = (link) => {
  const decoded = safeDecode(link)
  return /\.m3u8(\?|$|&)/i.test(decoded) || /\.m3u8(\?|$|&)/i.test(link) || link.toLowerCase().includes('m3u8')
}

const isDirectExt = (link) => {
  const decoded = safeDecode(link)
  return /\.(mp4|m3u8|webm|mov)(\?|$|&)/i.test(decoded) || /\.(mp4|m3u8|webm|mov)(\?|$|&)/i.test(link)
}

const getApiBase = () =>
  (import.meta.env.VITE_API_URL || import.meta.env.VITE_API_BASE_URL || '').replace(/\/+$/, '')

const toAbsoluteUrl = (link) => {
  if (!link) return link
  const base = getApiBase()
  if (link.startsWith('/') && base) {
    return `${base}${link}`
  }
  return link
}

function triggerHaptic() {
  window.Telegram?.WebApp?.HapticFeedback?.impactOccurred?.('light')
}

function showControlsTemporarily() {
  controlsVisible.value = true
  clearTimeout(hideTimer)
  hideTimer = setTimeout(() => {
    if (isPlaying.value) controlsVisible.value = false
  }, 3000)
}

function togglePlay() {
  const video = videoEl.value
  if (!video) return
  triggerHaptic()
  if (video.paused) {
    video.play().catch(() => {})
  } else {
    video.pause()
  }
  showControlsTemporarily()
}

function skip(sec) {
  const video = videoEl.value
  if (!video) return
  triggerHaptic()
  video.currentTime = Math.max(0, Math.min(duration.value || video.duration || 0, video.currentTime + sec))
  showControlsTemporarily()
}

function seekByClick(e) {
  const video = videoEl.value
  if (!video || !duration.value) return
  const rect = e.currentTarget.getBoundingClientRect()
  const ratio = Math.max(0, Math.min(1, (e.clientX - rect.left) / rect.width))
  video.currentTime = ratio * duration.value
  currentTime.value = video.currentTime
}

function cycleSpeed() {
  const video = videoEl.value
  if (!video) return
  triggerHaptic()
  const rates = [1, 1.25, 1.5, 2]
  playbackRate.value = rates[(rates.indexOf(playbackRate.value) + 1) % rates.length]
  video.playbackRate = playbackRate.value
}

function toggleMute() {
  const video = videoEl.value
  if (!video) return
  video.muted = !video.muted
  isMuted.value = video.muted
}

function onLoadedMetadata() {
  if (videoEl.value) {
    duration.value = videoEl.value.duration || 0
  }
}

function onTimeUpdate() {
  const video = videoEl.value
  if (!video) return
  currentTime.value = video.currentTime
  if (video.buffered.length > 0 && duration.value > 0) {
    const end = video.buffered.end(video.buffered.length - 1)
    bufferedPercent.value = Math.min(100, (end / duration.value) * 100)
  }
}

function formatTime(sec) {
  if (!sec || isNaN(sec)) return '00:00'
  const h = Math.floor(sec / 3600)
  const m = Math.floor((sec % 3600) / 60)
  const s = Math.floor(sec % 60)
  const pad = (n) => String(n).padStart(2, '0')
  return h > 0 ? `${h}:${pad(m)}:${pad(s)}` : `${pad(m)}:${pad(s)}`
}

function togglePseudoFullscreen() {
  isPseudoFullscreen.value = !isPseudoFullscreen.value
  const tg = window.Telegram?.WebApp

  if (isPseudoFullscreen.value) {
    tg?.requestFullscreen?.()
    tg?.disableVerticalSwipes?.()
    try {
      screen?.orientation?.lock?.('landscape').catch(() => {})
    } catch (e) {}
  } else {
    try {
      screen?.orientation?.unlock?.()
    } catch (e) {}
  }
}

function openInExternalBrowser() {
  const targetUrl = embedUrl.value || rawUrl.value
  if (!targetUrl) return
  const tg = window.Telegram?.WebApp

  if (typeof tg?.openLink === 'function') {
    tg.openLink(targetUrl)
  } else {
    window.open(targetUrl, '_blank')
  }
}

function onError() {
  isLoading.value = false
  isBuffering.value = false
  hasError.value = true
}

function destroyHls() {
  if (hls) {
    hls.destroy()
    hls = null
  }
  mediaRecoveries = 0
}

async function setupVideo() {
  hasError.value = false
  isPlaying.value = false
  currentTime.value = 0
  duration.value = 0
  destroyHls()

  const source = rawUrl.value
  if (!source) {
    resolvedUrl.value = ''
    isLoading.value = false
    return
  }

  isLoading.value = true
  const lower = source.toLowerCase()

  if (isDirectExt(source)) {
    resolvedUrl.value = toAbsoluteUrl(source)
    isIframe.value = false
  } else if (lower.includes('delivembd') || lower.includes('kodik')) {
    resolvedUrl.value = source
    isIframe.value = true
    return
  } else {
    try {
      const res = await fetch(
        `${getApiBase()}/api/v1/movies/stream?url=${encodeURIComponent(source)}`
      )
      const data = await res.json()
      resolvedUrl.value = toAbsoluteUrl(data.stream_url || source)
      isIframe.value = data.type !== 'direct'
    } catch {
      resolvedUrl.value = toAbsoluteUrl(source)
      isIframe.value = !isDirectExt(source)
    }
  }

  if (isIframe.value) return

  await nextTick()
  const video = videoEl.value
  if (!video) return

  if (isHlsUrl(resolvedUrl.value)) {
    if (Hls.isSupported()) {
      hls = new Hls({
        enableWorker: true,
        xhrSetup: (xhr, url) => {
          const abs = toAbsoluteUrl(url)
          if (abs !== url) {
            xhr.open('GET', abs, true)
          }
        }
      })
      hls.loadSource(resolvedUrl.value)
      hls.attachMedia(video)
      hls.on(Hls.Events.ERROR, (_, data) => {
        console.error('HLS ERROR:', data.type, data.details, data)
        if (!data.fatal) return
        if (data.type === Hls.ErrorTypes.NETWORK_ERROR && hls) {
          hls.startLoad()
        } else if (data.type === Hls.ErrorTypes.MEDIA_ERROR && hls && mediaRecoveries < 2) {
          mediaRecoveries += 1
          hls.recoverMediaError()
        } else {
          onError()
        }
      })
    } else if (video.canPlayType('application/vnd.apple.mpegurl')) {
      video.src = resolvedUrl.value
      video.load()
    } else {
      onError()
    }
  } else {
    video.src = resolvedUrl.value
    video.load()
  }
}

watch(() => [rawUrl.value, props.season, props.episode, props.translation], setupVideo)

onMounted(() => {
  setupVideo()
  showControlsTemporarily()
  const tg = window.Telegram?.WebApp
  tg?.expand?.()
  tg?.disableVerticalSwipes?.()
})

onBeforeUnmount(() => {
  clearTimeout(hideTimer)
  destroyHls()
  if (isPseudoFullscreen.value) {
    try {
      screen?.orientation?.unlock?.()
    } catch (e) {}
  }
})
</script>