# 🖥️ VM1 — Router / DNS / Firewall
### Proyecto 17: Infraestructura de Noticias con CDN Simulado
> **SIS313 — USFX Chuquisaca | Semestre 1/2026**

---

## 📋 Ficha Técnica

| Campo              | Detalle                          |
|--------------------|----------------------------------|
| **Nombre de VM**   | `vm1-router`                     |
| **Rol**            | Router Linux + DNS BIND9 + Firewall |
| **Sistema Operativo** | Ubuntu Server 22.04 LTS        |
| **RAM**            | 1024 MB                          |
| **CPU**            | 1 vCPU                           |
| **Disco**          | 20 GB                            |
| **Interfaces de red** | 3 (una por VLAN + NAT salida) |
| **IP — VLAN Editorial** | `192.168.10.1/24`           |
| **IP — VLAN Público**   | `192.168.20.1/24`           |
| **IP — VLAN Admin**     | `192.168.30.1/24`           |
| **Estado**         | 🟢 Operativo                     |

---

## 🗺️ Rol en la Arquitectura

```
Internet
    │
    │ NAT
  [VM1-Router]──────────────────────────────────
    │           │               │
  VLAN Editorial  VLAN Público  VLAN Admin
  192.168.10.0/24  192.168.20.0/24  192.168.30.0/24
  (VM2-Editorial)  (VM3-Cache/Nginx) (VM4-Admin/Mon)
```

Esta VM es el **corazón de la red**. Todo el tráfico inter-VLAN pasa por aquí. También aloja el **servidor DNS BIND9** que resuelve los subdominios internos del portal de noticias.

---

## ⚙️ Configuración Inicial del Sistema

### 1. Actualizar el sistema
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y net-tools curl wget vim git
```

### 2. Configurar hostname
```bash
sudo hostnamectl set-hostname vm1-router
```

### 3. Verificar hostname
```bash
hostnamectl
```

---

## 🌐 Configuración de Interfaces de Red (Netplan)

### Editar configuración de red
```bash
sudo vim /etc/netplan/00-installer-config.yaml
```

### Contenido del archivo
```yaml
network:
  version: 2
  ethernets:
    enp0s3:           # Interfaz NAT hacia Internet
      dhcp4: true
    enp0s8:           # VLAN Editorial
      dhcp4: false
      addresses: [192.168.10.1/24]
    enp0s9:           # VLAN Público
      dhcp4: false
      addresses: [192.168.20.1/24]
    enp0s10:          # VLAN Admin
      dhcp4: false
      addresses: [192.168.30.1/24]
```

### Aplicar configuración
```bash
sudo netplan apply
```

### Verificar interfaces
```bash
ip addr show
ip route show
```

---

## 🔀 Habilitar Routing entre VLANs

### Activar IP forwarding (permanente)
```bash
sudo sed -i 's/#net.ipv4.ip_forward=1/net.ipv4.ip_forward=1/' /etc/sysctl.conf
sudo sysctl -p
```

### Verificar que está activo
```bash
cat /proc/sys/net/ipv4/ip_forward
# Debe mostrar: 1
```

---

## 🔥 Configuración de Firewall (UFW + iptables NAT)

### Instalar y habilitar UFW
```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

### Permitir tráfico necesario
```bash
# SSH (puerto no estándar - hardening)
sudo ufw allow 2222/tcp comment 'SSH endurecido'

# DNS
sudo ufw allow 53/tcp comment 'DNS TCP'
sudo ufw allow 53/udp comment 'DNS UDP'

# Tráfico inter-VLAN permitido (editorial → público)
sudo ufw allow from 192.168.10.0/24 to 192.168.20.0/24
sudo ufw allow from 192.168.20.0/24 to 192.168.30.0/24

# Bloquear acceso editorial directo a admin
sudo ufw deny from 192.168.10.0/24 to 192.168.30.0/24 comment 'Bloquear editorial→admin'
```

### Habilitar UFW
```bash
sudo ufw enable
sudo ufw status verbose
```

### Configurar NAT con iptables (salida a Internet)
```bash
# Editar antes de habilitar UFW
sudo vim /etc/ufw/before.rules
```

Agregar **al inicio del archivo** (antes de `*filter`):
```
*nat
:POSTROUTING ACCEPT [0:0]
-A POSTROUTING -s 192.168.10.0/24 -o enp0s3 -j MASQUERADE
-A POSTROUTING -s 192.168.20.0/24 -o enp0s3 -j MASQUERADE
-A POSTROUTING -s 192.168.30.0/24 -o enp0s3 -j MASQUERADE
COMMIT
```

