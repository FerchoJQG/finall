# 🎯 Guía de Muestra — Segundo Parcial SIS313
### Proyecto 17: Infraestructura de Noticias con CDN Simulado
> **Universidad San Francisco Xavier de Chuquisaca | Semestre 1/2026**
> **Docente:** Ing. Marcelo Quispe Ortega | **Fecha:** 29 de mayo de 2026

---

## ⚠️ Entregables Obligatorios en eCampus (antes de las 09:00)

> Los grupos que **no suban estos 3 documentos** antes de las 09:00 **no podrán defender** y obtienen **0 puntos**.

| # | Documento | Máx. páginas | Estado |
|---|-----------|:---:|:---:|
| 1 | Tabla de infraestructura actualizada | 1 | ☐ |
| 2 | Bitácora de avance (mínimo 3 entradas) | 1 | ☐ |
| 3 | Diagrama de arquitectura con leyenda de estado | 1 | ☐ |

---

## 📋 Tabla de Infraestructura

> *Llevar impresa o en PDF listo para mostrar al docente al inicio de la presentación.*

| VM | Nombre | Rol | SO | IP | Estado |
|----|--------|-----|----|----|:------:|
| VM1 | `vm1-router` | Router Linux + DNS BIND9 + Firewall UFW | Ubuntu 22.04 | 192.168.10.1 / 192.168.20.1 / 192.168.30.1 | 🟢 Operativo |
| VM2 | `vm2-editorial` | Servidor Node.js + PM2 (API dinámica) | Ubuntu 22.04 | 192.168.10.10 | 🟢 Operativo |
| VM3 | `vm3-cache` | NGINX Proxy Inverso + Caché + Fail2ban | Ubuntu 22.04 | 192.168.20.10 | 🟢 Operativo |
| VM4 | `vm4-admin` | Administración + Monitoreo + Backups remotos | Ubuntu 22.04 | 192.168.30.10 | 🟢 Operativo |

---

## 📓 Bitácora de Avance

> Mínimo 3 entradas. Completar con datos reales del grupo.

| # | Fecha | Actividad realizada | Responsable | Dificultad superada |
|---|-------|---------------------|-------------|---------------------|
| 1 | DD/MM/2026 | Creación de las 4 VMs en VirtualBox y configuración de interfaces de red por VLAN | [Nombre] | Las IPs estáticas con Netplan requerían reiniciar el servicio de red correctamente con `sudo netplan apply` |
| 2 | DD/MM/2026 | Instalación y configuración de BIND9 en VM1. Creación de zonas directa e inversa para `noticias.local` | [Nombre] | Los registros de zona inversa fallaban por la sintaxis del archivo PTR; se corrigió con `named-checkzone` |
| 3 | DD/MM/2026 | Despliegue de aplicación Node.js + PM2 en VM2. Configuración de NGINX como proxy inverso en VM3 | [Nombre] | PM2 no persistía al reiniciar; se solucionó con `pm2 startup systemd` + `pm2 save` |
| 4 | DD/MM/2026 | Configuración de Fail2ban en VM3 para bloquear escaneos de rutas administrativas | [Nombre] | El filtro personalizado de `nginx-botsearch` requería ajustar la regex para el formato de logs de NGINX |
| 5 | DD/MM/2026 | Implementación de scripts de backup remoto y menú de administración en VM4 | [Nombre] | El SCP entre VMs sin contraseña requería copiar claves SSH correctamente con `ssh-copy-id` |

---

## 🗺️ Diagrama de Arquitectura

