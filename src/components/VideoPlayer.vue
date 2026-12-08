<template>
  <div class="player-wrapper">
    <div
      ref="containerRef"
      class="custom-player"
      @mousemove="showControlsTemporarily"
      @touchstart="showControlsTemporarily"
    >
      <div v-if="isResolving" class="center-spinner">
        <div class="spinner"></div>
      </div>

      <div v-else-if="hasError" class="error-box">
        <span>Не удалось загрузить видеопоток</span>
        <button type="button" class="ctrl-btn" @click="resolveAndInit(false)">Повторить</button>
      </div>

      <!-- КАСТОМНЫЙ ПЛЕЕР -->
      <template v-else-if="streamType === 'direct' && resolvedUrl">
        <video
          ref="videoRef"
          :poster="poster"
          playsinline
          preload="metadata"
          class="video-surface"
          @click="togglePlay"
          @loadedmetadata="onLoadedMetadata"
          @timeupdate="onTimeUpdate"
          @play="isPlaying = true"
          @pause="isPlaying = false; controlsVisible = true"
          @ended="onVideoEnded"
          @waiting="isBuffering = true"
          @playing="isBuffering = false"
          @error="onMediaError"
        ></video>

        <div v-if="isBuffering" class="center-spinner">
          <div class="spinner"></div>
        </div>

        <button
          v-if="!isPlaying && !isBuffering"
          type="button"
          class="center-play-btn"
          @click="togglePlay"
          aria-label="Воспроизвести"
        >
          ▶
        </button>

        <div class="controls-overlay" :class="{ visible: controlsVisible || !isPlaying }">
          <div class="progress-bar-wrap" @click="seekByClick">
            <div class="progress-bg">
              <div class="progress-buffered" :style="{ width: bufferedPercent + '%' }"></div>
              <div class="progress-filled" :style="{ width: progressPercent + '%' }">
                <span class="progress-thumb"></span>
              </div>
            </div>
          </div>

          <div class="controls-row">
            <div class="controls-left">
              <button type="button" class="ctrl-btn" @click="togglePlay">{{ isPlaying ? '❚❚' : '▶' }}</button>
              <button type="button" class="ctrl-btn" @click="skip(-10)">↺ 10</button>
              <button type="button" class="ctrl-btn" @click="skip(10)">10 ↻</button>
              <span class="time-display">{{ formatTime(currentTime) }} / {{ formatTime(duration) }}</span>
            </div>

            <div class="controls-right">
              <button
                v-if="hasNextEpisode"
                type="button"
                class="ctrl-btn"
                @click="playNextEpisode"
                title="Следующая серия"
              >
                ⏭
              </button>
              <button type="button" class="ctrl-btn" @click="cycleSpeed">{{ playbackRate }}x</button>
              <button type="button" class="ctrl-btn" @click="toggleMute">{{ isMuted ? '🔇' : '🔊' }}</button>
              <button type="button" class="ctrl-btn" @click="toggleFullscreen">⛶</button>
            </div>
          </div>
        </div>
      </template>

      <!-- РЕЗЕРВНЫЙ IFRAME -->
      <iframe
        v-else-if="resolvedUrl"
        :src="resolvedUrl"
        frameborder="0"
        allowfullscreen
        allow="autoplay; fullscreen; encrypted-media"
        class="video-surface"
      ></iframe>
    </div>

    <!-- ПАНЕЛЬ ВЫБОРА ОЗВУЧКИ, СЕЗОНА И СЕРИИ -->
    <div v-if="showSelectorBar" class="selector-panel">
      <div v-if="translators.length > 0" class="selector-row">
        <span class="selector-label">Озвучка:</span>
        <div class="chips-scroll">
          <button
            v-for="tr in translators"
            :key="tr.id"
            type="button"
            class="chip-btn"
            :class="{ active: selectedTranslator === tr.id }"
            @click="selectTranslator(tr.id)"
          >
            {{ tr.name }}
          </button>
        </div>
      </div>

      <div v-if="isSeries && seasonKeys.length > 0" class="selector-row">
        <span class="selector-label">Сезон:</span>
        <div class="chips-scroll">
          <button
            v-for="s in seasonKeys"
            :key="s"
            type="button"
            class="chip-btn"
            :class="{ active: selectedSeason === Number(s) }"
            @click="selectSeason(Number(s))"
          >
            {{ s }} сезон
          </button>
        </div>
      </div>

      <div v-if="isSeries && currentEpisodes.length > 0" class="selector-row">
        <span class="selector-label">Серия:</span>
        <div class="chips-scroll">
          <button
            v-for="ep in currentEpisodes"
            :key="ep"
            type="button"
            class="chip-btn"
            :class="{ active: selectedEpisode === ep }"
            @click="selectEpisode(ep)"
          >
            {{ ep }} серия
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onBeforeUnmount, nextTick } from 'vue';
import Hls from 'hls.js';

