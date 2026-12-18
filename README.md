# Sistema Multi-Canal de Verificación y Conciliación de Transferencias Bancarias

![Estado](https://img.shields.io/badge/Estado-En%20Operaci%C3%B3n-0D9488?style=flat-square)
![Periodo](https://img.shields.io/badge/Periodo-2026%20--%20Actualidad-1E3A5F?style=flat-square)
![Mobile](https://img.shields.io/badge/Android-.NET%2010%20Nativo%20%7C%20C%23%20%7C%20SQLite-512BD4?style=flat-square)
![Automation](https://img.shields.io/badge/Backend-n8n%20%7C%20PostgreSQL%20%7C%20Evolution%20API-EA4B71?style=flat-square)

> **Nota sobre propiedad intelectual y seguridad:** Este repositorio presenta la arquitectura técnica (*Case Study*) y evidencia visual de una plataforma SaaS multi-tenant de verificación de pagos. Por confidencialidad y protección de propiedad intelectual, el código fuente (.NET Android), las definiciones de flujos n8n, credenciales, endpoints y datos de comercios se mantienen en infraestructura privada.

---

## 1. Resumen Ejecutivo

Plataforma **multi-tenant** de automatización bancaria y prevención de fraude diseñada para comercios que reciben pagos por transferencia. Centraliza la confirmación en tiempo real a través de **tres canales independientes** (notificaciones push desde un agente Android propio, correos electrónicos bancarios vía IMAP y validación de comprobantes con código QR enviados por WhatsApp), concilia la información en **PostgreSQL**, alerta inmediatamente por WhatsApp y consolida registros contables en **Google Sheets** por empresa.

* **Periodo y estado:** 2026 (plataforma operativa).
* **Problema resuelto:** Reducir demoras operativas en caja al confirmar transferencias y mitigar el riesgo de comprobantes falsos, alterados, reutilizados o dirigidos a cuentas ajenas.
* **Alcance técnico:** Desarrollo de agente nativo `.NET 10 Android` con tolerancia a *Doze Mode*, orquestación multi-canal en `n8n`, *parsing* regex de notificaciones y HTML bancario, pipeline adaptativo de preprocesamiento de imágenes para decodificación QR (`Jimp` + `jsQR`), conciliación atómica mediante CTE en `PostgreSQL` y mensajería automatizada con **Evolution API**.

---

## 2. Arquitectura del Sistema

```mermaid
flowchart LR
    subgraph EDGE["Agente Android Nativo (.NET 10 / C#)"]
        NLS["NotificationListenerService<br/>(Filtro + Anti-rebote 8 s)"]
        SQLITE[("Cola Local SQLite<br/>(Pendiente / Enviado)")]
        WM["WorkManager + AlarmManager<br/>(Rescate + Heartbeat 15/20 min)"]
        NLS --> SQLITE
        SQLITE --> WM
    end

    subgraph IN["Canales de Entrada"]
        WH_PAY["Webhook Push<br/>(Banca Móvil / Billetera)"]
        IMAP["Triggers IMAP Multi-tenant<br/>(Produbanco / Guayaquil / Pacífico)"]
        WA_IN["WhatsApp — Evolution API<br/>(Imágenes de Comprobantes QR)"]
    end

    subgraph N8N["Orquestación n8n (JavaScript / HTTP)"]
        P_PUSH["Parser Regex Push<br/>(Normalización de montos)"]
        P_MAIL["Parser HTML Bancario<br/>(Reglas por entidad)"]
        QR["Pipeline QR Adaptativo<br/>(Jimp + jsQR · 5 pasadas)"]
        VAL_EXT["API Externa de Firma<br/>Criptográfica QR (20 s timeout)"]
        UNI["Unificación de Pago"]
    end

    subgraph DB["PostgreSQL (Multi-tenant)"]
        COLA[("cola_notificaciones")]
        DEDUP[("whatsapp_mensajes_procesados")]
        PAGOS[("pagos_procesados + empresas")]
    end

    subgraph OUT["Salidas y Auditoría"]
        WA_OUT["Alertas WhatsApp<br/>(Confirmación / Rechazos)"]
        SHEETS["Google Sheets<br/>(Sub-workflow + Control)"]
        SMTP["Alerta SMTP<br/>(Caída del validador)"]
    end

    SQLITE -->|"HTTP POST JSON"| WH_PAY
    WM -->|"Reintentos"| WH_PAY
    WH_PAY --> P_PUSH --> COLA

    IMAP --> P_MAIL --> UNI

    WA_IN --> DEDUP --> QR --> COLA
    COLA -->|"CONCILIADO_PUSH"| UNI
    COLA -->|"REQUIERE VALIDACIÓN"| VAL_EXT
    VAL_EXT -->|"Firma Válida + Match ID"| UNI
    VAL_EXT -->|"Auditoría"| SHEETS
    VAL_EXT -->|"Timeout / Error"| SMTP
    VAL_EXT -->|"Falso / Error"| WA_OUT

    UNI --> PAGOS --> WA_OUT --> SHEETS
```

---

## 3. Componentes y Stack Tecnológico

### Agente Móvil Auxiliar (`.NET 10 Android` Nativo)
> Implementado con **.NET Android nativo** (UI XML sobre AndroidX, **sin .NET MAUI**) para reducir consumo de recursos y facilitar la operación continua en segundo plano.

| Aspecto | Detalle Técnico |
| :--- | :--- |
| **Plataforma y Lenguaje** | `.NET 10` (`net10.0-android`) · C# (*nullable references* e *implicit usings*) · Android API mínimo `24` (Android 7.0) |
| **Optimización de compilación** | *Full Trimming* habilitado en Release + *Source Generator* de `System.Text.Json` (compatible con trimming/AOT) |
| **Persistencia y Concurrencia** | `sqlite-net-pcl 1.11.285` · `Xamarin.AndroidX.Work.Runtime 2.12.0` (`WorkManager`, `Lifecycle`, `Core`) · `SharedPreferences` |
| **APIs Android Clave** | `NotificationListenerService`, `AlarmManager`, `WorkManager`, `PowerManager`, `NotificationManagerCompat`, `HttpClient` |
| **Monitoreo de salud (*Heartbeat*)** | Periódico cada **15 min** (`WorkManager`) + alarma de respaldo cada **20 min** (`AlarmManager` resistente a *Doze*), ventana anti-duplicado de **5 min**, reprogramación tras reinicio (`BootReceiver`) y reporte de estado de permisos/batería (Samsung y Xiaomi) |

### Backend de Automatización, Visión y Datos
| Capa | Tecnología / Función |
| :--- | :--- |
| **Orquestador** | **n8n** (nodos Webhook, Email IMAP, Code JS, Postgres, Switch/IF, HTTP Request, SMTP y sub-workflow modular) |
| **Procesamiento de Comprobantes QR** | **`Jimp` + `jsQR`** en JavaScript para preprocesamiento de imagen, binarización por umbrales y lectura tolerante a reflejos, sombra, *moiré* e inclinación |
| **Base de Datos** | **PostgreSQL** (configuración multi-tenant, deduplicación de mensajes, cola de notificaciones pendientes y registro transaccional atómico) |
| **Mensajería WhatsApp** | **Evolution API** (recepción de imágenes entrantes, descarga Base64 y envío de confirmaciones/alertas por instancia de empresa) |
| **Contabilidad y Observabilidad** | **Google Sheets** (sub-workflow desacoplado de registro por empresa + hoja de auditoría de validaciones) y **SMTP** para alertas operativas |
| **Seguridad Externa** | Consumo de API externa de validación de firma criptográfica para códigos QR bancarios con *timeout* de 20 s y contingencia |

---

## 4. Flujos Operativos Principales

### A. Captura Móvil y Resiliencia *Offline* (Push)
1. El `NotificationListenerService` descarta resúmenes de grupo, filtra las aplicaciones financieras autorizadas (Banco Pichincha y App DeUna) y aplica una ventana anti-rebote de **8 segundos** en memoria (clave compuesta: origen + título + texto).
2. Cada evento válido se persiste en **SQLite** como `Pendiente` y se intenta despachar por `HTTP POST` (UTF-8 JSON) con *timeout* corto.
3. Si no hay red o falla el backend, `WorkManager` (política única con restricción de conectividad) reintenta el envío de pendientes y cambia el estado a `Enviado` únicamente tras una respuesta HTTP exitosa.
4. En el servidor, n8n aplica un *parser* regex sobre verbos bancarios (*te envió, te transfirió, te transfirieron, te pagó, recibiste*), normaliza formatos numéricos mixtos (punto/coma decimal y miles) y encola en `cola_notificaciones` (`PENDIENTE`), evitando duplicar pagos ya conciliados por QR en las últimas **3 horas** o ya encolados en los últimos **5 minutos**.

### B. Ingesta Multi-Tenant por Correo Bancario (IMAP)
Dos disparadores IMAP independientes asocian automáticamente cada buzón con su empresa. El *parser* limpia HTML (`&nbsp;`, saltos de línea) y aplica reglas diferenciadas para transferencias interbancarias de **Produbanco**, **Banco Guayaquil** y **Banco del Pacífico**, encaminando el resultado directo al nodo de unificación.

### C. Validación de Comprobantes QR por WhatsApp y Conciliación Anti-Fraude
1. **Filtro y deduplicación:** Solo procesa imágenes entrantes no propias (`fromMe = false`) y registra el `message_id` en PostgreSQL (`ON CONFLICT DO NOTHING`) para evitar reprocesamientos.
2. **Pipeline de lectura QR en 5 pasadas (`Jimp` + `jsQR`):**
   * Pasada 1: Lectura directa (capturas limpias).
   * Pasada 2: Recorte inferior (45 %–100 % de altura, orientado a comprobantes de banca móvil/billetera).
   * Pasada 3: Recorte central (76 % × 76 % + reescalado a 1000 px para fotos tomadas con cámara).
   * Pasada 4: Reescalados completos (1100 px y 700 px) para suavizar efecto *moiré* de pantallas.
   * Pasada 5: Corrección de rotación (`-10°`, `10°`, `-20°`, `20°`, `90°`) sobre copia en escala de grises normalizada.
   * Cada recorte prueba lectura directa, normalización + alto contraste, reducción de brillo (sobreexposición) y **binarización manual con múltiples umbrales** (`165` reflejos, `130` luz media y `95` sombra).
3. **Reglas de negocio y conciliación en PostgreSQL:**
   * Valida formato estándar de QR de transferencia (mínimo 13 campos y monto > 0).
   * Comprueba empresa activa por instancia/destino, **últimos 4 dígitos de cuenta autorizada** y coincidencia normalizada del **titular** (mínimo 2 palabras clave sin tildes ni conectores).
   * Bloquea transacciones cuyo `transaccion_id` ya exista en `pagos_procesados`.
   * Si existe coincidencia en `cola_notificaciones` (`PENDIENTE`, mismo monto, últimos 3 h y ≥ 2 palabras clave del remitente), marca atómicamente `CONCILIADO` y aprueba sin llamadas externas (`CONCILIADO_PUSH`).
   * Si no hubo push previo, envía la imagen binaria a una API externa de verificación de firma criptográfica QR, exigiendo `firmaValida = true` y coincidencia exacta de `transaccionId`. Registra auditoría (`VALIDO`/`FALSO`) en Google Sheets y emite alertas por WhatsApp ante cada excepción (**cuenta incorrecta, duplicado, posible comprobante falso/alterado, QR no legible, QR inválido o servicio externo caído**).

### D. Unificación, Registro Atómico y Notificación
Un CTE atómico en PostgreSQL valida empresa activa y token, inserta en `pagos_procesados` únicamente si no existe duplicado (por `transaccion_id` o por empresa + monto + primer nombre del remitente en ventana de **5 minutos**), despacha la confirmación formateada por **WhatsApp** y ejecuta un **sub-workflow desacoplado de registro en Google Sheets** (con tolerancia a errores para no detener la alerta al comercio).

---

## 5. Retos Técnicos Resueltos

* **Supervivencia en segundo plano frente a *Doze Mode*:** Combinación de `WorkManager` + `AlarmManager` + `BootReceiver` + guía de exención de batería específica para Samsung y Xiaomi, reduciendo falsas alertas de desconexión.
* **Lectura robusta de comprobantes reales:** Estrategia escalonada de recortes, escalas, rotaciones y binarización manual que permite rescatar códigos QR con reflejos, baja iluminación o capturados desde otra pantalla.
* **Conciliación multi-fuente tolerante a acentos y formato:** Normalización de texto (remoción de diacríticos y conectores) y coincidencia por palabras clave para cruzar notificaciones push con datos de QR y evitar dobles alertas.
* **Desacoplamiento ante fallos externos:** Ejecución tolerante a fallos en el sub-workflow y hoja de auditoría de Google Sheets, más doble alerta de contingencia (correo SMTP técnico + aviso WhatsApp al comercio) si el validador externo no responde en 20 s.

---

## 6. Evidencia Visual

### Arquitectura del Flujo en n8n
![Arquitectura del flujo en n8n](./media/flujo-n8n-arquitectura.png)

### Agente Android (.NET 10)
<p align="center">
  <img src="./media/app-android-config.png" width="320" alt="Configuración del agente Android Notificador de Transferencias" />
</p>

### Alertas y Confirmaciones en WhatsApp

**Confirmación de nuevo pago recibido**
![Confirmación de nuevo pago recibido en WhatsApp](./media/alerta-whatsapp-demo1.png)

**Alerta de comprobante duplicado**
![Alerta de comprobante duplicado en WhatsApp](./media/alerta-whatsapp-demo.png)

**Alerta de código QR no legible**
![Alerta de QR no legible en WhatsApp](./media/alerta-whatsapp-demo2.png)