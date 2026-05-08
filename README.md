# 🛡️ AdGuard Home DNS - M0378 Bloc 4

Este repositorio contiene la implementación de un servidor DNS privado utilizando **AdGuard Home** desplegado en un entorno de contenedores **Docker**. Esta práctica forma parte del módulo **M0378 - Bloc 4**.

## 🚀 Descripción

AdGuard Home es un software para bloquear publicidad y rastreadores a nivel de red. En este proyecto se configura como un servidor DNS recursivo que filtra las peticiones antes de resolverlas, mejorando la privacidad y seguridad de todos los dispositivos conectados.

## 🛠️ Requisitos

- Docker
- Docker Compose

## 📦 Despliegue

Para poner en marcha el servidor, navega a la carpeta del proyecto y ejecuta:

```bash
docker-compose up -d
```

### Puertos utilizados:
- **53 (TCP/UDP)**: Servicio DNS.
- **80 (TCP)**: Interfaz de administración (Panel de control).
- **3000 (TCP)**: Instalación inicial.

## 📸 Evidencias de la Práctica

A continuación se muestran las capturas del proceso y la verificación del funcionamiento:

### 1. Dashboard Principal
Resumen del tráfico DNS y bloqueos realizados.
![Dashboard](./screenshots/dashboard.png)

### 2. Listas de Bloqueo DNS
Configuración de los filtros de publicidad activos.
![Blocklists](./screenshots/blocklists.png)

### 3. Registro de Consultas (Bloqueo Verificado)
Demostración de cómo AdGuard bloquea dominios de rastreo como `doubleclick.net`.
![Query Log](./screenshots/query_log.png)

---

## 📄 Licencia
Este proyecto es para fines educativos.
