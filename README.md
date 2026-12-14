# PersonalFuelToken

Prototipo en Python para una **Raspberry Pi con pantalla OLED SSD1306 de 128 × 64 píxeles**. Muestra una presentación personal y consulta una página del Ministerio de Industria, Comercio y Mipymes (MICM) de la República Dominicana para mostrar precios de combustibles.

La alternancia entre las dos vistas se realiza mediante un script Bash. El árbol revisado contiene únicamente `gas.py`, `press.py` y `shellthing.sh`.

> **Estado:** proyecto experimental. La extracción depende de posiciones fijas del texto de una página externa. Se verificaron los scripts con red y pantalla simuladas; no se validaron precios actuales ni funcionamiento sobre una Raspberry Pi física.

## Funcionalidades

| Función | Estado observado en el código |
| --- | --- |
| Presentación personal en OLED | Implementada en `press.py` |
| Consulta de precios de combustibles | Implementada en `gas.py`, pendiente de validar contra el HTML vigente |
| Alternancia automática de vistas | Implementada en `shellthing.sh` |
| Consulta de gas natural vehicular (GNV) | Se extrae al diccionario, pero no se dibuja en pantalla |
| Tipos de cambio de dólares y euros | Mencionados en comentarios; sin implementación |
| Información del sistema de la Raspberry Pi | Mencionada en comentarios; sin implementación |
| Cambio de vista mediante botón | Mencionado en comentarios y texto de pantalla; sin lectura de GPIO ni eventos |

No hay una aplicación web, API, base de datos ni configuración de tokens en los archivos revisados.

## Estructura

```text
.
├── gas.py          # Consulta HTTP, extracción de precios y dibujo de la vista
├── press.py        # Dibujo de la presentación personal
└── shellthing.sh   # Bucle que ejecuta ambas vistas en secuencia
```

Ambos scripts Python inicializan la pantalla al cargar el módulo. Importarlos también intenta acceder al hardware.

## Requisitos

- Raspberry Pi con un sistema Linux y Python 3.
- Pantalla OLED SSD1306 compatible, de 128 × 64 píxeles.
- Interfaz I²C habilitada y pantalla conectada correctamente.
- Conexión a Internet para la consulta de combustibles.
- Bash para ejecutar el bucle de alternancia.

Los scripts construyen `Adafruit_SSD1306.SSD1306_128_64(rst=None)` sin pasar un dispositivo SPI. Su configuración está orientada al uso de I²C con los valores predeterminados de esa biblioteca. Aunque declaran `DC`, `SPI_PORT` y `SPI_DEVICE`, no utilizan esas constantes para configurar la pantalla.

El repositorio no incluye un diagrama de conexiones, una dirección I²C explícita, un modelo de Raspberry Pi ni versiones de Python o sistema operativo. Verifica el voltaje, pinout, dirección y bus de tu módulo antes de conectarlo; no se puede deducir un cableado completo de estos archivos.

### Dependencias de Python

| Importación | Distribución correspondiente |
| --- | --- |
| `Adafruit_GPIO.SPI` | `Adafruit-GPIO` |
| `Adafruit_SSD1306` | `Adafruit-SSD1306` |
| `PIL` | `Pillow` |
| `bs4` | `beautifulsoup4` |

`time`, `subprocess` y `urllib.request` forman parte de la biblioteca estándar. Algunas importaciones no se utilizan.

No existe `requirements.txt` ni un archivo que fije versiones. Los nombres anteriores se derivan de las importaciones del código; no se comprobó una combinación instalable de los controladores Adafruit con un sistema actual.

## Instalación

Clona el repositorio:

```bash
git clone https://github.com/MikeHiciano/PersonalFuelToken.git
cd PersonalFuelToken
python3 -m venv .venv
source .venv/bin/activate
```

Como punto de partida para reproducir el entorno, las dependencias externas se pueden solicitar así:

```bash
python3 -m pip install Adafruit-GPIO Adafruit-SSD1306 Pillow beautifulsoup4
```

**Este procedimiento de instalación no se ejecutó durante la revisión.** Puede requerir bibliotecas del sistema, acceso al bus y ajustes por compatibilidad de los controladores. Si se cambia a otra biblioteca de pantalla, habrá que adaptar las importaciones y la inicialización; instalar un controlador distinto por sí solo no modifica el código.

Configura I²C y comprueba que el sistema detecta la pantalla antes de ejecutar los scripts.

## Uso

Desde la raíz del repositorio y con el entorno activado:

```bash
python3 press.py
```

Muestra una presentación en inglés que incluye “Hi Everyone”, el nombre Mike y “*Press the button*”. El texto invita a pulsar un botón, pero el programa no implementa esa interacción.

Para consultar y mostrar combustibles:

```bash
python3 gas.py
```

La pantalla presenta gasolina premium, gasolina regular, gasoil óptimo, gasoil regular, kerosene y GLP. Los valores se dibujan como texto extraído; no se convierten a números ni se comprueba su moneda, unidad o período de vigencia.

Para alternar las vistas:

```bash
bash shellthing.sh
```

Detén el bucle con `Ctrl+C`. No se necesita cambiar el permiso del archivo al invocarlo mediante Bash.

### Qué hace el bucle

1. Ejecuta `python3 press.py` en primer plano.
2. Ejecuta `kill $!` y espera cinco segundos.
3. Ejecuta `python3 gas.py` en primer plano.
4. Ejecuta de nuevo `kill $!`, espera cinco segundos y repite.

