# 🖥️ VM4 — Administración / Monitoreo
### Proyecto 17: Infraestructura de Noticias con CDN Simulado
> **SIS313 — USFX Chuquisaca | Semestre 1/2026**

---

## 📋 Ficha Técnica

| Campo              | Detalle                                         |
|--------------------|-------------------------------------------------|
| **Nombre de VM**   | `vm4-admin`                                     |
| **Rol**            | Servidor de administración + Monitoreo + Backups remotos |
| **Sistema Operativo** | Ubuntu Server 22.04 LTS                      |
| **RAM**            | 1024 MB                                         |
| **CPU**            | 1 vCPU                                          |
| **Disco**          | 25 GB                                           |
| **Interfaz de red** | 1 (VLAN Admin)                                 |
| **IP**             | `192.168.30.10/24`                              |
| **Gateway**        | `192.168.30.1` (VM1)                            |
| **DNS**            | `192.168.10.1` (VM1-BIND9)                      |
| **Estado**         | 🟢 Operativo                                    |

---

## 🗺️ Rol en la Arquitectura

```
VLAN Admin (192.168.30.0/24)
        │
  [VM4-Admin]
  ├── Script de monitoreo de toda la infraestructura
  ├── Backup remoto de VM2 (editorial)
  ├── Menú interactivo de administración
  └── Health checks automatizados (cron)

  Solo esta VM tiene acceso SSH completo a las demás
  (política de firewall en todas las VMs)
```

Esta VM actúa como el **panel de control** de toda la infraestructura. Desde aquí el administrador monitorea el estado de todos los servicios, ejecuta backups remotos y gestiona la red. Es la única VM de la VLAN Admin, lo que la hace una zona de acceso privilegiado.

---

## ⚙️ Configuración Inicial del Sistema

### 1. Actualizar el sistema
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget vim git net-tools nmap dnsutils bc
```

### 2. Configurar hostname
```bash
sudo hostnamectl set-hostname vm4-admin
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
      addresses: [192.168.30.10/24]
      gateway4: 192.168.30.1
      nameservers:
        addresses: [192.168.10.1]
        search: [noticias.local]
```

```bash
sudo netplan apply
```

### 4. Verificar conectividad completa
```bash
ping -c 3 192.168.10.1    # VM1-Router
ping -c 3 192.168.10.10   # VM2-Editorial
ping -c 3 192.168.20.10   # VM3-Cache
dig www.noticias.local @192.168.10.1
```

---

## 🔑 Configurar Acceso SSH sin Contraseña a las Demás VMs

Esta VM necesita acceso SSH a las otras para ejecutar monitoreo y backups remotos.

### Generar par de claves
```bash
ssh-keygen -t ed25519 -C "vm4-admin-sis313" -f ~/.ssh/id_ed25519 -N ""
```

### Copiar clave pública a cada VM
```bash
# A VM1
ssh-copy-id -p 2222 usuario@192.168.10.1

# A VM2
ssh-copy-id -p 2222 usuario@192.168.10.10

# A VM3
ssh-copy-id -p 2222 usuario@192.168.20.10
```

### Probar acceso sin contraseña
```bash
ssh -p 2222 usuario@192.168.10.10 "hostname && ip addr | grep inet"
ssh -p 2222 usuario@192.168.20.10 "nginx -v && pm2 list 2>/dev/null || echo 'No PM2'"
```

---

## 📊 Script de Monitoreo de Infraestructura

### Crear directorio de scripts
```bash
sudo mkdir -p /opt/admin/{scripts,logs,backups,reportes}
sudo chown -R $USER:$USER /opt/admin
```

### Script principal de monitoreo
```bash
vim /opt/admin/scripts/monitor_infraestructura.sh
```

```bash
#!/bin/bash
# ═══════════════════════════════════════════════════════════════
#  MONITOR DE INFRAESTRUCTURA — Proyecto 17 SIS313 USFX
#  VM4-Admin | Verifica todos los servicios de la red
# ═══════════════════════════════════════════════════════════════

# ─── Colores ─────────────────────────────────────────────────
VERDE='\033[0;32m'
ROJO='\033[0;31m'
AMARILLO='\033[1;33m'
AZUL='\033[0;34m'
CYAN='\033[0;36m'
BOLD='\033[1m'
RESET='\033[0m'

