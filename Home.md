# **AutoCare+ (Posible nombre) — Aplicacición de Cuidado para Vehículos**

**Integrantes:** Daniel Esquinas

**Tipo de proyecto:** Aplicación móvil B2B SaaS

**Enfoque:** Gestión post-venta y digitalización para concesionarios y talleres. También soporta propietarios particulares y entusiastas automotrices.

**Tecnologías (Posibles):** React Native · PostgreSQL · Firebase o Supabase

**Modelo de arquitectura:** Cliente–Servidor

**Público objetivo:** Concesionarios, talleres, gestores de flotas, entusiastas automotrices y usuarios inexpertos que desean mantener su vehículo en buen estado.

---

## Descripción general

**AutoCare+** es una aplicación móvil B2B SaaS orientada a concesionarios, talleres y propietarios de vehículos con foco en la **gestión post-venta** y en el cuidado preventivo del vehículo. Proporciona herramientas para onboarding en el punto de venta, mantenimiento preventivo personalizado, diagnóstico guiado (incluyendo IA), gestión de citas on-demand, historial de servicio centralizado, control de gastos por vehículo y un marketplace de repuestos integrado.  

La plataforma permite obtener datos de piezas y su vida útil mediante **peritaje profesional** (talleres o concesionarios) o mediante **telemetría/sensores** (microcontroladores, OBD-II, ESP32/Arduino) que alimentan indicadores de desgaste y alertas predictivas. También ofrece tutoriales, recomendaciones de productos y la posibilidad de ordenar partes desde la misma app (la plataforma cobra comisión al concesionario/taller).

Se ha diseñado pensando cuándo el usuario descarga la aplicación: naturalizar la descarga en el **punto de venta (concesionario)** con onboarding asistido y trial; en el **taller** al recibir servicio; o en búsquedas por síntomas (testigo encendido, ruidos) que lleven al usuario a instalar la app en busca de solución.

---

## Objetivos

### Propósito principal
Desarrollar una aplicación móvil para concesionarios y talleres (y sus clientes) que gestione el ciclo post-venta: onboarding en punto de venta, recordatorios y mantenimientos preventivos, diagnósticos asistidos por IA, compra integrada de repuestos, control de gastos por vehículo, gestión de citas y telemetría para flotas; todo ello con un backend SaaS que permita a talleres y concesionarios mejorar retención e ingresos.

### Objetivos específicos
1. Permitir el **onboarding en punto de venta**: concesionarios cargan la ficha del vehículo al venderlo y ofrecen un periodo trial para el comprador.  
2. Diseñar una interfaz móvil intuitiva para que propietarios gestionen su vehículo y reciban recordatorios según modelo, kilometraje y estado de piezas (si hay telemetría).  
3. Desarrollar un módulo de agenda que permita la solicitud y confirmación de citas, con prioridad para clientes post-venta si aplica.  
4. Integrar IA para diagnósticos por texto, foto y audio (ej. testigo encendido, ruidos), con recomendaciones y sugerencias de piezas.  
5. Implementar sincronización offline que garantice funcionalidad en talleres con conectividad limitada y permita el trabajo en campo.  
6. Implementar marketplace de repuestos con conexión al inventario del concesionario/taller, gestión de pedidos y cálculo de comisión.  
7. Soportar telemetría y gestión de flotas: envío de alertas a gestores y reportes agregados.  (Posible)
8. Incluir control de gastos por vehículo (parte de gastos) con exportes y reportes para el usuario y el taller.  
9. Ofrecer contenidos educativos (tutoriales) y recomendaciones de producto (aceites, filtros, baterías) basadas en modelo/VIN.

---

## Funcionalidades principales (núcleo del MVP)

1. **Onboarding y registro (punto de venta / usuario)**
   - Concesionarios registran vehículo al venderlo; pre-cargan datos, ofrecen suscripción trial y envían invitación al comprador.  
   - Al registrarse por cuenta propia el usuario ingresa datos básicos (marca, modelo, año, matrícula, VIN opcional).  
   - *Datos sincronizados al backend y vinculados al taller o cencesionario si procede.*  
   - **Quién llena los datos:** el usuario rellena lo básico en registro; el concesionario/taller puede realizar peritaje y completar ficha técnica; sensores/OBD pueden subir telemetría automáticamente.

