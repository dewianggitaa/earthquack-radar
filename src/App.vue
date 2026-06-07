<template>
  <div class="dashboard" data-theme="light">
    <!-- Global JS Error Banner for debugging -->
    <div v-if="jsError" style="position: fixed; top: 0; left: 0; right: 0; background: #ef4444; color: #fff; padding: 12px 20px; z-index: 10000; font-size: 13px; font-family: monospace; display: flex; align-items: center; justify-content: space-between; box-shadow: 0 4px 12px rgba(0,0,0,0.25);">
      <div><strong>JavaScript Error:</strong> {{ jsError }}</div>
      <button @click="jsError = ''" style="background: none; border: none; color: #fff; cursor: pointer; font-weight: bold; font-size: 14px; padding: 4px;">✕</button>
    </div>

    <!-- ═══ HEADER ═══ -->
    <header class="dashboard-header">
      <div style="display: flex; align-items: center; gap: 12px;">
        <div style="width: 32px; height: 32px; border-radius: 8px; background: linear-gradient(135deg, #ef4444, #991b1b); display: flex; align-items: center; justify-content: center;">
          <Globe :size="16" color="#fff" />
        </div>
        <div>
          <h1 style="margin: 0; font-size: 15px; font-weight: 700; color: var(--color-text); letter-spacing: -0.3px;">Earthquake Radar</h1>
          <p style="margin: 0; font-size: 10px; color: var(--color-text-muted);">Seismic Activity Monitor — USGS Live Feed</p>
        </div>
      </div>
      
      <div style="display: flex; align-items: center; gap: 16px;">
        <div style="display: flex; align-items: center; gap: 6px; font-size: 11px;">
          <div class="live-dot"></div>
          <span style="color: #22c55e; font-weight: 600;">LIVE</span>
        </div>
        <div style="font-size: 11px; color: var(--color-text-muted);">{{ lastUpdated }}</div>
      </div>
    </header>

    <!-- ═══ SIDEBAR ═══ -->
    <aside class="dashboard-sidebar">
      <!-- Search & Filter Row -->
      <div class="search-box">
        <div class="search-wrapper">
          <Search class="search-icon" :size="14" />
          <input v-model="searchQuery" class="search-input" type="text" placeholder="Cari lokasi, negara, daerah..." />
        </div>
        
        <button
          ref="filterToggleBtnRef"
          class="filter-toggle-btn"
          :class="{ active: showFilters }"
          @click="showFilters = !showFilters"
          title="Filter Gempa"
        >
          <SlidersHorizontal :size="15" />
        </button>

        <!-- Floating Popover Filter Menu -->
        <div v-if="showFilters" ref="filterPopoverRef" class="filter-popover">
          <div class="popover-header">
            <h3 class="popover-title">Filter &amp; Sortir</h3>
            <button class="popover-close" @click="showFilters = false">
              <X :size="14" />
            </button>
          </div>
          
          <div>
            <label class="filter-label">Minimum Magnitudo: {{ minMagFilter.toFixed(1) }}</label>
            <input type="range" class="mag-slider" min="0" max="8" step="0.5" v-model.number="minMagFilter" />
          </div>
          
          <div>
            <label class="filter-label">Rentang Waktu</label>
            <div class="filter-chips">
              <button v-for="t in timeOptions" :key="t.value" class="chip" :class="{ active: timeFilter === t.value }" @click="timeFilter = t.value">{{ t.label }}</button>
            </div>
          </div>
          
          <div>
            <label class="filter-label">
              Kedalaman
              <span class="info-tip">
                <span class="tip-icon"><Info :size="8" /></span>
                <span class="tip-content">Dangkal (0–70 km) cenderung lebih merusak, Menengah (70–300 km), Dalam (&gt;300 km) umumnya kurang terasa di permukaan.</span>
              </span>
            </label>
            <div class="filter-chips">
              <button v-for="d in depthOptions" :key="d.value" class="chip" :class="{ active: depthFilter === d.value }" @click="depthFilter = d.value">{{ d.label }}</button>
            </div>
          </div>
          
          <button class="chip" style="align-self: flex-start; color: #ef4444; border-color: rgba(239,68,68,0.2); margin-top: 4px;" @click="resetFilters">
            <X :size="10" style="margin-right: 4px;" /> Reset Filter
          </button>
        </div>
      </div>

      <!-- Collapsible Stats -->
      <div class="stats-header" @click="showStats = !showStats">
        <h3>Statistik Ringkasan</h3>
        <ChevronDown :size="14" style="color: var(--color-text-muted); transition: transform 0.2s;" :style="{ transform: showStats ? 'rotate(180deg)' : '' }" />
      </div>
      
      <div v-if="showStats" class="stats-grid">
        <div class="stat-card">
          <div class="label">
            Total Gempa
            <span class="info-tip">
              <span class="tip-icon"><Info :size="8" /></span>
              <span class="tip-content">Jumlah seluruh kejadian gempa bumi yang tercatat oleh <strong>USGS</strong> dalam 24 jam terakhir secara global.</span>
            </span>
          </div>
          <div class="value">{{ totalQuakes }}</div>
        </div>
        <div class="stat-card">
          <div class="label">
            Terkuat
            <span class="info-tip">
              <span class="tip-icon"><Info :size="8" /></span>
              <span class="tip-content"><strong>Magnitudo (SR)</strong> tertinggi yang tercatat. Skala Richter mengukur energi gempa: &lt;2.5 tidak terasa, 2.5–5.4 terasa ringan, 5.5–6.0 kerusakan ringan, 6.1–6.9 berpotensi merusak, 7.0+ gempa besar.</span>
            </span>
          </div>
          <div class="value" style="color: #ef4444;">{{ maxMag.toFixed(1) }}</div>
        </div>
        <div class="stat-card">
          <div class="label">
            Rata-rata Mag
            <span class="info-tip">
              <span class="tip-icon"><Info :size="8" /></span>
              <span class="tip-content">Rata-rata magnitudo dari seluruh gempa yang terjadi.</span>
            </span>
          </div>
          <div class="value" style="color: #fb923c;">{{ avgMag.toFixed(1) }}</div>
        </div>
        <div class="stat-card">
          <div class="label">
            Signifikan
            <span class="info-tip">
              <span class="tip-icon"><Info :size="8" /></span>
              <span class="tip-content">Gempa dengan magnitudo <strong>&ge; 4.5</strong> dianggap signifikan karena berpotensi menyebabkan kerusakan.</span>
            </span>
          </div>
          <div class="value" style="color: #eab308;">{{ significantCount }}</div>
        </div>
      </div>

      <!-- Result Count -->
      <div class="filter-result-count">
        Menampilkan <strong style="color: var(--color-text);">{{ filteredQuakes.length }}</strong> dari {{ totalQuakes }} gempa
      </div>

      <!-- Quake List Header -->
      <div class="quake-list-header">
        <h2>Gempa Terbaru</h2>
        <span style="font-size: 10px; color: var(--color-text-muted);">24 jam terakhir</span>
      </div>

      <!-- Quake List -->
      <div class="quake-list">
        <div v-if="loading" class="empty-state">
          <div class="spinner" style="margin: 0 auto 12px;"></div>
          Memuat data gempa...
        </div>
        <div v-else-if="!filteredQuakes.length" class="empty-state">
          <div class="empty-icon"><SearchX :size="32" color="var(--color-text-muted)" /></div>
          Tidak ada gempa yang cocok dengan filter.
        </div>
        <div
          v-for="quake in filteredQuakes"
          :key="quake.id"
          class="quake-item"
          :class="{ active: selectedQuake?.id === quake.id }"
          @click="selectQuake(quake)"
        >
          <div class="mag-badge" :class="getMagClass(quake.mag)">
            {{ quake.mag?.toFixed(1) }}
          </div>
          <div class="quake-info">
            <div class="place">{{ quake.place || 'Unknown Location' }}</div>
            <div class="meta">
              <span><ArrowDownFromLine :size="10" style="vertical-align: middle;" /> {{ quake.depth?.toFixed(0) }} km</span>
              <span><Clock :size="10" style="vertical-align: middle;" /> {{ timeAgo(quake.time) }}</span>
              <span v-if="quake.tsunami" style="color: #38bdf8;"><Waves :size="10" /></span>
            </div>
          </div>
        </div>
      </div>
    </aside>

    <!-- ═══ MAP ═══ -->
    <section class="dashboard-map">
      <div v-show="mapLoading" class="loading-overlay">
        <div class="spinner"></div>
        <span style="font-size: 13px; color: var(--color-text-muted);">Memuat peta...</span>
      </div>

      <!-- Floating Status & System Diagnostics Panel -->
      <div class="system-status-container">
        <button class="status-pill-btn" @click="showStatusPanel = !showStatusPanel" :class="'status-' + (systemLogs.some(l => l.type === 'error') ? 'error' : mapMode === 'raster' ? 'warning' : 'ok')">
          <span class="status-dot"></span>
          <span class="status-text">Status: {{ mapMode === 'vector' ? 'Vektor (HD)' : 'Raster (Safe)' }}</span>
          <ChevronDown :size="10" style="margin-left: 4px; transition: transform 0.2s;" :style="{ transform: showStatusPanel ? 'rotate(180deg)' : '' }" />
        </button>

        <div v-show="showStatusPanel" class="status-dropdown-panel">
          <div class="dropdown-header">
            <div style="display: flex; align-items: center; gap: 6px;">
              <Terminal :size="13" style="color: var(--color-text-muted);" />
              <h4 style="margin: 0; font-size: 11px; font-weight: 700; color: var(--color-text);">Diagnosa Sistem</h4>
            </div>
            <button class="panel-close-btn" @click="showStatusPanel = false">
              <X :size="10" />
            </button>
          </div>

          <!-- Map Mode Switcher -->
          <div class="mode-switcher-section">
            <span style="font-size: 10px; font-weight: 600; color: var(--color-text-muted);">Mode Tampilan Peta:</span>
            <div class="mode-buttons">
              <button class="mode-btn" :class="{ active: mapMode === 'vector' }" @click="switchMapMode('vector')">Vektor (HD)</button>
              <button class="mode-btn" :class="{ active: mapMode === 'raster' }" @click="switchMapMode('raster')">Raster (Kompatibel)</button>
            </div>
          </div>

          <!-- Logs List -->
          <div class="logs-list-container">
            <div v-for="(log, idx) in systemLogs" :key="idx" class="log-entry" :class="'log-' + log.type">
              <span class="log-time">[{{ log.time }}]</span>
              <span class="log-msg">{{ log.message }}</span>
            </div>
            <div v-if="!systemLogs.length" style="padding: 12px; text-align: center; font-size: 10px; color: var(--color-text-muted);">
              Belum ada log tercatat.
            </div>
          </div>

          <!-- Refresh Control -->
          <div class="dropdown-footer">
            <button class="footer-action-btn" @click="fetchEarthquakes">
              <RefreshCw :size="8" style="margin-right: 4px;" /> Segarkan Data
            </button>
            <span style="font-size: 9px; color: var(--color-text-muted);">MapLibre GL v5.24.0</span>
          </div>
        </div>
      </div>

      <div id="map"></div>
    </section>

    <!-- ═══ SLIDE-IN DETAIL PANEL ═══ -->
    <template v-if="selectedQuake">
      <div class="slide-backdrop" @click="selectedQuake = null"></div>
      <div class="slide-panel">
        <!-- Header -->
        <div class="slide-header">
          <div style="display: flex; align-items: center; gap: 14px;">
            <div class="mag-badge" :class="getMagClass(selectedQuake.mag)" style="width: 56px; height: 56px; font-size: 20px; border-radius: 14px;">
              {{ selectedQuake.mag?.toFixed(1) }}
            </div>
            <div>
              <div style="font-size: 10px; color: var(--color-text-muted); text-transform: uppercase; letter-spacing: 0.6px; margin-bottom: 2px;">Magnitudo</div>
              <div style="font-size: 24px; font-weight: 800; color: var(--color-text); letter-spacing: -0.5px;">{{ selectedQuake.mag?.toFixed(1) }} <span style="font-size: 14px; font-weight: 500; color: var(--color-text-muted);">SR</span></div>
              <div v-if="selectedQuake.alert" class="alert-badge" :class="'alert-' + selectedQuake.alert" style="margin-top: 6px;">
                PAGER: {{ selectedQuake.alert }}
              </div>
            </div>
          </div>
          <button class="slide-close" @click="selectedQuake = null"><X :size="16" /></button>
        </div>

        <!-- Body -->
        <div class="slide-body">
          <!-- Lokasi -->
          <div class="detail-section">
            <div class="detail-section-title"><MapPin :size="12" style="vertical-align: middle; margin-right: 6px;" />Lokasi</div>
            <div class="detail-row">
              <span class="dr-label">Tempat</span>
              <span class="dr-value">{{ selectedQuake.place || 'Tidak diketahui' }}</span>
            </div>
            <div class="detail-row">
              <span class="dr-label">Koordinat</span>
              <span class="dr-value">{{ selectedQuake.lat?.toFixed(4) }}, {{ selectedQuake.lng?.toFixed(4) }}</span>
            </div>
          </div>

          <!-- Kedalaman -->
          <div class="detail-section">
            <div class="detail-section-title">
              <ArrowDownFromLine :size="12" style="vertical-align: middle; margin-right: 6px;" />Kedalaman
              <span class="info-tip align-right" style="margin-left: 4px;">
                <span class="tip-icon"><Info :size="8" /></span>
                <span class="tip-content">Jarak vertikal dari permukaan bumi ke pusat gempa (hiposenter). Gempa dangkal (&lt;70 km) paling merusak karena energinya dekat permukaan.</span>
              </span>
            </div>
            <div class="detail-row">
              <span class="dr-label">Kedalaman</span>
              <span class="dr-value">{{ selectedQuake.depth?.toFixed(1) }} km</span>
            </div>
            <div class="detail-row">
              <span class="dr-label">Kategori</span>
              <span class="dr-value" :style="{ color: depthColor(selectedQuake.depth) }">{{ depthLabel(selectedQuake.depth) }}</span>
            </div>
            <div class="depth-bar-container">
              <div class="depth-bar" :style="{ width: depthPercent(selectedQuake.depth) + '%', background: depthColor(selectedQuake.depth) }"></div>
            </div>
            <div style="display: flex; justify-content: space-between; font-size: 9px; color: var(--color-text-muted); margin-top: 4px;">
              <span>0 km</span>
              <span>70 km</span>
              <span>300 km</span>
              <span>700 km</span>
            </div>
          </div>

          <!-- Waktu -->
          <div class="detail-section">
            <div class="detail-section-title"><Clock :size="12" style="vertical-align: middle; margin-right: 6px;" />Waktu</div>
            <div class="detail-row">
              <span class="dr-label">Waktu Kejadian</span>
              <span class="dr-value">{{ formatTime(selectedQuake.time) }}</span>
            </div>
            <div class="detail-row">
              <span class="dr-label">Relatif</span>
              <span class="dr-value">{{ timeAgo(selectedQuake.time) }}</span>
            </div>
          </div>

          <!-- Intensitas & Dampak -->
          <div class="detail-section">
            <div class="detail-section-title">
              <Activity :size="12" style="vertical-align: middle; margin-right: 6px;" />Intensitas &amp; Dampak
              <span class="info-tip align-right" style="margin-left: 4px;">
                <span class="tip-icon"><Info :size="8" /></span>
                <span class="tip-content"><strong>MMI</strong> (Modified Mercalli Intensity) mengukur intensitas guncangan (I–XII). <strong>DYFI</strong> (Did You Feel It?) adalah jumlah laporan masyarakat yang merasakan gempa. Data ini hanya tersedia untuk gempa signifikan.</span>
              </span>
            </div>
            <div class="detail-row">
              <span class="dr-label">MMI (Intensitas Guncangan)</span>
              <span class="dr-value">{{ selectedQuake.mmi ? romanNumeral(selectedQuake.mmi) + ' (' + selectedQuake.mmi.toFixed(1) + ')' : 'Belum tersedia' }}</span>
            </div>
            <div class="detail-row">
              <span class="dr-label">Laporan Dirasakan (DYFI)</span>
              <span class="dr-value">{{ selectedQuake.felt ? selectedQuake.felt + ' orang' : 'Belum ada laporan' }}</span>
            </div>
            <div class="detail-row">
              <span class="dr-label">
                Status Tsunami
                <span class="info-tip align-right" style="margin-left: 4px;">
                  <span class="tip-icon"><Info :size="8" /></span>
                  <span class="tip-content"><strong>Tsunami</strong> adalah gelombang laut besar yang dapat dipicu oleh gempa bawah laut. USGS menandai event jika ada potensi tsunami.</span>
                </span>
              </span>
              <span class="dr-value" :style="{ color: selectedQuake.tsunami ? '#38bdf8' : 'var(--color-text-muted)' }">
                <template v-if="selectedQuake.tsunami"><Waves :size="12" style="vertical-align: middle; margin-right: 4px;" />Potensi Tsunami</template>
                <template v-else>Tidak ada</template>
              </span>
            </div>
            <div class="detail-row">
              <span class="dr-label">
                PAGER Alert
                <span class="info-tip align-right" style="margin-left: 4px;">
                  <span class="tip-icon"><Info :size="8" /></span>
                  <span class="tip-content"><strong>PAGER</strong> memperkirakan dampak gempa. Green = minim, Yellow = sedang, Orange = signifikan, Red = berat.</span>
                </span>
              </span>
              <span class="dr-value">
                <span v-if="selectedQuake.alert" class="alert-badge" :class="'alert-' + selectedQuake.alert">{{ selectedQuake.alert }}</span>
                <span v-else class="alert-badge alert-none">Belum tersedia</span>
              </span>
            </div>
          </div>

          <!-- Buffer Analisis -->
          <div class="detail-section">
            <div class="detail-section-title">
              <Crosshair :size="12" style="vertical-align: middle; margin-right: 6px;" />Analisis Spasial
              <span class="info-tip align-right" style="margin-left: 4px;">
                <span class="tip-icon"><Info :size="8" /></span>
                <span class="tip-content"><strong>Buffer Spasial</strong> adalah area lingkaran estimasi yang menggambarkan jangkauan dampak gempa berdasarkan magnitudo. Dihitung menggunakan <strong>Turf.js</strong>.</span>
              </span>
            </div>
            <div class="detail-row" style="background: rgba(239,68,68,0.06); border: 1px solid rgba(239,68,68,0.12);">
              <span class="dr-label" style="color: #ef4444;">Radius Estimasi Dampak</span>
              <span class="dr-value" style="color: #ef4444; font-weight: 600;">~{{ getBufferRadius(selectedQuake.mag).toFixed(0) }} km</span>
            </div>
          </div>

          <!-- Link USGS -->
          <a v-if="selectedQuake.url" :href="selectedQuake.url" target="_blank" rel="noopener" class="usgs-link">
            <ExternalLink :size="14" /> Lihat detail di USGS.gov
          </a>
        </div>
      </div>
    </template>
  </div>
