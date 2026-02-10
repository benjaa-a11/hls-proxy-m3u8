# 🎬 M3U8 Proxy Buffer Server v2.0

Sistema profesional de proxy M3U8 con buffer de 30 segundos para estabilizar canales de TV lentos. Incluye panel de administración con diseño terminal cibernético.

## ✨ Características

- **Buffer de 30 segundos**: Inyecta un delay automático para estabilizar streams inestables
- **User-Agent Rotation**: Evita bloqueos simulando diferentes dispositivos
- **Gestión CRUD de Canales**: Panel de administración completo
- **Reproductor Integrado**: Vista previa con HLS.js
- **Optimizado para Render**: Gestión eficiente de memoria para hosting gratuito
- **Persistencia**: Guarda canales en archivo JSON
- **Auto-limpieza**: Elimina segmentos antiguos automáticamente

## 🚀 Despliegue en Render.com (GRATIS)

### Paso 1: Preparar Repositorio

1. Crea un nuevo repositorio en GitHub
2. Clona el repositorio y copia todos los archivos de este proyecto
3. Haz push:

```bash
git init
git add .
git commit -m "Initial commit - M3U8 Proxy Buffer"
git remote add origin https://github.com/TU-USUARIO/m3u8-proxy.git
git push -u origin main
```

### Paso 2: Crear Web Service en Render

