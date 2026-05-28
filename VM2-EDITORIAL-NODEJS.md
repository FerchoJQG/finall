# 🖥️ VM2 — Servidor Editorial (Backend Dinámico)
### Proyecto 17: Infraestructura de Noticias con CDN Simulado
> **SIS313 — USFX Chuquisaca | Semestre 1/2026**

---

## 📋 Ficha Técnica

| Campo              | Detalle                          |
|--------------------|----------------------------------|
| **Nombre de VM**   | `vm2-editorial`                  |
| **Rol**            | Servidor de aplicación Node.js + PM2 (contenido dinámico/API) |
| **Sistema Operativo** | Ubuntu Server 22.04 LTS        |
| **RAM**            | 1536 MB                          |
| **CPU**            | 2 vCPU                           |
| **Disco**          | 25 GB                            |
| **Interfaz de red** | 1 (VLAN Editorial)              |
| **IP**             | `192.168.10.10/24`               |
| **Gateway**        | `192.168.10.1` (VM1)             |
| **DNS**            | `192.168.10.1` (VM1-BIND9)       |
| **Estado**         | 🟢 Operativo                     |

---

## 🗺️ Rol en la Arquitectura

```
VLAN Editorial (192.168.10.0/24)
        │
  [VM2-Editorial]
  Node.js + PM2
  Puerto 3000 (API dinámica)
  Puerto 3001 (artículos)
        │
        └──► NGINX en VM3 hace proxy hacia aquí
             para peticiones /api/* y dinámicas
```

Esta VM es el **servidor de aplicación**. Aquí viven los artículos del portal, la API REST que entrega noticias en JSON, y la lógica de negocio dinámica. El servidor de caché (VM3) actúa como intermediario entre los usuarios y esta VM.

---

## ⚙️ Configuración Inicial del Sistema

### 1. Actualizar el sistema
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget vim git build-essential net-tools
```

### 2. Configurar hostname
```bash
sudo hostnamectl set-hostname vm2-editorial
```

### 3. Configurar IP estática (Netplan)
```bash
sudo vim /etc/netplan/00-installer-config.yaml
```

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.10.10/24]
      gateway4: 192.168.10.1
      nameservers:
        addresses: [192.168.10.1]
        search: [noticias.local]
```

```bash
sudo netplan apply
```

### 4. Verificar conectividad
```bash
ping -c 3 192.168.10.1
ping -c 3 google.com
dig www.noticias.local
```

---

## 🟢 Instalación de Node.js y PM2

### Instalar Node.js 20 LTS
```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

### Verificar versiones
```bash
node --version
npm --version
```

### Instalar PM2 globalmente
```bash
sudo npm install -g pm2
pm2 --version
```

---

## 📁 Estructura del Proyecto de Noticias

### Crear estructura de directorios
```bash
sudo mkdir -p /opt/noticias/{api,articulos,logs,backups}
sudo chown -R $USER:$USER /opt/noticias
```

### Estructura completa
```
/opt/noticias/
├── api/
│   ├── app.js          ← Servidor principal API
│   ├── package.json
│   └── routes/
│       ├── articulos.js
│       └── health.js
├── articulos/
│   ├── index.html      ← Portal de noticias
│   └── assets/
├── logs/
│   ├── api.log
│   └── error.log
└── backups/            ← Scripts de backup
```

---

## 🚀 Crear la Aplicación Node.js (API Dinámica)

### Inicializar proyecto
```bash
cd /opt/noticias/api
npm init -y
npm install express cors morgan
```

### Crear servidor principal
```bash
vim /opt/noticias/api/app.js
```

```javascript
const express = require('express');
const cors    = require('cors');
const morgan  = require('morgan');
const path    = require('path');
const fs      = require('fs');

const app  = express();
const PORT = process.env.PORT || 3000;

// Middlewares
app.use(cors());
app.use(morgan('combined'));
app.use(express.json());