LOG="/opt/admin/logs/monitor_$(date +%Y%m%d).log"
ERRORES=0

# ─── Función de estado ────────────────────────────────────────
check() {
    local nombre="$1"
    local cmd="$2"
    printf "  %-35s" "$nombre"
    if eval "$cmd" > /dev/null 2>&1; then
        echo -e "${VERDE}✅ OK${RESET}"
        echo "[$(date +%H:%M:%S)] OK    - $nombre" >> "$LOG"
    else
        echo -e "${ROJO}❌ FALLA${RESET}"
        echo "[$(date +%H:%M:%S)] ERROR - $nombre" >> "$LOG"
        ((ERRORES++))
    fi
}

# ─── Cabecera ────────────────────────────────────────────────
clear
echo -e "${BOLD}${AZUL}"
echo "  ╔══════════════════════════════════════════════════════╗"
echo "  ║    MONITOR DE INFRAESTRUCTURA — SIS313 USFX 2026    ║"
echo "  ║          Proyecto 17: CDN Simulado de Noticias       ║"
echo "  ╚══════════════════════════════════════════════════════╝"
echo -e "${RESET}"
echo -e "  ${CYAN}Fecha/Hora:${RESET} $(date '+%d/%m/%Y %H:%M:%S')"
echo -e "  ${CYAN}Monitor desde:${RESET} vm4-admin (192.168.30.10)"
echo ""

# ─── VM1: Router / DNS / Firewall ────────────────────────────
echo -e "${BOLD}${AMARILLO}━━━ VM1 — Router / DNS / Firewall (192.168.10.1) ━━━${RESET}"
check "Ping a VM1-Router"          "ping -c 1 -W 2 192.168.10.1"
check "SSH activo en VM1"          "nc -z -w 3 192.168.10.1 2222"
check "DNS: www.noticias.local"    "dig @192.168.10.1 www.noticias.local +short | grep -q '.'"
check "DNS: static.noticias.local" "dig @192.168.10.1 static.noticias.local +short | grep -q '.'"
check "DNS: api.noticias.local"    "dig @192.168.10.1 api.noticias.local +short | grep -q '.'"
check "DNS: resolución inversa"    "dig @192.168.10.1 -x 192.168.10.10 +short | grep -q '.'"
echo ""

# ─── VM2: Servidor Editorial ──────────────────────────────────
echo -e "${BOLD}${AMARILLO}━━━ VM2 — Servidor Editorial Node.js (192.168.10.10) ━━━${RESET}"
check "Ping a VM2-Editorial"       "ping -c 1 -W 2 192.168.10.10"
check "SSH activo en VM2"          "nc -z -w 3 192.168.10.10 2222"
check "API Node.js puerto 3000"    "nc -z -w 3 192.168.10.10 3000"
check "Health check API"           "curl -sf http://192.168.10.10:3000/health | grep -q OK"
check "Ruta /api/noticias OK"      "curl -sf http://192.168.10.10:3000/api/noticias | grep -q noticias"
echo ""

# ─── VM3: Cache / NGINX / Fail2ban ──────────────────────────
echo -e "${BOLD}${AMARILLO}━━━ VM3 — Cache NGINX + Fail2ban (192.168.20.10) ━━━${RESET}"
check "Ping a VM3-Cache"           "ping -c 1 -W 2 192.168.20.10"
check "SSH activo en VM3"          "nc -z -w 3 192.168.20.10 2222"
check "NGINX puerto 80"            "nc -z -w 3 192.168.20.10 80"
check "Portal principal"           "curl -sf http://192.168.20.10/ | grep -qi noticias"
check "Proxy /api/noticias"        "curl -sf http://192.168.20.10/api/noticias | grep -q noticias"
check "Contenido /static/"         "curl -sf http://192.168.20.10/static/ | grep -qi estatico"
check "NGINX health endpoint"      "curl -sf http://192.168.20.10/nginx-health | grep -q OK"
echo ""

# ─── Resumen ─────────────────────────────────────────────────
echo -e "${BOLD}━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━${RESET}"
if [ "$ERRORES" -eq 0 ]; then
    echo -e "  ${VERDE}${BOLD}✅ TODOS LOS SERVICIOS OPERATIVOS${RESET}"
    echo -e "  ${CYAN}Infraestructura 100% funcional${RESET}"
