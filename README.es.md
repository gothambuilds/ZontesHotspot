# OpenCfMoto para Zontes: modo hotspot

**Android Auto en tableros Zontes que se conectan al hotspot del teléfono.**

[Descargar el último APK](../../releases/latest) · [Full documentation in English](README.md)

Algunos tableros Zontes no crean su propia red Wi‑Fi: vos encendés el hotspot del teléfono y la moto se
conecta. Este repositorio tiene un parche que agrega ese modo a
[OpenCfMoto](https://github.com/zanderp/open-cfmoto) y compila el APK listo para instalar.

Probado en una **Zontes T310 T2** con un OnePlus CPH2655, Android 16 y Android Auto 18.2. Si lo probás en
otro modelo, contá en un issue cómo te fue.

## Instalación

1. Bajá el APK e instalalo. Si ya tenías OpenCfMoto de otro origen, desinstalalo antes.
2. En **Garage**, cargá la moto a mano y marcá **La moto se conecta al punto de acceso de mi teléfono**. El
   QR que solo abre la descarga de Carbit no sirve.

## Conectar a mano (sin root)

### 1. Activá el servidor de Android Auto

1. En los ajustes del teléfono, buscá **Android Auto** y abrilo.
2. Bajá hasta **Versión** y tocala unas 10 veces, hasta que ofrezca activar las opciones de desarrollador.
   Aceptá.
3. Tocá **⋮** arriba a la derecha, entrá en **Configuración de desarrollador** y activá **Fuentes
   desconocidas**.
4. Volvé, tocá **⋮** otra vez y elegí **Iniciar servidor de unidad principal** (*Start head unit server*).
   Tiene que quedar una notificación fija.

Los pasos 1 a 3 se hacen una sola vez. El 4 se repite cada vez que reiniciás el teléfono o se actualiza
Android Auto.

### 2. Conectá la moto

1. Forzá el cierre de la app oficial (驾驶伴侣 o Carbit Ride), porque usa los mismos puertos.
2. Encendé el hotspot con el nombre y la clave que muestra la moto, respetando mayúsculas y minúsculas.
3. Dejá el tablero en la pantalla de conexión.
4. Fijate en los ajustes del hotspot que aparezca **1 dispositivo conectado**. Si no aparece, revisá el
   nombre y la clave.
5. En OpenCfMoto, tocá **Connect** y esperá 2 o 3 minutos sin tocar **Stop**.

Al terminar, tocá **Stop** y apagá el hotspot. El servidor se apaga desde el mismo menú **⋮** de Android Auto.

Si no conecta, abrí un issue con el log (**Share Logs**) y contá si la moto figuraba conectada al hotspot.
Revisalo antes de publicarlo: puede incluir el nombre de tu hotspot y de tus dispositivos Bluetooth.

## Inicio automático con root (opcional)

Activá **Setup → Inicio automático con root** y Connect enciende el servidor y el hotspot. Para
que no arranque al abrir la app, desactivá **Conexión automática al iniciar**.

La app se detiene sola tras 10 minutos sin señal de la moto. Sin root, el servidor y el hotspot los apagás
vos.

Es una versión no oficial y sin garantía. Probala con la moto parada. Licencia
[AGPL-3.0](LICENSE), igual que OpenCfMoto.
