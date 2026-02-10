# 🏗️ Arquitectura Técnica - M3U8 Proxy Buffer

## Visión General

Este sistema implementa un proxy inverso especializado para streams HLS (HTTP Live Streaming) que inyecta un buffer de 30 segundos para estabilizar transmisiones inestables.

## Diagrama de Flujo

```
Cliente (Reproductor)
    ↓
    → GET /proxy/CANAL_ID.m3u8
    ↓
Servidor Proxy
    ↓
    ├→ Busca canal en memoria
    ├→ Filtra segmentos con delay >= 30s
    ├→ Genera nuevo manifiesto M3U8
    └→ Retorna playlist modificado
    ↓
Cliente solicita segmentos
    ↓
    → GET /proxy/CANAL_ID_571.ts
    ↓
Servidor Proxy
    ↓
    ├→ Busca URL real en caché
    ├→ Descarga segmento de origen
    ├→ Retorna buffer binario
    └→ Cliente reproduce

Actualizador en Background (cada 5s)
    ↓
    ├→ Fetch M3U8 original
    ├→ Parsea nuevos segmentos
    ├→ Agrega a lista con timestamp
    └→ Limpia segmentos antiguos
```

## Componentes Principales

### 1. Backend (server.js)

#### a) Storage Layer
```javascript
const channels = new Map();       // Canales activos
const segmentCache = new Map();   // Segmentos en caché
```

**Estructura de Canal:**
```javascript
{
  id: "ESPN_HD",
  name: "ESPN HD", 
  url: "https://origin.com/stream.m3u8",
  segments: [
    {
      url: "https://origin.com/seg_1.ts",
      duration: 10.0,
      timestamp: 1706912345678
    }
  ],
  lastUpdate: 1706912345678,
  status: "online" | "offline" | "error"
}
```

**Estructura de Segmento en Caché:**
```javascript
{
  url: "https://origin.com/seg_1.ts",
  timestamp: 1706912345678,
  channelId: "ESPN_HD"
}
```

#### b) Update Engine

**Ciclo de actualización:**
1. Cada 5 segundos por canal
2. Fetch del M3U8 original con User-Agent rotado
3. Parse de nuevos segmentos
4. Merge con segmentos existentes
5. Eliminación de duplicados por URL
6. Limpieza de segmentos > 5 minutos

**Algoritmo de parsing:**
```javascript
function parseM3U8(content, baseUrl) {
  // 1. Split por líneas
  // 2. Buscar #EXTINF: para obtener duración
  // 3. Siguiente línea no-comentario = URL de segmento
  // 4. Resolver URLs relativas con baseUrl
  // 5. Retornar array con {url, duration, timestamp}
}
```

#### c) Buffer Builder

**Algoritmo de delay:**
```javascript
function buildBufferedM3U8(channelId, segments, mediaSequence) {
  const now = Date.now();
  const BUFFER_DELAY = 30000; // 30 segundos
  
  // Filtrar solo segmentos con antigüedad >= 30s
  const bufferedSegments = segments.filter(seg => 
    now - seg.timestamp >= BUFFER_DELAY
  );
  
  // Generar nuevo M3U8
  // Media sequence incremental basado en timestamp
  // Mapear segmentos a IDs únicos: channelId_sequenceNumber
}
```

**Formato de salida:**
```m3u8
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-MEDIA-SEQUENCE:571
#EXT-X-TARGETDURATION:11
#EXTINF:10.009367,
ESPN_HD_571.ts
#EXTINF:10.009367,
ESPN_HD_572.ts
```

#### d) Segment Proxy

**Pipeline de segmento:**
```
1. Cliente pide ESPN_HD_571.ts
2. Buscar en segmentCache[ESPN_HD_571]
3. Obtener URL real del origen
4. Fetch con retry (3 intentos)
5. User-Agent rotation
6. Retornar buffer binario
7. Headers: Content-Type: video/mp2t
```