```
                        ┌─────────────────────────────────────────────────────┐
                        │          PROYECTO 17 — CDN Simulado de Noticias     │
                        │               SIS313 USFX | 2026                   │
                        └─────────────────────────────────────────────────────┘

                                         Internet
                                             │
                                        [NAT - VirtualBox]
                                             │
                          ┌──────────────────┴──────────────────────┐
                          │          VM1 — vm1-router                │  🟢 OPERATIVO
                          │  Router Linux · BIND9 DNS · UFW Firewall │
                          │  192.168.10.1 / .20.1 / .30.1           │
                          └────────────┬──────────┬─────────────────┘
                                       │          │
                    ┌──────────────────┘          └──────────────────┐
                    │                                                  │
        ┌───────────┴─────────────┐               ┌──────────────────┴───────────┐
        │   VLAN Editorial        │               │      VLAN Público             │
        │   192.168.10.0/24       │               │      192.168.20.0/24          │
        │                         │               │                               │
        │  ┌─────────────────┐    │               │   ┌─────────────────────┐    │
        │  │  VM2-editorial  │    │               │   │    VM3-cache        │    │  🟢 OPERATIVO
        │  │  Node.js + PM2  │◄───┼───────────────┼───│  NGINX Proxy Inv.  │    │
        │  │  API Dinámica   │    │               │   │  Caché + Fail2ban  │    │
        │  │  :3000          │    │               │   │  :80               │◄───┼── Usuarios
        │  └─────────────────┘    │               │   └─────────────────────┘    │
        │   🟢 OPERATIVO          │               │                               │
        └─────────────────────────┘               └───────────────────────────────┘
                                                                │
                                              ┌─────────────────┘
                                              │    VLAN Admin
                                              │    192.168.30.0/24
                                              │
                                   ┌──────────┴──────────┐
                                   │    VM4-admin        │  🟢 OPERATIVO
                                   │  Monitoreo          │
                                   │  Backups remotos    │
                                   │  Menú interactivo   │
                                   │  192.168.30.10      │
                                   └─────────────────────┘

LEYENDA:
  🟢 Operativo     = Servicio funcionando y verificado
  🟡 En config.    = Instalado, pendiente de ajustes finales
  ⚫ Pendiente     = No iniciado aún

FLUJO DE DATOS:
  Usuario → VM3:80 → [estático: responde directo]
                   → [/api/*: proxy → VM2:3000 → responde]
  Admin   → VM4 → SSH a cualquier VM → gestión y monitoreo
  DNS     → VM1:53 → resuelve www / static / api / admin .noticias.local
```

---

## ⏱️ Cronograma de los 10 Minutos — Guión de Presentación

> **Ensayar en casa con cronómetro. El docente corta exactamente a los 10 minutos.**

---

### 🔵 APERTURA — 30 segundos

**Quién habla:** Integrante 1 (presentador del grupo)

**Guión:**
> *"Buenos días/tardes Ingeniero. Somos el Grupo [N], presentamos el **Proyecto 17: Infraestructura de Noticias con CDN Simulado**. Contamos con 4 VMs en VirtualBox simulando 3 VLANs segmentadas: editorial, pública y de administración. El portal sirve contenido estático desde NGINX en VM3 y delega las peticiones dinámicas a Node.js en VM2. Procedemos con la demostración."*

**Entregar al docente:** Tabla de infraestructura + Bitácora + Diagrama impresos.

---

### 🟢 HITO 1 — Infraestructura Base (1 minuto)

**Objetivo:** Demostrar que las 4 VMs están encendidas, con IPs correctas y conectividad.

**Comandos a ejecutar (tener terminales listas):**

```bash
# En VM1 — mostrar IPs de las 3 VLANs
ip addr show | grep "inet "

# Ping cruzado desde VM1
ping -c 3 192.168.10.10   # → VM2
ping -c 3 192.168.20.10   # → VM3
ping -c 3 192.168.30.10   # → VM4

# SSH activo en VM1
sudo systemctl status ssh --no-pager
```

**Qué decir:**
> *"Tenemos 4 VMs operativas con IPs estáticas en 3 VLANs distintas. El ping cruzado confirma conectividad inter-VLAN a través del router Linux en VM1."*

---

### 🟡 HITO 2 — Servicios Core (4 minutos)

**Objetivo:** Demostrar DNS (T7) y Proxy Inverso/Caché (T4) funcionando en vivo.

#### Parte 1 — DNS con BIND9 (2 minutos)

```bash
# Desde VM4-Admin o cualquier VM, verificar todos los subdominios
dig @192.168.10.1 www.noticias.local
dig @192.168.10.1 static.noticias.local
dig @192.168.10.1 api.noticias.local

# Resolución inversa
dig @192.168.10.1 -x 192.168.10.10

# BIND9 corriendo
sudo systemctl status bind9 --no-pager
```

**Qué decir:**
> *"DNS BIND9 en VM1 resuelve los tres subdominios del portal: `www`, `static` y `api`, todos apuntando a la IP del proxy en VM3. También funciona la resolución inversa."*

#### Parte 2 — NGINX Proxy Inverso + Caché (2 minutos)