2. **Registro y perfil de vehículo (completo)**
   - Ficha con piezas clave (frenos, correas, filtros, batería), fechas/odómetro de último cambio y vida útil estimada.  
   - Historial de peritajes, garantías y notas del taller.

3. **Recordatorios de mantenimiento preventivo (sin push)**
   - Panel "Próximos servicios" dentro de la app con recordatorios generados por tiempo/km y por vida útil estimada de piezas (si hay telemetría).  
   - Exportación de recordatorio a calendario (.ics / deep link) y opción de email digest (diario/semanal).  
   - Recordatorios visibles en UI con posibilidad de marcar como realizado.

4. **Agenda de citas on-demand**
   - Solicitud de cita especificando servicio, vehículo, fecha/ventana y adjunto fotos.  
   - Taller/Concesionario confirma/rechaza desde su panel; asociación de pedidos de piezas a la cita.  
   - Prioridad en la agenda para clientes post-venta/contratos del concesionario (si aplica).

5. **Historial y parte de gastos**
   - Registro de todos los servicios, piezas cambiadas, facturas y coste asociado.  
   - Control de gastos por vehículo y periodos; exporte a PDF/CSV para contabilidad o venta del vehículo.

6. **Diagnóstico guiado (IA + reglas)**
   - Chatbot conversacional para guiar al usuario por síntomas básicos.  
   - Subida de foto del testigo del tablero → identificación del símbolo + posibles causas.  
   - Subida de audio (ruido) → análisis orientativo (ej.: rodamiento, tensor, escape).  
   - Resultado = 2–4 hipótesis con nivel de urgencia y recomendación (llevar pronto / agendar / rutina).

7. **Marketplace de repuestos**
   - Búsqueda por VIN/modelo → listado de piezas compatibles.  
   - Reserva/compra con pago integrado; opción de enviar al taller para instalación.  
   - Cálculo de comisión para la plataforma; gestión de stock (dealer/taller stock visible) y logística.

8. **Tutoriales y recomendaciones**
   - Biblioteca de videos y guías paso a paso para mantenimiento básico (cambio de aceite, revisión de frenos, chequeo de niveles).  
   - Recomendaciones de productos compatibles (aceite, filtros, baterías) con enlaces a compra y datos de compatibilidad.

9. **Localización de talleres y rutas**
   - Mapa con talleres aliados, distancia, horarios y posibilidad de reservar cita o solicitar asistencia.

10. **Telemetría y peritaje (opcional en MVP)**
    - Formularios de peritaje que el taller completa con estado de piezas y vida útil estimada.  
    - Integración opcional con OBD-II / microcontroladores para recoger variables (vibración, temperatura, voltaje, horas de uso) y ajustar recordatorios/predicciones.

---

## Funcionalidades adicionales (versión avanzada)

1. **Escaneo de código QR o matrícula / VIN** para registro automático.  
2. **Escaneo e interpretación de testigos** con modelos ML en dispositivo (TFLite) o en backend.  
3. **Programas de mantenimiento contractuales** (planes de servicio) gestionados desde la app.  
4. **Predictive maintenance** con modelos ML que predicen sustituciones antes de la falla.  
5. **Integración con CRM e inventario del concesionario** para sincronizar clientes, ventas y stock.  
6. **Entrega logística integrada** con proveedores para envío same-day o recogida local.  
7. **Monitorización de flotas avanzada** con dashboards y alertas agregadas. (posible)

---

## Componentes técnicos (requisitos del proyecto)

| Requisito del proyecto | Implementación sugerida |
|------------------------|-------------------------|
| **Autenticación (auth)** | Email/password + Autenticación Supabase. |
| **Chatbot / IA** | Reglas + LLM (OpenAI) para diálogo; TFLite / ML Kit para clasificación de imágenes y audio en dispositivo. |
| **Datos** | Uso de Supabase/Firebase para almacenar la base de datos. |
| **Recordatorios (no push)** | Calendar export (.ics), in-app dashboard, email digests. |
| **API externas** | VIN decoder (CarMD / NHTSA / RapidAPI), catálogos de piezas, conectores CRM. |
| **Integración cámara/audio** | Captura y compresión de fotos/áudios; upload mediante signed URLs a S3/Storage. |
| **IoT / OBD** | BLE/Wi-Fi plugin para conexión con OBD-II/ESP32; protocolo MQTT para gateways. (posible) |
| **Marketplace / Pagos** | Stripe / MercadoPago, cálculo de comisión, webhooks para confirmación de pago y gestión de stock. |
| **Workers / Jobs** | Procesado de imágenes/audio, generación de PDFs, matching de piezas, notificaciones por email. |
| **Seguridad / Privacidad** | HTTPS/TLS, JWT, cifrado en reposo (KMS), consentimiento explícito y políticas de privacidad. |