**Retry Logic:**
```javascript
async function fetchWithRetry(url, options, retries = 3) {
  for (let i = 0; i < retries; i++) {
    try {
      return await fetch(url, options);
    } catch (error) {
      if (i === retries - 1) throw error;
      await sleep(1000 * (i + 1)); // Backoff exponencial
    }
  }
}
```

#### e) Memory Management

**Estrategia de limpieza:**
```javascript
// Ejecuta cada 60 segundos
function cleanupOldSegments() {
  // 1. Eliminar segmentos > 1 hora
  // 2. Si caché > MAX_CACHE_SIZE (500):
  //    - Ordenar por timestamp (más antiguos primero)
  //    - Eliminar excedentes
}
```

**Límites de memoria:**
- Segmentos por canal: ~60 (últimos 5 minutos)
- Máximo de segmentos en caché: 500
- Tamaño promedio de segmento: ~1-2 MB
- **Memoria total estimada: ~500-1000 MB**

### 2. Frontend (public/index.html)

#### a) Stack Tecnológico
- **Vanilla JavaScript** (sin frameworks)
- **HLS.js** para reproducción
- **Fetch API** para comunicación con backend
- **CSS Grid** para layout responsivo

#### b) Design System

**Paleta de Colores:**
```css
--matrix-green: #00ff41   /* Primario */
--cyan: #00ffff           /* Acentos */
--dark-bg: #0a0e0f        /* Fondo principal */
--terminal-bg: #0d1117    /* Paneles */
--error-red: #ff0040      /* Errores */
```

**Tipografía:**
- **Display**: Orbitron 700/900 (headers, títulos)
- **Body**: JetBrains Mono 400/600 (texto, código)

**Efectos Visuales:**
1. **Matrix Rain**: Canvas con caracteres japoneses cayendo
2. **CRT Scanlines**: Overlay con líneas horizontales animadas
3. **Glitch/Flicker**: Animación en título principal
4. **Pulse Effects**: Dots de estado con respiración
5. **Loading Bars**: Gradiente animado en paneles

#### c) Estado de la Aplicación

```javascript
let channels = [];           // Lista de canales
let hlsPlayer = null;        // Instancia HLS.js
let currentProxyUrl = '';    // URL en modal
let startTime = Date.now();  // Para calcular uptime
```

#### d) Ciclo de Actualización

```javascript
// Carga inicial
loadChannels();

// Polling cada 10 segundos
setInterval(loadChannels, 10000);

// Uptime cada segundo
setInterval(updateUptime, 1000);
```

#### e) HLS.js Integration

```javascript
const hlsPlayer = new Hls({
  maxBufferLength: 30,      // Buffer máximo del cliente
  maxMaxBufferLength: 60,   
  liveSyncDuration: 3       // Distancia del borde en vivo
});

hlsPlayer.loadSource(proxyUrl);
hlsPlayer.attachMedia(videoElement);
```

## Optimizaciones de Rendimiento

### 1. User-Agent Rotation
**Propósito**: Evitar bloqueos por proveedor de streaming

```javascript
const USER_AGENTS = [
  'Chrome Windows',
  'Chrome Mac',
  'Chrome Linux',
  'Smart TV Samsung',
  'Smart TV LG'
];

function getRandomUserAgent() {
  return USER_AGENTS[Math.floor(Math.random() * USER_AGENTS.length)];
}
```

### 2. Deduplicación de Segmentos

```javascript
// Remover duplicados basados en URL
const uniqueUrls = new Set();
channel.segments = channel.segments.filter(seg => {
  if (uniqueUrls.has(seg.url)) return false;
  uniqueUrls.add(seg.url);
  return true;
});
```

### 3. Time-Window de Segmentos

Mantener solo 5 minutos de segmentos:
```javascript
const fiveMinutesAgo = Date.now() - 300000;
channel.segments = channel.segments.filter(seg => 
  seg.timestamp > fiveMinutesAgo
);
```

### 4. Caché con TTL