</template>

<script setup>
import { onMounted, onUnmounted, ref, computed, nextTick } from 'vue';
import maplibregl from 'maplibre-gl';
import * as turf from '@turf/turf';
import 'maplibre-gl/dist/maplibre-gl.css';
import {
  Globe, Search, SearchX, Info, SlidersHorizontal, ChevronDown,
  X, MapPin, ArrowDownFromLine, Clock, Waves, Activity, Crosshair,
  ExternalLink, Terminal, RefreshCw
} from '@lucide/vue';

// ── State ──
const jsError = ref('');

// ── Diagnostics & Self-Healing State ──
const systemLogs = ref([]);
const mapMode = ref('vector'); // 'vector' or 'raster'
const showStatusPanel = ref(false);
let styleLoadTimeout = null;

function logSystem(message, type = 'info') {
  const time = new Date().toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
  systemLogs.value.unshift({ time, message, type });
  if (systemLogs.value.length > 25) {
    systemLogs.value.pop();
  }
}

// Intercept console.error and console.warn for real-time visual diagnostics
const originalConsoleError = console.error;
console.error = (...args) => {
  const msg = args.map(arg => typeof arg === 'object' ? JSON.stringify(arg) : arg).join(' ');
  logSystem(msg, 'error');
  originalConsoleError.apply(console, args);
};