else
    echo -e "  ${ROJO}${BOLD}⚠️  $ERRORES SERVICIO(S) CON PROBLEMAS${RESET}"
    echo -e "  ${AMARILLO}Revisar log: $LOG${RESET}"
fi
echo -e "  Log guardado en: ${CYAN}$LOG${RESET}"
echo ""
```

```bash
chmod +x /opt/admin/scripts/monitor_infraestructura.sh
```

### Ejecutar monitor
```bash
/opt/admin/scripts/monitor_infraestructura.sh
```

---

## 🖥️ Menú Interactivo de Administración

```bash
vim /opt/admin/scripts/menu_admin.sh
```

```bash
#!/bin/bash
# ═══════════════════════════════════════════════════════════════
#  MENÚ DE ADMINISTRACIÓN — Proyecto 17 SIS313 USFX
# ═══════════════════════════════════════════════════════════════

VERDE='\033[0;32m'; ROJO='\033[0;31m'; CYAN='\033[0;36m'
AZUL='\033[1;34m';  BOLD='\033[1m';    RESET='\033[0m'

mostrar_menu() {
    clear
    echo -e "${BOLD}${AZUL}"
    echo "  ╔══════════════════════════════════════════════════╗"
    echo "  ║   ADMINISTRACIÓN — Noticias CDN · SIS313 USFX   ║"
    echo "  ╚══════════════════════════════════════════════════╝"
    echo -e "${RESET}"
    echo -e "  ${CYAN}[1]${RESET}  Monitorear toda la infraestructura"
    echo -e "  ${CYAN}[2]${RESET}  Ver estado de servicios (resumen rápido)"
    echo -e "  ${CYAN}[3]${RESET}  Ejecutar backup de contenido editorial"
    echo -e "  ${CYAN}[4]${RESET}  Ver logs de NGINX en VM3"
    echo -e "  ${CYAN}[5]${RESET}  Ver IPs bloqueadas por Fail2ban"
    echo -e "  ${CYAN}[6]${RESET}  Consultar API de noticias"
    echo -e "  ${CYAN}[7]${RESET}  Verificar DNS (todos los subdominios)"
    echo -e "  ${CYAN}[8]${RESET}  Ver últimos backups"
    echo -e "  ${CYAN}[9]${RESET}  Conectar SSH a una VM"
    echo -e "  ${ROJO}[0]${RESET}  Salir"
    echo ""
    echo -n "  Seleccione una opción: "
}

opcion_1() {
    echo -e "${CYAN}Ejecutando monitor...${RESET}"
    /opt/admin/scripts/monitor_infraestructura.sh
    read -p "  Presione ENTER para continuar..."
}

opcion_2() {
    echo -e "${BOLD}Estado rápido de servicios:${RESET}"
    echo ""
    for ip_port in "192.168.10.1:2222:VM1-Router-SSH" \
                   "192.168.10.10:2222:VM2-SSH" \
                   "192.168.10.10:3000:VM2-NodeJS-API" \
                   "192.168.20.10:80:VM3-NGINX" \
                   "192.168.20.10:2222:VM3-SSH"; do
        IFS=':' read -r ip port nombre <<< "$ip_port"
        if nc -z -w 2 "$ip" "$port" 2>/dev/null; then
            echo -e "  ${VERDE}✅ ${nombre}${RESET} (${ip}:${port})"
        else
            echo -e "  ${ROJO}❌ ${nombre}${RESET} (${ip}:${port})"
        fi
    done
    echo ""
    read -p "  Presione ENTER para continuar..."
}

opcion_3() {
    echo -e "${CYAN}Ejecutando backup remoto de VM2...${RESET}"
    /opt/admin/scripts/backup_remoto.sh
    read -p "  Presione ENTER para continuar..."
}

opcion_4() {
    echo -e "${CYAN}Últimas 30 líneas de access.log en VM3:${RESET}"
    ssh -p 2222 usuario@192.168.20.10 "sudo tail -30 /var/log/nginx/noticias_access.log"
    echo ""
    read -p "  Presione ENTER para continuar..."
}