Segmentos se eliminan automáticamente después de 1 hora:
```javascript
const oneHourAgo = Date.now() - 3600000;
for (const [key, value] of segmentCache.entries()) {
  if (value.timestamp < oneHourAgo) {
    segmentCache.delete(key);
  }
}
```

## Manejo de Errores

### 1. Canal Origen Caído
```javascript
try {
  const response = await fetchWithRetry(channel.url);
  // ...actualizar segmentos
} catch (error) {
  channel.status = 'error';
  // No crash - siguiente ciclo reintentará
}
```

### 2. Segmento No Disponible
```javascript
// Cliente pide segmento expirado
if (!segmentCache.has(segmentId)) {
  return res.status(404).send('Segment not found or expired');
}
// Cliente pedirá siguiente segmento automáticamente
```

### 3. Buffer No Listo
```javascript
if (bufferedSegments.length === 0) {
  return res.status(503).send('Buffer not ready yet (30s delay)');
}
// Cliente reintentará en unos segundos
```

## Seguridad

### 1. CORS Habilitado
```javascript
res.setHeader('Access-Control-Allow-Origin', '*');
```
**Razón**: Permitir embedding en otros dominios

### 2. Sin Autenticación
**Razón**: Diseñado para uso personal/interno  
**Riesgo**: Cualquiera con la URL puede acceder  
**Mitigación**: Desplegar en URL privada o añadir Basic Auth

### 3. IP del Origen Oculta
Los segmentos pasan a través del proxy, el cliente nunca ve la IP de origen.

## Escalabilidad

### Límites del Plan Gratuito de Render

- **RAM**: 512 MB
- **CPU**: Compartida
- **Canales soportados**: ~10-15 simultáneos
- **Espectadores por canal**: ~5-10

### Para Mayor Escala

1. **Upgrade a Render Starter ($7/mes)**
   - 2 GB RAM
   - ~50 canales simultáneos

2. **Usar Redis para Caché**
   - Compartir caché entre instancias
   - Soportar clustering

3. **CDN para Segmentos**
   - Cloudflare R2 + Workers
   - Reducir carga del servidor

## Casos de Uso

### 1. Estabilizar Stream Inestable
Canal con cortes frecuentes → Buffer de 30s absorbe fluctuaciones

### 2. Ocultar IP de Origen
Proveedor bloquea IPs específicas → Proxy cambia User-Agent y oculta cliente

### 3. CORS Bypass
Stream sin headers CORS → Proxy añade headers necesarios

### 4. Múltiples Reproductores
Un stream caro/limitado → Proxy permite múltiples clientes

## Limitaciones Conocidas

1. **No soporta DRM**: Streams encriptados (Widevine, FairPlay) no funcionan
2. **Latencia añadida**: +30 segundos mínimo
3. **No catch-up**: No puedes retroceder más allá del buffer
4. **Memoria finita**: Con plan gratuito, ~10-15 canales máximo

## Monitoreo y Debug

### Health Check Endpoint

```bash
curl https://tu-dominio.com/health
```

**Respuesta:**
```json
{
  "status": "ok",
  "channels": 5,
  "cachedSegments": 247,
  "uptime": 3600,
  "memory": {
    "rss": 134217728,
    "heapTotal": 41943040,
    "heapUsed": 26214400
  }
}
```

### Logs del Servidor

```
✅ Loaded 5 channels from storage
🧹 Cleaned up 23 old segments. Cache size: 247
❌ Error updating ESPN_HD: HTTP 403
```

## Mejoras Futuras

### v2.1 (Planeado)
- [ ] Autenticación con API Key
- [ ] Estadísticas de visualización
- [ ] Notificaciones cuando canal cae
- [ ] Soporte para múltiples calidades (adaptive bitrate)

### v3.0 (Roadmap)
- [ ] Redis para caché distribuida
- [ ] Clustering para alta disponibilidad
- [ ] Panel de analytics con gráficos
- [ ] Soporte para DASH (Dynamic Adaptive Streaming)
- [ ] Grabación de streams

---

**Arquitectura diseñada para máxima estabilidad y eficiencia en entornos con recursos limitados.**