const props = defineProps({
  src: { type: String, required: true },
  poster: { type: String, default: '' },
  apiBaseUrl: { type: String, default: '' },
});

const containerRef = ref(null);
const videoRef = ref(null);

const isResolving = ref(true);
const hasError = ref(false);
const resolvedUrl = ref('');
const streamType = ref('iframe');

const translators = ref([]);
const seasonsMap = ref({});
const isSeries = ref(false);
const selectedTranslator = ref('');
const selectedSeason = ref(1);
const selectedEpisode = ref(1);
const resumeAtTime = ref(0);

const isPlaying = ref(false);
const isBuffering = ref(false);
const isMuted = ref(false);
const currentTime = ref(0);
const duration = ref(0);
const bufferedPercent = ref(0);
const playbackRate = ref(1);
const controlsVisible = ref(true);

let hls = null;
let hideTimer = null;

const seasonKeys = computed(() => Object.keys(seasonsMap.value));
const currentEpisodes = computed(() => seasonsMap.value[String(selectedSeason.value)] || []);
const showSelectorBar = computed(
  () => translators.value.length > 1 || (isSeries.value && seasonKeys.value.length > 0)
);

const hasNextEpisode = computed(() => {
  if (!isSeries.value) return false;
  const eps = currentEpisodes.value;
  const idx = eps.indexOf(selectedEpisode.value);
  if (idx >= 0 && idx < eps.length - 1) return true;
  const sIdx = seasonKeys.value.indexOf(String(selectedSeason.value));
  return sIdx >= 0 && sIdx < seasonKeys.value.length - 1;
});

const progressPercent = computed(() =>
  duration.value ? Math.min(100, (currentTime.value / duration.value) * 100) : 0
);

const getApiBase = () => {
  const raw = (props.apiBaseUrl || import.meta.env.VITE_API_URL || '').trim().replace(/\/+$/, '');
  return raw.replace(/\/api\/v1$/i, '');
};

const toAbsoluteApiUrl = (url) => {
  if (!url) return url;
  const base = getApiBase();
  if (url.startsWith('/') && base) {
    return `${base}${url}`;
  }
  return url;
};

const isDirectFileUrl = (url) => {
  let target = url;
  try {
    target = decodeURIComponent(url);
  } catch {
    // оставляем исходный url при некорректном encoding
  }
  return /\.(m3u8|mp4|webm|mov)(\?|$|&)/i.test(target) || /\.(m3u8|mp4|webm|mov)(\?|$|&)/i.test(url);
};

const destroyHls = () => {
  if (hls) {
    hls.destroy();
    hls = null;
  }
};

const onMediaError = () => {
  isBuffering.value = false;
  hasError.value = true;
};

