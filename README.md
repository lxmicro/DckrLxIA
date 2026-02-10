# LXia - Sistema de Gestión de asuntos jurídicos.

LXia es una plataforma integral de gestión de servidores, seguridad y servicios de Inteligencia Artificial, diseñada con un enfoque en la simplicidad, seguridad y eficiencia.

## 🚀 Características Principales

*   **Panel de Control Centralizado**: Gestión intuitiva de servicios desde una interfaz web unificada.
*   **Seguridad de Grado Empresarial**:
    *   Autenticación híbrida PHP/Flask mediante tokens JWT.
    *   Protección contra CSRF y ataques de Timing.
    *   Rate Limiting persistente en base de datos.
    *   Gestión automatizada de secretos y llaves criptográficas.
*   **Módulos Integrados**:
    *   **Antivirus (ClamAV)**: Escaneo en tiempo real y bajo demanda del sistema y datos.
    *   **Backup & Sync (Rsync)**: Gestión de copias de seguridad comprimidas y sincronización remota.
    *   **IA (Ollama & OpenWebUI)**: Infraestructura para modelos de lenguaje locales.
*   **Monitoreo**: Status del sistema detallado con healthchecks automáticos.
*   **Terminal Web**: Acceso SSH seguro vía navegador.

## 🏗️ Arquitectura

La plataforma está construida sobre **Alpine Linux** para maximizar la ligereza y seguridad, utilizando:

*   **Frontend**: PHP 8.5 (Apache2 / PHP-FPM).
*   **Backend API**: Python Flask (JWT Auth Server).
*   **Base de Datos**: MariaDB 11.
*   **Gestión de Procesos**: Supervisor.
*   **Estilo Visual**: Diseño "Flat", Blanco y Negro, tipografía Ubuntu.

## 🛠️ Instalación Rápida

Requisitos: Docker y Docker Compose instalados.

1.  **Clonar el repositorio**:
    ```bash
    git clone https://github.com/tu-usuario/lxia.git
    cd lxia/lxia
    ```

2.  **Iniciar el sistema**:
    ```bash
    docker-compose up -d
    ```

3.  **Configuración Inicial**:
    Acceda a `http://localhost:8080/ini.php` para completar el wizard de configuración:
    *   Paso 1: Creación de usuario administrador.
    *   Paso 2: Configuración de contraseña root del sistema.
    *   Paso 3: Sincronización con servicios de IA.

## 🔑 Credenciales de Emergencia

El sistema cuenta con un acceso de emergencia predefinido:
*   **Usuario**: `root`
*   **Contraseña**: `12345` (Se recomienda cambiarla inmediatamente en el panel).

## 📂 Estructura de Puertos

| Puerto | Servicio |
| :--- | :--- |
| **8080** | Interfaz Web Principal (Apache) |
| **8081** | phpMyAdmin |
| **2222** | Acceso SSH |
| **8888** | WebSSH Terminal |
| **5051** | API de Autenticación JWT |
| **3306** | MariaDB |

## 📊 Logging y Diagnóstico

LXia implementa un sistema de logs detallados y rotativos. Para ver los logs desde el contenedor:

```bash
# Ver todos los logs combinados
ver-logs todos

# Ver logs específicos
ver-logs apache
ver-logs php
ver-logs app
```

## 🔐 Seguridad y Persistencia

*   Los secretos (`JWT_SECRET_KEY`, `DB_PASSWORD`) se generan aleatoriamente en el primer inicio y se guardan en `/www/ini/.secrets`.
*   El rate limiting persiste en la tabla `rate_limits` de MariaDB, protegiendo contra ataques de fuerza bruta incluso tras reiniciar el sistema.

---
**Contacto**: alvaro.ramos.soltero@gmail.com
**Versión**: 1.0.0
**Licencia**: Propia