const originalConsoleWarn = console.warn;
console.warn = (...args) => {
  const msg = args.map(arg => typeof arg === 'object' ? JSON.stringify(arg) : arg).join(' ');
  logSystem(msg, 'warn');
  originalConsoleWarn.apply(console, args);
};

// Carto Positron Raster Style configuration (100% stable compatibility layer)
const positronRasterStyle = {
  version: 8,
  sources: {
    'carto-positron-raster': {
      type: 'raster',
      tiles: [
        'https://a.basemaps.cartocdn.com/light_all/{z}/{x}/{y}@2x.png',
        'https://b.basemaps.cartocdn.com/light_all/{z}/{x}/{y}@2x.png',
        'https://c.basemaps.cartocdn.com/light_all/{z}/{x}/{y}@2x.png',
        'https://d.basemaps.cartocdn.com/light_all/{z}/{x}/{y}@2x.png'
      ],
      tileSize: 256,
      attribution: '&copy; <a href="https://www.openstreetmap.org/copyright" target="_blank">OpenStreetMap</a> contributors &copy; <a href="https://carto.com/attributions" target="_blank">CARTO</a>'
    }
  },
  layers: [
    {
      id: 'carto-positron-layer',
      type: 'raster',
      source: 'carto-positron-raster',
      minzoom: 0,
      maxzoom: 20
    }
  ]
};

