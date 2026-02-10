# ✅ CHECKLIST DE DESPLIEGUE

## Pre-requisitos
- [ ] Cuenta GitHub (gratis)
- [ ] Cuenta Render.com (gratis)
- [ ] Git instalado en tu PC
- [ ] Node.js 18+ (solo para prueba local)

## Paso a Paso

### 1️⃣ Setup Local (Opcional - para probar)
```bash
# Navegar a la carpeta del proyecto
cd m3u8-proxy-buffer

# Instalar dependencias
npm install

# Ejecutar en modo desarrollo
npm start

# Abrir en navegador
# → http://localhost:3000
```

### 2️⃣ Subir a GitHub
```bash
# Inicializar git
git init

# Añadir archivos
git add .

# Primer commit
git commit -m "🎬 M3U8 Proxy Buffer v2.0 - Initial deployment"

# Crear repo en GitHub y luego:
git remote add origin https://github.com/TU-USUARIO/m3u8-proxy.git
git branch -M main
git push -u origin main
```

### 3️⃣ Desplegar en Render
```
1. Ir a: https://render.com/signup
2. Sign up with GitHub
3. Dashboard → New + → Web Service
4. Connect Repository → Seleccionar tu repo
5. Configurar:
   ├─ Name: m3u8-proxy-buffer
   ├─ Environment: Node
   ├─ Build Command: npm install
   ├─ Start Command: npm start
   └─ Plan: Free
6. Create Web Service
7. Esperar deploy (3-5 min)
```

### 4️⃣ Configurar Primer Canal
```
1. Abrir: https://m3u8-proxy-buffer.onrender.com
2. Panel "Add New Channel":
   ├─ Channel Name: ESPN HD
   ├─ Channel ID: ESPN_HD
   └─ M3U8 URL: https://tu-fuente-original.com/stream.m3u8
3. Click "Initialize Channel"
4. Esperar 30-40 segundos (buffer inicial)
5. Status debería cambiar a 🟢 Online
```

### 5️⃣ Probar el Stream
```
Opción A - En el panel:
   └─ Click "Play" en el canal

Opción B - En VLC:
   ├─ Media → Open Network Stream
   └─ Pegar: https://m3u8-proxy-buffer.onrender.com/proxy/ESPN_HD.m3u8

Opción C - Copiar URL:
   ├─ Click "Copy URL" en el canal
   └─ Usar en tu reproductor favorito
```

### 6️⃣ (Opcional) Evitar Sleep en Render
```
Plan Free se duerme tras 15 min sin actividad.

Solución 1 - UptimeRobot (Recomendado):
   1. Ir a: https://uptimerobot.com (gratis)
   2. Add Monitor → HTTP(s)
   3. URL: https://m3u8-proxy-buffer.onrender.com/health
   4. Interval: 5 minutos
   5. Save

Solución 2 - Cron Job:
   Crear tarea que haga curl cada 5 min

Solución 3 - Upgrade:
   Render Starter: $7/mes (nunca se duerme)
```

## 🎯 Verificación de Funcionamiento

### ✅ Servidor OK
```bash
curl https://m3u8-proxy-buffer.onrender.com/health
# Respuesta esperada:
# {"status":"ok","channels":1,"cachedSegments":...}
```

### ✅ Canal Activo
```bash
curl https://m3u8-proxy-buffer.onrender.com/api/channels
# Respuesta esperada:
# [{"id":"ESPN_HD","status":"online",...}]
```

### ✅ Stream Funcionando
```bash
curl -I https://m3u8-proxy-buffer.onrender.com/proxy/ESPN_HD.m3u8
# Respuesta esperada:
# HTTP/1.1 200 OK
# Content-Type: application/vnd.apple.mpegurl
```

## 🐛 Troubleshooting

### ❌ "Build failed" en Render
```
Causa: Node.js version incompatible
Solución: 
   1. En Render → Settings
   2. Environment → Add Environment Variable
   3. NODE_VERSION = 18.18.0
   4. Redeploy
```

### ❌ "Module not found" error
```
Causa: package.json no está en root
Solución:
   Verificar estructura:
   m3u8-proxy-buffer/
   ├── package.json  ← debe estar aquí
   ├── server.js
   └── public/
```

### ❌ Panel no carga
```
Causa: Carpeta public no existe
Solución:
   mkdir public
   # Copiar index.html a public/
```

### ❌ "Channel buffering" por más de 1 minuto
```
Causa: URL M3U8 original no accesible
Solución:
   1. Verificar URL en navegador
   2. Revisar logs en Render → Logs
   3. Probar con otra URL
```

### ❌ Stream se corta cada 30 segundos
```
Causa: Configuración del reproductor
Solución (HLS.js):
   const hls = new Hls({
     maxBufferLength: 30,
     liveSyncDuration: 3
   });
```

## 📊 Monitoreo Post-Deploy

### Métricas Importantes
- **Channels**: Número de canales activos
- **Cached Segments**: Segmentos en memoria (~500 máx)
- **Uptime**: Tiempo sin reiniciar
- **Memory**: Uso de RAM (máx ~400 MB en plan Free)

### Logs en Render
```
Dashboard → Tu servicio → Logs

Logs normales:
   ✅ Loaded 5 channels from storage
   🧹 Cleaned up 23 old segments

Logs de error:
   ❌ Error updating ESPN_HD: HTTP 403
   → Fuente bloqueada o caída
```

## 🎉 ¡Deployment Exitoso!

Si llegaste aquí, tu proxy está funcionando correctamente.

### Próximos Pasos:
- [ ] Añadir más canales
- [ ] Crear lista M3U para IPTV apps
- [ ] Configurar UptimeRobot
- [ ] Compartir URL con amigos/familia
- [ ] ⭐ Star el repo si te fue útil

### URLs Importantes:
- **Panel Admin**: https://m3u8-proxy-buffer.onrender.com
- **Health Check**: https://m3u8-proxy-buffer.onrender.com/health
- **API Docs**: Ver EXAMPLES.md
- **Soporte**: Abrir issue en GitHub

---

**¿Necesitas ayuda?**  
Consulta [README.md](README.md) → Sección "Troubleshooting"

**Deploy en producción: ✅ COMPLETADO**
