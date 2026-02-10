# 📺 Ejemplos de Integración - M3U8 Proxy Buffer

## Tabla de Contenidos
1. [Integración con Reproductores Populares](#reproductores)
2. [Configuración de IPTV Apps](#iptv-apps)
3. [Embedding en Sitios Web](#web-embedding)
4. [Automatización y Scripts](#automation)
5. [Troubleshooting Común](#troubleshooting)

---

## 🎥 Reproductores

### VLC Media Player

#### Opción 1: URL Directa
1. Abrir VLC
2. `Media` → `Open Network Stream` (Ctrl+N)
3. Pegar URL: `https://tu-dominio.com/proxy/ESPN_HD.m3u8`
4. Click `Play`

#### Opción 2: Lista M3U
Crear archivo `canales.m3u8`:
```m3u8
#EXTM3U
#EXTINF:-1,ESPN HD
https://tu-dominio.com/proxy/ESPN_HD.m3u8
#EXTINF:-1,FOX Sports
https://tu-dominio.com/proxy/FOX_SPORTS.m3u8
#EXTINF:-1,CNN
https://tu-dominio.com/proxy/CNN_LIVE.m3u8
```

Luego: `Media` → `Open File` → Seleccionar `canales.m3u8`

---

### JW Player (JavaScript)

```html
<!DOCTYPE html>
<html>
<head>
    <script src="https://cdn.jwplayer.com/libraries/KB5zFt7A.js"></script>
</head>
<body>
    <div id="player"></div>

    <script>
        jwplayer("player").setup({
            playlist: [{
                sources: [{
                    file: "https://tu-dominio.com/proxy/ESPN_HD.m3u8",
                    type: "hls"
                }]
            }],
            width: "100%",
            height: "100%",
            autostart: true,
            mute: false,
            cast: {},
            stretching: "uniform",
            preload: "auto",
            liveSyncDuration: 3
        });
    </script>
</body>
</html>
```

---

### HLS.js (JavaScript Nativo)

```html
<!DOCTYPE html>
<html>
<head>
    <title>Reproductor HLS</title>
    <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
    <style>
        video {
            width: 100%;
            max-width: 1280px;
            display: block;
            margin: 0 auto;
        }
    </style>
</head>
<body>
    <video id="video" controls></video>

    <script>
        const video = document.getElementById('video');
        const videoSrc = 'https://tu-dominio.com/proxy/ESPN_HD.m3u8';

        if (Hls.isSupported()) {
            const hls = new Hls({
                maxBufferLength: 30,
                maxMaxBufferLength: 60,
                liveSyncDuration: 3,
                enableWorker: true,
                lowLatencyMode: false
            });
            
            hls.loadSource(videoSrc);
            hls.attachMedia(video);
            
            hls.on(Hls.Events.MANIFEST_PARSED, function() {
                video.play();
            });

            hls.on(Hls.Events.ERROR, function(event, data) {
                if (data.fatal) {
                    console.error('Fatal error:', data);
                    switch(data.type) {
                        case Hls.ErrorTypes.NETWORK_ERROR:
                            console.log('Network error, trying to recover...');
                            hls.startLoad();
                            break;
                        case Hls.ErrorTypes.MEDIA_ERROR:
                            console.log('Media error, trying to recover...');
                            hls.recoverMediaError();
                            break;
                        default:
                            hls.destroy();
                            break;
                    }
                }
            });
        } 
        // Safari nativo
        else if (video.canPlayType('application/vnd.apple.mpegurl')) {
            video.src = videoSrc;
            video.addEventListener('loadedmetadata', function() {
                video.play();
            });
        }
    </script>
</body>
</html>
```

---

### Video.js

```html
<!DOCTYPE html>
<html>
<head>
    <link href="https://vjs.zencdn.net/8.10.0/video-js.css" rel="stylesheet">
    <script src="https://vjs.zencdn.net/8.10.0/video.min.js"></script>
</head>
<body>
    <video id="my-player" class="video-js vjs-default-skin" controls preload="auto" 
           width="640" height="360">
        <source src="https://tu-dominio.com/proxy/ESPN_HD.m3u8" type="application/x-mpegURL">
    </video>

    <script>
        const player = videojs('my-player', {
            liveui: true,
            controls: true,
            autoplay: true,
            preload: 'auto'
        });
    </script>
</body>
</html>
```

---

## 📱 IPTV Apps

### IPTV Smarters

1. Abrir IPTV Smarters
2. `Add New User`
3. Seleccionar `Load Your Playlist or File/URL`
4. Pegar URL de tu lista M3U: `https://tu-dominio.com/canales.m3u8`
5. Guardar

**Ejemplo de lista M3U completa:**
```m3u8
#EXTM3U
#EXTINF:-1 tvg-id="" tvg-name="ESPN HD" tvg-logo="" group-title="Deportes",ESPN HD
https://tu-dominio.com/proxy/ESPN_HD.m3u8

#EXTINF:-1 tvg-id="" tvg-name="FOX Sports" tvg-logo="" group-title="Deportes",FOX Sports
https://tu-dominio.com/proxy/FOX_SPORTS.m3u8

#EXTINF:-1 tvg-id="" tvg-name="CNN" tvg-logo="" group-title="Noticias",CNN
https://tu-dominio.com/proxy/CNN_LIVE.m3u8
```

---

### GSE Smart IPTV

1. Abrir GSE Smart IPTV
2. `+` para añadir playlist
3. Seleccionar `Remote Playlist`
4. URL: `https://tu-dominio.com/canales.m3u8`
5. Nombre: `Mis Canales`
6. Guardar

---

### Perfect Player IPTV

1. Abrir Perfect Player
2. Settings → `General` → `Playlist`
3. Tipo: `URL`
4. URL: `https://tu-dominio.com/canales.m3u8`
5. OK

---

## 🌐 Web Embedding

### Reproductor Multi-Canal con Selector

```html
<!DOCTYPE html>
<html>
<head>
    <title>TV en Vivo</title>
    <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
    <style>
        body {
            margin: 0;
            padding: 20px;
            font-family: Arial, sans-serif;
            background: #1a1a1a;
            color: white;
        }
        #player {
            width: 100%;
            max-width: 1280px;
            margin: 0 auto 20px;
        }
        .channels {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 10px;
            max-width: 1280px;
            margin: 0 auto;
        }
        .channel-btn {
            padding: 15px;
            background: #2a2a2a;
            border: 2px solid #00ff41;
            color: #00ff41;
            cursor: pointer;
            font-size: 16px;
            transition: all 0.3s;
        }
        .channel-btn:hover {
            background: #00ff41;
            color: #000;
        }
        .channel-btn.active {
            background: #00ff41;
            color: #000;
        }
    </style>
</head>
<body>
    <video id="player" controls></video>
    
    <div class="channels" id="channel-list"></div>

    <script>
        const channels = [
            { id: 'ESPN_HD', name: 'ESPN HD', category: 'Deportes' },
            { id: 'FOX_SPORTS', name: 'FOX Sports', category: 'Deportes' },
            { id: 'CNN_LIVE', name: 'CNN', category: 'Noticias' },
            { id: 'DISCOVERY', name: 'Discovery Channel', category: 'Documentales' }
        ];

        const BASE_URL = 'https://tu-dominio.com/proxy';
        let hls = null;

        function createChannelButtons() {
            const container = document.getElementById('channel-list');
            
            channels.forEach(channel => {
                const btn = document.createElement('button');
                btn.className = 'channel-btn';
                btn.textContent = channel.name;
                btn.onclick = () => playChannel(channel.id, btn);
                container.appendChild(btn);
            });
        }

        function playChannel(channelId, button) {
            const video = document.getElementById('player');
            const url = `${BASE_URL}/${channelId}.m3u8`;

            // Remover clase active de todos los botones
            document.querySelectorAll('.channel-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            button.classList.add('active');

            if (hls) {
                hls.destroy();
            }

            if (Hls.isSupported()) {
                hls = new Hls();
                hls.loadSource(url);
                hls.attachMedia(video);
                hls.on(Hls.Events.MANIFEST_PARSED, () => {
                    video.play();
                });
            } else if (video.canPlayType('application/vnd.apple.mpegurl')) {
                video.src = url;
                video.addEventListener('loadedmetadata', () => {
                    video.play();
                });
            }
        }

        createChannelButtons();
    </script>
</body>
</html>
```

---

### Iframe Embedding

```html
<!-- Página principal -->
<iframe src="https://tu-dominio.com/player.html?channel=ESPN_HD" 
        width="100%" 
        height="500" 
        frameborder="0" 
        allowfullscreen>
</iframe>
```

```html
<!-- player.html en tu servidor -->
<!DOCTYPE html>
<html>
<head>
    <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
</head>
<body style="margin:0;background:#000;">
    <video id="video" controls style="width:100%;height:100vh;"></video>
    <script>
        const urlParams = new URLSearchParams(window.location.search);
        const channelId = urlParams.get('channel') || 'ESPN_HD';
        const videoSrc = `https://tu-dominio.com/proxy/${channelId}.m3u8`;
        
        const video = document.getElementById('video');
        const hls = new Hls();
        hls.loadSource(videoSrc);
        hls.attachMedia(video);
        hls.on(Hls.Events.MANIFEST_PARSED, () => video.play());
    </script>
</body>
</html>
```

---

## 🤖 Automation

### Script Python: Verificar Estado de Canales

```python
#!/usr/bin/env python3
import requests
import json
from datetime import datetime

API_URL = "https://tu-dominio.com/api/channels"

def check_channels():
    try:
        response = requests.get(API_URL)
        channels = response.json()
        
        print(f"\n{'='*60}")
        print(f"REPORTE DE CANALES - {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
        print(f"{'='*60}\n")
        
        for channel in channels:
            status_emoji = {
                'online': '🟢',
                'offline': '🟠',
                'error': '🔴'
            }.get(channel['status'], '⚪')
            
            print(f"{status_emoji} {channel['name']}")
            print(f"   ID: {channel['id']}")
            print(f"   Status: {channel['status']}")
            print(f"   Segments: {channel.get('segmentCount', 0)}")
            print(f"   URL: https://tu-dominio.com/proxy/{channel['id']}.m3u8")
            print()
            
    except Exception as e:
        print(f"❌ Error: {e}")

if __name__ == "__main__":
    check_channels()
```

**Uso:**
```bash
python3 check_channels.py
```

---

### Bash Script: Auto-ping para Evitar Sleep en Render

```bash
#!/bin/bash
# keep_alive.sh - Mantiene el servidor activo en Render.com

URL="https://tu-dominio.com/health"
INTERVAL=300  # 5 minutos

echo "🚀 Keep-Alive iniciado para $URL"
echo "⏰ Ping cada $INTERVAL segundos"

while true; do
    TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')
    
    RESPONSE=$(curl -s -w "%{http_code}" -o /dev/null "$URL")
    
    if [ "$RESPONSE" -eq 200 ]; then
        echo "[$TIMESTAMP] ✅ Server OK (HTTP $RESPONSE)"
    else
        echo "[$TIMESTAMP] ❌ Server Error (HTTP $RESPONSE)"
    fi
    
    sleep $INTERVAL
done
```

**Ejecutar en background:**
```bash
chmod +x keep_alive.sh
nohup ./keep_alive.sh > keep_alive.log 2>&1 &
```

---

### Node.js Script: Añadir Canales Masivamente

```javascript
// bulk_add_channels.js
const fetch = require('node-fetch');

const API_URL = 'https://tu-dominio.com/api/channels';

const channels = [
    { id: 'ESPN_HD', name: 'ESPN HD', url: 'https://origin1.com/espn.m3u8' },
    { id: 'FOX_SPORTS', name: 'FOX Sports', url: 'https://origin2.com/fox.m3u8' },
    { id: 'CNN_LIVE', name: 'CNN', url: 'https://origin3.com/cnn.m3u8' }
];

async function addChannels() {
    for (const channel of channels) {
        try {
            console.log(`Adding ${channel.name}...`);
            
            const response = await fetch(API_URL, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(channel)
            });

            if (response.ok) {
                console.log(`✅ ${channel.name} added successfully`);
            } else {
                const error = await response.json();
                console.log(`❌ ${channel.name} failed: ${error.error}`);
            }
            
            // Esperar 1 segundo entre requests
            await new Promise(resolve => setTimeout(resolve, 1000));
            
        } catch (error) {
            console.log(`❌ ${channel.name} error: ${error.message}`);
        }
    }
    
    console.log('\n🎉 Bulk import completed!');
}

addChannels();
```

**Uso:**
```bash
node bulk_add_channels.js
```

---

## 🔧 Troubleshooting

### Problema: "Buffer not ready yet"

**Solución:**
```javascript
// Esperar a que el buffer esté listo antes de reproducir
async function waitForBuffer(channelId, maxWait = 45000) {
    const startTime = Date.now();
    const url = `https://tu-dominio.com/proxy/${channelId}.m3u8`;
    
    while (Date.now() - startTime < maxWait) {
        try {
            const response = await fetch(url);
            if (response.ok) {
                console.log('✅ Buffer ready!');
                return true;
            }
        } catch (error) {
            console.log('⏳ Buffering...');
        }
        
        await new Promise(resolve => setTimeout(resolve, 2000));
    }
    
    console.log('❌ Buffer timeout');
    return false;
}

// Uso
waitForBuffer('ESPN_HD').then(ready => {
    if (ready) {
        playChannel('ESPN_HD');
    }
});
```

---

### Problema: Stream se corta cada 30 segundos

**Causa**: El reproductor no está cargando nuevos segmentos

**Solución HLS.js:**
```javascript
const hls = new Hls({
    maxBufferLength: 30,
    maxMaxBufferLength: 60,
    liveSyncDuration: 3,
    manifestLoadingRetryDelay: 1000,
    levelLoadingRetryDelay: 1000,
    fragLoadingRetryDelay: 1000
});
```

---

### Problema: CORS Error

**Solución (si controlas el frontend):**
Asegúrate de que el servidor proxy tenga CORS habilitado (ya está en server.js).

Si el error persiste, proxy también el frontend:
```javascript
// En server.js, añadir:
app.get('/player/:channelId', (req, res) => {
    const { channelId } = req.params;
    const html = `
        <!DOCTYPE html>
        <html>
        <head>
            <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
        </head>
        <body>
            <video id="video" controls autoplay style="width:100%;height:100vh;"></video>
            <script>
                const hls = new Hls();
                hls.loadSource('/proxy/${channelId}.m3u8');
                hls.attachMedia(document.getElementById('video'));
            </script>
        </body>
        </html>
    `;
    res.send(html);
});
```

Luego acceder: `https://tu-dominio.com/player/ESPN_HD`

---

## 📊 Monitoreo Avanzado

### Dashboard Simple en HTML

```html
<!DOCTYPE html>
<html>
<head>
    <title>Monitor de Canales</title>
    <style>
        body { font-family: monospace; background: #000; color: #0f0; padding: 20px; }
        .channel { margin: 10px 0; padding: 10px; border: 1px solid #0f0; }
        .online { border-color: #0f0; }
        .offline { border-color: #ff0; }
        .error { border-color: #f00; }
    </style>
</head>
<body>
    <h1>📡 MONITOR DE CANALES</h1>
    <div id="status"></div>

    <script>
        async function updateStatus() {
            const response = await fetch('https://tu-dominio.com/api/channels');
            const channels = await response.json();
            
            document.getElementById('status').innerHTML = channels.map(ch => `
                <div class="channel ${ch.status}">
                    <strong>${ch.name}</strong> [${ch.id}]<br>
                    Status: ${ch.status} | Segments: ${ch.segmentCount}
                </div>
            `).join('');
        }
        
        updateStatus();
        setInterval(updateStatus, 5000);
    </script>
</body>
</html>
```

---

**¡Estos ejemplos cubren el 99% de casos de uso! Para más info, consulta la [documentación principal](README.md).**