// ── State ──
let map = null;
const loading = ref(true);
const mapLoading = ref(true);
const earthquakes = ref([]);
const selectedQuake = ref(null);
const lastUpdated = ref('');

const searchQuery = ref('');
const showFilters = ref(false);
const showStats = ref(true);
const minMagFilter = ref(0);
const timeFilter = ref('24h');
const depthFilter = ref('all');

const filterPopoverRef = ref(null);
const filterToggleBtnRef = ref(null);

const USGS_URL = 'https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson';

const timeOptions = [
  { label: '1 Jam', value: '1h' },
  { label: '6 Jam', value: '6h' },
  { label: '12 Jam', value: '12h' },
  { label: '24 Jam', value: '24h' },
];
const depthOptions = [
  { label: 'Semua', value: 'all' },
  { label: 'Dangkal (<70km)', value: 'shallow' },
  { label: 'Menengah (70–300km)', value: 'intermediate' },
  { label: 'Dalam (>300km)', value: 'deep' },
];

// ── Computed ──
const totalQuakes = computed(() => earthquakes.value.length);
const maxMag = computed(() => {
  if (!earthquakes.value.length) return 0;
  return Math.max(...earthquakes.value.map(q => q.mag || 0));
});
const avgMag = computed(() => {
  if (!earthquakes.value.length) return 0;
  return earthquakes.value.reduce((acc, q) => acc + (q.mag || 0), 0) / earthquakes.value.length;
});
const significantCount = computed(() => earthquakes.value.filter(q => (q.mag || 0) >= 4.5).length);