// ─── Base de datos simulada de noticias ──────────────────────────
const noticias = [
  {
    id: 1,
    titulo: "Infraestructura tecnológica en USFX",
    categoria: "tecnologia",
    contenido: "La carrera de Ingeniería de Sistemas implementa nuevo centro de datos...",
    autor: "Redacción USFX",
    fecha: new Date().toISOString(),
    vistas: 1240
  },
  {
    id: 2,
    titulo: "Avances en redes de fibra óptica en Sucre",
    categoria: "tecnologia",
    contenido: "La ciudad de Sucre moderniza su infraestructura de telecomunicaciones...",
    autor: "Redacción TIC",
    fecha: new Date().toISOString(),
    vistas: 892
  },
  {
    id: 3,
    titulo: "Seguridad informática: mejores prácticas 2026",
    categoria: "seguridad",
    contenido: "Expertos recomiendan implementar hardening en todos los servidores...",
    autor: "Equipo de Seguridad",
    fecha: new Date().toISOString(),
    vistas: 3105
  }
];

// ─── Rutas API ────────────────────────────────────────────────────

// Health check
app.get('/health', (req, res) => {
  res.json({
    status:    'OK',
    servidor:  'vm2-editorial',
    timestamp: new Date().toISOString(),
    uptime:    process.uptime()
  });
});

// Todas las noticias
app.get('/api/noticias', (req, res) => {
  const { categoria } = req.query;
  const resultado = categoria
    ? noticias.filter(n => n.categoria === categoria)
    : noticias;
  res.json({ total: resultado.length, noticias: resultado });
});

// Noticia por ID
app.get('/api/noticias/:id', (req, res) => {
  const noticia = noticias.find(n => n.id === parseInt(req.params.id));
  if (!noticia) return res.status(404).json({ error: 'Noticia no encontrada' });
  res.json(noticia);
});

// Info del servidor
app.get('/api/info', (req, res) => {
  res.json({
    servidor:   'vm2-editorial',
    ip:         '192.168.10.10',
    rol:        'Servidor editorial dinámico',
    version:    '1.0.0',
    node:       process.version,
    timestamp:  new Date().toISOString()
  });
});

// ─── Iniciar servidor ─────────────────────────────────────────────
app.listen(PORT, '0.0.0.0', () => {
  console.log(`[VM2-Editorial] API corriendo en puerto ${PORT}`);
  console.log(`[VM2-Editorial] Health: http://192.168.10.10:${PORT}/health`);
});
```

---

## ⚙️ Gestión con PM2

### Iniciar la aplicación
```bash
cd /opt/noticias/api
pm2 start app.js --name "noticias-api" --log /opt/noticias/logs/api.log
```

### Verificar estado
```bash
pm2 status
pm2 logs noticias-api
pm2 monit
```

### Configurar inicio automático con systemd
```bash
pm2 startup systemd
# Copiar y ejecutar el comando que PM2 genera
pm2 save
```

### Comandos útiles de PM2
```bash
pm2 restart noticias-api    # Reiniciar
pm2 stop noticias-api       # Detener
pm2 delete noticias-api     # Eliminar proceso
pm2 logs --lines 50         # Ver últimas 50 líneas de log
pm2 reload noticias-api     # Recarga sin downtime
```

---

## 🔐 Hardening de SSH

### Editar configuración SSH
```bash
sudo vim /etc/ssh/sshd_config
```

```
Port 2222
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
AllowUsers tu_usuario
```

```bash
sudo systemctl restart ssh
```

### Verificar hardening
```bash
grep -E "^(Port|PermitRootLogin|PasswordAuthentication)" /etc/ssh/sshd_config
```

---

## 🔥 Firewall Local (UFW)

```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing

# SSH endurecido
sudo ufw allow from 192.168.30.0/24 to any port 2222 comment 'SSH solo desde Admin'

# API Node.js (solo desde VLAN Público y Admin)
sudo ufw allow from 192.168.20.0/24 to any port 3000 comment 'API desde Cache'
sudo ufw allow from 192.168.30.0/24 to any port 3000 comment 'API desde Admin'