const loadRezkaMetadata = async (cleanSrc) => {
  translators.value = [];
  seasonsMap.value = {};
  isSeries.value = false;
  selectedTranslator.value = '';
  selectedSeason.value = 1;
  selectedEpisode.value = 1;

  const lower = cleanSrc.toLowerCase();
  if (
    !lower.startsWith('rezka://') &&
    !lower.includes('rezka') &&
    !lower.startsWith('zona://') &&
    !lower.includes('zona.plus')
  ) {
    return;
  }

  const base = getApiBase();
  try {
    const res = await fetch(`${base}/api/v1/movies/rezka-info?url=${encodeURIComponent(cleanSrc)}`);
    if (!res.ok) return;
    const meta = await res.json();
    isSeries.value = Boolean(meta.is_series);
    translators.value = Array.isArray(meta.translators) ? meta.translators : [];
    seasonsMap.value = meta.seasons || {};

    if (translators.value.length > 0) {
      selectedTranslator.value = translators.value[0].id;
    }
    const keys = Object.keys(seasonsMap.value);
    if (keys.length > 0) {
      selectedSeason.value = Number(keys[0]);
      const firstEps = seasonsMap.value[keys[0]] || [];
      if (firstEps.length > 0) selectedEpisode.value = firstEps[0];
    }
  } catch {
    // Игнорируем ошибку метаданных — основной поток всё равно загрузится
  }
};