const filteredQuakes = computed(() => {
  let result = [...earthquakes.value];
  if (searchQuery.value.trim()) {
    const q = searchQuery.value.toLowerCase();
    result = result.filter(quake => (quake.place || '').toLowerCase().includes(q));
  }
  if (minMagFilter.value > 0) {
    result = result.filter(quake => (quake.mag || 0) >= minMagFilter.value);
  }
  if (timeFilter.value !== '24h') {
    const hours = { '1h': 1, '6h': 6, '12h': 12 };
    const cutoff = Date.now() - (hours[timeFilter.value] || 24) * 3600000;
    result = result.filter(quake => quake.time >= cutoff);
  }
  if (depthFilter.value !== 'all') {
    result = result.filter(quake => {
      const d = quake.depth || 0;
      if (depthFilter.value === 'shallow') return d < 70;
      if (depthFilter.value === 'intermediate') return d >= 70 && d <= 300;
      if (depthFilter.value === 'deep') return d > 300;
      return true;
    });
  }
  result.sort((a, b) => b.time - a.time);
  return result;
});

// ── Helpers ──
function getMagClass(mag) {
  if (mag >= 6) return 'mag-extreme';
  if (mag >= 4.5) return 'mag-high';
  if (mag >= 2.5) return 'mag-medium';
  return 'mag-low';
}
function timeAgo(timestamp) {
  const diff = Date.now() - timestamp;
  const mins = Math.floor(diff / 60000);
  if (mins < 1) return 'baru saja';
  if (mins < 60) return `${mins}m lalu`;
  const hours = Math.floor(mins / 60);
  if (hours < 24) return `${hours}j lalu`;
  return `${Math.floor(hours / 24)}h lalu`;
}
function formatTime(timestamp) {
  return new Date(timestamp).toLocaleString('id-ID', {
    day: 'numeric', month: 'long', year: 'numeric',
    hour: '2-digit', minute: '2-digit', second: '2-digit'
  });
}
function getBufferRadius(mag) { return Math.max((mag || 1) * 30, 10); }
function depthLabel(depth) {
  if (depth < 70) return 'Dangkal (0–70 km)';
  if (depth <= 300) return 'Menengah (70–300 km)';
  return 'Dalam (>300 km)';
}
function depthPercent(depth) { return Math.min((depth / 700) * 100, 100); }
function depthColor(depth) {
  if (depth < 70) return '#22c55e';
  if (depth <= 300) return '#eab308';
  return '#ef4444';
}
function romanNumeral(value) {
  const num = Math.round(value);
  const numerals = ['I','II','III','IV','V','VI','VII','VIII','IX','X','XI','XII'];
  return numerals[num - 1] || num.toString();
}
function resetFilters() {
  searchQuery.value = '';
  minMagFilter.value = 0;
  timeFilter.value = '24h';
  depthFilter.value = 'all';
}



