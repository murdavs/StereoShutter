# Cyberpunk 2077 2.51 · 3D gratuito para Steam y GOG

[Descargar StereoShutter Manager](https://github.com/murdavs/StereoShutter/releases/download/manager-v0.1.175/StereoShutterManager.zip) · [English](CYBERPUNK_2077.md)

**3D 1.0.3** · Instala la versión estable gratuita desde StereoShutter Manager 0.1.171 o posterior. Necesitas tu propia copia del juego en Steam o GOG. Puedes jugar sin cuenta de StereoShutter.

**3D nativo de CD PROJEKT RED**

**Adaptación y mejoras de murdavs · StereoShutter Team**

## Novedades

- Ahora puedes acercar o alejar el arma al apuntar sin cambiar su posición en reposo.
- Las manos ocupan menos pantalla al bloquear con la katana y al apuntar con miras abiertas.
- El arma se distingue mejor del salpicadero. Los indicadores de impacto, las marcas del escáner y la mira del vehículo siguen mejor la profundidad del objetivo.
- Se reduce la separación entre las dos imágenes al acercarte mucho a un personaje o sujetarlo por detrás.

## Jugar desde el Manager

1. Si aún no has guardado tus ajustes, abre Cyberpunk 2077 en 2D desde tu tienda. Aplica los ajustes en el menú principal y sal. No hace falta empezar una partida. Si usas Steam, déjalo abierto.
2. En la ficha pulsa **Añadir 3D** o **Actualizar 3D** con el juego cerrado. En **Configurar 3D** puedes cambiar la salida inicial, **SBS** (lado a lado). Para gafas de obturación, selecciona **StereoShutter**, la pantalla y el perfil de las gafas. Desactiva G-SYNC para esa pantalla y revisa el ajuste de HDR si lo usas.
3. Al **100 %** cada ojo recibe la resolución de la pantalla principal. Si necesitas más rendimiento, elige **75 %** o **50 %** cuando estén disponibles. El modo de DLSS se ajusta por separado en el juego.
4. Guarda y pulsa **Iniciar juego**. El Manager activa el 3D nativo durante la sesión y lo desactiva al salir. Si la profundidad se ve invertida, pulsa **Ctrl + Alt + F9** una vez.

Si cambias Ray Tracing o Path Tracing, guarda los ajustes, cierra el juego y vuelve a abrirlo desde el Manager. El juego selecciona las correcciones de reflejos y sombras al arrancar.

En el Manager 0.1.171.1 puedes guardar el brillo de las gafas aunque el HDR esté desactivado. Para ver los demás ajustes de imagen, activa **Opciones avanzadas**.

Si **Añadir 3D** reconoce un parche que ya tienes instalado, puedes volver a vincularlo sin cambiar los archivos del juego. Si ves una lista de rutas ocupadas, comprueba qué mod utiliza esos archivos y haz una copia antes de desactivarlo.

Para retirar el fix, cierra el juego y pulsa **Desinstalar 3D** en su ficha.

## Imagen limpia en 3D

El Manager desactiva temporalmente cinco efectos cuando están disponibles y los restaura al salir. Si cambias de preset gráfico, revísalos en **Ajustes → Gráficos → Básico**.

- **Profundidad de campo** y **desenfoque de movimiento** pueden emborronar los objetos al cambiar de distancia o girar.
- **Viñeteado**, **aberración cromática** y **grano de película** pueden añadir bordes oscuros, franjas de color o ruido distinto en cada ojo.

Los **destellos de lente** son opcionales. Puedes mantenerlos junto con los halos de las luces. Deja desactivada la resolución dinámica. Si ves los textos dobles, activa la reducción de efectos de posprocesado de la interfaz en **Accesibilidad → Interfaz**.

## DLSS y generación de fotogramas

Con el juego cerrado, abre **Configurar 3D** en el Manager. Puedes desactivar la generación de fotogramas o elegir **NVIDIA DLSS 2×** o **NVIDIA DLSS 3×** cuando estén disponibles. Esta elección conserva tu método de escalado.

Si prefieres hacerlo en el juego, ábrelo en 2D y entra en **Ajustes → Gráficos → Generación de fotogramas**. Elige **Desactivada** o **NVIDIA DLSS**, aplica los cambios, sal y vuelve a iniciar desde el Manager. Para DLSS Frame Generation, activa la programación de GPU acelerada por hardware (HAGS) en Windows y reinicia el PC si cambias este ajuste.

La generación de fotogramas AMD FSR aún no es compatible con el 3D. Si tienes activa la generación AMD FSR, el Manager te ofrece **Desactivar y jugar** o, con una NVIDIA compatible y HAGS activo, **Usar DLSS y jugar**. Guarda tu elección e inicia el juego en 3D sin cambiar el escalado. **Cancelar** deja tus ajustes como estaban.

- **Sin generación** se prioriza la respuesta del control.
- **2×** añade una imagen entre dos reales. Con gafas a 60 ciclos, empieza aquí si mantienes al menos 30 FPS reales.
- **3×** añade dos imágenes entre dos reales. Si el juego ofrece Multi Frame Generation en tu RTX 50, elige **3× fijo**. Con gafas a 90 ciclos busca al menos 30 FPS reales estables. El control sigue dependiendo de los fotogramas reales. Si notas tirones, reduce la carga gráfica o prueba 2×.
- **DLSS Equilibrado** es un buen punto de partida. Prueba **Rendimiento** si necesitas más fluidez con Path Tracing o **Calidad** si tienes margen. Ray Tracing y Path Tracing no requieren 3×. Si ves estelas al girar, prueba a desactivar la reconstrucción de rayos.

La RTX 4090 admite 2× de forma nativa.

## Miras y aplicaciones opcionales

La mira adaptativa se activa automáticamente en las ópticas compatibles. Prueba a apuntar primero a una superficie cercana y después a un objeto lejano. La marca central sigue la distancia del objetivo y el cuerpo del visor conserva su posición. Si falta una referencia de profundidad, la marca mantiene brevemente el último ajuste. Algunas ópticas especiales conservan su comportamiento original.

Con gafas, inicia RTSS antes del juego si quieres ver tus gráficas. Si usas MSI Afterburner, selecciona qué datos mostrar en su pestaña de monitorización. La posición, el tamaño y el diseño se ajustan en RTSS. En SBS directo se conserva la presentación habitual de RTSS.

ReShade y RenoDX son opcionales y se instalan por separado. La integración local se probó con ReShade 6.9.0 de 64 bits con soporte de complementos. Si ya está cargado por otra vía compatible, evita instalar una segunda copia. Para la vía local, el archivo de la versión compatible es **bin/x64/StereoShutterFX/ReShade64.dll**. Conserva las DLL que instala el Manager. Si el rendimiento baja, compara primero la misma escena con los efectos de ReShade desactivados.

## Tres perfiles de cámara

En el Manager 0.1.175, abre **Configurar 3D → Cámara y HUD** y elige un perfil. En el apartado de apuntado, **Convergencia** acerca o aleja el arma mientras apuntas. Cada perfil guarda su propio valor.

Con el juego cerrado puedes editarlos en **Cámara y HUD**. En partida, mantén **Ctrl + F2** para ver los ajustes. Pulsa el **botón Guía de Xbox** o **Ctrl + F7** para cambiar de perfil. Si otra aplicación captura Guía, usa el teclado.

La primera instalación incluye el perfil **A pie** ya ajustado. Al actualizar se conservan tus ajustes guardados.

1. **On foot · A pie** para explorar y apuntar.
2. **Exterior** para conducir en tercera persona.
3. **Cabin · Cabina** para leer el salpicadero y mirar al exterior.

**Ctrl + Mayús + F7** alterna el cambio automático al conducir. Al salir del vehículo recuperas el perfil que usabas a pie. Para fijar uno, desactiva el cambio automático y selecciónalo manualmente.

## Ajustar el perfil activo

Los cambios se guardan automáticamente en cada perfil. El cambio automático al conducir es común a los tres. Cambiar de perfil conserva la salida 3D, DLSS y la generación de fotogramas.

- **Escena** · Ctrl + F3 / F4 ajusta la profundidad (25–600 %). Ctrl + F5 / F6 cambia la convergencia (25–750 %). Ctrl + ← / → aleja o acerca la escena (−150 a +150).
- **Arma en reposo** · Añade Mayús a esos tres atajos para ajustar la profundidad (25–1200 %), la convergencia (10–900 %) o la posición del arma (−124 a +150).
- **Profundidad al apuntar** · Ctrl + ↓ / ↑ ajusta cuánta profundidad conserva la escena (5–100 %). Ctrl + Av Pág / Re Pág ajusta el relieve del arma (100–800 %).
- **Convergencia del arma al apuntar** · **Ctrl + Supr** aleja el arma y **Ctrl + Insert** la acerca (−100 a +500, de dos en dos). Cero deja el ajuste neutro. También puedes usarlo al bloquear con la katana si el relieve al apuntar supera el 100 %. El recorrido depende de la mira y es menor en cabina. Si ves **Locked** con una mira de gran aumento, el ajuste se guarda pero no se aplica a esa mira.
- **Diálogos y primeros planos** · Ctrl + Mayús + Av Pág / Re Pág ajusta la intensidad de la corrección (0–100 %). Cero la desactiva.
- **Interfaz** · Ctrl + Mayús + ↓ / ↑ aleja o acerca el HUD (−100 a +150). Cero sitúa su posición base en la pantalla. Ctrl + Mayús + H alterna el ajuste adaptativo, activado de inicio.

## Informar de un problema con gafas activas

Con el juego cerrado, abre el informe del juego en el Manager y pulsa **Diagnosticar el próximo inicio**. Inicia el juego desde el Manager. Si ves un parpadeo, pulsa **Ctrl+Alt+F1**. Sal del juego normalmente y deja el Manager abierto hasta que se cierre StereoShutter. Pulsa **Ver archivo** y revisa el ZIP local antes de compartirlo en privado. Si aparece un ZIP anterior, pertenece a otra sesión y queda fuera del informe nuevo.