const resolveAndInit = async (keepPosition = false) => {
  const cleanSrc = (props.src || '').trim();
  if (!cleanSrc) {
    isResolving.value = false;
    return;
  }

  if (keepPosition && videoRef.value) {
    resumeAtTime.value = videoRef.value.currentTime || 0;
  } else {
    resumeAtTime.value = 0;
  }

  isResolving.value = true;
  hasError.value = false;
  destroyHls();

  const lower = cleanSrc.toLowerCase();
  if (lower.includes('kodik')) {
    resolvedUrl.value = cleanSrc;
    streamType.value = 'iframe';
    isResolving.value = false;
    return;
  }

  const base = getApiBase();
  const params = new URLSearchParams({ url: cleanSrc });
  if (selectedTranslator.value) params.set('translator_id', selectedTranslator.value);
  if (isSeries.value) {
    params.set('season', String(selectedSeason.value));
    params.set('episode', String(selectedEpisode.value));
  }

  try {
    const res = await fetch(`${base}/api/v1/movies/stream?${params.toString()}`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const data = await res.json();
    resolvedUrl.value = toAbsoluteApiUrl(data.stream_url || cleanSrc);
    streamType.value = data.type === 'direct' ? 'direct' : 'iframe';
  } catch {
    resolvedUrl.value = toAbsoluteApiUrl(cleanSrc);
    streamType.value = isDirectFileUrl(cleanSrc) ? 'direct' : 'iframe';
  } finally {
    isResolving.value = false;
  }

  if (streamType.value === 'direct') {
    await nextTick();
    attachVideoSource();
  }
};

const attachVideoSource = () => {
  const video = videoRef.value;
  if (!video || !resolvedUrl.value) return;

  let decodedUrl = resolvedUrl.value;
  try {
    decodedUrl = decodeURIComponent(resolvedUrl.value);
  } catch {
    // оставляем исходный url при некорректном encoding
  }

  const isHlsStream =
    /\.m3u8(\?|$|&)/i.test(decodedUrl) || /\.m3u8(\?|$|&)/i.test(resolvedUrl.value);

  if (isHlsStream) {
    if (Hls.isSupported()) {
      hls = new Hls({
        enableWorker: true,
        xhrSetup: (xhr, url) => {
          const abs = toAbsoluteApiUrl(url);
          if (abs !== url) {
            xhr.open('GET', abs, true);
          }
        },
      });
      hls.loadSource(resolvedUrl.value);
      hls.attachMedia(video);
      hls.on(Hls.Events.ERROR, (_, data) => {
        if (data.fatal) {
          onMediaError();
        }
      });
    } else if (video.canPlayType('application/vnd.apple.mpegurl')) {
      video.src = resolvedUrl.value;
      video.load();
    } else {
      onMediaError();
    }
  } else {
    video.src = resolvedUrl.value;
    video.load();
  }
};

const triggerHaptic = () => window.Telegram?.WebApp?.HapticFeedback?.impactOccurred?.('light');

const selectTranslator = (trId) => {
  if (selectedTranslator.value === trId) return;
  triggerHaptic();
  selectedTranslator.value = trId;
  resolveAndInit(true);
};

const selectSeason = (seasonNum) => {
  if (selectedSeason.value === seasonNum) return;
  triggerHaptic();
  selectedSeason.value = seasonNum;
  const eps = seasonsMap.value[String(seasonNum)] || [1];
  selectedEpisode.value = eps[0] || 1;
  resolveAndInit(false);
};

const selectEpisode = (epNum) => {
  if (selectedEpisode.value === epNum) return;
  triggerHaptic();
  selectedEpisode.value = epNum;
  resolveAndInit(false);
};

const playNextEpisode = () => {
  const eps = currentEpisodes.value;
  const idx = eps.indexOf(selectedEpisode.value);
  if (idx >= 0 && idx < eps.length - 1) {
    selectEpisode(eps[idx + 1]);
    return;
  }
  const sIdx = seasonKeys.value.indexOf(String(selectedSeason.value));
  if (sIdx >= 0 && sIdx < seasonKeys.value.length - 1) {
    const nextSeason = Number(seasonKeys.value[sIdx + 1]);
    selectSeason(nextSeason);
  }
};

const initAll = async () => {
  currentTime.value = 0;
  duration.value = 0;
  bufferedPercent.value = 0;
  isPlaying.value = false;
  const cleanSrc = (props.src || '').trim();
  await loadRezkaMetadata(cleanSrc);
  await resolveAndInit(false);
};

onMounted(() => {
  initAll();
  showControlsTemporarily();
});

watch(() => props.src, initAll);

const onLoadedMetadata = () => {
  if (!videoRef.value) return;
  duration.value = videoRef.value.duration || 0;
  if (resumeAtTime.value > 0 && resumeAtTime.value < duration.value) {
    videoRef.value.currentTime = resumeAtTime.value;
    resumeAtTime.value = 0;
    videoRef.value.play().catch(() => {});
  }
};

const onVideoEnded = () => {
  isPlaying.value = false;
  controlsVisible.value = true;
  if (hasNextEpisode.value) {
    playNextEpisode();
  }
};

const togglePlay = () => {
  if (!videoRef.value) return;
  triggerHaptic();
  if (videoRef.value.paused) {
    videoRef.value.play().catch(onMediaError);
  } else {
    videoRef.value.pause();
  }
  showControlsTemporarily();
};

const skip = (sec) => {
  if (!videoRef.value) return;
  triggerHaptic();
  const maxTime = duration.value || videoRef.value.duration || 0;
  videoRef.value.currentTime = Math.max(0, Math.min(maxTime, videoRef.value.currentTime + sec));
  showControlsTemporarily();
};

const seekByClick = (e) => {
  if (!videoRef.value || !duration.value) return;
  const rect = e.currentTarget.getBoundingClientRect();
  const ratio = Math.max(0, Math.min(1, (e.clientX - rect.left) / rect.width));
  videoRef.value.currentTime = ratio * duration.value;
  currentTime.value = videoRef.value.currentTime;
};

const cycleSpeed = () => {
  if (!videoRef.value) return;
  triggerHaptic();
  const rates = [1, 1.25, 1.5, 2];
  playbackRate.value = rates[(rates.indexOf(playbackRate.value) + 1) % rates.length];
  videoRef.value.playbackRate = playbackRate.value;
};

const toggleMute = () => {
  if (!videoRef.value) return;
  videoRef.value.muted = !videoRef.value.muted;
  isMuted.value = videoRef.value.muted;
};

const toggleFullscreen = () => {
  const el = containerRef.value;
  if (!el) return;
  if (!document.fullscreenElement) {
    el.requestFullscreen?.().catch(() => videoRef.value?.webkitEnterFullscreen?.());
  } else {
    document.exitFullscreen?.();
  }
};

const showControlsTemporarily = () => {
  controlsVisible.value = true;
  clearTimeout(hideTimer);
  hideTimer = setTimeout(() => {
    if (isPlaying.value) controlsVisible.value = false;
  }, 3000);
};

const onTimeUpdate = () => {
  if (!videoRef.value) return;
  currentTime.value = videoRef.value.currentTime;
  if (videoRef.value.buffered.length > 0 && duration.value > 0) {
    const end = videoRef.value.buffered.end(videoRef.value.buffered.length - 1);
    bufferedPercent.value = Math.min(100, (end / duration.value) * 100);
  }
};

const formatTime = (sec) => {
  if (!sec || isNaN(sec)) return '00:00';
  const h = Math.floor(sec / 3600);
  const m = Math.floor((sec % 3600) / 60);
  const s = Math.floor(sec % 60);
  const pad = (n) => String(n).padStart(2, '0');
  return h > 0 ? `${h}:${pad(m)}:${pad(s)}` : `${pad(m)}:${pad(s)}`;
};

onBeforeUnmount(() => {
  clearTimeout(hideTimer);
  destroyHls();
});
</script>

<style scoped>
.player-wrapper {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.custom-player {
  position: relative;
  width: 100%;
  aspect-ratio: 16 / 9;
  background: #070709;
  border-radius: 14px;
  overflow: hidden;
  user-select: none;
}
.video-surface { width: 100%; height: 100%; display: block; object-fit: contain; background: #000; }
.error-box {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  color: #d4d4d8;
  font-size: 13px;
  padding: 16px;
  text-align: center;
}
.center-play-btn {
  position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
  width: 60px; height: 60px; border-radius: 50%; border: none;
  background: rgba(229, 9, 20, 0.92); color: #fff; font-size: 22px; padding-left: 4px;
  cursor: pointer; box-shadow: 0 8px 24px rgba(0, 0, 0, 0.55);
}
.center-spinner { position: absolute; inset: 0; display: flex; align-items: center; justify-content: center; pointer-events: none; }
.spinner { width: 38px; height: 38px; border: 3px solid rgba(255, 255, 255, 0.25); border-top-color: #e50914; border-radius: 50%; animation: spin 0.8s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }
.controls-overlay {
  position: absolute; left: 0; right: 0; bottom: 0; padding: 24px 12px 10px;
  background: linear-gradient(transparent, rgba(0, 0, 0, 0.88));
  opacity: 0; transition: opacity 0.22s ease; pointer-events: none;
}
.controls-overlay.visible { opacity: 1; pointer-events: auto; }
.progress-bar-wrap { padding: 8px 0; cursor: pointer; }
.progress-bg { position: relative; height: 4px; background: rgba(255, 255, 255, 0.22); border-radius: 4px; }
.progress-buffered { position: absolute; top: 0; left: 0; height: 100%; background: rgba(255, 255, 255, 0.35); border-radius: 4px; }
.progress-filled { position: relative; height: 100%; background: #e50914; border-radius: 4px; }
.progress-thumb { position: absolute; right: -6px; top: -4px; width: 12px; height: 12px; border-radius: 50%; background: #fff; }
.controls-row { display: flex; align-items: center; justify-content: space-between; margin-top: 4px; }
.controls-left, .controls-right { display: flex; align-items: center; gap: 8px; }
.ctrl-btn { background: rgba(255, 255, 255, 0.1); border: none; color: #fff; border-radius: 8px; padding: 5px 9px; font-size: 12px; font-weight: 600; cursor: pointer; }
.time-display { color: rgba(255, 255, 255, 0.85); font-size: 11px; font-variant-numeric: tabular-nums; }

.selector-panel {
  display: flex;
  flex-direction: column;
  gap: 8px;
  background: #121216;
  border: 1px solid rgba(255, 255, 255, 0.07);
  border-radius: 12px;
  padding: 10px 12px;
}
.selector-row {
  display: flex;
  align-items: center;
  gap: 8px;
}
.selector-label {
  color: #8e8e98;
  font-size: 12px;
  font-weight: 500;
  white-space: nowrap;
}
.chips-scroll {
  display: flex;
  align-items: center;
  gap: 6px;
  overflow-x: auto;
  scrollbar-width: none;
}
.chips-scroll::-webkit-scrollbar {
  display: none;
}
.chip-btn {
  background: rgba(255, 255, 255, 0.07);
  border: 1px solid transparent;
  color: #d4d4d8;
  border-radius: 8px;
  padding: 5px 10px;
  font-size: 12px;
  font-weight: 500;
  white-space: nowrap;
  cursor: pointer;
  transition: all 0.15s ease;
}
.chip-btn.active {
  background: rgba(229, 9, 20, 0.18);
  border-color: #e50914;
  color: #fff;
  font-weight: 600;
}
</style>