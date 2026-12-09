# Moto Firmware Downloader (MFD)

[![Latest Release](https://img.shields.io/github/v/release/JoshRob297/moto-firmware-downloader.svg)](https://github.com/JoshRob297/moto-firmware-downloader/releases/latest)
[![CI](https://github.com/JoshRob297/moto-firmware-downloader/actions/workflows/ci.yml/badge.svg)](https://github.com/JoshRob297/moto-firmware-downloader/actions/workflows/ci.yml)
[![Node Version](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-blue.svg)](#requisitos)

Herramienta CLI moderna y autónoma para Node.js que se autentica contra la API de Motorola Rescue and Smart Assistant (RSA), descubre las versiones de firmware disponibles en los canales regionales y descarga paquetes ROM oficiales directamente desde los buckets AWS S3 de alta velocidad.

La herramienta evita los errores `410 Missing device fingerprint` y `411 Invalid device fingerprint` introducidos por las actualizaciones de seguridad del servidor entre 2024 y 2026, replicando dinámicamente el cifrado RSA del cliente oficial de Windows.

---

## Política de distribución

**MFD se distribuye exclusivamente a través de GitHub desde la v1.3.0.** No hay publicación en el registro de npm: sin cuenta, sin tokens, sin renovaciones y sin un registro de terceros en la cadena de suministro. Cada release publica el artefacto exacto `mfd-cli.mjs` como asset del GitHub Release junto con los instaladores, de modo que lo que ejecutas es lo que contiene el repositorio.

Las versiones antiguas (`<= 1.2.4`) siguen en el registro de npm como artefactos congelados. No tienen mantenimiento y ya no coinciden con el código actual.

---

## Funciones principales

* **Asistente interactivo:** ejecuta `mfd` sin argumentos para lanzar un asistente paso a paso que busca, lista las compilaciones regionales disponibles y descarga con un solo comando.
* **Búsqueda por IMEI o número de serie:** los equipos celulares se consultan por IMEI y las tablets solo WiFi por número de serie, replicando el endpoint que usa el cliente oficial en cada caso. Ver [`docs/DEVICE-IDENTIFIERS.md`](docs/DEVICE-IDENTIFIERS.md).
* **Captura guiada del token:** el prompt de login imprime los pasos exactos para tomar el token de sesión desde el navegador (consola o pestaña Network). Acepta tanto el formato JWT como el token de 32 caracteres. Ver [`docs/AUTHENTICATION.md`](docs/AUTHENTICATION.md).
* **Descargas aceleradas multihilo:** usa peticiones HTTP `Range: bytes` en paralelo para aprovechar el ancho de banda en conexiones rápidas.
* **Verificación de integridad automática:** valida la estructura del ZIP (EOCD/Directorio Central) y los checksums ETag/MD5 de AWS S3 después de descargar.
* **Doctor de red integrado:** `mfd doctor` aísla las capas DNS, TCP/TLS, proxy y HTTP, y expone el código de error real de transporte detrás del genérico `fetch failed` de Node.
* **Cero dependencias externas:** construido únicamente con módulos estándar nativos de Node.js (`crypto`, `readline`, `child_process`, `stream`, `fs`).

---

## Requisitos
* **Node.js:** v18.0 o superior.
* **Cero dependencias:** implementación pura con Node.js nativo.

---

## Instalación

### Opción A: instalador de una línea (recomendado)

Linux y macOS:

```bash
curl -fsSL https://raw.githubusercontent.com/JoshRob297/moto-firmware-downloader/main/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://raw.githubusercontent.com/JoshRob297/moto-firmware-downloader/main/install.ps1 | iex
```

El instalador valida la versión de Node, comprueba la sintaxis del script, coloca `mfd` en `~/.local/bin` (o `%LOCALAPPDATA%\mfd` en Windows) y avisa de la entrada de PATH cuando hace falta. Cambia el destino con `MFD_DEST=/usr/local/bin`, o instala una revisión concreta con `MFD_REF=v1.3.0`.

### Opción B: descarga manual desde el último release

```bash
curl -fsSL -O https://github.com/JoshRob297/moto-firmware-downloader/releases/latest/download/mfd-cli.mjs
chmod +x mfd-cli.mjs
./mfd-cli.mjs --version
```

### Opción C: clonar el repositorio

```bash
git clone https://github.com/JoshRob297/moto-firmware-downloader.git
cd moto-firmware-downloader
chmod +x mfd-cli.mjs
./mfd-cli.mjs --help
```

Opcional, para exponer el comando `mfd` en local sin ningún registro de por medio:

```bash
npm link        # solo un enlace simbólico local, nunca toca un registro
```

---

## Uso

### 1. Asistente interactivo (recomendado)
Ejecuta `mfd` sin parámetros:
```bash
mfd
```
El asistente hará lo siguiente:
1. Verificar o iniciar tu sesión de Motorola.
2. Pedir el modelo del dispositivo y el IMEI.
3. Consultar el catálogo de Motorola en varios canales regionales (`retla`, `reteu`, `retus`, `retbr`, etc.).
4. Presentar un menú numerado con todas las versiones de firmware disponibles, con nombre de compilación, fecha y tamaño.
5. Descargar el firmware elegido con aceleración multihilo y verificar su integridad.

---

### 2. Modo CLI manual (avanzado y para scripts)

#### Autenticación
```bash
mfd login
```

1. Abre la URL nueva que imprime el CLI e inicia sesión con tu cuenta Motorola / Lenovo.
2. Captura el token de sesión que el navegador entrega al cliente de escritorio:
   * **Consola:** `F12` → Consola → busca `Prevented navigation to "softwareFix://authcallback?...Authorization=eyJ..."`.
   * **Network (lo más fiable):** `F12` → Network → filtra `callback.jhtml` → Response → copia el valor de `Authorization`.
3. Pega la URI completa o solo el token en el prompt.

Ambos formatos funcionan: el JWT (`eyJ...`) de `softwareFix://authcallback` y el valor de 32 caracteres de `softwarefix://callback`. Los tokens duran poco, así que pégalos de inmediato. **No** pegues el `code=` de la URL de redirección `lenovoIdSuccess.html`: el navegador consume ese código de un solo uso antes de que puedas reutilizarlo.

Alternativas no interactivas, útiles cuando la terminal estropea el texto pegado (consola de Windows, tmux, SSH):

```bash
mfd login --token "<token>"              # valida y guarda directamente
mfd login --token-file ~/token.txt       # lee el token desde un archivo
Get-Clipboard | mfd login --stdin        # Windows PowerShell: pasa el portapapeles
```

Procedimiento completo, tabla de códigos de respuesta y solución de problemas: [`docs/AUTHENTICATION.md`](docs/AUTHENTICATION.md).

*Consejo para servidores sin interfaz:* exporta el token directamente por variable de entorno:
```bash
export MFD_JWT="tu_token_de_autorizacion_aqui"
```

#### Buscar y descargar firmware
```bash
mfd imei <Modelo> <IMEI|Serie> [opciones]
```

Pasa un IMEI (`14-15` dígitos) para equipos celulares o un número de serie para tablets solo WiFi; el tipo de identificador se detecta solo, o se fuerza con `--serial`.

**Opciones:**
* `-c, --carrier <Carrier>`: canal del operador objetivo (por defecto: `retla`).
* `-d, --download`: descarga directamente los ZIP de ROM y Fastboot Tool.
* `-o, --output <Directory>`: carpeta de destino personalizada para las descargas.
* `-t, --threads <Number>`: número de hilos de descarga en paralelo (por defecto: `4`).
* `--json`: emite la respuesta cruda de la API en JSON estructurado (ideal para CI/automatización).
* `--urls-only`: emite solo los enlaces S3 firmados y directos (uno por línea) para pasarlos a `curl`, `wget` o `aria2c`.
* `--serial`: trata el identificador como número de serie en lugar de IMEI.

**Ejemplos:**
```bash
# Retail Latinoamérica (por defecto)
mfd imei XT2435-1 351234567890123

# Canal de operador con 8 hilos de descarga en paralelo
mfd imei XT2415-1 351234567890123 --carrier reteu --download -t 8 -o ./firmwares

# Pasar las URLs S3 directas a aria2c
mfd imei XT2435-1 351234567890123 --urls-only | xargs -n 1 aria2c -x 16
```

#### Consultar los parámetros de coincidencia del dispositivo
```bash
mfd search <Modelo> [--json]
```

#### Diagnosticar la conectividad
```bash
mfd doctor [--json]
```
Informa la resolución DNS, el handshake TCP/TLS y el emisor del certificado, el estado del proxy y el código HTTP por endpoint, y luego indica si el backend de Lenovo es alcanzable desde tu máquina.

---

## Detalles técnicos: el bypass del fingerprint
Los servidores de Motorola exigen la cabecera HTTP `X-Device-Fingerprint`. Esta herramienta implementa la lógica reconstruida del cliente oficial de Windows:
1. Pide dinámicamente la clave pública del servidor en `/common/rsa.jhtml`.
2. Construye una cadena en claro: `Timestamp|JWT_Token|EndpointNameinterface`.
3. Cifra la cadena con RSA PKCS#1 v1.5 usando la clave pública del servidor y codifica el resultado en Base64.

---

## Solución de problemas

### `Backend Validation Failed` durante `mfd login`

Desde la v1.3.1, la prueba de login informa el endpoint consultado, la respuesta literal del servidor, el cuerpo crudo y el estado del proxy, y valida contra el mismo endpoint de catálogo que usan los comandos. Lee el código de respuesta:

| Observado | Significado | Acción |
|---|---|---|
| `403 Invalid token.` | El token no es (o ya no es) válido. | Genera una sesión nueva con `N` y pégala de inmediato |
| `410 Missing device fingerprint.` | No se obtuvo la clave RSA antes de la llamada. | Comprueba que `mfd doctor` muestre la prueba RSA como LMSA `0000` |
| `412 Fingerprint expired.` | Desfase de reloj en la máquina. | Sincroniza el reloj del sistema y reintenta |
| `unexpected non-LMSA response (HTTP 404 ...)` | Respondió algo distinto de la API de Lenovo. | Un proxy, VPN, portal cautivo o antivirus con inspección HTTPS está reescribiendo las respuestas; ejecuta `mfd doctor` |

**Qué valor pegar.** Los dos formatos de token que ofrece el flujo LMSA funcionan y el backend los acepta:

* `softwareFix://authcallback?Authorization=eyJ...` (JWT, del prompt del navegador o de la consola).
* `softwarefix://callback?fullName=...&Authorization=<32 caracteres hex>`.

Pega la URI completa o solo el valor del token. Estos tokens duran poco: uno viejo o ya usado responde `403 Invalid token.`, así que pega inmediatamente después de iniciar sesión.

No pegues el parámetro `code=...` de la URL de redirección `lenovoIdSuccess.html`: la página de éxito del navegador consume ese código de un solo uso, y un segundo intento de intercambio responde `oauth2 state not found`.

### `Network failure connecting to https://lsa.lenovo.com/...: fetch failed`

Desde la v1.2.5 el CLI imprime el código real de error de transporte (`ENOTFOUND`, `ECONNRESET`, `ETIMEDOUT`, errores TLS) en lugar del opaco `fetch failed`, y reintenta los fallos transitorios automáticamente. Ejecuta primero el doctor de conectividad:

```bash
mfd doctor
```

Aísla cada capa e informa la resolución DNS, el handshake TCP/TLS (incluido el emisor del certificado, que delata una interceptación TLS), el estado del proxy y el código HTTP por endpoint, y luego indica si el backend es alcanzable. Una corrida sana se ve así:

```text
[OK]   HTTP 302 cookie handshake (GET)
[OK]   HTTP 200 RSA public key (POST) (LMSA code 0000: ...)
[OK]   HTTP 200 login URL dictionary (POST) (LMSA code 0000: success)
[OK]   HTTP 200 catalog endpoint gated (POST) (LMSA code 410: Missing device fingerprint.)
```

Se espera que la prueba del catálogo responda `410 Missing device fingerprint.` antes de iniciar sesión: eso demuestra que el borde de la API sirve a la herramienta y no a un intermediario. Un `404` en HTML o cualquier cuerpo sin campos LMSA significa que algo en tu red está respondiendo en nombre de Lenovo. Un emisor de certificado inesperado significa interceptación TLS.

El backend de Lenovo responde con normalidad cuando se llega por una ruta limpia. Un fallo general de todas las peticiones (handshake de cookies, clave RSA y diccionario de login fallando a la vez) apunta a la salida local, no a una caída del servicio:

* **Bloqueo DNS o resolver filtrado:** `nslookup lsa.lenovo.com` no devuelve nada. Cambia de resolver, desactiva el split-tunnel de la VPN o el portal cautivo.
* **Interceptación TLS:** `mfd doctor` muestra un emisor inesperado en la cadena. Excluye Node.js del escaneo HTTPS del antivirus o proxy.
* **Proxy corporativo:** exporta `HTTPS_PROXY=http://host:port`. MFD instala un dispatcher de proxy automáticamente; con Node 24+ también puedes arrancarlo como `NODE_USE_ENV_PROXY=1 node mfd-cli.mjs`.
* **Bloqueo del ISP o regional:** si el doctor falla en DNS o TCP mientras el servicio está confirmado arriba, reintenta por VPN u otra red.

### La URL de login no abre en el navegador

`mfd login` intenta abrir la URL automáticamente. En Windows usa `rundll32 url.dll,FileProtocolHandler`; se evita `explorer.exe` a propósito porque trata la URL como una ruta y abre tu carpeta de Documentos. Si no se abre nada, la URL siempre se imprime completa: cópiala a mano.

Para forzar un navegador o comando concreto:

```bash
MFD_BROWSER="firefox --new-window" mfd login     # Linux / macOS
$env:MFD_BROWSER="C:\path\to\browser.exe"; mfd login   # Windows PowerShell
```

### Otros problemas

* **El navegador abre una página de login que falla (Windows):** corregido en la v1.3.1. Las compilaciones anteriores lanzaban el navegador con `cmd.exe /c start`, que trunca las URL OAuth en el primer `&`, así que la página se abría solo con `?state=...`. Ahora el CLI entrega la URL completa. La consola siempre imprimió la URL correcta, así que pegarla a mano era el rodeo.
* **Comando no encontrado tras instalar:** el instalador imprime la entrada de PATH que hay que añadir; en Windows reinicia la terminal después.
* **Error de autenticación:** vuelve a ejecutar `mfd login` (o define `export MFD_JWT="..."`).
* **Resultados vacíos o ROM no encontrada:** verifica el código exacto del modelo (por ejemplo `XT2415-1` frente a `XT2435-1`) y prueba otros canales (`retla`, `reteu`, `retus`, `retbr`). MFD imprime la última respuesta del catálogo (endpoint, código y forma del `content`) para que veas si la API no devolvió nada o devolvió una compilación sin recurso de descarga. Ver [`docs/DEVICE-IDENTIFIERS.md`](docs/DEVICE-IDENTIFIERS.md).
* **Entradas duplicadas en la lista de firmware:** MFD colapsa las compilaciones que solo difieren por la firma S3. Si dos entradas siguen pareciendo iguales, la línea de operador las distingue (la lista muestra el canal consultado cuando difiere del reportado).
* **Ejecutar una copia vieja:** comprueba con `mfd --version` y vuelve a ejecutar el instalador para pasar al último release.

---

## Créditos y agradecimientos
* **Ingeniería inversa e implementación en Node.js:** **JoshRob**
* **Arquitectura y concepto base:** [enigma550/LenovoMotoFirmwareDownloader]
* **Discusión de la comunidad:** [Hilo oficial en XDA Forums](https://xdaforums.com/t/tool-cross-platform-moto-firmware-downloader-mfd-v1-1-0-official-s3-roms-rsa-410-411-bypass.4799998/)

---

## Licencia
MIT. Consulta [LICENSE](LICENSE) para los detalles.
