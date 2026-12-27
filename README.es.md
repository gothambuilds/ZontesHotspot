# OpenCfMoto para Zontes: modo hotspot

**Android Auto en tableros Zontes que se conectan al hotspot del teléfono.**

[Descargar el último APK](../../releases/latest) · [Full documentation in English](README.md)

Algunos tableros Zontes no crean su propia red Wi‑Fi: vos encendés el hotspot del teléfono y la moto se
conecta. Este repositorio tiene un parche que agrega ese modo a
[OpenCfMoto](https://github.com/zanderp/open-cfmoto) y compila el APK listo para instalar.

Probado en una **Zontes T310 T2** con un OnePlus CPH2655, Android 16 y Android Auto 18.2. Si lo probás en
otro modelo, contá en un issue cómo te fue.

## Uso

1. Instalá el APK. Si ya tenías OpenCfMoto de otro origen, desinstalalo antes.
2. En los ajustes de Android Auto, tocá **Versión** unas 10 veces. Después, en **⋮ → Configuración de
   desarrollador**, activá **Fuentes desconocidas**, y en **⋮** tocá **Iniciar servidor de unidad
   principal**. Este último paso se repite cada vez que reiniciás el teléfono.
3. Forzá el cierre de la app oficial (驾驶伴侣 o Carbit Ride).
4. Encendé el hotspot con el nombre y la clave que muestra la moto, y dejá el tablero en la pantalla de
   conexión.
5. En **Garage**, cargá la moto a mano y marcá **La moto se conecta al punto de acceso de mi teléfono**.
6. Tocá **Connect**.

**Con root:** activá **Setup → Inicio automático con root** y Connect enciende el servidor y el hotspot. Para
que no arranque al abrir la app, desactivá **Conexión automática al iniciar**.

Todo se apaga solo tras 10 minutos sin señal de la moto.

Es una versión no oficial y sin garantía. Probala con la moto parada. Licencia
[AGPL-3.0](LICENSE), igual que OpenCfMoto.
