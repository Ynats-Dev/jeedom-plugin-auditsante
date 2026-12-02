---
layout: default
lang: es_ES
---

# Plugin Audit Santé

Audit Santé revisa a fondo su instalación Jeedom y reúne en una sola página todo lo necesario para auditarla: los **huérfanos** (escenarios que nunca se ejecutan, equipos que no sirven para nada, variables sin usar...), las **referencias rotas** a elementos eliminados, los elementos **olvidados** o **desactivados**, y lo que **satura** la box (historial, logs, mensajes).

Se centra en lo que Jeedom no señala en ninguna parte: un escenario disparado por un equipo desactivado, una vista que muestra un comando eliminado, los equipos de un plugin desinstalado, el historial de comandos que ya no existen, las tareas programadas de un plugin eliminado...

Cada problema aparece con un **enlace** a la página de Jeedom donde corregirlo. El plugin también da una nota en porcentaje, con una letra de **A** (en plena forma) a **F** (estado crítico).

## Instalación

Instale el plugin y actívelo. El equipo **Auditoría de salud** se crea automáticamente. No se necesita ninguna dependencia.

Requisito: Jeedom 4.4 o superior.

## Ejecutar una auditoría

Abra *Plugins > Monitoring > Audit Santé* y haga clic en **Ejecutar la auditoría**. La auditoría dura de unos segundos a un minuto según el tamaño de la instalación. No modifica nada en Jeedom: lee la base de datos y los archivos de log, y solo escribe sus propios archivos de datos.

**Antes de la primera auditoría**, dos pasos:

1. **Leer las copias de seguridad**: el plugin lee una vez sus copias de seguridad de Jeedom para construir el archivo de nombres (ver más abajo), de modo que el informe pueda nombrar los elementos eliminados. Esta lectura empieza en cuanto se instala el plugin, en segundo plano; mientras no se haya hecho, el botón de la cabecera propone **Leer las copias de seguridad**. La cabecera muestra su progreso; puede salir de la página. Sin copias de seguridad en la box, termina en unos segundos. La duración de lectura de cada copia de seguridad se anota en el log y en el informe de diagnóstico.
2. **Ejecutar la auditoría**: una vez leídas las copias de seguridad, es usted quien ejecuta la auditoría. El plugin nunca la ejecuta por su cuenta (salvo la auditoría automática, si la ha configurado).

![Paso 1: leer las copias de seguridad](images/step1.png)

![Lectura de las copias de seguridad en curso](images/scan.png)

El informe muestra:

- la **letra** y la **nota** en porcentaje;
- **Por tratar con prioridad**: los tres problemas más importantes;
- el número de comprobaciones **Por corregir**, **Por verificar**, **Nada que señalar**, las **Informaciones** y las que ha **Ignorados**;
- una nota por categoría: haga clic en una categoría para mostrar sus comprobaciones;
- la lista de comprobaciones. Por defecto, solo se muestran las **Por tratar**. Haga clic en una comprobación para ver los elementos afectados (cada uno es un enlace a su página), por qué es importante y qué hacer.

![Informe de auditoría](images/report.png)

### Seguir la evolución

- **Novedades**: cada auditoría se compara con la anterior. Un elemento aparecido desde entonces lleva la etiqueta **Nuevo**, y la comprobación indica cuántos ha ganado («+2 nuevos»). También se marca una comprobación que no señalaba nada, o que pasa de «A verificar» a «A corregir». La cabecera del informe da su número; un clic muestra el filtro **Nuevos**. Los valores que cambian de una auditoría a otra (fecha, nivel de pila, tamaño) no cuentan como novedad. El mensaje enviado al centro de mensajes (opción «Avisar de nuevos problemas») cita también las comprobaciones que han ganado elementos.
- **Evolución de la nota**: la curva de la cabecera muestra la nota de las 30 últimas auditorías, con la diferencia respecto a la auditoría anterior. Pase el ratón por un punto para ver su fecha y el número de problemas. En el primer uso, la curva retoma el historial del comando «Nota» del equipo.

