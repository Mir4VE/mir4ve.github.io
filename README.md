# ⏱️ MIR4VE Timers

[![Visitar sitio](https://img.shields.io/badge/Sitio_en_vivo-mir4ve.github.io-2ea44f?style=for-the-badge)](https://mir4ve.github.io/)

**MIR4VE Timers** es una aplicación web estática y progresiva (PWA) diseñada para consultar temporizadores, gestionar alarmas por región y seguir información clave en tiempo real desde una interfaz rápida y adaptable.

Puedes acceder directamente a la versión publicada en [mir4ve.github.io](https://mir4ve.github.io/).

---

## ✨ Características principales

* **Temporizadores y alarmas por región.** Permite seleccionar el servidor y mantener alertas configuradas de forma independiente para cada región.
* **Soporte multilenguaje.** Interfaz disponible en español, portugués e inglés.
* **Seguimiento de tokens.** Incluye módulos dedicados para consultar los precios de los tokens.
* **Notificaciones locales.** Muestra avisos directamente en el navegador cuando el usuario concede el permiso correspondiente.
* **Experiencia mejorada.** Integra un modo lectura y avisos flotantes para eventos.
* **Instalable y con soporte offline.** Puede instalarse como aplicación en el dispositivo y almacena en caché la interfaz principal para una carga más veloz.
* **Preferencias persistentes.** La configuración del servidor y las alertas se guardan localmente en el navegador.

---

## 📁 Estructura del proyecto

```text
├── index.html                  Página principal y carga de módulos
├── css/                        Estilos principales y mejoras visuales
├── js/                         Lógica de temporizadores, idiomas, notificaciones y tokens
├── assets/                     Fondos, ilustraciones, logotipos e iconos
├── manifest.webmanifest        Configuración de instalación PWA
└── service-worker.js           Caché offline de la aplicación
```

---

## 🚀 Despliegue

El proyecto está preparado para publicarse directamente en **GitHub Pages**, conservando la estructura de carpetas y las rutas relativas tal como se encuentran en la raíz del repositorio.

---

## 📝 Notas de uso

* **Almacenamiento local.** Las preferencias permanecen guardadas en el navegador mientras no se borren los datos del sitio o se bloquee el almacenamiento.
* **Notificaciones.** Funcionan únicamente en el navegador cuando el usuario otorga permiso.
* **Indicador de actividad.** Presenta una estimación aproximada de conexiones activas en tiempo real.

---

## 🔍 Registro de auditoría y limpieza

**Última revisión.** 28 de diciembre de 2026.

* **Depuración de etiquetas.** Se eliminó una segunda etiqueta redundante del favicon que apuntaba al mismo archivo, manteniendo únicamente la declaración estándar.
* **Verificación de recursos.** Se confirmó que todos los scripts, hojas de estilo, imágenes e iconos se encuentran enlazados y en uso, sin archivos duplicados ni huérfanos.
* **Integridad del proyecto.** No se eliminaron recursos gráficos ni módulos funcionales para evitar afectar la visualización, el modo offline o la instalación PWA.
* **Seguridad del repositorio.** Se comprobó que el código publicado no contiene claves privadas, credenciales administrativas ni archivos de cuentas de servicio.