---

## Valor agregado por rol

**Para concesionarios:**  
- Onboarding automático en punto de venta y ofertas post-venta (trial, planes).  
- Control de inventario y ventas de repuestos, comisiones e informes de conversión.  
- Mejor retención, upselling y reporting para justificar inversión.

**Para talleres:**  
- Agenda optimizada, pedidos de piezas reservadas y diagnósticos con mejor contexto (peritaje/telemetría).  
- Facilita la gestión de garantías y reduce tiempo de diagnóstico.

**Para gestores de flota / usuarios particulares:**  
- Monitorización centralizada, alertas prioritarias, reportes de costes y posibilidad de comprar piezas y reservar instalación localmente.

---

## Criterios de éxito (KPIs)

- **Onboarding en punto de venta:** % vehículos vendidos que se registran en la app.  
- **Reducción de averías evitables:** ≥25% en 6 meses.  
- **Conversión marketplace:** % pedidos / vistas y facturación mensual por comisiones.  
- **Retención de clientes (concesionario/taller):** +20 puntos porcentuales en reconsulta.  
- **Tasa de adopción en flotas:** número de vehículos monitorizados por gestor.  (posible)
- **Conversión de citas:** ≥60% (confirmadas/solicitadas).  
- **Tiempo medio de respuesta del taller:** ≤4 horas.  
- **Satisfacción usuario:** ≥4/5.  
- **Disponibilidad del sistema:** ≥99%.

---

## Historias de usuario

1. **Onboarding en punto de venta:** Como concesionario, quiero registrar el vehículo y enviar invitación al comprador para activar la suscripción trial y pre-cargar la ficha técnica.  
2. **Registrar cuenta y acceder:** Como propietario, quiero registrarme e iniciar sesión para gestionar mis vehículos y servicios.  
3. **Añadir y ver vehículo (registro básico):** Como propietario, quiero ingresar datos básicos al registrarme (marca, modelo, año, matrícula y odómetro) para utilizar funcionalidades básicas; el taller/concesionario completará peritaje y detalles avanzados.  
4. **Panel "Próximos servicios" y exportar a calendario:** Como propietario, quiero ver mis mantenimientos próximos y agregarlos a mi calendario.  
5. **Solicitar cita y adjuntar evidencia:** Como propietario, quiero solicitar una cita e incluir fotos del problema; como taller quiero ver pedidos asociados y confirmar instalaciones.  
6. **Comprar repuestos desde la app:** Como propietario, quiero pedir piezas compatibles y reservar instalación en el taller asociado.  
7. **Diagnóstico IA por testigo/audio:** Como propietario, quiero subir foto del testigo o audio del ruido y recibir hipótesis para decidir si acudir al taller.  
8. **Control de gastos por vehículo:** Como propietario, quiero registrar gastos y ver reportes por periodo para gestionar presupuesto y justificar mantenimientos.  
9. **¿Cuándo descargar la app?:** Como comprador en concesionario o cliente de taller, quiero recibir una invitación o código de activación (trial) para descargar la app y disfrutar del onboarding asistido.

---

## Requisitos funcionales (MVP - esenciales)

- **Onboarding dealer**: registro de vehículo en punto de venta y generación de invitaciones/periodo trial.  
- **Autenticación (email/password, OAuth)** y manejo de roles (owner / dealer / workshop).  
- **CRUD de vehículos** y perfil por vehículo (marca, modelo, año, kilometraje, dealer_id).  
- **Registro básico por usuario**: al registrarse el usuario completa datos mínimos para empezar (marca, modelo, año, matrícula, odómetro).  
- **Cálculo y visualización de recordatorios in-app**; exporte a calendario (.ics) y email digest.  
- **Solicitud de citas** y **panel del taller** para confirmar o rechazar; asociación de pedidos de piezas a citas.  
- **Marketplace básico** con catálogo limitado, carrito y pago; cálculo de comisión y reserva en taller.  
- **Historial y parte de gastos** (PDF/CSV).  
- **Chatbot IA (texto/foto/audio)** para diagnósticos orientativos.  
- **Subida segura** de imágenes/audios (signed URLs).  
- **Sincronización offline** con cola persistente.  
- **Reportes B2B básicos** para concesionarios y talleres (ventas, pedidos, conversiones).

