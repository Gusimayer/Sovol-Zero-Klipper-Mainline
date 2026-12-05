# 12 — Sistema de audio HDMI en Sovol Zero

## Alcance

Este capítulo documenta la habilitación de audio HDMI en la Sovol Zero (Allwinner H616) para utilizar la salida de audio integrada en la pantalla BTT HDMI5. El trabajo se realizó sobre Armbian y la pila ALSA del sistema.

## Punto de partida

En la configuración Device Tree inicial se observaron estos elementos:

- Dispositivos de audio AHUB1 (`ahub1_plat` y `ahub1_mach`) y componentes DAM.
- El códec H616 aparecía deshabilitado.
- La salida HDMI estaba habilitada.
- El kernel utilizado durante el diagnóstico inicial era `6.18.44-current-sunxi64`.

En esa situación no aparecía un dispositivo PCM utilizable en `/proc/asound/pcm`.

## Configuración Device Tree para HDMI

Las pruebas anteriores permitieron identificar la combinación de estados necesaria para la ruta HDMI:

| Nodo | Estado |
|---|---|
| `ahub1_plat` | `okay` |
| `ahub1_mach` | `okay` |
| `ahub_dam_plat@5097000` | `okay` |
| `ahub_dam_mach` | `disabled` |

Esta configuración corresponde a la variante de pruebas denominada `audio-test3.dtb`. Se mantiene deshabilitado `ahub_dam_mach`; no debe activarse como parte de este procedimiento.

## Instalación persistente mediante User Device Tree Overlay

Para evitar modificar o sustituir el DTB oficial administrado por Armbian, la configuración se aplica mediante un overlay de usuario.

Configuración utilizada:

- DTB base: `/boot/dtb/allwinner/sun50i-h616-sovol-zero.dtb`.
- Directorio de overlays: `/boot/overlay-user/`.
- Nombre del overlay: `sovol-hdmi-audio.dtbo`.
- Fichero de configuración: `/boot/armbianEnv.txt`.

Las líneas relevantes de `/boot/armbianEnv.txt` deben ser:

```ini
fdtfile=sun50i-h616-sovol-zero.dtb
user_overlays=sovol-hdmi-audio
```

No se debe apuntar `fdtfile` a un DTB personalizado ubicado en el directorio gestionado por el paquete del kernel. El DTB oficial permanece como base y el overlay de usuario aplica únicamente los cambios de audio.

### Código fuente del overlay

Crear el fichero `/tmp/sovol-hdmi-audio-overlay-v2.dts` con este contenido:

```dts
/dts-v1/;
/plugin/;

/ {
    fragment@0 {
        target-path = "/soc/ahub1_plat";
        __overlay__ {
            status = "okay";
        };
    };

    fragment@1 {
        target-path = "/soc/ahub1_mach";
        __overlay__ {
            status = "okay";
        };
    };

    fragment@2 {
        target-path = "/soc/ahub_dam_plat@5097000";
        __overlay__ {
            status = "okay";
        };
    };
};
```

El overlay no contiene ningún fragmento para `ahub_dam_mach`, por lo que conserva el estado `disabled` definido por el DTB base.

### Compilar y probar antes de instalar

Compilar el DTS:

```bash
dtc -@ -I dts -O dtb -o /tmp/sovol-hdmi-audio-overlay-v2.dtbo /tmp/sovol-hdmi-audio-overlay-v2.dts
```

Probar la fusión con el DTB oficial, sin modificar todavía los ficheros de arranque:

```bash
fdtoverlay -i /boot/dtb/allwinner/sun50i-h616-sovol-zero.dtb -o /tmp/sovol-hdmi-audio-test-v2.dtb /tmp/sovol-hdmi-audio-overlay-v2.dtbo
```

Inspeccionar los estados resultantes:

```bash
dtc -I dtb -O dts /tmp/sovol-hdmi-audio-test-v2.dtb 2>/dev/null | grep -A 18 -E 'ahub1_plat \\{|ahub1_mach \\{|ahub_dam_plat@5097000 \\{|ahub_dam_mach \\{'
```

Antes de instalar, comprobar que el resultado contiene los tres nodos indicados en `okay` y que `ahub_dam_mach` continúa en `disabled`.

### Copia de seguridad e instalación

Crear el directorio si todavía no existe:

```bash
sudo mkdir -p /boot/overlay-user
```

Si ya existe un overlay activo con el mismo nombre, conservarlo antes de sustituirlo:

