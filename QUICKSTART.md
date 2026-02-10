# ⚡ GUÍA DE INICIO RÁPIDO

## 🚀 Despliegue en 5 minutos

### Paso 1: Crear Repositorio GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/m3u8-proxy.git
git push -u origin main
```

### Paso 2: Desplegar en Render
1. Ve a [render.com](https://render.com) → Sign Up (gratis)
2. Click **"New +"** → **"Web Service"**
3. Conecta tu repo de GitHub
4. Configuración:
   - **Name**: m3u8-proxy-buffer
   - **Environment**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: Free
5. Click **"Create Web Service"**
6. Espera 3-5 minutos al despliegue

### Paso 3: Añadir tu primer canal
1. Abre tu URL de Render: `https://m3u8-proxy-buffer.onrender.com`
2. En el panel de admin:
   - **Channel Name**: ESPN HD
   - **Channel ID**: ESPN_HD
   - **M3U8 URL**: (tu URL original)
3. Click **"Initialize Channel"**
4. Espera 30-40 segundos (buffer inicial)
5. Click **"Play"** para previsualizar

### Paso 4: Copiar URL del Proxy
1. Click **"Copy URL"** en el canal
2. Usa la URL en VLC, JW Player, o tu app favorita:
   ```
   https://m3u8-proxy-buffer.onrender.com/proxy/ESPN_HD.m3u8
   ```

¡Listo! Tu canal ahora tiene buffer de 30 segundos y es más estable.

---

## 🎯 Prueba Rápida Local

Si quieres probar primero en tu PC:

```bash
# Instalar
npm install

# Ejecutar
npm start

# Abrir en navegador
http://localhost:3000
```

---

## 📝 Ejemplo Completo de Uso

### Añadir Canal:
```bash
curl -X POST http://localhost:3000/api/channels \
  -H "Content-Type: application/json" \
  -d '{
    "id": "ESPN_HD",
    "name": "ESPN HD",
    "url": "https://ejemplo.com/stream.m3u8"
  }'
```

### Ver Canales:
```bash
curl http://localhost:3000/api/channels
```

### Reproducir en VLC:
```
Ctrl+N → Pegar: http://localhost:3000/proxy/ESPN_HD.m3u8
```

---

## 🆘 Problemas Comunes

### "Channel buffering, please wait..."
→ Normal, espera 30-40 segundos después de añadir el canal

### Render se "duerme" tras 15 minutos
→ Usa [UptimeRobot](https://uptimerobot.com) (gratis) para hacer ping cada 5 min

### Canal se corta
→ La fuente original puede estar caída, verifica la URL

---

## 📚 Documentación Completa

- **[README.md](README.md)** - Guía completa
- **[ARCHITECTURE.md](ARCHITECTURE.md)** - Cómo funciona internamente
- **[EXAMPLES.md](EXAMPLES.md)** - Integraciones con VLC, JW Player, IPTV

---

## 🎉 ¡Felicidades!

Tu proxy M3U8 con buffer está funcionando. Ahora puedes:
- ✅ Estabilizar canales lentos
- ✅ Ocultar la IP de origen
- ✅ Saltarte bloqueos CORS
- ✅ Servir múltiples reproductores desde una fuente

**Deploy en Render: Gratis Forever** 🚀