1. Ve a [render.com](https://render.com) y crea una cuenta (gratis)
2. Click en **"New +"** → **"Web Service"**
3. Conecta tu repositorio de GitHub
4. Configura:
   - **Name**: `m3u8-proxy-buffer`
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: `Free`
5. Click **"Create Web Service"**

### Paso 3: Acceder al Panel

Una vez desplegado, accede a tu URL de Render:
```
https://m3u8-proxy-buffer.onrender.com
```

## 💻 Instalación Local

```bash
# Instalar dependencias
npm install

# Iniciar servidor
npm start

# Modo desarrollo (con auto-reload)
npm run dev
```

El servidor estará disponible en `http://localhost:3000`

## 📖 Uso

### 1. Añadir Canal

En el panel de administración:

1. **Channel Name**: Nombre descriptivo (ej: "ESPN HD")
2. **Channel ID**: Identificador alfanumérico (ej: "ESPN_HD")
3. **M3U8 URL**: URL original del stream
4. Click **"Initialize Channel"**

El sistema comenzará a buffear automáticamente.

### 2. Obtener URL del Proxy

Click en **"Copy URL"** en cualquier canal para obtener:

```
https://tu-dominio.com/proxy/ESPN_HD.m3u8
```

### 3. Usar en Reproductores

La URL generada funciona en:

- **VLC Media Player**: `Media → Open Network Stream`
- **JW Player**: Como fuente M3U8
- **Video.js / HLS.js**: Directamente en HTML
- **Apps IPTV**: Como lista M3U8

#### Ejemplo con JW Player:

```javascript
jwplayer("player").setup({
  playlist: [{
    sources: [{
      file: "https://tu-dominio.com/proxy/ESPN_HD.m3u8"
    }]
  }],
  autostart: true
});
```

#### Ejemplo con HLS.js:

```html
<video id="video" controls></video>
<script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
<script>
  const video = document.getElementById('video');
  const hls = new Hls();
  hls.loadSource('https://tu-dominio.com/proxy/ESPN_HD.m3u8');
  hls.attachMedia(video);
</script>
```

## 🔧 API Endpoints

### GET /api/channels
Obtiene todos los canales configurados.

```bash
curl https://tu-dominio.com/api/channels
```

### POST /api/channels
Añade un nuevo canal.

```bash
curl -X POST https://tu-dominio.com/api/channels \
  -H "Content-Type: application/json" \
  -d '{
    "id": "ESPN_HD",
    "name": "ESPN HD",
    "url": "https://example.com/stream.m3u8"
  }'
```

### DELETE /api/channels/:id
Elimina un canal.

```bash
curl -X DELETE https://tu-dominio.com/api/channels/ESPN_HD
```

### GET /proxy/:channelId.m3u8
Obtiene el manifiesto M3U8 buffeado.

### GET /proxy/:segmentId.ts
Obtiene un segmento de video.

### GET /health
Health check del servidor.

```bash
curl https://tu-dominio.com/health
```

## ⚙️ Configuración Avanzada

### Variables de Entorno

Puedes configurar en Render.com:

- `PORT`: Puerto del servidor (default: 3000)
- `NODE_ENV`: `production` o `development`

### Ajustar Buffer

Edita `server.js` línea 12:

```javascript
const BUFFER_DELAY = 30000; // Cambiar a 60000 para 60 segundos
```

### Límite de Caché

Edita `server.js` línea 15:

```javascript
const MAX_CACHE_SIZE = 500; // Aumentar si tienes más RAM
```

## 📊 Monitoreo

### Panel de Administración

El HUD superior derecha muestra:
- **Status**: Estado del servidor
- **Channels**: Canales activos
- **Buffer**: Delay configurado
- **Uptime**: Tiempo activo

### Estados de Canal

- 🟢 **Online**: Funcionando correctamente
- 🟠 **Offline**: Buffering inicial
- 🔴 **Error**: Error de conexión

## 🛠️ Troubleshooting

### "Channel buffering, please wait..."

**Causa**: El buffer de 30s aún no se ha completado.  
**Solución**: Espera 30-40 segundos después de añadir el canal.

### "Segment not found or expired"

**Causa**: Segmento muy antiguo o caché limpiada.  
**Solución**: Normal - el cliente pedirá el siguiente segmento.

### "Error fetching segment"

**Causa**: La fuente original está caída o bloqueada.  
**Solución**: Verifica que la URL M3U8 original funcione.

### Canal se corta constantemente

**Causa**: Fuente muy inestable o bandwidth insuficiente.  
**Solución**: Aumenta `BUFFER_DELAY` a 60 segundos.

### Render.com se duerme

**Solución**: El plan gratuito se duerme tras 15 min de inactividad. Opciones:
1. Upgrade a plan de pago ($7/mes)
2. Usa [UptimeRobot](https://uptimerobot.com) para hacer ping cada 5 minutos
3. Crea un cron job que acceda a `/health` periódicamente

## 🎨 Personalización del Panel

El diseño usa:
- **Tipografía**: Orbitron + JetBrains Mono (Google Fonts)
- **Colores**: Matrix Green (#00ff41) + Cyan (#00ffff)
- **Efectos**: Scanlines CRT, Matrix rain, glitch text

Para cambiar colores, edita en `public/index.html`:

```css
:root {
    --matrix-green: #00ff41;  /* Cambiar a tu color */
    --cyan: #00ffff;
    --dark-bg: #0a0e0f;
}
```

## 📝 Estructura del Proyecto

```
m3u8-proxy-buffer/
├── server.js           # Servidor Node.js principal
├── package.json        # Dependencias
├── channels.json       # BD de canales (auto-generado)
├── public/
│   └── index.html     # Panel de administración
└── README.md
```

## 🔒 Seguridad

- **CORS**: Habilitado para permitir embedding
- **User-Agent Spoofing**: Rotación automática
- **No API Keys**: Sistema sin autenticación (para uso personal)

⚠️ **Advertencia**: Este proxy es para uso personal/educativo. No alojes streams con copyright sin permiso.

## 🤝 Contribuciones

Si quieres mejorar el proyecto:

1. Fork el repositorio
2. Crea una rama (`git checkout -b feature/mejora`)
3. Commit tus cambios (`git commit -m 'Añade mejora'`)
4. Push a la rama (`git push origin feature/mejora`)
5. Abre un Pull Request

## 📄 Licencia

MIT License - Úsalo libremente, bajo tu propio riesgo.

## 🆘 Soporte

¿Problemas? Abre un [Issue en GitHub](https://github.com/TU-USUARIO/m3u8-proxy/issues)

---

**Hecho con ⚡ por un Senior Fullstack Engineer**

Deploy en Render: [![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy)
