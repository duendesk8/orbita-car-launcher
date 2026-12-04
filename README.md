<p align="center"><img src="docs/presentacion/00-portada.png" alt="Órbita, la pantalla inteligente de tu carro"></p>

<p align="center">
  <a href="https://github.com/duendesk8/orbita-car-launcher/releases/latest"><b>⬇ Descargar Órbita</b></a> &nbsp;·&nbsp;
  <a href="https://duendesk8.github.io/orbita-car-launcher/">Página web</a> &nbsp;·&nbsp;
  <a href="https://duendesk8.github.io/orbita-car-launcher/generador/">Pon tu carro en 3D</a> &nbsp;·&nbsp;
  <a href="#tutorial">Tutorial</a>
</p>

# Órbita

Órbita convierte una tablet Android en la pantalla de tu carro. Trae un mapa 3D que gira contigo, música con letras y los datos del motor por OBD II. También lleva tus tanqueos y el mantenimiento, y tiene un asistente que entiende español. Es gratis y sin publicidad. Está hecho en Rionegro, Antioquia, para una Lenovo Tab M9 en un Ford Fiesta, y sirve en cualquier tablet Android en horizontal.

| | |
|---|---|
| 🗺️ **Navegación 3D** con voz en español y rutas sin internet | 🎵 **Música** con ArchiveTune, letras y barras |
| 🔧 **OBD II** Bluetooth: motor en vivo y fallas en español | ⛽ **Tanqueos**: km por galón real y gasto del mes |
| 🎙️ **Asistente** por voz, y con IA si pones tu clave gratis | 🛣️ **Pico y placa** según tu placa y ciudad |
| 🧩 **Diseño a tu gusto**: secciones, widgets y perfiles | ⬆️ **Se actualiza solo** desde este repositorio |

## Conócelo

### Pantalla de conducción
<p align="center"><img src="docs/presentacion/01-conduccion.png" alt="Pantalla de conducción"></p>

### Navegación
<p align="center"><img src="docs/presentacion/02-navegacion.png" alt="Navegación"></p>

### Menú de burbujas
<p align="center"><img src="docs/presentacion/03-menu.png" alt="Menú de burbujas"></p>

### Pantalla de inicio
<p align="center"><img src="docs/presentacion/04-inicio.png" alt="Pantalla de inicio"></p>

### Música
<p align="center"><img src="docs/presentacion/05-musica.png" alt="Música"></p>

### Asistente
<p align="center"><img src="docs/presentacion/06-asistente.png" alt="Asistente"></p>

### Mi carro · OBD II
<p align="center"><img src="docs/presentacion/07-obd.png" alt="Mi carro · OBD II"></p>

### Estadísticas
<p align="center"><img src="docs/presentacion/08-estadisticas.png" alt="Estadísticas"></p>

### Tanqueos
<p align="center"><img src="docs/presentacion/09-tanqueos.png" alt="Tanqueos"></p>

### Diseño de las pantallas
<p align="center"><img src="docs/presentacion/10-diseno.png" alt="Diseño de las pantallas"></p>

### Diagnóstico
<p align="center"><img src="docs/presentacion/11-diagnostico.png" alt="Diagnóstico"></p>

## Todo lo que puedes configurar
<p align="center"><img src="docs/presentacion/12-ajustes.png" alt="Ajustes de Órbita"></p>

> Las capturas son del launcher real. El mapa de algunas imágenes es ilustrativo; en la tablet se ve el mapa real de tu ciudad.

## Tutorial

