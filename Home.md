# **AutoCare+ (Posible nombre) — Plataforma Inteligente para Talleres Mecánicos**
  
**Integrantes:** Daniel Esquinas

**Tipo de proyecto:** Aplicación móvil B2B SaaS

**Enfoque:** Transformación digital de talleres mecánicos independientes
 
**Tecnologías (Posibles):** React Native · PostgreSQL · Firebase o Supabase

**Modelo de arquitectura:** Cliente–Servidor (offline-first)

---

## Descripción general

**AutoCare+** es una aplicación móvil B2B SaaS enfocada en talleres mecánicos independientes y propietarios de vehículos. Proporciona herramientas digitales para mantenimiento preventivo personalizado, diagnóstico guiado, gestión de citas on-demand y un historial de servicio centralizado.  
El objetivo es reducir averías costosas, mejorar la seguridad vial y transformar procesos manuales del taller en flujos digitales que aumenten la retención y estabilidad de ingresos.

---

## Objetivos

### Propósito principal
Desarrollar una aplicación móvil para talleres mecánicos independientes que entregue a los propietarios de vehículos herramientas digitales —recordatorios personalizados, diagnósticos guiados, tutoriales prácticos y agenda de citas— para prevenir fallas mecánicas, optimizar costos de mantenimiento y mejorar la experiencia de servicio. Paralelamente, proporcionar al taller funcionalidades comerciales (gestión de citas, comunicación con clientes, historial y reportes) que incrementen la recurrencia y estabilidad de ingresos.

### Objetivos específicos
1. Diseñar una interfaz móvil intuitiva que permita al usuario registrar su vehículo y recibir recordatorios de mantenimiento según su modelo y kilometraje.  
2. Desarrollar un módulo de agenda que permita la solicitud y confirmación de citas en tiempo real entre usuario y taller.  
3. Permitir a los talleres administrar su cartera de clientes y acceder al historial digital de vehículos atendidos.  
4. Integrar un chatbot para diagnósticos básicos y guía sobre síntomas, testigos y pasos recomendados para el usuario.  
5. Implementar sincronización offline que garantice funcionalidad sin conexión y posterior actualización en la nube.  
6. Generar reportes y métricas para el taller que demuestren ahorro, retención y uso (soporte al modelo B2B SaaS).

---

## Funcionalidades principales (núcleo del MVP)

1. **Registro y perfil de vehículo**
   - Ingreso de marca, modelo, año, matrícula y kilometraje.  
   - Personalización de recordatorios según mantenimiento recomendado por fabricante.  
   - *Datos almacenados localmente y sincronizados al backend.*

2. **Recordatorios de mantenimiento preventivo (sin push)**
   - Generación de recordatorios y visualización en un panel "Próximos servicios" dentro de la app.  
   - Exportación de recordatorio a calendario (.ics / deep link) para que el usuario lo añada a su calendario nativo (Google Calendar / Apple Calendar).  
   - Opción de programar envío de email digest (diario/semanal) para usuarios que prefieran recordatorios por correo.  

3. **Agenda de citas on-demand**
   - Solicitud de cita para mantenimiento o reparación desde la app.  
   - Integración (simple) con calendario del taller y notificación/confirmación via la interfaz (sin push).

4. **Historial del vehículo**
   - Registro de mantenimientos pasados (tipo de servicio, fecha, costo, taller).  
   - Exportación en PDF o CSV para control o venta del vehículo.

5. **Diagnóstico remoto básico**
   - Chatbot que guía al usuario a describir síntomas y sugiere causas / urgencia.  
   - Ejemplo: "¿El testigo del motor está encendido? Describe color o símbolo."

6. **Educación y tutoriales**
   - Videos o guías interactivas de mantenimiento básico y cuidados.  
   - Recomendaciones según el modelo del auto.

---

## Funcionalidades adicionales (versión avanzada)

1. **Escaneo de código QR o matrícula / VIN**  
   - Registro automático del vehículo con decodificador VIN (CarMD, NHTSA, RapidAPI).

2. **Escaneo de testigos del tablero**  
   - El usuario toma una foto del testigo activo; la app identifica el símbolo y genera posible causas y como resolverlo.

3. **Programa de lealtad para talleres**  
   - Puntos o descuentos por servicios realizados en talleres aliados (retención).

4. **Presupuestos rápidos**  
   - Estimaciones de costos basadas en plantillas del taller + inputs del usuario (fotos, síntoma).

5. **Ubicación y rutas a talleres aliados**  
   - Mapa con talleres certificados e integración con Google Maps / Mapbox.

---

## Componentes técnicos (requisitos del proyecto)

| Requisito del proyecto | Implementación |
|------------------------|----------------|
| **Autenticación (auth)** | Email/password + OAuth (Google). Roles: propietario, taller_admin, mecánico. |
| **Chatbot** | Servicio simple de reglas + opción IA (OpenAI / Dialogflow) para respuestas. |
| **Datos locales** | Firebase o Supabase para historial y recordatorios offline. |
| **Recordatorios (no push)** | Calendar export (.ics), in-app dashboard, email digests. |
| **API externa** | VIN decoder (CarMD / NHTSA / RapidAPI) para precargar datos. |
| **Integración cámara** | Tomar fotos de fallas / testigos; compresión y subida a storage. |

---

## Valor agregado por rol

**Para el conductor / propietario:**
- Ahorro en costos por prevención de averías.  
- Historial centralizado y recordatorios controlados por el usuario.  
- Acceso a guías y diagnósticos iniciales.