```bash
# Desde VM3 o VM4 — demostrar portal principal
curl -I http://192.168.20.10/               # Cabeceras de respuesta estática
curl http://192.168.20.10/nginx-health      # Health del proxy

# Demostrar proxy hacia VM2
curl http://192.168.20.10/api/noticias      # Pasa por proxy → VM2
curl -I http://192.168.20.10/api/noticias   # Ver X-Cache-Status

# Demostrar contenido estático directo
curl http://192.168.20.10/static/           # Servido por NGINX sin tocar VM2

# En navegador (si se puede mostrar)
# http://www.noticias.local → Portal completo
```

**Qué decir:**
> *"NGINX en VM3 actúa como CDN simulado: sirve estáticos directamente en caché y reenvía las peticiones `/api/*` a Node.js en VM2. El encabezado `X-Cache-Status` confirma el comportamiento del caché. El portal muestra las noticias cargadas dinámicamente desde la API."*

---

### 🔴 HITO 3 — Seguridad y Hardening (1 minuto 30 segundos)

**Objetivo:** Demostrar SSH endurecido, firewall y Fail2ban.

```bash
# SSH endurecido (en cualquier VM)
grep -E "^(Port|PermitRootLogin|PasswordAuthentication)" /etc/ssh/sshd_config

# Firewall activo — VM3 (la más expuesta)
sudo ufw status verbose

# Fail2ban activo y con jails
sudo fail2ban-client status
sudo fail2ban-client status nginx-botsearch

# Simular escaneo de ruta admin (para demostrar)
curl http://192.168.20.10/admin        # Debe devolver 403
curl http://192.168.20.10/wp-admin     # Debe devolver 403

# Usuarios diferenciados
ls -la /opt/noticias/      # VM2 — usuario noticias-app
ls -la /opt/admin/scripts/ # VM4 — usuario adminsis313
```

**Qué decir:**
> *"SSH está en puerto 2222 sin acceso root y solo por clave pública en todas las VMs. UFW activo con política de denegación por defecto. Fail2ban en VM3 monitorea escaneos de rutas administrativas y las bloquea automáticamente. Los directorios críticos tienen permisos 750 con usuarios dedicados no-root."*

---

### 🟣 HITO 4 — Planificación y Defensa (2 minutos)

**Objetivo:** Mostrar documentación y defensa individual breve.

#### Mostrar diagrama (30 seg)
> *"El diagrama refleja el estado actual: las 4 VMs operativas, las 3 VLANs segmentadas y el flujo de datos desde el usuario hasta la API pasando por el proxy."*

#### Mostrar bitácora (20 seg)
> *"La bitácora tiene [N] entradas. Destacamos que el reto mayor fue [mencionar la dificultad real más interesante]."*

#### Defensa individual (~15 seg por persona)

Cada integrante dice:

| Integrante | Guión sugerido |
|------------|----------------|
| **[Nombre 1]** | *"Yo configuré VM1: el router Linux con IP forwarding, NAT con iptables y el servidor DNS BIND9 con las zonas directa e inversa."* |
| **[Nombre 2]** | *"Yo desplegué VM2: la aplicación Node.js con Express, la configuré con PM2 para autostart y definí la API de noticias con sus rutas."* |
| **[Nombre 3]** | *"Yo configuré VM3: NGINX como proxy inverso con caché, los bloques de contenido estático vs dinámico, y Fail2ban con el filtro personalizado."* |
| **[Nombre 4]** | *"Yo administré VM4: los scripts de monitoreo, el menú interactivo de administración y el sistema de backups remotos con cron."* |

---

## 📊 Rúbrica y Puntaje Esperado

| Hito | Criterio | Pts totales | Puntaje esperado |
|------|----------|:-----------:|:----------------:|
| **Hito 1** | Infraestructura base y conectividad | 20 | **18–20** |
| | VMs levantadas (≥60%) y accesibles | 8 | 8 |
| | Red configurada y ping funcional | 7 | 7 |
| | Tabla de infraestructura entregada | 5 | 5 |
| **Hito 2** | Servicios core en ejecución | 35 | **33–35** |
| | DNS (T7) operativo y verificado | 17 | 17 |
| | Proxy Inverso/Caché (T4) operativo | 17 | 17 |
| | Integración coherente entre ambos | 1 | 1 |
| **Hito 3** | Seguridad y hardening inicial | 25 | **23–25** |
| | SSH endurecido | 10 | 10 |
| | Firewall activo y restrictivo (UFW) | 10 | 10 |
| | Usuarios y permisos diferenciados | 5 | 5 |
| **Hito 4** | Planificación y defensa | 20 | **18–20** |
| | Diagrama con leyenda de estado | 5 | 5 |
| | Bitácora (3+ entradas) | 5 | 5 |
| | Defensa grupal clara | 10 | 8–10 |
| **TOTAL** | | **100** | **92–100** |