opcion_5() {
    echo -e "${CYAN}IPs baneadas por Fail2ban en VM3:${RESET}"
    ssh -p 2222 usuario@192.168.20.10 "sudo fail2ban-client status nginx-botsearch 2>/dev/null || echo 'Fail2ban no activo'"
    echo ""
    read -p "  Presione ENTER para continuar..."
}

opcion_6() {
    echo -e "${CYAN}Consultando API de noticias:${RESET}"
    echo ""
    curl -s http://192.168.10.10:3000/api/noticias | python3 -m json.tool 2>/dev/null \
        || curl -s http://192.168.10.10:3000/api/noticias
    echo ""
    read -p "  Presione ENTER para continuar..."
}

opcion_7() {
    echo -e "${CYAN}Verificando DNS para todos los subdominios:${RESET}"
    echo ""
    for sub in www static api admin; do
        result=$(dig @192.168.10.1 ${sub}.noticias.local +short 2>/dev/null)
        if [ -n "$result" ]; then
            echo -e "  ${VERDE}✅${RESET} ${sub}.noticias.local → ${result}"
        else
            echo -e "  ${ROJO}❌${RESET} ${sub}.noticias.local → Sin respuesta"
        fi
    done
    echo ""
    read -p "  Presione ENTER para continuar..."
}

opcion_8() {
    echo -e "${CYAN}Backups disponibles:${RESET}"
    ls -lh /opt/admin/backups/ 2>/dev/null || echo "  No hay backups aún"
    echo ""
    read -p "  Presione ENTER para continuar..."
}

opcion_9() {
    echo -e "${CYAN}¿A qué VM conectar?${RESET}"
    echo "  [1] VM1-Router    (192.168.10.1)"
    echo "  [2] VM2-Editorial (192.168.10.10)"
    echo "  [3] VM3-Cache     (192.168.20.10)"
    echo -n "  Opción: "
    read vm_opcion
    case $vm_opcion in
        1) ssh -p 2222 usuario@192.168.10.1 ;;
        2) ssh -p 2222 usuario@192.168.10.10 ;;
        3) ssh -p 2222 usuario@192.168.20.10 ;;
        *) echo "Opción inválida" ;;
    esac
}

# ─── Loop principal ──────────────────────────────────────────
while true; do
    mostrar_menu
    read opcion
    case $opcion in
        1) opcion_1 ;;
        2) opcion_2 ;;
        3) opcion_3 ;;
        4) opcion_4 ;;
        5) opcion_5 ;;
        6) opcion_6 ;;
        7) opcion_7 ;;
        8) opcion_8 ;;
        9) opcion_9 ;;
        0) echo -e "${VERDE}Saliendo...${RESET}"; exit 0 ;;
        *) echo -e "${ROJO}Opción inválida${RESET}"; sleep 1 ;;
    esac
done
```

```bash
chmod +x /opt/admin/scripts/menu_admin.sh
```

---

## 💾 Script de Backup Remoto

```bash
vim /opt/admin/scripts/backup_remoto.sh
```

```bash
#!/bin/bash
# ─────────────────────────────────────────────────────────────
#  Backup remoto de VM2-Editorial → VM4-Admin
#  Proyecto 17 SIS313 USFX
# ─────────────────────────────────────────────────────────────

FECHA=$(date +%Y%m%d_%H%M%S)
DESTINO="/opt/admin/backups"
LOG="/opt/admin/logs/backup_remoto.log"
VM2_IP="192.168.10.10"
VM2_PUERTO="2222"
VM2_USER="usuario"
VM2_RUTA="/opt/noticias"
ARCHIVO="backup_vm2_${FECHA}.tar.gz"

mkdir -p "$DESTINO"

echo "[$(date)] ─── Iniciando backup remoto de VM2 ───" | tee -a "$LOG"

# Comprimir en VM2 y traer via SSH
ssh -p "$VM2_PUERTO" "${VM2_USER}@${VM2_IP}" \
    "tar -czf /tmp/${ARCHIVO} --exclude=/opt/noticias/backups ${VM2_RUTA}/api ${VM2_RUTA}/articulos" && \
scp -P "$VM2_PUERTO" "${VM2_USER}@${VM2_IP}:/tmp/${ARCHIVO}" "${DESTINO}/" && \
ssh -p "$VM2_PUERTO" "${VM2_USER}@${VM2_IP}" "rm /tmp/${ARCHIVO}"