```bash
# También en /etc/default/ufw cambiar:
sudo sed -i 's/DEFAULT_FORWARD_POLICY="DROP"/DEFAULT_FORWARD_POLICY="ACCEPT"/' /etc/default/ufw
sudo ufw reload
```

---

## 🌍 Instalación y Configuración de DNS (BIND9)

### Instalar BIND9
```bash
sudo apt install -y bind9 bind9utils bind9-doc dnsutils
```

### Verificar estado
```bash
sudo systemctl status bind9
```

### Configurar opciones globales
```bash
sudo vim /etc/bind/named.conf.options
```

```
options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.10.1; 192.168.20.1; 192.168.30.1; };
    allow-query { localhost; 192.168.10.0/24; 192.168.20.0/24; 192.168.30.0/24; };
    forwarders { 8.8.8.8; 8.8.4.4; };
    recursion yes;
    dnssec-validation auto;
};
```

### Configurar zonas
```bash
sudo vim /etc/bind/named.conf.local
```

```
zone "noticias.local" {
    type master;
    file "/etc/bind/zones/db.noticias.local";
};

zone "10.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.192.168.10";
};
```

### Crear directorio de zonas
```bash
sudo mkdir -p /etc/bind/zones
```

### Zona directa
```bash
sudo vim /etc/bind/zones/db.noticias.local
```

```
$TTL    604800
@   IN  SOA vm1-router.noticias.local. admin.noticias.local. (
            2024010101  ; Serial
            604800      ; Refresh
            86400       ; Retry
            2419200     ; Expire
            604800 )    ; Negative TTL

; Servidores de nombres
@       IN  NS  vm1-router.noticias.local.

; Registros A
vm1-router  IN  A   192.168.10.1
vm2-editorial IN A  192.168.10.10
vm3-cache   IN  A   192.168.20.10
vm4-admin   IN  A   192.168.30.10

; Subdominios del portal de noticias
www         IN  A   192.168.20.10
static      IN  A   192.168.20.10
api         IN  A   192.168.20.10
admin       IN  A   192.168.30.10
```

### Zona inversa
```bash
sudo vim /etc/bind/zones/db.192.168.10
```

```
$TTL    604800
@   IN  SOA vm1-router.noticias.local. admin.noticias.local. (
            2024010101
            604800
            86400
            2419200
            604800 )

@   IN  NS  vm1-router.noticias.local.

1   IN  PTR vm1-router.noticias.local.
10  IN  PTR vm2-editorial.noticias.local.
```

### Verificar configuración y reiniciar
```bash
sudo named-checkconf
sudo named-checkzone noticias.local /etc/bind/zones/db.noticias.local
sudo named-checkzone 10.168.192.in-addr.arpa /etc/bind/zones/db.192.168.10
sudo systemctl restart bind9
sudo systemctl enable bind9
```

---

## 🔐 Hardening de SSH

### Editar configuración SSH
```bash
sudo vim /etc/ssh/sshd_config
```

Modificar/agregar estas líneas:
```
Port 2222
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
```

### Reiniciar SSH
```bash
sudo systemctl restart ssh
sudo systemctl status ssh
```

### Generar par de claves (en la máquina cliente)
```bash
ssh-keygen -t ed25519 -C "sis313-proyecto17"
ssh-copy-id -p 2222 usuario@192.168.10.1
```

---

## ✅ Verificaciones Finales (para el parcial)

```bash
# 1. Estado de interfaces
ip addr show

# 2. Tabla de rutas
ip route show

# 3. IP Forwarding activo
cat /proc/sys/net/ipv4/ip_forward

# 4. UFW activo
sudo ufw status verbose

# 5. DNS respondiendo
dig @192.168.10.1 www.noticias.local
dig @192.168.10.1 static.noticias.local
dig @192.168.10.1 api.noticias.local

# 6. Resolución inversa
dig @192.168.10.1 -x 192.168.10.10

# 7. SSH endurecido
grep -E "^(Port|PermitRootLogin|PasswordAuthentication)" /etc/ssh/sshd_config

# 8. BIND9 activo
sudo systemctl status bind9

# 9. Ping entre VLANs
ping -c 3 192.168.20.10
ping -c 3 192.168.30.10
```

---

## 🚨 Comandos de Emergencia

```bash
# Si BIND9 no arranca
sudo journalctl -u bind9 -n 50
sudo named-checkconf

# Si el routing no funciona
sudo sysctl net.ipv4.ip_forward
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward

# Reiniciar red
sudo netplan apply

# Ver logs UFW
sudo tail -f /var/log/ufw.log
```

---

*Proyecto 17 — SIS313 USFX | VM1 Router/DNS/Firewall*
