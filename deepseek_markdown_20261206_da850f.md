# 📘 MANUAL DEL PROYECTO: Sistema de Detección Dermatológica con Arduino UNO Q e IA

## 1. Información General y Arquitectura

**Nombre del Proyecto:** Sistema de Detección Dermatológica Automatizada.
**Plataforma:** Arduino UNO Q (Qualcomm QRB2210).
**Descripción:** Este sistema permite capturar imágenes de la piel (a través de la cámara de un celular o subiendo un archivo) y analizarlas utilizando Inteligencia Artificial (IA) para determinar si la piel parece "Sana" o "Enferma". El sistema guarda un historial con la imagen procesada, un contador de detecciones y ofrece recomendaciones médicas básicas.

**Flujo de Trabajo:**
1. El usuario accede a la interfaz web alojada en el Arduino UNO Q.
2. Toma una foto o sube un archivo desde su dispositivo móvil o laptop.
3. El Arduino envía la imagen a la API de CometAPI (modelo de visión `gpt-4o`).
4. La IA responde con la clasificación ("piel_sana" o "piel_enferma").
5. El Arduino guarda la imagen y la información en una base de datos SQLite local.
6. El usuario visualiza el resultado en pantalla y puede ver el historial completo en el panel de administración.

---

## 2. Requisitos Previos

*   **Hardware:** Placa Arduino UNO Q con suministro de energía.
*   **Red:** El Arduino y el dispositivo para visualizar (Laptop/Celular) deben estar conectados a la **misma red WiFi** (mismo enrutador).
*   **API Key (Token):** Es necesario registrarse en [CometAPI](https://www.cometapi.com/) para obtener una clave de API y acceder a los modelos de visión (específicamente `gpt-4o`). La cuenta debe contar con crédito/saldo disponible.
*   **Conocimientos básicos:** Uso de terminal de Linux (Debian) y manejo de editores de texto por consola (`nano`).

---

## 3. Preparación del Entorno (Instalación en Arduino)

Enciende el Arduino UNO Q, abre una terminal (por SSH o con monitor/teclado) y ejecuta los siguientes comandos en orden:

### Paso 3.1: Crear la estructura de carpetas
```bash
cd ~
mkdir -p proyecto_piel/templates proyecto_piel/static/uploads proyecto_piel/dataset
cd proyecto_piel