### Análisis de impacto

Antes de eliminar, desactivar o sustituir un equipo, un comando o un escenario, el botón **Análisis de impacto** (arriba de la página) lista todo lo que lo utiliza: escenarios (con la ubicación: disparador, bloque SI, acción...), otros equipos y comandos, interacciones, vistas, diseños, resúmenes de objetos, configuración y usuarios. Para un equipo, se detalla cada uno de sus comandos. Escriba al menos dos caracteres del nombre y elija el elemento. Como en el resto de la auditoría, un comando llamado por su nombre en un bloque de código o por un programa externo no se detecta.

## Qué comprueba el plugin

El plugin lee una sola vez toda la instalación (objetos, equipos, comandos, escenarios y todos sus bloques, interacciones, vistas, diseños, diseños 3D, resúmenes, configuración, usuarios) y construye el índice « quién usa qué ». Reconoce las referencias `#1234#` (comando), `#eqLogic12#` (equipo), `#scenario5#` y `scenario_id` (escenario), así como los elementos colocados en las vistas y los diseños. Un número mayor que el último identificador asignado por Jeedom no se indica como no encontrado: nunca designó un elemento (identificador de conversación de Telegram, número de teléfono escrito entre almohadillas...).

### Referencias rotas

| Comprobación | Importancia | Qué se busca | Corrección automática |
|---|---|---|---|
| Escenarios que usan elementos eliminados | Alta | Cuando se elimina un comando, un equipo o un escenario, los escenarios que lo usaban conservan una referencia a un número que ya no existe (#1234#). El bloque afectado falla en silencio o se detiene con un error. |  |
| Equipos y comandos vinculados a elementos eliminados | Alta | Virtuales, acciones sobre valor, pre y post ejecución, comandos vinculados (estado de un interruptor...): un equipo o comando que apunta a un comando eliminado ya no funciona correctamente. |  |
| Vistas, diseños y resúmenes vinculados a elementos eliminados | Media | Las vistas, diseños, diseños 3D y resúmenes de objetos conservan los elementos eliminados: se muestran vacíos o falsean los resúmenes (temperatura media, número de luces encendidas...). |  |
| Interacciones vinculadas a elementos eliminados | Media | Una interacción cuya respuesta o acciones usan un comando eliminado responde mal o ya no hace nada. |  |
| Configuración y usuarios vinculados a comandos eliminados | Media | Comandos de alerta (timeout, batería, peligro...), comando de respuesta de las interacciones o comando de notificación de un usuario: si se ha eliminado, Jeedom ya no le avisa. |  |

### Escenarios

| Comprobación | Importancia | Qué se busca | Corrección automática |
|---|---|---|---|
| Escenarios en error | Alta | La última ejecución de estos escenarios terminó en error. Puede que ya no hagan lo que espera sin que usted lo note. |  |
| Escenarios disparados por un equipo desactivado | Alta | Un equipo desactivado, o cuyo plugin está desactivado o eliminado, ya no envía ningún valor: los escenarios que desencadena ya no se ejecutan. Jeedom no lo indica en ningún sitio. |  |
| Escenarios activos que nunca pueden ejecutarse | Media | Estos escenarios están activos pero no tienen ni disparador ni programación, no los llama ningún otro escenario, equipo, interacción, vista o diseño, y no se muestran en el dashboard. Por lo tanto nunca se ejecutan, salvo a mano o por la API. |  |
| Escenarios que usan elementos desactivados | Media | Estos escenarios activos leen o controlan el comando de un equipo desactivado (o cuyo plugin está desactivado o eliminado), o inician un escenario desactivado: estas acciones no tienen efecto y las condiciones leen un valor congelado. |  |
| Escenarios que pueden relanzarse en bucle | Media | Un escenario lanza otro, escribe una variable o actualiza un comando que dispara otro escenario, el cual acaba relanzando el primero. Sin una condición que detenga la cadena, se ejecutan sin fin y saturan la box. Una variable relanza los escenarios que dispara en cada escritura, aunque su valor no cambie. |  |
| Programaciones que nunca se disparan | Media | Programación no válida, imposible (30 de febrero, 31 de abril...) o fechada en un año pasado: Jeedom la acepta sin avisar, pero el escenario nunca se inicia por ella. |  |
| Escenarios disparados por un comando de acción | Media | Jeedom solo inicia un escenario ante un cambio de valor de un comando info. Un disparador en un comando de acción (Encender, Abrir...) nunca se produce. |  |
| Escenarios que ya no se ejecutan | Baja | Estos escenarios activos tienen un desencadenante o una programación, pero no se han ejecutado desde hace mucho tiempo (o nunca). Puede que la condición de desencadenamiento ya no se produzca: sensor sustituido, modo eliminado... Los que ya no pueden ejecutarse en absoluto (desencadenante eliminado, desactivado o sobre un comando de acción, programación imposible) los indica su control específico y no se repiten aquí. |  |
| Escenarios desactivados olvidados | Baja | Escenarios desactivados que ningún otro elemento activa ni ejecuta. Saturan la lista y pueden reactivarse por error. |  |
| Escenarios vacíos | Baja | Escenarios sin ningún bloque: se ejecutan para nada o se crearon y luego se olvidaron. Los escenarios desactivados que nada utiliza aparecen en «Escenarios desactivados olvidados». |  |
| Escenarios en curso desde hace mucho | Baja | Estos escenarios se ejecutan desde hace más de una hora: espera (sleep, wait) muy larga o bucle infinito. Mientras un escenario se ejecuta, Jeedom ignora sus nuevos disparos, salvo si permite varias ejecuciones simultáneas. |  |
| Logs de los escenarios | Baja | Un escenario con log en tiempo real o muy hablador puede producir un archivo de varias decenas de MB. Los logs de los escenarios eliminados también permanecen en el disco. | Sí |
| Escenarios programados cada minuto | Info | Un escenario programado cada minuto se ejecuta 1440 veces al día. A menudo, un disparador sobre el comando vigilado hace lo mismo sin cargar la box. |  |

### Equipos

| Comprobación | Importancia | Qué se busca | Corrección automática |
|---|---|---|---|
| Equipos fantasma (plugin eliminado o desactivado) | Alta | Cuando un plugin se elimina o desactiva, sus equipos permanecen en la base: ya no aparecen en ninguna parte, pero los escenarios, vistas y diseños que los usan dejan de funcionar. | Sí |
| Equipos en timeout | Media | Estos equipos no se han comunicado dentro del plazo de alerta configurado: pila agotada, módulo fuera de alcance, aparato desenchufado... |  |
| Pilas bajas | Media | El nivel de pila de estos equipos está por debajo del umbral de alerta (Ajustes > Sistema > Configuración > Equipos, o umbral propio del equipo). |  |
| Equipos mudos | Baja | Equipos activos cuyos comandos info no han recibido ningún valor desde hace mucho tiempo, y sin plazo de alerta (timeout) configurado: Jeedom nunca los señala. A menudo son módulos muertos o retirados de la casa. |  |
| Equipos huérfanos | Baja | Equipos activos pero ocultos, ninguno de cuyos comandos está historizado ni se usa en otro lugar (escenario, otro equipo, interacción, vista, diseño, resumen). Aparentemente no sirven para nada. Los comandos usados solo en un bloque código de un escenario, por su nombre, no se detectan. |  |
| Equipos desactivados | Baja | Un equipo desactivado ya no envía nada pero conserva sus comandos, su historial y sus vínculos. A menudo corresponde a un aparato que ya no existe. |  |
| Equipos visibles sin objeto padre | Baja | Un equipo sin objeto padre no aparece en ningún dashboard, aunque esté marcado como « Visible ». |  |
| Equipos sin comandos | Baja | Equipos activos que no tienen ningún comando: creación sin terminar, inclusión fallida o resto de un antiguo aparato. Los equipos desactivados aparecen en «Equipos desactivados». |  |
| Equipos duplicados | Baja | Varios equipos de un mismo plugin tienen el mismo identificador de aparato (dirección del módulo): inclusión hecha dos veces, equipo antiguo conservado tras una reinclusión... Los escenarios pueden usar la copia que ya no recibe nada. |  |
| Pilas pronto agotadas | Info | Según el historial de su nivel de batería, estos equipos alcanzarán el umbral crítico en los próximos tres meses. Solo se analizan los comandos de batería historizados (tipo genérico Batería) actualizados en las dos últimas semanas; un cambio de pila reinicia el cálculo. |  |

### Comandos e historial

| Comprobación | Importancia | Qué se busca | Corrección automática |
|---|---|---|---|
| Comandos sin equipo | Media | Comandos cuyo equipo ya no existe. Invisibles en la interfaz, permanecen en la base con su historial. | Sí |
| Historial de comandos eliminados | Media | Valores historizados de comandos que ya no existen. Ocupan espacio en la base y ralentizan las copias de seguridad, sin poder consultarse. | Sí |
| Sensores congelados | Media | Estas medidas (temperatura, humedad, presión, luminosidad, CO2...) siguen llegando, pero su valor no ha cambiado desde hace mucho: sonda desconectada o averiada cuyo módulo reenvía el último valor. Los escenarios y la calefacción se basan en un valor falso. |  |
| Valores anómalos | Baja | El valor actual de estos comandos sale de los límites mínimo y máximo de su configuración, o vale -127 u 85 °C, valores devueltos por una sonda de temperatura DS18B20 defectuosa. O el sensor falla, o los límites están mal ajustados (indicadores y gráficos falseados). |  |
| Volumen del historial | Info | Los comandos historizados sin purga, o que registran un valor cada segundo, hacen crecer la base, alargan las copias de seguridad y ralentizan los gráficos. |  |
| Comandos sin usar | Info | Comandos ocultos, no historizados y no usados en ninguna parte (escenario, equipo, interacción, vista, diseño, resumen). No molestan, pero a menudo señalan equipos que hay que limpiar. |  |
| Comandos sin tipo genérico | Info | El tipo genérico indica a la aplicación móvil, a los asistentes de voz y a algunos plugins lo que hace un comando (luz, enchufe, temperatura...). Sin él, el comando no aparece o aparece mal. |  |

### Objetos, vistas y diseños

| Comprobación | Importancia | Qué se busca | Corrección automática |
|---|---|---|---|
| Objetos vacíos | Baja | Objetos (habitaciones) sin equipo, sin escenario mostrado, sin objeto hijo y sin resumen: sobrecargan el dashboard y las listas de selección. |  |
| Vistas y diseños vacíos | Baja | Vistas sin ningún elemento y diseños sin ningún elemento colocado: creación inacabada o resto de una organización antigua. |  |
| Widgets personalizados sin usar | Baja | Widgets creados en Herramientas > Widgets que ningún comando usa. |  |

### Plugins y tareas

| Comprobación | Importancia | Qué se busca | Corrección automática |
|---|---|---|---|
| Demonios y dependencias en fallo | Alta | Un plugin cuyo demonio está detenido o cuyas dependencias no están instaladas ya no se comunica con sus equipos. |  |
| Tareas programadas en error | Media | Las tareas del motor de tareas (crons del core y de los plugins) en error ya no se ejecutan correctamente. |  |
| Tareas y listeners huérfanos | Media | Tareas programadas y listeners que llaman a una clase o función que ya no existe, generalmente la de un plugin eliminado. Funcionan en vacío y llenan los logs de errores. | Sí |
| Plugins desactivados | Baja | Un plugin desactivado sigue instalado: ocupa espacio, aparece en el centro de actualizaciones y sus equipos se convierten en fantasmas. |  |
| Plugins activos sin equipos | Info | Plugins activados que no tienen ningún equipo. Algunos plugins funcionan sin equipos (herramientas, temas, pasarelas); los demás quizá sean inútiles. Los plugins que por naturaleza no gestionan equipos (su página no muestra ni lista de equipos ni botón Añadir: asistentes, herramientas, temas) no se señalan; solo se indica su número. |  |
| Restos de plugins eliminados | Baja | Configuración y entradas del centro de actualizaciones de plugins que ya no están instalados. No afectan al funcionamiento pero reaparecen si se reinstala el plugin. |  |

### Base de datos y archivos

| Comprobación | Importancia | Qué se busca | Corrección automática |
|---|---|---|---|
| Variables sin usar | Baja | Variables de escenario que ningún escenario (incluidos los bloques de código), equipo, interacción, vista o diseño lee ni escribe. Suelen ser restos de escenarios eliminados. Las usadas solo por un programa externo (API) o por un plugin que guarda su propia configuración también aparecen. El control cubre los usos que Jeedom muestra en Herramientas > Variables y busca además en los bloques de código, las vistas y los diseños. |  |
| Variables de elementos eliminados | Baja | Variables vinculadas a un escenario o un equipo que ya no existe. | Sí |
| Bloques de escenarios huérfanos | Baja | Bloques, subbloques y expresiones de escenarios que ya no están vinculados a ningún escenario (restos de eliminaciones o copias interrumpidas). Ocupan la base sin servir. |  |
| Tamaño de la base de datos | Info | Las tablas más voluminosas de la base de Jeedom. El historial casi siempre representa la mayor parte. |  |
| Archivos de log voluminosos | Baja | Un log voluminoso suele indicar un plugin dejado en Debug o un error que se repite. Desgasta la tarjeta SD y llena el disco. |  |
| Errores repetidos en los logs | Baja | Errores escritos varias veces en los logs en las últimas 24 horas, agrupados por mensaje (los números variables, como identificadores y duraciones, se confunden). Un error que se repite indica un plugin mal configurado, una tarea que falla en cada paso o un aparato inalcanzable, y oculta los errores puntuales. |  |
| Centro de mensajes | Baja | Decenas de mensajes sin tratar ahogan las alertas importantes: ya no se leen. |  |

## Cálculo de la nota

Cada comprobación tiene una importancia, que da su peso en la nota:

| Importancia | Peso |
|-------------|------|
| Alta        | 10   |
| Media       | 5    |
| Baja        | 2    |
| Info        | 0    |

Una comprobación **Nada que señalar** suma todos sus puntos, una comprobación **Por verificar** la mitad, una comprobación **Por corregir** ninguno. Las informaciones y las comprobaciones ignoradas no cuentan.

| Letra | Nota mínima |
|-------|-------------|
| A     | 90          |
| B     | 80          |
| C     | 65          |
| D     | 50          |
| E     | 35          |
| F     | 0           |

## Corregir un problema

Según la comprobación, el detalle propone:

- un **enlace** en cada elemento listado (escenario, equipo, vista...), que abre su página en Jeedom;
- un botón de **corrección automática** (icono de varita mágica) solo para los casos sin riesgo: eliminar lo que ya nada puede usar (comandos sin equipo, historial de comandos eliminados, logs de escenarios eliminados, tareas y listeners de un plugin eliminado, variables de elementos eliminados, equipos de un plugin que ya no está instalado). Una ventana explica lo que se va a eliminar antes de cualquier acción. Haga antes una copia de seguridad;
- **Volver a comprobar**, para relanzar solo esta comprobación tras una corrección manual;
- **Ignorar**, si la situación es intencionada (un equipo de reserva mantenido desactivado, un escenario ejecutado por la API...). La comprobación sale de la nota y sigue visible en el filtro **Ignorados**. Elija una duración (7 días, 30 días, 3 meses, 1 año o sin límite): al terminar, la comprobación vuelve a contar y un mensaje de Jeedom le avisa. Puede anotar el motivo;
- **Excluir un elemento** (botón **Excluir** a la derecha de su nombre, para las variables no usadas), cuando sabe que se usa aunque la auditoría no lo vea (variable leída por un programa externo, nombre construido de una forma que la auditoría no reconoce). La comprobación se vuelve a ejecutar de inmediato: el elemento sale de la lista y del recuento, y pasa a la lista **Excluidos de la auditoría**, desde donde un clic lo vuelve a incluir. A diferencia de **Ignorar**, el resto de la comprobación sigue contando en la nota;
- **Excluir un escenario o un equipo** (botón a la derecha del elemento, para los escenarios que nunca pueden lanzarse, que ya no se lanzan, que utilizan elementos desactivados o que se disparan por un equipo desactivado, los escenarios desactivados olvidados, los equipos desactivados, mudos, huérfanos o en timeout, los plugins desactivados y sus equipos fantasma (la exclusión vale para ambos controles), los objetos vacíos, las vistas y diseños vacíos, los widgets personalizados sin usar, los escenarios vacíos o programados cada minuto, los equipos sin comandos o visibles sin objeto padre, los plugins activos sin equipos, los bucles entre escenarios, las programaciones que nunca se disparan, los escenarios en curso desde hace mucho, los equipos duplicados, los sensores congelados, los valores anómalos y los errores repetidos en los logs): la situación es voluntaria (escenario lanzado por una URL o la API, alarma de intrusión que solo se dispara en caso de robo, equipo que se desactiva y reactiva según ciertos eventos...). El elemento sigue apareciendo en la lista **Excluidos de la auditoría**, pero ya no cuenta en la nota; si todos los elementos de la comprobación son intencionados, pasa a verde. El botón **Reintegrar** anula esta elección;
- **Quitar una referencia no encontrada** (botón rojo **Eliminar el valor info huérfano** o **Eliminar la referencia huérfana**, a la derecha de un comando o equipo vinculado a un elemento eliminado): la acción que utiliza el elemento eliminado (acción antes o después de la ejecución, acción sobre valor...) se quita, o el parámetro que solo lo contiene se vacía, y Jeedom guarda el elemento. La configuración anterior se anota en el log del plugin. Una referencia dentro de una fórmula no se toca: un clic en el comando abre su configuración avanzada y la ubicación indicada dice dónde corregirla;
- **Comentar**, para guardar una nota sobre la comprobación.

El plugin nunca elimina un escenario, ni un equipo cuyo plugin sigue instalado (aunque esté desactivado), ni un comando que aún tiene un equipo: esas decisiones le corresponden.

## Recuperar el nombre de un elemento eliminado

Una referencia rota es solo un número (`#1234#`, `#scenario250#`): el elemento ya no existe, ni su nombre. Por eso el plugin mantiene un **archivo de nombres**:

- **Registro cada hora**: se anota el nombre de cada comando, equipo, objeto y escenario, escribiendo solo lo que cambia. Cuando un elemento desaparece, su nombre ya se conoce, con la hora de eliminación. No se necesita ninguna copia de seguridad para lo que se elimina después de instalar el plugin.
- **Copias de seguridad de Jeedom, leídas una sola vez**: para las eliminaciones más antiguas, el plugin lee cada copia de seguridad (la copia de la base que contiene) una sola vez, en segundo plano, sin extraer nada al disco ni modificar nada. Las nuevas copias de seguridad se detectan cada noche; las hechas después de instalar el plugin se omiten, el registro horario sabe más.
- **Timeline**: nombre de los escenarios y comandos que escribían en ella.

El nombre recuperado se muestra junto a la referencia, con el periodo de eliminación: « comando #999# no encontrado (antes [Salón][Lámpara][Estado], eliminado entre el 10/11/2026 y el 17/11/2026) ».

![Nombres recuperados en una comprobación](images/names.png)

La primera lectura de las copias de seguridad es el paso 1 de la primera auditoría (ver « Ejecutar una auditoría »). Después, todo ocurre en un **banner en la parte superior del informe**, el único lugar donde se actúa sobre el archivo:

- **nuevas copias de seguridad por leer** (carpeta añadida, copias más antiguas): botón **Leer las nuevas copias de seguridad**. Si no hace nada, se leen la noche siguiente;
- **lectura en curso**: progreso (copia de seguridad leída, duración, nombres encontrados). La lectura continúa si sale de la página; al final, el informe existente se completa con los nombres encontrados, sin volver a ejecutar la auditoría;
- **lectura fallida**: mensaje de error y botón para relanzarla;
- nada que leer: sin banner.

![Banner del archivo de nombres](images/banner.png)

En las comprobaciones de referencias rotas, comandos sin equipo e historial huérfano, un recuadro solo indica si los elementos sin nombre se buscarán en el próximo escaneo, o si están ausentes del archivo (con la fecha hasta la que se remonta: se eliminaron antes).

### Remontarse más atrás en el tiempo

Por defecto, Jeedom solo conserva sus copias de seguridad unos días en la box. Si las copia en otro lugar (recurso NAS, carpeta sincronizada con la nube), monte esa carpeta en la box y añada su ruta en **Carpetas de copias de seguridad adicionales** (configuración del plugin). Allí se proponen en un clic los recursos de red montados y las carpetas que contienen copias de seguridad. El botón **Probar** comprueba que Jeedom puede leer la carpeta, cuenta sus copias y verifica que la más reciente contiene la base de datos de Jeedom (`DB_backup.sql`). Solo se tienen en cuenta los archivos `.tar.gz` situados directamente en la carpeta. Las copias se leen una vez, la noche siguiente, desde la página del plugin o enseguida con **Leer las copias ahora**, que también guarda la lista de carpetas. Una copia de seguridad presente en dos lugares se lee una sola vez; la fecha se toma del nombre del archivo, más fiable que la fecha de una copia.

### Enviar una copia desde el ordenador

Si sus copias antiguas están en su ordenador, **Enviar una copia de seguridad** (configuración del plugin) permite leerlas sin dar a la box acceso a una carpeta. Elija uno o varios archivos `.tar.gz`, `.tgz`, `.tar` o `.zip` (el zip puede contener la copia `.tar.gz`). Cada archivo se envía por fragmentos, sin depender del límite de tamaño de PHP. El plugin comprueba que contiene la base de datos de Jeedom, lo lee en segundo plano y lo elimina. No se restaura nada. El espacio libre necesario se comprueba antes del envío.

La fecha es la del nombre del archivo; si no, la de la base de datos dentro del archivo; si no, la del archivo en el ordenador. Una copia ya leída, o posterior al primer registro del plugin, se rechaza porque no aportaría nada.

## Dónde se guardan los datos

Todos los datos del plugin son archivos JSON en `plugins/auditsante/data/`, independientes de la base de datos de Jeedom:

| Archivo | Contenido |
|---|---|
| `report.json` | último informe de auditoría |
| `ignored.json`, `comments.json` | comprobaciones ignoradas y comentarios |
| `excluded.json` | elementos excluidos de una comprobación (variables) |
| `history.json` | historial de notas (un punto por auditoría completa: nota, letra, número de comprobaciones a corregir y a verificar) |
| `names.json` | archivo de nombres (una entrada por elemento: nombre, fechas de presencia y de eliminación) |
| `archive-state.json` | copias de seguridad ya leídas, fechas de los registros, progreso de la lectura en curso |
| `tmp/` | copias enviadas desde el ordenador, hasta que se leen (excluidas de las copias de Jeedom) |

La carpeta se conserva al actualizar el plugin, se incluye en las copias de seguridad de Jeedom y se elimina con el plugin. Está protegida contra la lectura desde la web. Las escrituras son atómicas: un corte de corriente durante una escritura deja intacto el archivo anterior. Solo los ajustes de la página de configuración permanecen en la configuración de Jeedom.

Eliminar uno de estos archivos no tiene riesgo: el informe reaparece en la próxima auditoría, el archivo de nombres en el próximo registro (las copias de seguridad se vuelven a leer).

## Equipo y escenarios

El equipo **Auditoría de salud** lleva los siguientes comandos, utilizables en sus escenarios:

| Comando                | Tipo   | Descripción                                    |
|------------------------|--------|------------------------------------------------|
| Nota                   | info   | Nota en porcentaje (historizada)               |
| Letra                  | info   | Letra de A a F                                 |
| Problemas graves       | info   | Número de comprobaciones de importancia alta por corregir |
| Por corregir           | info   | Número de comprobaciones por corregir          |
| Por verificar          | info   | Número de comprobaciones por verificar         |
| Última auditoría       | info   | Fecha de la última auditoría                   |
| Resumen                | info   | Resumen en una línea                           |
| Ejecutar la auditoría  | action | Vuelve a ejecutar la auditoría                 |

![Widget en el dashboard](images/widget.png)

Ejemplo: un escenario semanal que le envía el resumen, o que le avisa cuando **Problemas graves** supera 0.

## Configuración

- **Auditoría automática**: todos los días, todas las semanas (el lunes, por defecto) o nunca.
- **Avisar de nuevos problemas**: añade un mensaje en el centro de mensajes cuando una comprobación que no señalaba nada señala un problema.
- **Umbrales**: plazo tras el cual se señala un escenario que ya no se ejecuta (180 días), plazo tras el cual se señala un equipo mudo (30 días), plazo tras el cual se señala una medida que ya no cambia (7 días), tamaño de un log voluminoso (20 MB), número de mensajes a partir del cual el centro de mensajes está saturado (50).
- **Carpetas de copias de seguridad adicionales**: ver « Remontarse más atrás en el tiempo ».
- **Enviar una copia de seguridad**: ver « Enviar una copia desde el ordenador ».

## Límites

- Un comando usado solo en un **bloque código** de un escenario, por su nombre (`cmd::byString('#[Salón][Lámpara][Estado]#')`), no se reconoce: el equipo puede aparecer como huérfano.
- En un **bloque código**, una variable se reconoce si su nombre completo figura entre comillas (`getData('SL_cycle')`, o un array de nombres); si su nombre se compone (`getData('SL_' . $nombre)`, `"SL_{$nombre}"`, `sprintf('SL_%s', $nombre)`, o `variable(SL_#trigger_name#)` en una acción), toda variable que empieza o termina por la parte fija (`SL_` aquí, al menos 3 caracteres) se considera usada, y el resultado solo indica su número. A la inversa, un nombre entre comillas que no se usa realmente (en un comentario, por ejemplo) cuenta como un uso.
- Un escenario ejecutado solo por la **API**, un programa externo o la aplicación móvil aparece como « que nunca puede ejecutarse ». Ignore la comprobación en ese caso.
- Los plugins que guardan sus vínculos fuera de la configuración de sus equipos o comandos no se detectan.
- « Equipo mudo » se basa en la fecha del último valor recibido, que se reinicia con un reinicio que vacía la caché.

## FAQ

**¿La auditoría modifica algo?**
No. Solo los botones de corrección automática modifican la base, y siempre tras confirmación.

**¿Por qué un equipo que uso aparece como huérfano?**
Está oculto, ninguno de sus comandos está historizado y el plugin no encuentra ninguna referencia a él (ver los límites más arriba). Ignore la comprobación o haga visible el equipo.

**Se indica una referencia no encontrada en un escenario, pero no la veo en el editor**
Cada línea indica dónde está la referencia: disparador, condición o acción de un bloque (SI, ENTONCES, SI NO...), y «en sus opciones» cuando no es el comando de la acción sino uno de sus campos (mensaje, título...). Los disparadores de un escenario en modo **Programado** no se comprueban: Jeedom los conserva en la base pero los oculta y no los usa.

**Informar de un problema**
Ponga el log del plugin en Debug, vuelva a ejecutar la auditoría, haga clic en **Diagnóstico** en la página del plugin y adjunte el archivo a su mensaje en el foro (las direcciones públicas, las cuentas y los correos electrónicos están ocultos).