sudo ufw enable
sudo ufw status verbose
```

---

## 💾 Script de Backup de Artículos

### Crear script
```bash
vim /opt/noticias/backups/backup_editorial.sh
```

```bash
#!/bin/bash
# ─────────────────────────────────────────
# Backup de contenido editorial - VM2
# Proyecto 17 SIS313 USFX
# ─────────────────────────────────────────

FECHA=$(date +%Y%m%d_%H%M%S)
ORIGEN="/opt/noticias"
DESTINO="/opt/noticias/backups"
ARCHIVO="backup_editorial_${FECHA}.tar.gz"
LOG="/opt/noticias/logs/backup.log"

echo "[$(date)] Iniciando backup..." | tee -a "$LOG"

# Crear backup comprimido (excluir carpeta backups misma)
tar -czf "${DESTINO}/${ARCHIVO}" \
    --exclude="${ORIGEN}/backups" \
    --exclude="${ORIGEN}/logs" \
    "${ORIGEN}/api" \
    "${ORIGEN}/articulos"

# Verificar integridad
if tar -tzf "${DESTINO}/${ARCHIVO}" > /dev/null 2>&1; then
    TAMANIO=$(du -sh "${DESTINO}/${ARCHIVO}" | cut -f1)
    echo "[$(date)] ✅ Backup exitoso: ${ARCHIVO} (${TAMANIO})" | tee -a "$LOG"
else
    echo "[$(date)] ❌ ERROR: Backup corrompido!" | tee -a "$LOG"
    exit 1
fi

# Rotación: conservar solo los últimos 7 backups
ls -t "${DESTINO}"/backup_editorial_*.tar.gz | tail -n +8 | xargs rm -f
echo "[$(date)] Backups conservados: $(ls ${DESTINO}/backup_editorial_*.tar.gz | wc -l)" | tee -a "$LOG"
```

```bash
chmod +x /opt/noticias/backups/backup_editorial.sh
```

### Programar con cron (backup diario a las 02:00)
```bash
crontab -e
# Agregar:
0 2 * * * /opt/noticias/backups/backup_editorial.sh
```

---

## 👤 Usuarios y Permisos

```bash
# Crear usuario dedicado para la app
sudo useradd -m -s /bin/bash noticias-app
sudo usermod -aG sudo noticias-app

# Asignar permisos al directorio
sudo chown -R noticias-app:noticias-app /opt/noticias
sudo chmod -R 750 /opt/noticias
sudo chmod -R 640 /opt/noticias/logs

# Verificar permisos
ls -la /opt/noticias/
```

---

## ✅ Verificaciones Finales (para el parcial)

```bash
# 1. Node.js y PM2
node --version && pm2 --version

# 2. App corriendo
pm2 status

# 3. API respondiendo
curl http://localhost:3000/health
curl http://localhost:3000/api/noticias
curl http://localhost:3000/api/info

# 4. Desde otra VM (reemplazar IP)
curl http://192.168.10.10:3000/health

# 5. Firewall activo
sudo ufw status verbose

# 6. SSH endurecido
grep -E "^(Port|PermitRootLogin)" /etc/ssh/sshd_config

# 7. Permisos de directorios
ls -la /opt/noticias/

# 8. Backup funcional
/opt/noticias/backups/backup_editorial.sh
ls -lh /opt/noticias/backups/

# 9. PM2 con autostart
pm2 list
systemctl status pm2-$USER
```

---

## 🚨 Comandos de Emergencia

```bash
# Si la API no responde
pm2 logs noticias-api --lines 30
pm2 restart noticias-api

# Verificar puerto en uso
ss -tlnp | grep 3000
sudo lsof -i :3000

# Reiniciar desde cero
pm2 delete noticias-api
cd /opt/noticias/api && pm2 start app.js --name "noticias-api"

# Ver logs del sistema
sudo journalctl -f
```

---

*Proyecto 17 — SIS313 USFX | VM2 Servidor Editorial*
