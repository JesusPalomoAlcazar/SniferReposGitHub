# Manual técnico: SniferReposGitHub

Fecha del documento: 20/12/2026. El proyecto no lleva número de versión.

SniferReposGitHub avisa al móvil cuando sube el contador de descargas de algún archivo publicado en las Releases de una lista de repositorios de GitHub. Este manual explica cómo está construido y cómo funciona por dentro. Para ponerlo en marcha, consulta el [README](../README.md).

## Índice

1. [Qué es y cómo encaja](#1-qué-es-y-cómo-encaja)
2. [Tecnologías](#2-tecnologías)
3. [Estructura del repositorio](#3-estructura-del-repositorio)
4. [Esquema de componentes](#4-esquema-de-componentes)
5. [Funciones del script](#5-funciones-del-script)
6. [Arranque y ciclo de vida](#6-arranque-y-ciclo-de-vida)
7. [Flujo de una comprobación](#7-flujo-de-una-comprobación)
8. [Conexiones externas](#8-conexiones-externas)
9. [Cálculo de descargas nuevas](#9-cálculo-de-descargas-nuevas)
10. [Configuración](#10-configuración)
11. [Datos guardados y seguridad](#11-datos-guardados-y-seguridad)
12. [Errores y registro](#12-errores-y-registro)
13. [Pruebas](#13-pruebas)
14. [Cómo hacer cambios habituales](#14-cómo-hacer-cambios-habituales)
15. [Limitaciones conocidas](#15-limitaciones-conocidas)

## 1. Qué es y cómo encaja

Es un script de Python que se ejecuta en GitHub Actions. No tiene servidor, base de datos ni interfaz. Tres ideas explican el diseño:

- **GitHub no avisa de las descargas.** Solo ofrece un contador acumulado por archivo. Para saber si ha habido descargas hay que guardar el valor anterior y compararlo con el actual.
- **El propio repositorio es la memoria.** Cada ejecución de Actions empieza en una máquina limpia, así que los últimos contadores se guardan en `estado.json` mediante un commit.
- **La notificación la envía ntfy.sh.** El script publica un mensaje en un tema y la app de ntfy del móvil, suscrita a ese tema, lo muestra.

## 2. Tecnologías

| Elemento | Versión | Uso |
|---|---|---|
| Python | El `python3` que traiga `ubuntu-latest`; hace falta 3.9 o posterior por `str.removesuffix` | Lenguaje del script |
| Biblioteca estándar de Python | – | `urllib.request` para la red y `json` para los datos. No hay dependencias que instalar |
| GitHub Actions | `actions/checkout@v7` en `ubuntu-latest` | Ejecución programada |
| API REST de GitHub | Sin versión fijada | Lectura de los contadores |
| ntfy.sh | Servicio público | Envío del aviso al móvil |

## 3. Estructura del repositorio

| Archivo | Contenido |
|---|---|
| [monitor.py](../monitor.py) | Todo el código: consulta, compara, avisa y guarda |
| [config.json](../config.json) | Lista de repositorios vigilados |
| [estado.json](../estado.json) | Últimos contadores conocidos. Lo escribe el script; no se edita a mano |
| [.github/workflows/monitor.yml](../.github/workflows/monitor.yml) | Programación, permisos y pasos en GitHub Actions |
| [README.md](../README.md) | Puesta en marcha y uso |
| `docs/` | Este manual |

## 4. Esquema de componentes

```mermaid
flowchart LR
    subgraph actions["GitHub Actions: monitor.yml"]
        cron["Cron o botón Run workflow"]
        script["monitor.py"]
        guardar["Paso Guardar estado<br/>commit y push"]
    end
    subgraph repo["Archivos del repositorio"]
        config["config.json"]
        estado["estado.json"]
    end
    subgraph externos["Servicios externos"]
        api["API REST de GitHub<br/>Releases"]
        ntfy["ntfy.sh"]
    end
    movil["App ntfy en el móvil"]

    cron -->|lanza| script
    config -->|repos que vigilar| script
    estado -->|contadores anteriores| script
    api -->|contadores actuales| script
    script -->|contadores nuevos| estado
    script -->|aviso| ntfy
    ntfy -->|notificación| movil
    estado -->|si ha cambiado| guardar
```

Cada flecha indica hacia dónde va la información o la orden. Se omite el paso inicial, que descarga el repositorio.

| Componente | Responsabilidad |
|---|---|
| `monitor.yml` | Decide cuándo se ejecuta, entrega los secretos y hace el commit de `estado.json` |
| `monitor.py` | Contiene toda la lógica. No sabe nada de git: solo lee y escribe archivos |
| `config.json` | Dice qué se vigila |
| `estado.json` | Recuerda los contadores entre ejecuciones |

## 5. Funciones del script

El código no tiene clases. Son cuatro funciones en [monitor.py](../monitor.py):

| Función | Qué hace | La llama |
|---|---|---|
| `api(url)` | Hace una petición GET a GitHub y devuelve el JSON. Añade el token si existe `GITHUB_TOKEN` | `contadores` |
| `contadores(repo)` | Recorre todas las Releases de un repositorio y devuelve un diccionario `{"tag/archivo": descargas}` | `main` |
| `avisar(topic, titulo, mensaje)` | Publica el mensaje en ntfy.sh | `main` |
| `main()` | Lee la configuración y el estado, compara, avisa y guarda | El arranque del script |

## 6. Arranque y ciclo de vida

El workflow se lanza de dos formas: por el cron `4-59/5 * * * *` o a mano con **Run workflow**. El cron pide una ejecución cada 5 minutos, en los minutos 4, 9, 14… para evitar los minutos redondos.

**La frecuencia real es mucho menor.** GitHub no garantiza los cron y se salta la mayoría. Entre el 25/11/2026 y el 20/12/2026 hubo 66 ejecuciones programadas: la separación mínima fue de 2 h 19 min, la mediana de 8 h 9 min y la máxima de 25 h 53 min. No se pierden descargas, porque el contador es acumulado, pero el aviso puede tardar horas.

Cada ejecución tiene tres pasos:

1. Descargar el repositorio con `actions/checkout`.
2. Ejecutar `python3 monitor.py`.
3. Si `estado.json` ha cambiado, hacer commit y push como `github-actions[bot]`.

Otros ajustes del workflow:

- `concurrency: monitor` impide que dos ejecuciones trabajen a la vez. La que está en marcha no se cancela.
- `timeout-minutes: 5` corta una ejecución atascada.
- `permissions: contents: write` permite el push del paso 3.

## 7. Flujo de una comprobación

Esto es lo que hace `main()`:

1. Lee `NTFY_TOPIC`. Si falta y no se ha usado `--dry-run`, termina con error.
2. Carga los repositorios de `config.json` y los contadores de `estado.json`. Si este no existe, parte de un estado vacío.
3. Pide los contadores actuales de cada repositorio. Si uno falla, conserva sus contadores anteriores y sigue con el siguiente. Si además es nuevo, no lo guarda, para que la próxima vez siga contando como nuevo.
4. Si el repositorio no estaba en el estado, guarda sus contadores como punto de partida y no avisa.
5. Si ya estaba, compara archivo por archivo y apunta los que han subido.
6. Muestra el resultado en el registro. Con `--dry-run` termina aquí, sin enviar ni guardar.
7. Si hay descargas nuevas, envía **un solo aviso** con una línea por archivo.
8. Guarda `estado.json` si los contadores han cambiado o si han pasado más de 30 días desde la última escritura.
9. Si han fallado todos los repositorios, termina con error.

El aviso se envía antes de guardar. Así, si ntfy falla, el estado no cambia y la siguiente ejecución lo vuelve a intentar.

## 8. Conexiones externas

| Servicio | Petición | Detalles |
|---|---|---|
| API de GitHub | `GET https://api.github.com/repos/<usuario>/<repo>/releases?per_page=100&page=N` | Pide páginas de 100 Releases hasta recibir una incompleta. Usa `tag_name`, `assets[].name` y `assets[].download_count` |
| ntfy.sh | `POST https://ntfy.sh/<tema>` | El cuerpo es el mensaje en UTF-8. Las cabeceras `Title` y `Tags: inbox_tray` ponen el título y el icono |

Las dos tienen un tiempo máximo de espera de 30 segundos y no se reintentan dentro de la misma ejecución.

En Actions se usa el token automático `github.token`, que amplía el límite de peticiones de la API. Ese token solo da acceso a su propio repositorio y a lo público, así que **los repositorios vigilados tienen que ser públicos**.

## 9. Cálculo de descargas nuevas

Para cada archivo, identificado por `tag/archivo`:

```text
descargas nuevas = contador actual - contador guardado   (0 si el archivo no estaba guardado)
```

Solo se avisa si el resultado es mayor que cero. En el texto se quita el sufijo `-releases` del nombre del repositorio.

Ejemplo con el repositorio `u/App-releases`, ya conocido:

| Archivo | Guardado | Actual | Línea del aviso |
|---|---|---|---|
| `v1.0/App.exe` | 5 | 7 | `App v1.0/App.exe: +2 (total 7)` |
| `v1.1/App.exe` | No estaba | 1 | `App v1.1/App.exe: +1 (total 1)` |

El título sería «2 assets con descargas nuevas». Con un solo archivo es «Nueva descarga», aunque haya subido en varias unidades.

Un archivo nuevo en un repositorio conocido cuenta desde cero, así que sus primeras descargas sí se avisan. Si un contador baja, por ejemplo al borrar un archivo y volver a subirlo, se guarda el valor nuevo sin avisar.

## 10. Configuración

| Opción | Dónde | Valor | Obligatoria |
|---|---|---|---|
| `repos` | `config.json` | Lista de textos `usuario/repo` | Sí |
| `NTFY_TOPIC` | Secret del repositorio, o variable de entorno en local | Tema de ntfy | Sí, salvo con `--dry-run` |
| `GITHUB_TOKEN` | Lo pone el workflow | Token automático de Actions | No |
| `DIAS_KEEPALIVE` | Constante en `monitor.py` | 30 días | – |
| `cron` | `monitor.yml` | `4-59/5 * * * *` | – |

El formato de `config.json` no se valida. Si el JSON es incorrecto o falta `repos`, el script termina con una excepción. Un nombre de repositorio mal escrito se trata como un repositorio que falla.

## 11. Datos guardados y seguridad

`estado.json` tiene dos campos:

- `keepalive`: fecha y hora UTC de la última escritura.
- `repos`: por cada repositorio, los contadores de cada `tag/archivo`.

El campo `keepalive` evita que GitHub desactive el cron, cosa que hace tras 60 días sin actividad en el repositorio. Aunque no haya descargas, el archivo se reescribe pasados 30 días y eso genera un commit.

Al quitar un repositorio de `config.json`, sus contadores desaparecen del estado en la siguiente ejecución.

**Secretos.** El tema de ntfy se guarda en el secret `NTFY_TOPIC` y no aparece en el código. Hay que tratarlo como una contraseña: los avisos se envían sin autenticación, y quien conozca el tema puede leerlos y también publicar en él.

**Datos públicos.** El repositorio es público, así que cualquiera puede ver `config.json`, `estado.json`, su historial y los registros de Actions.

## 12. Errores y registro

El registro es la salida del script, visible en la pestaña *Actions* de GitHub:

| Texto | Significado |
|---|---|
| `[NUEVO]` | Repositorio visto por primera vez; se guarda sin avisar |
| `[DESCARGA]` | Archivo con descargas nuevas |
| `[ERROR]` | No se ha podido consultar un repositorio |
| `Sin descargas nuevas` | No hay nada que avisar |

| Fallo | Qué ocurre |
|---|---|
| Falla algún repositorio, pero no todos | Se registra y la ejecución termina **como correcta** |
| Fallan todos | La ejecución termina con error y no se guarda nada en GitHub |
| Falla ntfy | La ejecución termina con error, sin guardar. Se reintenta en la siguiente |
| Falla el push de `estado.json` | El aviso ya se ha enviado y se repetirá en la siguiente ejecución |

## 13. Pruebas

No hay pruebas automáticas. Para comprobar un cambio sin enviar ni guardar nada:

```powershell
python monitor.py --dry-run
```

Consulta GitHub de verdad y compara con el `estado.json` local. Haz antes `git pull`: el workflow actualiza ese archivo en GitHub, y con una copia antigua saldrán como nuevas descargas que ya se avisaron.

`--dry-run` no prueba el envío a ntfy ni el commit. Para probarlo todo, descarga un archivo de una Release y lanza el workflow a mano.

## 14. Cómo hacer cambios habituales

| Cambio | Qué tocar |
|---|---|
| Vigilar otro repositorio, o dejar de hacerlo | La lista `repos` de `config.json` |
| Cambiar la frecuencia | La línea `cron` de `monitor.yml`. Pedir más ejecuciones no asegura que GitHub las haga |
| Cambiar el texto del aviso | En `main()`, la línea que añade a `avisos` y la llamada a `avisar` |
| Cambiar el icono o añadir prioridad | Las cabeceras de `avisar()` |
| Usar otro servicio de avisos | La función `avisar()` y, si cambia el secreto, el bloque `env` de `monitor.yml` |
| Cambiar el tema de ntfy | El secret `NTFY_TOPIC` en GitHub y la suscripción en el móvil |

Antes de subir un cambio hay que hacer `git pull`, porque el workflow añade commits a `main`.

## 15. Limitaciones conocidas

- **Los avisos pueden tardar horas**, por la frecuencia real del cron (apartado 6).
- **Un repositorio que falla siempre pasa desapercibido** mientras otro funcione: solo se ve en el registro.
- **Con la lista `repos` vacía** la ejecución termina con el error «No se pudo consultar ningún repo».
- **No se sabe quién descarga.** GitHub solo da el número, que incluye bots y escáneres.
- **No se cuentan** los archivos «Source code» automáticos ni los `git clone`.