// ── Document Click for Popover Outside Click ──
function handleDocumentClick(e) {
  if (showFilters.value && filterPopoverRef.value && filterToggleBtnRef.value) {
    if (!filterPopoverRef.value.contains(e.target) && !filterToggleBtnRef.value.contains(e.target)) {
      showFilters.value = false;
    }
  }
}

// ── Fetch ──
async function fetchEarthquakes() {
  logSystem('Mengambil data gempa terbaru dari feed USGS...', 'info');
  try {
    const res = await fetch(USGS_URL);
    const data = await res.json();
    earthquakes.value = data.features.map(f => ({
      id: f.id, mag: f.properties.mag, place: f.properties.place,
      time: f.properties.time, depth: f.geometry.coordinates[2],
      lng: f.geometry.coordinates[0], lat: f.geometry.coordinates[1],
      felt: f.properties.felt, cdi: f.properties.cdi, mmi: f.properties.mmi,
      alert: f.properties.alert, tsunami: f.properties.tsunami,
      sig: f.properties.sig, url: f.properties.url, type: f.properties.type,
    }));
    lastUpdated.value = new Date().toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
    logSystem(`Berhasil memuat ${earthquakes.value.length} kejadian gempa bumi.`, 'info');
  } catch (err) { 
    logSystem(`Gagal mengambil data gempa: ${err.message}`, 'error');
    console.error('Failed to fetch earthquake data:', err); 
  }
  finally { loading.value = false; }
}

// ── Select & Fly ──
function selectQuake(quake) {
  selectedQuake.value = quake;
  if (map) {
    map.flyTo({ center: [quake.lng, quake.lat], zoom: 6, duration: 1500, essential: true });
    
    const source = map.getSource('buffer-source');
    if (source) {
      const pt = turf.point([quake.lng, quake.lat]);
      const bufferArea = turf.buffer(pt, getBufferRadius(quake.mag), { units: 'kilometers' });
      source.setData(bufferArea);
    }
  }
}