**Para el taller:**
- Mayor fidelización y tasa de reconsulta.  
- Agenda más organizada y más citas confirmadas.  
- Reportes que justifican la inversión en la plataforma (B2B).

---

## Criterios de éxito (KPIs)
- **Reducción de averías evitables:** ≥25% en 6 meses (usuarios vs control).  
- **Retención de clientes (taller):** +20 pp en reconsulta.  
- **Conversión de citas:** ≥60% (confirmadas/solicitadas).  
- **Adopción inicial:** ≥100 vehículos activos en piloto.  
- **Tiempo medio de respuesta del taller:** ≤4 horas.  
- **Satisfacción usuario:** ≥4/5.  
- **Disponibilidad del sistema:** ≥99%.

---

## Historias de usuario

1. **Registrar cuenta y acceder:** Como propietario, quiero registrarme e iniciar sesión para gestionar mis vehículos y servicios.  
2. **Añadir y ver vehículo:** Como propietario, quiero registrar un vehículo (marca, modelo, año, VIN, odómetro) para recibir mantenimientos personalizados.  
3. **Panel "Próximos servicios" y exportar a calendario:** Como propietario, quiero ver mis mantenimientos próximos y agregarlos a mi calendario.  
4. **Solicitar cita y adjuntar evidencia:** Como propietario, quiero solicitar una cita e incluir fotos del problema.  
5. **Confirmar / gestionar citas:** Como administrador del taller, quiero confirmar o rechazar citas.  
6. **Registrar servicio realizado:** Como mecánico, quiero registrar los trabajos hechos y generar comprobantes.  
7. **Diagnóstico guiado:** Como propietario, quiero describir síntomas y recibir orientación.

---

## Requisitos funcionales (MVP - esenciales)

- **Autenticación (email/password, OAuth)** y manejo de roles (usuario / taller).  
- **CRUD de vehículos** y perfil por vehículo (marca, modelo, año, kilometraje).  
- **Cálculo y visualización de recordatorios in-app** según kilometraje o tiempo.  
- **Exportación de recordatorios a calendario (.ics)** para sincronización manual.  
- **Solicitud de citas** y **panel de control del taller** para confirmar o rechazar servicios.  
- **Registro de historial de servicios** con opción de exportar en **PDF o CSV**.  
- **Chatbot básico de diagnóstico** para guía inicial de problemas comunes.  
- **Subida y almacenamiento de imágenes** de fallas o testigos (usando signed URLs).  
- **Sincronización offline** incluyendo cola persistente para operaciones pendientes.  
- **Reportes B2B básicos** para talleres (servicios realizados, citas confirmadas, tasa de conversión).  

---

## Requisitos no funcionales

- **Compatibilidad multiplataforma:** Android (versión 10+) e iOS (versión 14+).  
- **Rendimiento:** La app debe cargar en menos de **3 segundos** en dispositivos promedio.  
- **Escalabilidad:** Backend diseñado para soportar aumento gradual de usuarios (SaaS B2B).  
- **Mantenibilidad:** Código modular con arquitectura **MVVM / Clean Architecture**.  
- **Disponibilidad offline:** Lectura y escritura temporal de datos sin conexión.  
- **Usabilidad:** Interfaz intuitiva, diseño accesible.  
- **Portabilidad:** Implementación adaptable con React Native.  
- **Integración backend:** Comunicación cliente-servidor.  
- **Respaldo de datos:** Copias automáticas diarias en el servidor. 

--- 

## Riesgos

- Fuga de datos personales (alto) 
- Diagnósticos erróneos (medio)
- Baja adopción por talleres (medio)
- Conflictos en sincronización offline (medio) 
- Costos de APIs externas (alto)
- Regulación local (medio-alto)
- Limitaciones de tiempo/presupuesto (alto)

---

## Limitaciones

- No incluirá notificaciones push; en su lugar se usarán recordatorios in-app y exportes al calendario del dispositivo.  
- El rendimiento y sincronización pueden depender de la estabilidad de la conexión móvil; la app debe manejar estos casos sin pérdida de datos.  
- Los dispositivos con poca memoria podrían tener límites de caché para imágenes o historiales extensos; se implementará limpieza automática de datos antiguos.   
- El uso de APIs externas será restringido a versiones gratuitas o de prueba durante el MVP.  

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
  - Procesamiento de diagnósticos y generación de reportes.

---

# Ideas Alternativas

## Transporte sostenible
**Problema:** Falta de conciencia ecológica en la movilidad urbana.  
**Solución:** Calcula rutas combinando transporte público, bicicleta o caminata; muestra ahorro de CO₂.  
**Valor agregado:** Gamificación (puntos por trayectos sostenibles).  

## Planificador de viajes
**Problema:** Desorganización en itinerarios y presupuestos de viaje.  
**Solución:** Crea itinerarios automáticos, muestra clima, presupuesto y lugares cercanos.  
**Valor agregado:** Compartir viajes en grupo y sincronizar gastos.  

## Gestión de lectura y conocimiento
**Problema:** Lectores olvidan ideas importantes de libros o artículos.  
**Solución:** Registro de lecturas, resúmenes automáticos e integración con IA.  
**Valor agregado:** Recomendaciones basadas en temas de interés.  

## Gestión de residuos y reciclaje
**Problema:** Desinformación sobre cómo reciclar correctamente.  
**Solución:** Clasifica residuos por imagen y sugiere puntos de recolección.  
**Valor agregado:** Ranking ecológico y recompensas por participación.  