#!/bin/bash

# Detener servicios de firewall (dependiendo del sistema)
systemctl stop ufw 2>/dev/null       # Para Ubuntu/Debian con UFW
systemctl stop firewalld 2>/dev/null  # Para CentOS/RHEL con Firewalld
systemctl stop iptables 2>/dev/null  # Para sistemas con iptables-service

# Limpiar todas las reglas de iptables
iptables -F          # Borrar reglas de filtrado
iptables -X          # Borrar cadenas personalizadas
iptables -t nat -F   # Limpiar NAT
iptables -t nat -X
iptables -t mangle -F
iptables -t mangle -X
iptables -P INPUT ACCEPT    # Aceptar todo en INPUT (sin bloqueos)
iptables -P FORWARD ACCEPT  # Aceptar todo en FORWARD
iptables -P OUTPUT ACCEPT   # Aceptar todo en OUTPUT

# Guardar reglas vacías para persistencia (dependiendo del sistema)
if command -v iptables-save > /dev/null; then
    iptables-save > /etc/iptables/rules.v4   # Ubuntu/Debian
    ip6tables-save > /etc/iptables/rules.v6  # IPv6 (opcional)
fi

# En CentOS/RHEL (si usas iptables-service)
if [ -f /etc/sysconfig/iptables ]; then
    echo "" > /etc/sysconfig/iptables
fi

# Deshabilitar firewalls persistentes (opcional)
systemctl disable ufw 2>/dev/null
systemctl disable firewalld 2>/dev/null
systemctl disable iptables 2>/dev/null

echo "Firewall e iptables limpiados. Todas las reglas eliminadas y políticas en ACCEPT."