// ── Switch Map Mode ──
function switchMapMode(mode) {
  if (!map) return;
  if (mapMode.value === mode) return;

  logSystem(`Mengubah mode peta ke: ${mode === 'vector' ? 'Vektor (HD)' : 'Raster (Kompatibilitas)'}`, 'info');
  mapMode.value = mode;
  mapLoading.value = true;

  if (styleLoadTimeout) {
    clearTimeout(styleLoadTimeout);
  }

  const styleUrl = mode === 'vector'
    ? 'https://basemaps.cartocdn.com/gl/positron-gl-style/style.json'
    : positronRasterStyle;

  try {
    map.setStyle(styleUrl);
    
    // Set timeout untuk auto-fallback ke Raster jika Vektor gagal memuat
    styleLoadTimeout = setTimeout(() => {
      if (mapLoading.value && mode === 'vector') {
        logSystem('Gaya Vektor melampaui batas waktu 4 detik. Berpindah ke Raster otomatis...', 'warn');
        switchMapMode('raster');
      }
    }, 4000);
  } catch (err) {
    logSystem(`Error saat mengganti gaya peta: ${err.message}`, 'error');
    if (mode === 'vector') {
      switchMapMode('raster');
    }
  }
}

// ── Setup Layers Helper ──
function setupMapLayers() {
  if (!map) return;

  // Add tectonic plates boundaries
  if (!map.getSource('tectonic-plates')) {
    map.addSource('tectonic-plates', { type: 'geojson', data: '/PB2002_boundaries.json' });
  }
  if (!map.getLayer('plates-layer')) {
    map.addLayer({
      id: 'plates-layer', type: 'line', source: 'tectonic-plates',
      paint: { 'line-color': '#ec4899', 'line-width': 1.2, 'line-opacity': 0.25 }
    });
  }

  // Add earthquakes source
  if (!map.getSource('earthquakes')) {
    map.addSource('earthquakes', { type: 'geojson', data: USGS_URL, cluster: false });
  }

  // Add heatmap layer
  if (!map.getLayer('earthquake-heat')) {
    map.addLayer({
      id: 'earthquake-heat', type: 'heatmap', source: 'earthquakes', maxzoom: 8,
      paint: {
        'heatmap-weight': ['interpolate', ['linear'], ['get', 'mag'], 0, 0, 6, 1],
        'heatmap-intensity': ['interpolate', ['linear'], ['zoom'], 0, 1, 8, 3],
        'heatmap-color': ['interpolate', ['linear'], ['heatmap-density'], 0, 'rgba(0,0,0,0)', 0.2, '#2d0036', 0.4, '#6b0f1a', 0.6, '#ef4444', 0.8, '#fb923c', 1, '#fde047'],
        'heatmap-radius': ['interpolate', ['linear'], ['zoom'], 0, 4, 8, 30],
        'heatmap-opacity': ['interpolate', ['linear'], ['zoom'], 6, 0.9, 8, 0.3]
      }
    });
  }

  // Add circle markers layer
  if (!map.getLayer('earthquake-circles')) {
    map.addLayer({
      id: 'earthquake-circles', type: 'circle', source: 'earthquakes', minzoom: 4,
      paint: {
        'circle-radius': ['interpolate', ['linear'], ['get', 'mag'], 1, 3, 4, 8, 7, 20],
        'circle-color': ['interpolate', ['linear'], ['get', 'mag'], 1, '#fde047', 3, '#fb923c', 5, '#ef4444', 7, '#7f1d1d'],
        'circle-opacity': 0.85, 'circle-stroke-width': 1, 'circle-stroke-color': 'rgba(0,0,0,0.4)'
      }
    });
  }

  // Add spatial buffer layers
  if (!map.getSource('buffer-source')) {
    map.addSource('buffer-source', { type: 'geojson', data: { type: 'FeatureCollection', features: [] } });
  }
  if (!map.getLayer('buffer-layer')) {
    map.addLayer({
      id: 'buffer-layer', type: 'fill', source: 'buffer-source',
      paint: { 'fill-color': '#ef4444', 'fill-opacity': 0.12, 'fill-outline-color': '#ef4444' }
    });
  }
  if (!map.getLayer('buffer-outline')) {
    map.addLayer({
      id: 'buffer-outline', type: 'line', source: 'buffer-source',
      paint: { 'line-color': '#ef4444', 'line-width': 1.5, 'line-dasharray': [4, 3] }
    });
  }

  // Re-draw selection buffer if a quake is currently selected
  if (selectedQuake.value) {
    const quake = selectedQuake.value;
    const pt = turf.point([quake.lng, quake.lat]);
    const bufferArea = turf.buffer(pt, getBufferRadius(quake.mag), { units: 'kilometers' });
    const source = map.getSource('buffer-source');
    if (source) source.setData(bufferArea);
  }
}