---

## Requisitos no funcionales

- **Compatibilidad multiplataforma:** Android (10+) e iOS (14+).  
- **Rendimiento:** App carga <3s; endpoints críticos <500ms (P95).  
- **Escalabilidad:** multi-tenant para concesionarios/talleres.  
- **Mantenibilidad:** MVVM / Clean Architecture.  
- **Disponibilidad offline:** lectura/escritura temporal; sync robusto.  
- **Seguridad:** HTTPS, JWT, cifrado KMS para secrets.  
- **Telemetría:** tolerancia a pérdidas y reintentos; configurable frecuencia.  
- **Privacidad:** consentimiento para telemetría y peritaje; regional data residency si aplica.  

---

## Riesgos

- Privacidad y legal (alto) — telemetría y datos post-venta.  
- Diagnósticos erróneos (medio) — IA como orientación; incluir disclaimers y escalar a taller.  
- Falsa disponibilidad de stock (medio) — sincronización inventario y políticas de reserva.  
- Baja adopción por dealers (medio) — programas piloto e incentivos.  
- Costos de APIs/ML e integración (alto).  
- Riesgos IoT/hardware (medio) — seguridad dispositivo, soporte y logística.

---

## Limitaciones

- MVP sin push notifications; usar .ics, email y banners in-app.  
- Integración completa con CRM y logística puede requerir acuerdos comerciales.  
- Telemetría/IoT funcionalidad opcional en MVP.  
- Marketplace limitado inicialmente a catálogo seleccionado y concesionarios pilotos.  
- El usuario rellena los datos básicos del vehículo al registrarse; el peritaje y datos avanzados los realiza el taller/concesionario o se obtienen vía sensores cuando estén disponibles.

---

## Diagrama y explicación modelo cliente-servidor

![Diagrama Cliente Servidor](https://github.com/user-attachments/assets/6f0e16f8-9c8f-4349-8ead-17cea5492c12)

### Descripción general

El diagrama representa la **arquitectura cliente-servidor** del sistema **AutoCare+**, una aplicación móvil orientada al mantenimiento preventivo de vehículos.  
Muestra cómo el **usuario**, a través de la **aplicación móvil**, se comunica con el **servidor remoto** mediante **Internet** para enviar y recibir información.

### Componentes principales

#### Usuario
Actor principal (propietario del vehículo o mecánico). Interactúa con la app para registrar vehículos, consultar recordatorios o agendar citas.

#### Cliente Móvil (App)
Es la **interfaz principal** que permite al usuario acceder a las funciones del sistema.  
En AutoCare+, esta app está desarrollada para **Android/iOS** y contiene:  
  - **Interfaz gráfica (UI)** para la interacción con el usuario.  
  - **Módulo de lógica local** que prepara y envía las solicitudes.  
  - **Módulo de sincronización** para almacenar temporalmente los datos (offline).  
  - Se comunica con el servidor enviando **peticiones HTTP (REST API)** y recibiendo **respuestas JSON**.  
  - **Módulos adicionales:** BLE/Wi-Fi para OBD/IoT, cámara/audio para diagnósticos y UI para marketplace.

#### Internet
Es el medio de transporte de las comunicaciones entre el cliente y el servidor.  
Todas las conexiones se realizan mediante el protocolo **HTTPS**, garantizando:  
  - **Cifrado de datos** durante la transmisión.  
  - **Integridad y autenticación** entre los extremos.  

#### Servidor AutoCare+
Es la parte central del sistema, donde se encuentran los **servicios backend** y la **base de datos**.  
Recibe las solicitudes del cliente móvil, las procesa y devuelve las respuestas adecuadas.  
Sus principales responsabilidades incluyen:  
  - Gestión de usuarios y autenticación.  
  - Administración de vehículos y mantenimientos.  
  - Gestión de citas y servicios realizados.  
  - Procesamiento de diagnósticos (IA) y generación de reportes.  
  - Gestión de catálogo y pedidos (marketplace).