### 1. Instalar
1. Descarga **[Orbita.apk](https://github.com/duendesk8/orbita-car-launcher/releases/latest/download/Orbita.apk)** en la tablet, o pásalo con una USB.
2. Ábrelo con el explorador de archivos y toca **Instalar**. Si Android lo pide, permite **Instalar apps desconocidas**.

Necesitas Android **8.0 o superior**; se recomiendan 3 GB de RAM o más.

### 2. Ponerlo como pantalla de inicio
Toca el botón de **Inicio** de la tablet y elige **Órbita → Siempre**. Si no aparece la pregunta, ve a **Ajustes › Diagnóstico completo › Pantalla de inicio › Hacer principal**.

### 3. Configura tus datos
La primera vez se abre **Ajustes**. Después lo abres con el botón del carro, en la barra de abajo.
- **Tu nombre:** para el saludo al encender el carro.
- **Placa:** para el pico y placa.
- **Kilometraje y aceite:** el kilometraje del tablero y el del último cambio. Órbita suma lo que recorres y te avisa a tiempo.
- **Ubicación:** permítela; sirve para el GPS, el clima, las rutas y la velocidad.
- **Ver la música que suena:** actívalo para ver la canción y controlarla. Si Android no deja, ve a **Ajustes de Android › Apps › Órbita › ⋮ › Permitir ajustes restringidos**.
- **Diagnóstico completo:** revisa que todo esté en verde. Cada punto rojo tiene un botón que te lleva al permiso que falta.

### 4. Navegar
- Toca la **lupa** y escribe una dirección o un lugar, o di **«llévame a…»**.
- **Casa y Trabajo:** la primera vez te pide la dirección.
- Al navegar, el mapa se inclina en 3D, gira con el carro y se abre un poco antes de cada giro. Parqueado queda plano.
- Mantén presionado **Mapas** en el menú de burbujas para abrir el mapa en pantalla dividida.

### 5. Voz en español latino
Si la voz suena con acento de España, instala **[SherpaTTS](https://f-droid.org/packages/org.woheller69.ttsengine/)** y descarga una voz **es_MX**. También puedes usar *Servicios de voz de Google* con «Español (Estados Unidos)». Luego elígela en **Ajustes de Android › Texto a voz**.

### 6. Pon tu propio carro en 3D
<img src="docs/captura-generador.png" width="420" align="right" alt="Generador de paquetes">

1. Busca tu carro en **[Sketchfab](https://sketchfab.com/search?features=downloadable&type=models&q=car)** con el filtro *Downloadable*. Bájalo en formato **glTF (.zip)** o **GLB** y revisa su licencia.
2. Ábrelo en el **[generador](https://duendesk8.github.io/orbita-car-launcher/generador/)**:
   - Elige el color.
   - En la vista **Atrás** debes ver las luces rojas; si ves el frente, toca **Girar 180°**.
   - Escribe el autor y la licencia del modelo.
3. Toca **Crear y descargar paquete** y se descarga `orbita-carro.zip`.
4. En la tablet ve a **Ajustes › Importar paquete del carro (.zip)** y elígelo.

Todo se hace en tu navegador: el modelo **no se sube a ningún servidor**. El código del generador está en [`docs/generador/`](docs/generador/).

<br clear="right">

### 7. Asistente con IA (opcional)
1. Entra a **[aistudio.google.com](https://aistudio.google.com/apikey)** con tu cuenta de Google y toca **Create API key**. Es gratis.
2. En Órbita ve a **Ajustes › Asistente de voz › Clave de API** y pégala.
3. Deja presionado el **micrófono** de la barra y pregunta, por ejemplo, «¿cuánto gasté en gasolina este mes?» o «¿cuánto me falta para el aceite?».

Sin clave, los comandos del carro funcionan igual y sin internet.

### 8. Volver al launcher de fábrica
Ve a **Ajustes de Android › Apps › Apps predeterminadas › App de inicio** y elige el launcher original. También puedes desinstalar Órbita.

### Actualizaciones
Vienen activadas de fábrica: cada 12 horas, con Wi-Fi, Órbita revisa este repositorio. Si hay versión nueva, la descarga y verifica que esté firmada con la misma llave. Luego te pregunta **Instalar** cuando estás parqueado. Nada se instala solo.

### En tu país
- **Colombia:** pico y placa de Bogotá, Medellín y Valle de Aburrá, Cali, Bucaramanga, Cartagena y Manizales. Búsqueda de direcciones tipo *Calle 43 # 52-10*. En otras ciudades, como Rionegro, marcas tus días en modo manual.
- **Ecuador:** pico y placa de Quito.
- **Otros países:** mapas, rutas, velocidad, música y OBD funcionan igual. Donde no hay reglas cargadas, la restricción por placa se configura en modo manual.

## Permisos y privacidad

| Permiso | Para qué |
|---|---|
| Ubicación | Velocidad, mapa, navegación, radares y pico y placa |
| Micrófono | Comandos de voz y barras de la música (no graba nada) |
| Bluetooth | Adaptador OBD II y luces LED |
| Notificaciones | Ver la canción que suena y leer mensajes |
| Mostrar sobre otras apps | Botón para volver a Órbita desde Waze o Maps |
| Instalar apps | Instalar las actualizaciones que tú apruebes |

- Tus viajes, tanqueos y mantenimiento se guardan **solo en la tablet**.
- Órbita no tiene cuentas, publicidad ni rastreo.
- Las claves de IA nunca van en las copias de seguridad.

## Reportar un problema
1. En Órbita ve a **Ajustes › Diagnóstico completo › Compartir**.
2. Abre un **[Issue](https://github.com/duendesk8/orbita-car-launcher/issues/new)** y pega el reporte. Cuenta qué tablet usas y qué pasó; una captura de pantalla ayuda mucho.

## Mapas y datos
Mapas: [MapLibre](https://maplibre.org) y [OpenFreeMap](https://openfreemap.org), con datos © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright). Letras: [LRCLIB](https://lrclib.net). Los modelos 3D de Sketchfab pertenecen a sus autores; cada paquete incluye un `LEEME.txt` con los créditos del modelo.

Órbita es un proyecto personal de Juan Carlos Mesa ([@duendesk8](https://github.com/duendesk8)), gratuito y sin publicidad.

## Para desarrolladores

### Compilar
Sin Gradle ni Android Studio, en Linux:

```sh
sudo apt install aapt dalvik-exchange zipalign apksigner default-jdk
ANDROID_JAR=/ruta/android-33/android.jar sh build_linux.sh
```

- `android.jar` (API 33) sale de cualquier Android SDK, en `platforms/android-33/android.jar`.
- Para que la APK se instale encima de la que ya tienes, fírmala con tu llave: `KEYSTORE=/ruta KS_PASS=… KS_ALIAS=…`. Sin llave se usa una de prueba y Android pedirá desinstalar primero.
- **La llave nunca se sube al repositorio** (`*.keystore` está en `.gitignore`).
- Pruebas: `cd tests && node run.js` (interfaz) y `sh tests/run_java.sh` (Java).

### Estructura
```
AndroidManifest.xml
src/com/simple/carlauncher/   Java: actividad, servicio, OBD, música, voz, rutas, actualizaciones
assets/home.html              la interfaz (WebView)
assets/js/                    módulos de la interfaz, se cargan en orden (00-core … r0-v423)
assets/css/                   estilos
res/                          ícono y temas
docs/                         página web (GitHub Pages) y generador de carros 3D
tests/                        pruebas automáticas
CHANGELOG.md                  qué cambió en cada versión
```