// ── Init Map ──
function initMap() {
  logSystem('Menginisialisasi peta...', 'info');
  
  const styleUrl = mapMode.value === 'vector'
    ? 'https://basemaps.cartocdn.com/gl/positron-gl-style/style.json'
    : positronRasterStyle;

  try {
    map = new maplibregl.Map({
      container: 'map',
      style: styleUrl,
      center: [118.0149, -2.5489], zoom: 3, pitch: 0, bearing: 0,
      attributionControl: false
    });
    
    map.addControl(new maplibregl.NavigationControl({ showCompass: false }), 'top-right');
    map.addControl(new maplibregl.AttributionControl({ compact: true }), 'bottom-right');

    const onStyleLoad = () => {
      logSystem(`Style peta berhasil dimuat (${mapMode.value === 'vector' ? 'Vektor' : 'Raster'})`, 'info');
      mapLoading.value = false;
      if (styleLoadTimeout) clearTimeout(styleLoadTimeout);
      setupMapLayers();
      // Force multiple resizes to handle late layout
      map.resize();
      setTimeout(() => map && map.resize(), 100);
      setTimeout(() => map && map.resize(), 500);
    };

    // Trigger setup when style is fully loaded (initial and on Style Switch)
    map.on('style.load', onStyleLoad);

    // Global map events
    map.on('click', (e) => {
      const features = map.queryRenderedFeatures(e.point, { layers: ['earthquake-circles'] });
      if (features.length) {
        const f = features[0];
        const match = earthquakes.value.find(q => q.lng === f.geometry.coordinates[0] && q.lat === f.geometry.coordinates[1]);
        if (match) selectQuake(match);
        else {
          selectQuake({
            id: f.id, mag: f.properties.mag, place: f.properties.place,
            time: f.properties.time, depth: f.geometry.coordinates[2],
            lng: f.geometry.coordinates[0], lat: f.geometry.coordinates[1],
            felt: f.properties.felt, mmi: f.properties.mmi,
            alert: f.properties.alert, tsunami: f.properties.tsunami,
            url: f.properties.url
          });
        }
      }
    });

    map.on('mousemove', (e) => {
      const features = map.queryRenderedFeatures(e.point, { layers: ['earthquake-circles'] });
      map.getCanvas().style.cursor = features.length ? 'pointer' : '';
    });

    map.on('error', (e) => {
      // Ignore tile/sprite errors in critical UI, log them to diagnostics
      if (e.error?.message?.includes('tile') || e.message?.includes('tile')) {
        logSystem(`Ubin Peta (Tile) gagal dimuat: ${e.error?.message || e.message}`, 'warn');
        return;
      }
      if (e.error?.message?.includes('sprite') || e.message?.includes('sprite')) {
        logSystem(`Sprite gagal dimuat: ${e.error?.message || e.message}`, 'warn');
        return;
      }
      
      logSystem(`Error MapLibre: ${e.error?.message || e.message || 'Check browser console'}`, 'error');
      
      // Auto fallback if we encounter render errors in vector mode
      if (mapMode.value === 'vector') {
        logSystem('Terdeteksi error rendering vektor. Berpindah ke Raster otomatis...', 'warn');
        switchMapMode('raster');
      }
    });

    // Fallback timeout for initial load
    if (mapMode.value === 'vector') {
      styleLoadTimeout = setTimeout(() => {
        if (mapLoading.value) {
          logSystem('Gaya Vektor melampaui batas waktu 4 detik. Berpindah ke Raster otomatis...', 'warn');
          switchMapMode('raster');
        }
      }, 4000);
    }
  } catch (err) {
    logSystem(`Gagal menginisialisasi MapLibre: ${err.message}`, 'error');
    jsError.value = `Gagal menginisialisasi Map: ${err.message}`;
  }
}

const handleGlobalError = (event) => {
  jsError.value = `${event.message} (${event.filename}:${event.lineno}:${event.colno})`;
};

const handleRejection = (event) => {
  jsError.value = `Promise Rejection: ${event.reason}`;
};

onMounted(async () => {
  window.addEventListener('error', handleGlobalError);
  window.addEventListener('unhandledrejection', handleRejection);
  document.addEventListener('click', handleDocumentClick);
  document.documentElement.setAttribute('data-theme', 'light');
  fetchEarthquakes();
  // Wait for DOM to be fully laid out before initializing the map
  await nextTick();
  initMap();
});

onUnmounted(() => {
  window.removeEventListener('error', handleGlobalError);
  window.removeEventListener('unhandledrejection', handleRejection);
  document.removeEventListener('click', handleDocumentClick);
  if (styleLoadTimeout) clearTimeout(styleLoadTimeout);
  if (map) map.remove();
});
</script>