```bash
sudo cp -a /boot/overlay-user/sovol-hdmi-audio.dtbo /boot/overlay-user/sovol-hdmi-audio-v1.dtbo
```

Instalar el nuevo overlay:

```bash
sudo cp /tmp/sovol-hdmi-audio-overlay-v2.dtbo /boot/overlay-user/sovol-hdmi-audio.dtbo
```

Comprobar que el fichero instalado coincide con el compilado:

```bash
cmp -s /tmp/sovol-hdmi-audio-overlay-v2.dtbo /boot/overlay-user/sovol-hdmi-audio.dtbo && echo "V2 VERIFICADO" || echo "ERROR: el overlay no coincide"
```

Comprobar la configuración de arranque:

```bash
grep -E '^(fdtfile|user_overlays)=' /boot/armbianEnv.txt
```

No reiniciar hasta confirmar el DTB oficial, el nombre del overlay y la copia instalada.

### Recuperación

Si el sistema no arranca correctamente después de instalar el overlay, se puede restaurar la copia anterior desde una sesión de recuperación:

```bash
sudo cp -a /boot/overlay-user/sovol-hdmi-audio-v1.dtbo /boot/overlay-user/sovol-hdmi-audio.dtbo
```

Si se necesita desactivar temporalmente el overlay, quitar `sovol-hdmi-audio` de `user_overlays` en `/boot/armbianEnv.txt`, manteniendo `fdtfile=sun50i-h616-sovol-zero.dtb`.

## Permisos de usuario

Se añadió el usuario `sovol` al grupo `audio`:

```bash
sudo usermod -aG audio sovol
```

Para que el nuevo grupo se aplique a una sesión existente, puede ser necesario cerrar la sesión y volver a entrar o reiniciar los servicios correspondientes.

## Prueba de sonido confirmada en las pruebas anteriores

En una prueba anterior se verificó la salida estéreo con ALSA mediante:

```bash
speaker-test -D hw:0,0 -c 2 -t sine -f 440
```

La prueba se ejecutó a 48 kHz y se confirmó sonido audible por la BTT HDMI5.

La enumeración ELD del monitor identificó un receptor HDMI Lontium Semi y capacidades LPCM estéreo con frecuencias de 32, 44,1 y 48 kHz, y formatos de 16, 20 y 24 bits.

En el sistema estaban disponibles `aplay` y `ffplay`; `mpg123` no estaba instalado en el momento de la comprobación.

## Validación del overlay V2 y estado pendiente

En la preparación de la versión V2 se ha comprobado:

- La compilación del overlay DTS mediante `dtc`.
- La fusión del overlay con el DTB oficial mediante `fdtoverlay`.
- Los estados resultantes de los cuatro nodos: AHUB1 y `ahub_dam_plat` en `okay`, y `ahub_dam_mach` en `disabled`.
- La instalación del fichero en `/boot/overlay-user/sovol-hdmi-audio.dtbo` y su coincidencia binaria con el overlay compilado.
- La configuración de `armbianEnv.txt` para cargar el DTB oficial y el overlay de usuario.

**Pendiente de confirmar tras el reinicio con V2:**

- Que Armbian arranca correctamente con el overlay aplicado.
- Que ALSA registra de nuevo la tarjeta HDMI.
- Que la reproducción vuelve a escucharse por la BTT HDMI5 usando el overlay V2.
- La selección persistente de la salida de audio tras cada arranque.
- La reproducción automática desde macros de Klipper y su latencia al iniciar.

Por tanto, la prueba de sonido histórica confirma que la ruta HDMI llegó a funcionar, pero no sustituye la validación de arranque y reproducción de esta instalación V2.

## Comprobaciones útiles

Después de reiniciar, comprobar la detección de la tarjeta:

```bash
cat /proc/asound/cards
cat /proc/asound/pcm
aplay -l
```

Para repetir la prueba de tono, una vez confirmada la tarjeta y su índice:

```bash
speaker-test -D hw:0,0 -c 2 -t sine -f 440
```

El índice `hw:0,0` depende del orden de enumeración ALSA; si cambia, consultar primero `aplay -l`. En las pruebas previas también se utilizó `plughw:0,0` a 48 kHz, estéreo y S16_LE.

## Referencias

- [ALSA — utils](https://www.alsa-project.org/wiki/ALSA_Utils)
- [Armbian](https://www.armbian.com/)

---

**Navegación:** [← Índice de hardware](README.md) | [Siguiente: migración OEM a Mainline](../migration/README.md)