# Verificar integridad
if tar -tzf "${DESTINO}/${ARCHIVO}" > /dev/null 2>&1; then
    TAMANIO=$(du -sh "${DESTINO}/${ARCHIVO}" | cut -f1)
    echo "[$(date)] ✅ Backup remoto OK: ${ARCHIVO} (${TAMANIO})" | tee -a "$LOG"
else
    echo "[$(date)] ❌ ERROR: Backup corrompido" | tee -a "$LOG"
    exit 1
fi

# Rotación: conservar últimos 5 backups remotos
ls -t "${DESTINO}"/backup_vm2_*.tar.gz | tail -n +6 | xargs rm -f 2>/dev/null
echo "[$(date)] Backups conservados: $(ls ${DESTINO}/backup_vm2_*.tar.gz 2>/dev/null | wc -l)" | tee -a "$LOG"
```

```bash
chmod +x /opt/admin/scripts/backup_remoto.sh
```

### Programar con cron
```bash
crontab -e
# Backup remoto cada 6 horas
0 */6 * * * /opt/admin/scripts/backup_remoto.sh
# Monitor automático cada 5 minutos (guarda log)
*/5 * * * * /opt/admin/scripts/monitor_infraestructura.sh >> /opt/admin/logs/monitor_auto.log 2>&1
```

---

## 🔥 Firewall Local (UFW)

```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing

# SSH endurecido
sudo ufw allow 2222/tcp comment 'SSH admin'

sudo ufw enable
sudo ufw status verbose
```

---

## 🔐 Hardening de SSH

```bash
sudo vim /etc/ssh/sshd_config
```

```
Port 2222
PermitRootLogin no
PasswordAuthentication no
MaxAuthTries 3
```

```bash
sudo systemctl restart ssh
```

---

## 👤 Usuarios y Permisos

```bash
# Usuario administrador dedicado (no root)
sudo useradd -m -s /bin/bash adminsis313
sudo usermod -aG sudo adminsis313

# Permisos de scripts
sudo chown -R adminsis313:adminsis313 /opt/admin
sudo chmod -R 750 /opt/admin/scripts
sudo chmod -R 640 /opt/admin/logs

# Verificar
ls -la /opt/admin/
ls -la /opt/admin/scripts/
```

---

## ✅ Verificaciones Finales (para el parcial)

```bash
# 1. Monitoreo completo
/opt/admin/scripts/monitor_infraestructura.sh

# 2. Menú interactivo
/opt/admin/scripts/menu_admin.sh

# 3. Backup remoto funcionando
/opt/admin/scripts/backup_remoto.sh
ls -lh /opt/admin/backups/

# 4. DNS completo
for sub in www static api admin; do
    echo -n "$sub.noticias.local → "
    dig @192.168.10.1 ${sub}.noticias.local +short
done

# 5. Firewall
sudo ufw status verbose

# 6. SSH endurecido
grep -E "^(Port|PermitRootLogin)" /etc/ssh/sshd_config

# 7. Permisos
ls -la /opt/admin/
ls -la /opt/admin/scripts/

# 8. Cron activo
crontab -l

# 9. Acceso a todas las VMs
ssh -p 2222 usuario@192.168.10.1 "hostname"
ssh -p 2222 usuario@192.168.10.10 "hostname && pm2 status"
ssh -p 2222 usuario@192.168.20.10 "hostname && sudo nginx -t"

# 10. Logs de monitoreo
cat /opt/admin/logs/monitor_$(date +%Y%m%d).log
```

---

## 🚨 Comandos de Emergencia

```bash
# Si no hay conexión SSH a otra VM
ssh -p 2222 -v usuario@192.168.10.10    # Verbose para depurar

# Si backup falla
scp -P 2222 usuario@192.168.10.10:/opt/noticias/api/app.js /tmp/

# Restaurar backup en VM2
scp -P 2222 /opt/admin/backups/backup_vm2_*.tar.gz usuario@192.168.10.10:/tmp/
ssh -p 2222 usuario@192.168.10.10 "tar -xzf /tmp/backup_vm2_*.tar.gz -C /opt/"

# Ver todos los logs
tail -f /opt/admin/logs/monitor_$(date +%Y%m%d).log
```

---

*Proyecto 17 — SIS313 USFX | VM4 Administración / Monitoreo*