---

## ✅ Checklist de Llegada el Día del Parcial

### Antes de salir de casa/laboratorio:

- [ ] Las **4 VMs están encendidas** en VirtualBox y se pueden ver las IPs
- [ ] **NGINX** en VM3 responde: `curl http://192.168.20.10/`
- [ ] **Node.js/PM2** en VM2 corre: `pm2 status`
- [ ] **BIND9** en VM1 resuelve: `dig @192.168.10.1 www.noticias.local`
- [ ] **Fail2ban** en VM3 activo: `sudo fail2ban-client status`
- [ ] **UFW activo** en todas las VMs: `sudo ufw status`
- [ ] **SSH endurecido** verificado: `grep Port /etc/ssh/sshd_config`
- [ ] **3 documentos subidos a eCampus** antes de las 09:00
- [ ] **Terminales abiertas**: una por VM, con el historial de comandos útil
- [ ] **Navegador apuntando** a `http://192.168.20.10/` con el portal cargado
- [ ] **Cronómetro ensayado**: la presentación cabe en 10 minutos

### En el sorteo (10:00):
- [ ] Todo el grupo presente 5 minutos antes del horario asignado
- [ ] Laptops con las VMs **ya encendidas** para entrar directo a presentar

---

## 🚨 Plan B — Si Algo Falla en la Presentación

| Fallo | Acción inmediata |
|-------|-----------------|
| NGINX caído | `sudo systemctl restart nginx` → `sudo nginx -t` |
| PM2/Node.js caído | `pm2 restart noticias-api` o `cd /opt/noticias/api && pm2 start app.js` |
| BIND9 caído | `sudo systemctl restart bind9` → `sudo named-checkconf` |
| DNS no resuelve | Usar IPs directas para demostrar (`curl http://192.168.10.10:3000/health`) |
| VM apagada | Encender rápido desde VirtualBox GUI, servicios arrancan solos (si `pm2 save` y `systemctl enable` están hechos) |
| Fail2ban te baneó | `sudo fail2ban-client set nginx-botsearch unbanip TU_IP` |

---

## 📌 Comandos Más Importantes — Hoja de Referencia Rápida

```bash
# ─── HITO 1: Infraestructura ─────────────────────────────────
ip addr show                          # Ver IPs de todas las interfaces
ip route show                         # Ver tabla de rutas
ping -c 3 192.168.XX.XX               # Ping entre VMs
sudo systemctl status ssh --no-pager  # SSH activo

# ─── HITO 2: Servicios Core ──────────────────────────────────
# DNS
dig @192.168.10.1 www.noticias.local
dig @192.168.10.1 static.noticias.local
dig @192.168.10.1 api.noticias.local
dig @192.168.10.1 -x 192.168.10.10   # Inversa
sudo systemctl status bind9 --no-pager

# NGINX / Proxy
sudo nginx -t
sudo systemctl status nginx --no-pager
curl http://192.168.20.10/
curl http://192.168.20.10/api/noticias
curl -I http://192.168.20.10/api/noticias   # Ver X-Cache-Status
curl http://192.168.20.10/nginx-health

# Node.js / PM2
pm2 status
pm2 logs noticias-api --lines 10
curl http://192.168.10.10:3000/health
curl http://192.168.10.10:3000/api/noticias

# ─── HITO 3: Seguridad ───────────────────────────────────────
grep -E "^(Port|PermitRootLogin|PasswordAuthentication)" /etc/ssh/sshd_config
sudo ufw status verbose
sudo fail2ban-client status
sudo fail2ban-client status nginx-botsearch
ls -la /opt/noticias/
ls -la /opt/admin/scripts/

# ─── HITO 4: Documentación ───────────────────────────────────
cat /opt/admin/logs/monitor_$(date +%Y%m%d).log
ls -lh /opt/admin/backups/
crontab -l
```

---

*Proyecto 17 — SIS313 USFX 2026 | Guía Segundo Parcial*
