# Cyberpunk 2077 2.51 · 3D gratuito para Steam y GOG

[Descargar StereoShutter Manager](https://github.com/murdavs/StereoShutter/releases/download/manager-v0.1.170/StereoShutterManager.zip) · [English](CYBERPUNK_2077.md)

**3D 1.0.0** · Instala el 3D gratis desde StereoShutter Manager. Necesitas tu propia copia del juego en Steam o GOG.

**3D nativo de CD PROJEKT RED**

**Adaptación y mejoras de murdavs · StereoShutter Team**

## Novedades

- El fix 3D de Cyberpunk 2077 es gratuito para Steam y GOG. Puedes jugar sin cuenta de StereoShutter.
- La profundidad cambia con más suavidad al recargar, en combate cercano y en los diálogos.
- Con DLSS Frame Generation 2× o 3× e imagen de 10 bits, el indicador de impacto y los recuadros de la mira del vehículo se ajustan mejor a la distancia del objetivo.
- Se mejora la transición del menú a la partida con DLSS Frame Generation 2× y 3×.

## Jugar desde el Manager

1. Necesitas el juego y StereoShutter Manager actualizado. Si es tu primera vez, abre Cyberpunk en 2D, aplica los ajustes en el menú principal y sal. Si usas Steam, déjalo abierto.
2. En la ficha pulsa **Añadir 3D** o **Actualizar 3D** con el juego cerrado. En **Configurar 3D** puedes cambiar la salida inicial, **SBS** (lado a lado). Para gafas de obturación, selecciona **StereoShutter**, la pantalla y el perfil de las gafas. Desactiva G-SYNC para esa pantalla y revisa el ajuste de HDR si lo usas.
3. Al **100 %** cada ojo recibe la resolución de la pantalla principal. Si necesitas más rendimiento, elige **75 %** o **50 %** cuando estén disponibles. El modo de DLSS se ajusta por separado en el juego.
4. Guarda y pulsa **Iniciar juego**. El Manager activa el 3D nativo para la sesión. Déjalo activado. Si la profundidad se ve invertida, pulsa **Ctrl + Alt + F9** una vez.

Para retirar el fix, cierra el juego y pulsa **Desinstalar 3D** en su ficha.

## Imagen limpia en 3D

El Manager desactiva temporalmente cinco efectos cuando están disponibles y los restaura al salir. Si cambias de preset gráfico, revísalos en **Ajustes → Gráficos → Básico**.

- **Profundidad de campo** y **desenfoque de movimiento** pueden emborronar los objetos al cambiar de distancia o girar.
- **Viñeteado**, **aberración cromática** y **grano de película** pueden añadir bordes oscuros, franjas de color o ruido distinto en cada ojo.

Los **destellos de lente** son opcionales. Puedes mantenerlos junto con los halos de las luces. Deja desactivada la resolución dinámica. Si ves los textos dobles, activa la reducción de efectos de posprocesado de la interfaz en **Accesibilidad → Interfaz**.

## DLSS y generación de fotogramas

Si tienes activa la generación AMD FSR, el Manager te ofrece **Desactivar y jugar** o, con una NVIDIA compatible y HAGS activo, **Usar DLSS y jugar**. Guarda tu elección e inicia el juego en 3D sin cambiar el escalado. **Cancelar** deja tus ajustes como estaban.

En **Ajustes → Gráficos → Generación de fotogramas** selecciona **Desactivada** o **NVIDIA DLSS**. Aplica los cambios, sal y vuelve a iniciar desde el Manager. La generación AMD FSR aún no es compatible con el 3D. Puedes mantener tu método de escalado. Para DLSS Frame Generation, activa la programación de GPU acelerada por hardware (HAGS) en Windows y reinicia el PC si cambias este ajuste.

- **Sin generación** se prioriza la respuesta del control.
- **2×** añade una imagen entre dos reales. Con gafas a 60 ciclos, empieza aquí si mantienes al menos 30 FPS reales.
- **3×** añade dos imágenes entre dos reales. Si el juego ofrece Multi Frame Generation en tu RTX 50, elige **3× fijo**. Con gafas a 90 ciclos busca al menos 30 FPS reales estables. El control sigue dependiendo de los fotogramas reales. Si notas tirones, reduce la carga gráfica o prueba 2×.
- **DLSS Equilibrado** es un buen punto de partida. Prueba **Rendimiento** si necesitas más fluidez con Path Tracing o **Calidad** si tienes margen. Ray Tracing y Path Tracing no requieren 3×. Si ves estelas al girar, prueba a desactivar la reconstrucción de rayos.

La RTX 4090 admite 2× de forma nativa.

## Tres perfiles de cámara

Con el juego cerrado puedes editarlos en **Cámara y HUD**. En partida, mantén **Ctrl + F2** para ver los ajustes. Pulsa el **botón Guía de Xbox** o **Ctrl + F7** para cambiar de perfil. Si otra aplicación captura Guía, usa el teclado.

Los valores iniciales indican **profundidad y convergencia** relativas a cada cámara. Las actualizaciones conservan tus perfiles.

1. **On foot · A pie** para explorar y apuntar. Escena 334 % y 29 %. Arma 800 % y 600 %.
2. **Exterior** para conducir en tercera persona. Escena 400 % y 150 %. Arma 600 % y 450 %.
3. **Cabin · Cabina** para leer el salpicadero y mirar al exterior. Escena 55 % y 500 %. Arma 400 % y 300 %.

**Ctrl + Mayús + F7** alterna el cambio automático al conducir. Al salir del vehículo recuperas el perfil que usabas a pie. Para fijar uno, desactiva el cambio automático y selecciónalo manualmente.

## Ajustar el perfil activo

Los cambios se guardan automáticamente en cada perfil. El cambio automático al conducir es común a los tres. Cambiar de perfil conserva la salida 3D, DLSS y la generación de fotogramas.

- **Escena** · Ctrl + F3 / F4 ajusta la profundidad. Ctrl + F5 / F6 cambia la convergencia. Ctrl + ← / → aleja o acerca la escena.
- **Arma** · Añade Mayús a esos tres atajos para ajustar solo el arma.
- **Apuntado** · Ctrl + ↓ / ↑ ajusta cuánta profundidad conserva la escena al apuntar (70 % inicial). Ctrl + Av Pág / Re Pág ajusta el relieve del arma al apuntar (400 % inicial).
- **Diálogos** · Ctrl + Mayús + Av Pág / Re Pág ajusta la corrección de primeros planos. Empieza al 100 %. Cero la desactiva.
- **Interfaz** · Ctrl + Mayús + ↓ / ↑ aleja o acerca el HUD. Empieza en +60. Cero sitúa su posición base en la pantalla. Ctrl + Mayús + H alterna el ajuste adaptativo, activado de inicio.
