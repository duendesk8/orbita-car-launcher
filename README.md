# Órbita · launcher para carro

**Órbita** convierte una tablet Android en la pantalla del carro: velocímetro, mapa con navegación, música, datos del motor por OBD II, mantenimiento y asistente por voz, todo en una sola pantalla pensada para manejar.

Nació para una Lenovo Tab M9 montada en un Ford Fiesta en Rionegro, Antioquia, y funciona en otras tablets Android en horizontal.

> Proyecto personal, gratuito y sin publicidad. Está en pruebas: algunas funciones solo se han probado en una tablet y un carro.

---

## Qué hace

**Manejo**
- Pantalla de conducción con velocidad, revoluciones, marcha estimada, consumo y alertas.
- Mapa 3D que gira con el carro mientras navegas y queda plano cuando estás parqueado.
- Navegación con instrucciones por voz en español, paradas intermedias y rutas sin internet en tu zona.
- Radares y fotomultas: avisos de cámaras de velocidad.
- Pico y placa: te dice si hoy tienes restricción (ciudades de Colombia).

**Música**
- Pantalla de música con carátula, letras sincronizadas y barras que se mueven con la canción.
- Se integra con ArchiveTune: buscas por voz o en pantalla y suena la versión original, no una versión karaoke.
- También reproduce tu propia música y radio por internet (opcional).

**El carro**
- OBD II por Bluetooth (adaptador ELM327): temperatura, batería, combustible, códigos de falla explicados en español.
- Mi carro: tanqueos con rendimiento real en km por galón, gasto del mes, cambio de aceite, SOAT, tecnomecánica y otros vencimientos.
- Resumen al terminar cada viaje y estadísticas de tus recorridos.

**Asistente**
- Comandos de voz sin internet: «pon [canción]», «llévame a casa», «sube el volumen», «modo oscuro».
- Conversación con IA (opcional, con tu propia clave gratis de Gemini): responde con tus datos reales. Por ejemplo, «¿cuánto gasté en gasolina este mes?» o «¿cuánto me falta para el aceite?».

**Otros**
- Mensajes del celular leídos en voz alta.
- Luces ambiente con tiras LED Bluetooth (ELK-BLEDOM).
- Diagnóstico completo de la tablet con botones para corregir problemas.
- Copia de seguridad automática semanal.
- Se actualiza solo desde este repositorio: pregunta antes de instalar y solo con el carro parqueado.

---

## Requisitos

- Tablet o radio Android **8.0 o superior**, usada en **horizontal**. Se recomiendan 3 GB de RAM o más.
- Para los datos del motor: un adaptador **OBD II Bluetooth ELM327**. Es opcional.
- Para la música: **ArchiveTune**. Es opcional; también funciona con otras apps de música.

---

## Cómo instalar

1. Entra a [**Releases**](../../releases/latest) y descarga el archivo `.apk` de la última versión.
2. Ábrelo en la tablet. Si Android lo pide, permite **«Instalar apps desconocidas»** para el navegador o el administrador de archivos.
3. Abre Órbita y sigue la bienvenida: tu nombre, tu placa y el permiso de ubicación.
4. Recomendado:
   - Toca el botón de inicio de la tablet y elige **Órbita → Siempre**, para que quede como pantalla principal.
   - En Ajustes › Diagnóstico completo, toca los botones rojos para dar los permisos que falten: batería sin restricciones, notificaciones y mostrar sobre otras apps.

**Para actualizar:** en Ajustes › Actualizaciones escribe `duendesk8/orbita-car-launcher`. Desde ahí, Órbita revisa cada 12 horas con Wi-Fi, verifica que la versión nueva sea auténtica y te pregunta si quieres instalarla. Nada se instala solo.

---

## Permisos y privacidad

| Permiso | Para qué se usa |
|---|---|
| Ubicación | Velocidad, mapa, navegación, radares y pico y placa |
| Micrófono | Comandos de voz y barras de la música (no graba nada) |
| Bluetooth | Adaptador OBD II y luces LED |
| Notificaciones | Mostrar la canción que suena y leer mensajes |
| Mostrar sobre otras apps | Botón flotante para volver a Órbita desde Waze o Maps |
| Instalar apps | Instalar las actualizaciones que tú apruebes |

- Tus datos (viajes, tanqueos, mantenimiento) se guardan **solo en la tablet**.
- Órbita no tiene cuentas, publicidad ni rastreo.
- Las claves de IA nunca se incluyen en las copias de seguridad.
- Solo se conecta a internet para mapas, clima, letras, búsqueda de música, actualizaciones y, si la activas, la IA.

---

## Estado de las pruebas

Probado a diario en Lenovo Tab M9 (Android 13) con un Ford Fiesta.

Todavía en prueba en la vida real:
- Rutas sin internet.
- Letras sincronizadas.
- Las barras de música: en algunas tablets Android no deja leer el sonido y en su lugar se ve un pulso suave.
- Modelos de carro distintos al Fiesta en el OBD.

Si algo falla en tu tablet, eso es justo lo que sirve saber.

---

## Reportar un problema o una idea

1. En Órbita ve a **Ajustes › Diagnóstico completo** y toca **Compartir**.
2. Abre un [**Issue**](../../issues/new) aquí en GitHub y pega el reporte. Cuenta qué tablet usas, qué hacías y qué pasó; una captura de pantalla ayuda mucho.

---

Hecho en Rionegro, Antioquia, por **Juan Carlos Mesa** (@duendesk8).