Cada script Python espera además 0,1 segundos antes de finalizar. El ciclo completo tarda aproximadamente diez segundos más los tiempos de ejecución y de consulta de red; no hay una temporización exacta.

**Problema del bucle:** no se crean trabajos en segundo plano con `&`, por lo que `$!` no identifica a los Python ejecutados. En una ejecución normal del script, los `kill` no tienen un PID válido y pueden mostrar errores. El bucle no usa `set -e`, por lo que puede continuar después de esos errores o de un fallo de Python.

El script usa rutas relativas: ejecútalo desde la carpeta del proyecto. El encabezado de estilo SysV init no instala ni configura un servicio automáticamente.

## Fuente y extracción de datos

`gas.py` consulta esta URL fija:

```text
https://micm.gob.do/direcciones/combustibles
```

La función `datagas()`:

1. Descarga la respuesta con `urllib.request.urlopen`.
2. Procesa el HTML con BeautifulSoup usando `html.parser`.
3. Busca el primer elemento `tbody` y obtiene todo su texto.
4. Extrae precios mediante segmentos de caracteres con posiciones fijas.
5. Guarda los resultados en el diccionario global `datos`.

| Clave de `datos` | Segmento del texto |
| --- | --- |
| `gasolina_premium` | `[16:26]` |
| `gasolina_regular` | `[42:52]` |
| `gasoil_optimo` | `[65:75]` |
| `gasoil_regular` | `[89:99]` |
| `kerosene` | `[107:117]` |
| `glp` | `[146:156]` |
| `gnv` | `[183:193]` |

No se buscan etiquetas de combustible ni se recorren celdas por significado. Cambios de espacios, etiquetas, orden o contenido pueden producir valores incorrectos sin generar una excepción.

La URL está documentada como fuente configurada en el código; su disponibilidad y el formato vigente no pudieron comprobarse con la herramienta de consulta durante esta revisión.

## Limitaciones conocidas

- **Sin validación del contenido:** una tabla corta puede generar precios vacíos y una página sin `tbody` provoca `IndexError`.
- **Sin tratamiento de fallos de red:** no hay reintentos, captura de excepciones ni un timeout explícito en `urlopen`. Una consulta lenta puede retrasar la alternancia.
- **Sin actualización del diccionario en llamadas repetidas:** `datos.setdefault(...)` conserva el primer valor de cada clave. Volver a llamar a `datagas()` en el mismo proceso no sustituye los precios previos. El bucle Bash inicia un proceso nuevo en cada ciclo, por lo que no reutiliza ese diccionario.
- **Pantalla pequeña:** no hay ajuste automático, paginación ni cálculo del ancho del texto; el resultado debe comprobarse físicamente para descartar recortes.
- **Funciones incompletas:** el botón, los tipos de cambio y la información del sistema no están implementados.
- **Sin persistencia:** no se guarda un histórico, una fecha de consulta ni una copia de los datos obtenidos.
- **Sin configuración externa:** URL y textos están definidos en el código; no hay argumentos de línea de comandos ni variables de entorno propias.
- **Sin entorno reproducible:** faltan versiones fijadas, pruebas automatizadas y configuración de integración continua.
- **Control de procesos incorrecto:** los `kill $!` del bucle no corresponden a los procesos ejecutados en primer plano.

## Verificación realizada

Revisión del **13 de diciembre de 2026**, sobre `master`, commit [a1fc725b5406ddd1bf2a0afadb108bd7e57fad46](https://github.com/MikeHiciano/PersonalFuelToken/commit/a1fc725b5406ddd1bf2a0afadb108bd7e57fad46).

| Comprobación | Resultado |
| --- | --- |
| Lectura de los tres archivos del repositorio | Completada |
| Sintaxis de ambos scripts con el parser de Python 3.14.4 | Correcta |
| Sintaxis Bash con `bash -n shellthing.sh` | Correcta |
| Ejecución de ambos scripts con pantalla simulada y Pillow real | Generan imágenes monocromas de 128 × 64 |
| Extracción con BeautifulSoup real y HTML sintético | Genera las siete claves previstas |
| Segunda consulta con valores distintos | Confirma que `setdefault` conserva los anteriores |
| HTML con tabla corta | Confirma precios vacíos sin validación |
| HTML sin `tbody` | Confirma `IndexError` |

Las comprobaciones de ejecución utilizaron dobles de los módulos Adafruit y una respuesta HTTP local simulada. No se ejecutó el bucle infinito ni se enviaron solicitudes reales desde esos scripts.

**Pendiente de validar:** instalación de las dependencias en Raspberry Pi, comunicación I²C, aspecto físico de la pantalla, compatibilidad de los controladores y exactitud de los precios frente a la fuente vigente. La sintaxis correcta no demuestra que el sistema completo funcione en hardware.

## Mejoras sugeridas

- Extraer filas y celdas por nombre de combustible en lugar de usar posiciones de caracteres.
- Validar precios y fecha de vigencia, mostrando un mensaje de error cuando la fuente no sea utilizable.
- Añadir timeout, manejo de errores y un intervalo de consulta configurable.
- Sustituir `setdefault` por asignación si se desea actualizar datos dentro del mismo proceso.
- Separar consulta, extracción y dibujo para probarlos sin inicializar la pantalla.
- Corregir la gestión del bucle y, si se necesita arranque automático, añadir una configuración de servicio explícita.
- Documentar el cableado probado y fijar versiones de dependencias.

## Licencia

No se encontró un archivo de licencia en el árbol revisado. Que el repositorio sea público no define por sí solo permisos de reutilización o redistribución; consulta al propietario.
