---
layout: default
lang: es_ES
---

# Changelog Audit Santé

# 26/11/2026 - 0.1.1

- Controles más precisos, sin doble conteo: los equipos de un plugin desactivado o eliminado ya no se repiten en los demás controles (mudos, en timeout, sin objeto, valores aberrantes...), y se señala un escenario desencadenado por uno de ellos; excluir un plugin desactivado también lo excluye de los «Equipos fantasma», cuya eliminación automática respeta las exclusiones; un objeto que muestra un escenario ya no está vacío; un escenario en error pero desactivado pasa a «a revisar»; un escenario que ya no puede ejecutarse ya no se cuenta también en «Escenarios que ya no se ejecutan»; los equipos y escenarios desactivados ya no se repiten en «sin comando» y «vacíos»; la previsión de las pilas parte del nivel actual e ignora las lecturas de más de dos semanas; el volumen del historial clasifica los comandos según el total de las dos tablas.
- Informe de diagnóstico: nuevas secciones «Controles ignorados» (fechas, autor y motivo) y «Elementos excluidos de los controles»; los elementos excluidos también aparecen bajo cada control.
- Seguimiento en el tiempo: etiqueta «Nuevo» en los elementos aparecidos desde la auditoría anterior, filtro «Nuevos» y aviso en la cabecera; curva de la nota en las 30 últimas auditorías; botón «Análisis de impacto» que lista todo lo que utiliza un equipo, un comando o un escenario antes de eliminarlo. Nueva comprobación «Errores repetidos en los logs» (errores agrupados por mensaje en las últimas 24 horas).
- Ocho comprobaciones nuevas. Escenarios: posibles bucles entre escenarios (lanzamiento, variable o comando que dispara otro), programaciones que nunca se disparan (no válidas, imposibles o fechadas en un año pasado), disparadores en un comando de acción, escenarios en curso desde hace más de una hora. Equipos y comandos: sensores congelados (valor recibido pero sin cambios, plazo ajustable), valores anómalos (fuera de límites o sonda DS18B20 defectuosa), equipos duplicados (mismo identificador de aparato) y previsión de las pilas pronto agotadas según su historial.
- Botón «Excluir» en más controles: widgets personalizados sin usar, escenarios vacíos, escenarios programados cada minuto, equipos sin comandos o visibles sin objeto padre, plugins activos sin equipos (widget guardado en reserva, regulación que debe ejecutarse cada minuto, equipo contenedor, plugin pasarela...).
- Referencias no encontradas: un número pegado a texto o que empieza por cero (identificador de hardware como `0B11002F#ID#03020#slider#00` en los comandos de un regulador) ya no se toma por un comando eliminado.
- Botón «Excluir» ampliado a los plugins desactivados, los equipos mudos, huérfanos o en timeout, los objetos vacíos y las vistas y diseños vacíos (sensor que cambia rara vez, aparato de temporada, equipo leído por la API, habitación preparada de antemano...).
- Escenarios y equipos desactivados a propósito: botón «Excluir» en seis comprobaciones (escenarios que nunca pueden lanzarse, que ya no se lanzan, que utilizan elementos desactivados, disparados por un equipo desactivado, escenarios desactivados olvidados, equipos desactivados). El elemento sigue apareciendo aparte, ya no cuenta en la nota y se reintegra con un clic.
- Equipos y comandos vinculados a elementos eliminados: ubicación de la referencia (acción antes o después de la ejecución, acción sobre valor, valor vinculado...), apertura directa de la configuración avanzada del comando y botón que quita la acción huérfana mediante Jeedom.
- Comando de información: una acción antes o después de la ejecución, que Jeedom no muestra en este tipo de comando, se indica como oculta, con el procedimiento (guardar el comando sin modificar nada, o el botón «Eliminar el valor info huérfano»).
- Equipos fantasma: corrección automática que elimina los equipos de los plugins que ya no están instalados, con sus comandos y su historial. Los de los plugins desactivados no se modifican.
- Escenarios que usan elementos eliminados: cada referencia indica su ubicación (disparador, condición o acción de un bloque, y «en sus opciones» si está en un campo de la acción).
- Los disparadores de un escenario en modo Programado, que Jeedom conserva en la base pero oculta y no usa, ya no se comprueban.
- Un número mayor que el último identificador asignado por Jeedom (identificador de conversación de Telegram, número de teléfono...) ya no se indica como referencia no encontrada.
- Restos de plugins: se muestran los nombres de los parámetros y se explican las configuraciones guardadas bajo una ruta de archivo o sin nombre de plugin («false», «null»).

# 24/11/2026 - 0.1.0

- Primera versión: 42 comprobaciones en 7 categorías (referencias rotas, escenarios, dispositivos, comandos e historial, objetos/vistas/diseños, plugins y tareas, base de datos y archivos).
- Índice «quién usa qué» creado en una sola lectura de la base de datos.
- Enlaces a la página de Jeedom de cada elemento señalado.
- Archivo de nombres: registro cada hora del nombre de cada elemento, lectura única de las copias de seguridad (y de carpetas adicionales) para las eliminaciones más antiguas, período de eliminación. Lectura en segundo plano con seguimiento del avance, iniciada en la instalación, antes de la primera auditoría (que inicia el usuario).
- Correcciones automáticas limitadas a los elementos que ya nada puede usar.
- Datos del plugin en archivos JSON (`data/`), independientes de la base de datos de Jeedom.
- Puntuación, letra, comprobaciones ignoradas durante un tiempo, comentarios, informe de diagnóstico, dispositivo utilizable en los escenarios.
- Interfaz y documentación ilustrada en francés, inglés, alemán, español e italiano.
- Envío de una copia de seguridad desde el ordenador (.tar.gz, .tgz, .tar o .zip), sin dar acceso a una carpeta.
