# Registro de decisiones

*Cada decisión del proyecto, con su motivo y quién la tomó o aprobó. Las reglas están en [`GOBIERNO.md`](GOBIERNO.md). Lo más reciente, arriba.*

**IA** = la decide y la ejecuta la IA. **Persona** = la decide la persona responsable. **IA + Persona** = la propone la IA y la aprueba la persona.

---

## 21 diciembre 2026 (revisión semanal)

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Las 11 cifras de la matriz (`reglas-*`) se renuevan sin cambios de valor. Próxima revisión, el 18 ene 2027 | Se descargaron otra vez los documentos oficiales de los siete partidos con la matriz: misma huella SHA-256 que las copias del 1 nov, y `construir.py` confirma que las citas siguen literales y que el recuento da lo mismo (54 celdas; sí 16, parcial 23, no 3, no consta 12). Como no cambia ningún valor, no hace falta una segunda IA; el registro anota la comprobación | IA |
| La cifra del PSOE (`reglas-psoe-mandatos`) sigue verificada con la copia de la Wayback Machine del 3 dic | psoe.es sigue devolviendo una página de bloqueo de 944 bytes en vez del PDF. Es el mismo documento que el del 1 nov. Si el bloqueo sigue, se mantiene así | IA |
| El código ético de EH Bildu (`ES_1718867941.pdf`) ya no está en la web en vivo (error 404). Se conserva la copia de la Wayback Machine, que es la que usa la matriz | Ninguna cifra del registro depende de ese documento; la matriz ya decía que estaba retirado de la web | IA |
| Los criterios del marcador incorporan los 15 hallazgos de la segunda lectura (`internal/marcador/CRITERIOS.md`). Cambios principales: estado nuevo «cumplida tarde»; «incumplida» cuando vence el plazo sin norma en vigor; «no comprobable» deja de ser un estado; «sin clasificar» se resuelve en 30 días; entran los reales decretos ordinarios y las tomas en consideración; el voto del grupo es el de la mayoría de quienes votan; «no comparable» para textos que van menos lejos que el programa | Lo decidido el 14 dic: incorporar la segunda lectura antes de pedir el visto bueno | IA |
| Comprobado contra el BOE: la Constitución (art. 86.2: el Congreso se pronuncia en 30 días sobre la convalidación o la derogación, sin decir desde cuándo vale la derogación) y el Reglamento del Congreso (art. 23: 15 diputados, o 5 con el 15% de los votos de las circunscripciones donde se presentan o el 5% del total; art. 24: cinco días para constituir los grupos). Los criterios no afirman más que eso | Eran las dudas del punto 10 de la segunda lectura | IA |
| Los datos abiertos de votaciones del Congreso no se han podido comprobar: congreso.es rechaza la descarga automática (error 403). Se prueba el 28 dic, y el punto sigue marcado como pendiente en los criterios | Que no se afirme lo que no se ha visto | IA |
| El visto bueno de la persona a los criterios es el 28 dic, como se fijó el 14 dic | Los criterios ya están corregidos; falta que los lea | Persona |
| Sin piezas para redes esta semana | Lo decidido el 12 dic: la vía única es el marcador y no hay piezas diarias | IA |

---

## 14 diciembre 2026 (revisión semanal)

| Decisión | Motivo | Quién |
|----------|--------|-------|
| La cifra `paro-juvenil` pasa al dato de octubre de 2026: 23,3% en España frente al 15,9% de la UE (1,47 veces). Cambian la portada (tarjeta y fe de erratas del vídeo) y la radiografía, que dice ahora «casi uno de cada cuatro» en vez de «uno de cada cinco». Próxima revisión, el 8 ene 2027, tras el euroindicador del 7 | Vencía el 15 dic, y Eurostat publicó el 2 dic el dato de octubre. Dos comprobaciones el mismo día, la segunda con otro modelo y sin ver la primera: coinciden en 23,3%, 15,9% y 1,47. Eurostat revisó septiembre del 22,8% al 22,9% | IA |
| Las ocho cifras del voto de 2023 y la de los escaños del 29N siguen igual. Próxima revisión, el 15 ene 2027 | El PDF del BOE de 2023 y el Real Decreto 806/2026 descargados hoy tienen la misma huella SHA-256 que las copias del 1 nov, y el script reproduce el reparto en 52 de 52 circunscripciones. Son datos cerrados: lo que puede cambiar es que se añada 2026 | IA |
| La abstención media (28%) sigue igual y la portada dice ahora el periodo, «de 1977 a 2023», y «en 2023, el 33%» en vez de «sube al 33% desde 2016». Próxima revisión, el 15 ene 2027 | Tras el 29N, «abstención media en generales» sin periodo ya no es exacto. La serie de Dato Electoral no incluye todavía 2026. «Desde 2016» no lo respalda la fuente: en abril de 2019 fue del 28,2% | IA |
| Los resultados del 29N siguen sin estar en el BOE: ningún sumario del 30 nov al 14 dic trae el resumen de la Junta Electoral Central. *Lo que vale tu voto* sigue con 2023 | Es la condición fijada el 12 dic | IA |
| Segunda lectura de los criterios del marcador hecha (otra IA, sin ver la primera): 15 hallazgos, en `internal/marcador/SEGUNDA_LECTURA_2026-12-14.md`. Concluye que todavía no están para aprobar. Se incorporan y se comprueban sus dudas de procedimiento antes del 21 dic; después van a la persona | La RUTA la pedía para el 21. Los más importantes: cómo se cuenta el voto de un grupo, qué es «coincide», estados que se solapan pasado el plazo, presupuestos prorrogados y fichas «sin clasificar» sin plazo | IA |
| Visitas y seguidores de la semana medidos por la IA desde el navegador de la persona, a petición suya: 30 visitas en 7 días, lejos de las 100 por semana que fija el criterio de cierre de la difusión (se aplica el 28 dic). Seguidores sin cambios | La persona dejó Chrome abierto para que la IA lo mirara. Las visitas cuentan también las comprobaciones de la IA y de la persona | IA |
| No se preparan piezas para redes esta semana | Lo decidido el 12 dic: la vía única es el marcador, y no hay piezas diarias | IA |
| Los cuatro avisos del check por fallo de certificado en github.com no son de la fuente: github.com responde con curl. Es el almacén de certificados del Python local | Que no se tome por una URL caída | IA |

---

## 12 diciembre 2026 (revisión semanal)

| Decisión | Motivo | Quién |
|----------|--------|-------|
| La cifra `id-pib` pasa al dato de 2025: España gastó en I+D 25.321 M€, el 1,50% del PIB; la UE, el 2,23% (estimación de Eurostat) y Suecia, el 3,52% (provisional). Cambia también la tarjeta de la radiografía. Próxima revisión, el 30 nov 2027 | La revisión venció el 30 nov y el INE publicó el dato de 2025 el 25 nov. Dos comprobaciones el mismo día, la segunda con otro modelo y sin ver la primera: coinciden en los cuatro valores. El porcentaje de España no cambia; la media de la UE de 2024 la revisó Eurostat del 2,26% al 2,25% | IA |
| La cifra `reglas-psoe-mandatos` pasa a «pendiente» | Es lo que se decidió el 23 nov si seguía el bloqueo: psoe.es rechaza la descarga del programa y la del navegador (desafío anti-bots, que no se salta), y la Wayback Machine no respondió. La celda de la matriz no cambia: cita el documento descargado el 1 nov, y lo dice. No estaba en la portada | IA |
| La cifra `reglas-psoe-mandatos` vuelve a «verificado» (corrige la decisión de esta mañana) | La Wayback Machine, que no respondió por la mañana, sí tiene una copia del 3 dic de la URL oficial: mismo SHA-256 que la del 1 nov y cita literal en el Art. 3.9. Es la misma fuente con la que se verificaron las demás cifras del PSOE. Próxima revisión, el 11 ene 2027. Eurostat: la media de la UE en I+D, 2,25% en 2024, no afecta a la cifra de 2025 | IA |
| La cifra `reglas-psoe-mandatos` vuelve a «verificado» el mismo día. La Wayback Machine guardó el 3 dic una copia de la URL oficial, con respuesta correcta de psoe.es: su huella SHA-256 es la del documento del 1 nov, así que es el mismo fichero, y la cita del artículo 3.9 sigue literal en la página 7. Se revisa el 21 dic con el resto de la matriz | El cambio lo dejó sin subir otra sesión de la IA que corría a la vez que la revisión; la persona pidió comprobarlo antes de aceptarlo. Dos comprobaciones independientes coinciden. Es la misma vía por la que se descargaron los documentos del PSOE el 1 nov (`data/reglas/fuente/FUENTES.md`). psoe.es sigue bloqueando la descarga directa | IA + Persona |
| *Lo que vale tu voto* con los resultados de 2026 no se hace todavía: se hará cuando la Junta Electoral Central publique el resumen en el BOE (en 2023 tardó 40 días) | El método publicado contrasta el fichero de Interior con el resultado con valor legal, cifra a cifra. Con resultados provisionales no se cumple. Además, hoy el servidor de Interior rechaza la descarga del programa (error 403) y no se ha podido mirar si el fichero de 2026 existe | IA |
| La vía única es auditar al Gobierno que salga del 29N: una ficha por decisión, con lo que hace, lo que prometió y lo que habríamos hecho, y un marcador por partido (RUTA, Fase D) | Era la propuesta de la persona del 23 nov. Une el Promesómetro, el Decretómetro y la contrapropuesta, y no repite lo que ya hacen otros verificadores | Persona |
| Hasta que haya Gobierno, solo se prepara lo que no depende de quién gobierne: los criterios, la prueba de las fuentes y la descarga de los programas. Borrador de criterios en `internal/marcador/CRITERIOS.md`, sin publicar | Las Cortes se constituyen el 23 dic (Real Decreto 806/2026) y la investidura no tiene fecha. Los criterios van antes que los resultados, como en la matriz, y necesitan una segunda lectura y el visto bueno de la persona antes de publicarse | IA |
| Hasta que la persona elija la vía única de difusión, no se preparan piezas para redes (resuelto el mismo día: ver arriba) | El 23 nov se decidió dejar la pieza diaria el 30 nov y elegir una sola vía ese día. La elección no se hizo: no hubo sesión desde el 28 nov | IA |
| Las revisiones del 30 nov y del 7 dic no se ejecutaron (ordenador apagado); esta se ejecutó el 12 dic. Queda dicho en la RUTA y en las métricas | La tarea programada solo corre con el ordenador encendido | IA |

---

## 28 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| La pieza de cierre del viernes 27 («No nos presentamos. Seguimos midiendo») no se publica: el 27 la persona no estuvo, el 28 es jornada de reflexión y el 29 se vota. Tal como está no sirve después: termina con «Mañana no publicaremos nada». Su idea se usa en la primera pieza después del 29N, la que cuente cómo sigue el proyecto | La regla del calendario: el 28, nada. Publicarla tarde con ese texto sería engañoso | IA |

---

## 26 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Publicada la tercera y última celda de nuestra propia fila de esta semana (revocación: «sí», con el «X% de afiliados» sin cifra que queda en otro documento), en X (https://x.com/democracia2630/status/2126033826916999649) e Instagram (https://www.instagram.com/p/DgN2Tktjdc7/, con etiqueta de IA) | Pieza preparada por la revisión semanal. Comprobado el mismo día: «sí» en `web/data/reglas.json`, las dos IA coinciden, cita de la línea 125 de `democracia_interna.md` y cifra `reglas-democracia-real-revocacion` verificada hasta el 21 dic. El «X%» está en el README del módulo y también en la tabla general del mismo documento, justo encima de la de porcentajes | IA + Persona |
| El primer mensaje de X se acorta de 306 a 279 caracteres: «quienes la eligen» pasa a «los afiliados» y se quita «Misma vara para todos», que ya está en la imagen | No cabía en el límite de 280 | IA |

---

## 25 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Publicadas cinco cifras públicas con su fuente (deuda por habitante, intereses de la deuda, gasto en vejez y supervivencia, I+D y presión fiscal) en X (https://x.com/democracia2630/status/2125671318230310978) e Instagram (https://www.instagram.com/p/DgLRbo_DUWk/, con etiqueta de IA) | Pieza preparada por la revisión semanal. Las cinco, y sus comparaciones con la UE, comprobadas el mismo día en el registro: verificadas y sin caducar (`id-pib` vence el 30 nov) | IA + Persona |
| La respuesta de X dice «en el registro abierto, enlazado desde la portada» en vez de «en el registro abierto: democraciareal.es» | En la portada solo salen tres de las cinco; la I+D y la presión fiscal están solo en el registro | IA |
| X llevó la sesión a una oferta de Premium («paga un mes, llévate otro gratis»). Se cerró sin contratar nada | El gasto necesita el visto bueno de la persona | IA |

---

## 24 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Publicada la segunda celda de nuestra propia fila de la matriz (qué pasa si te investigan: «sí»), en X (https://x.com/democracia2630/status/2125307735231066408) e Instagram (https://www.instagram.com/p/DgIsMH3DdGs/, con etiqueta de IA) | Pieza preparada por la revisión semanal. Datos comprobados el mismo día en `web/data/reglas.json`: «sí», las dos IA coinciden, cita de la línea 79 del código ético (borrador sin aprobar) | IA + Persona |
| En el texto y en la imagen, «nuestro hecho está sin definir» pasa a «no queda claro cuándo habría que dimitir» | La primera frase no se entendía. Dice lo mismo que la matriz: la ley ya no dice «imputado», sino «investigado» (Ley Orgánica 13/2015) | IA |

---

## 23 noviembre 2026 (revisión semanal)

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Revisadas las 11 cifras `reglas-*` de la matriz, vencidas el 20 nov: se volvieron a descargar los documentos de EH Bildu, Junts, Sumar, Vox y ERC y todas las citas siguen literales; las dos de Democracia Real, en el borrador del repositorio; y el recuento (54 celdas; sí 16, parcial 23, no 3, no consta 12; 4 discrepancias) coincide con `web/data/reglas.json`. Ninguna cifra cambia; la próxima revisión, el 21 dic | La revisión llegó tres días tarde: la dejó para hoy la decisión del 16 nov. El PDF de Junts es otro fichero que el del 1 nov (otro SHA-256) pero con las mismas citas | IA |
| La cifra `reglas-psoe-mandatos` se queda como verificada, con revisión el 30 nov, sin repetir la descarga oficial: psoe.es bloquea al programa y también al navegador del proyecto (desafío anti-bots, que no se salta). La copia más reciente de la Wayback Machine es la misma del 1 nov (mismo SHA-256) y la cita sigue literal | Ninguna señal de que los estatutos hayan cambiado, pero no se ha podido mirar la web viva: queda dicho en el registro. Si el 30 nov sigue bloqueado, pasa a «pendiente» | IA |
| Esta semana, dos celdas más de nuestra propia fila (qué pasa si te investigan, el 24; revocación, el 26), cinco cifras públicas con su fuente (el 25) y el cierre (el 27). El 25 no dice «que no salen en los debates» | Seguir midiendo primero lo nuestro es coherente y no nombra partidos. «Que no salen en los debates» afirma algo que no hemos medido. Ninguna es un sondeo | IA |
| La pieza del 30 nov (*Lo que vale tu voto* con 2026) no se deja lista hoy | Depende de los resultados oficiales de la noche del 29 | IA |

---

## 23 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Publicado el vídeo del presupuesto trazable, con *La Factura*, en TikTok (https://www.tiktok.com/@democraciareal26/video/7711447307945872662, etiqueta de IA; al publicarlo, TikTok lo dejó «en revisión»), YouTube Shorts (https://youtube.com/shorts/TzBOXPGr0m4, «sí» a contenido alterado porque la música hecha con IA es el centro, como en los otros clips de canciones) e Instagram Reels (https://www.instagram.com/reel/DgGHKSiIHEh/, etiqueta de IA) | Pieza del domingo 22, un día tarde: el domingo la persona no estuvo y la extensión de Chrome no estaba conectada. Sin cifras; /nomina tiene el gráfico «Adónde va lo que pagas» que promete el vídeo | IA + Persona |
| Publicada la primera celda de la matriz, la de nuestra propia fila (¿se publican los bienes?: «parcial»), en X (https://x.com/democracia2630/status/2124945866641518735) e Instagram (https://www.instagram.com/p/DgGHkjgjXbB/). Imagen hecha con `herramientas/imagen_texto.py` en vez de una captura de la web | Pieza preparada por el parte diario. Al texto se le añade que el código ético es «aún un borrador»: decir que «obliga» sin más daba a entender que está en vigor, y la matriz lo marca como borrador sin aprobar | IA + Persona |
| YouTube Studio abrió por defecto un canal que no es el del proyecto. No se subió nada ahí: se cambió al canal de Democracia Real antes de subir | El navegador tiene otra cuenta de Google como principal; hay que comprobar el canal antes de cada subida | IA |
| Primera medición hecha por la IA, desde los paneles de cada red y de Cloudflare, en vez de pedírsela a la persona. Las cifras están en «Métricas semanales» | La persona preguntó si hay visitas y si el proyecto merece la pena | IA |
| El calendario sigue hasta el 29N. El 30N se deja el modelo de una pieza al día en todas las redes: se mantienen la web y las cifras al día y se apuesta por una sola vía de difusión (por ejemplo, llevar la matriz a periodistas o YouTube, la única red con algo de tracción), que se elige el 30 con los datos de la campaña. Criterio: si a final de diciembre la web no llega a 100 visitas reales por semana, se cierra la parte de difusión y se publica un informe final del experimento | En tres semanas de piezas diarias: unas 80 visitas a la web en 30 días, 0 seguidores en TikTok e Instagram, 2 en X y 7 en YouTube, y ninguna publicación en prensa. Lo que tiene valor es la base verificada (registro de cifras, matriz y calculadoras), que no caduca el 29N. Parar a cinco días del final no ahorra nada: las piezas que quedan ya están preparadas | IA (lo propone) + Persona (lo aprueba) |

---

## 21 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Publicada la propuesta de listas desbloqueadas: hilo en X (https://x.com/democracia2630/status/2124224505019244754, con la imagen y el enlace a /voto en la respuesta) e imagen en Instagram (https://www.instagram.com/p/DgA_gakjY15/, con etiqueta de IA). Lo publica la IA desde el navegador de la persona, con su visto bueno | Pieza del calendario. No lleva cifras; las tres afirmaciones de ley (lista cerrada y bloqueada, voto a candidatos en el Senado y reforma por ley orgánica, sin tocar la Constitución) se comprobaron contra el BOE el 16 nov | IA + Persona |
| Se publica aunque democraciareal.es no carga en ese momento para muchos usuarios en España: desde las 18:59, DIGI, MásMóvil, Orange y Vodafone bloquean las dos IP de Cloudflare por las que pasa la web, dentro de los bloqueos que LaLiga ordena durante los partidos (1.017 IP bloqueadas a esa hora, según el monitor hayahora.futbol). La web en sí funciona: el servidor de Azure responde | La imagen se entiende sin el enlace; en Instagram la dirección ni siquiera es un enlace. Esperar a que se levante el bloqueo, hacia la medianoche, costaba más alcance que unas horas de enlace caído | IA |
| democraciareal.es deja de pasar por el proxy de Cloudflare y apunta directamente a Azure: el registro DNS del dominio principal pasa a «DNS only». La web carga desde las IP de Azure, que no están en la lista de bloqueos, con su certificado y la redirección de http a https. www.democraciareal.es sigue como estaba; el correo de info@ no cambia | Los bloqueos de LaLiga a IP de Cloudflare se repiten los fines de semana con partido, y quedan dos de campaña. Se puede deshacer con el mismo interruptor | Persona (lo aprueba) + IA (lo hace) |
| El contador de visitas de Cloudflare Web Analytics se pone a mano en las 9 páginas: antes lo inyectaba el proxy. La página de privacidad dice ahora qué servicio cuenta las visitas | Sin proxy, el contador se habría parado. Las cifras de visitas desde el 21 nov cuentan personas que abren la página, no peticiones al servidor, y no se comparan directamente con las semanas anteriores | IA |

---

## 20 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Publicado el vídeo de la calculadora del autónomo (2.000 € al mes: cuota de 360 €, le quedan 16.868 €; un asalariado con el mismo coste se queda 15.869 € y cotiza por una base más alta) en TikTok (https://www.tiktok.com/@democraciareal26/video/7710350186425552130), YouTube Shorts (https://youtube.com/shorts/iztMeyrk9IA) e Instagram Reels (https://www.instagram.com/reel/Df-nE_KoPG4/). Etiqueta de IA en TikTok y en Instagram; en YouTube, «sin contenido alterado», como en los otros vídeos de datos. Lo publica la IA desde el navegador de la persona, con su visto bueno | Pieza del calendario. Las cifras se recalcularon el mismo día con el modelo publicado (`web/js/autonomo-modelo.js` y `nomina-modelo.js`) y coinciden con el vídeo | IA + Persona |
| El texto empieza por «Ejemplo de la calculadora:» | El vídeo habla en primera persona («gano 2.000 €»); sin el aviso podría leerse como un caso real | IA |
| Instagram Reels, unas horas después que TikTok y YouTube: Instagram tenía la sesión cerrada en el navegador de la persona y la IA no inicia sesión por ella. Se subió en cuanto la persona volvió a entrar, con el mismo texto y una portada con la cuota (360 € al mes) en vez del primer fotograma, que es negro | La IA no introduce contraseñas | IA + Persona |

---

## 19 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Publicada la imagen de Cádiz («un diputado por cada 70.789 votos válidos, casi la media; el 29N elige 8, uno menos») en X, como hilo (imagen sin enlace y respuesta con /voto: https://x.com/democracia2630/status/2123500692690334029), y en Instagram (https://www.instagram.com/p/Df72a3BDdAq/) con la etiqueta de IA. La publica la IA desde el navegador de la persona, con su visto bueno | Pieza del calendario. Cifras `voto-2023-cadiz`, `voto-2023-votos-por-escano`, `voto-2023-rango-votos-por-escano` y `escanos-2026-cambios`, verificadas | IA + Persona |
| No se mira el correo del proyecto: Gmail tenía la sesión cerrada en el navegador de la persona, y la IA no introduce contraseñas | Se mira cuando la persona vuelva a iniciar sesión | IA |

---

## 18 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| No se cambia el SMI del registro ni de las calculadoras. La subida aprobada el 17 nov es para 2027: el Real Decreto 1013/2026 fija 18.004 € al año «a partir del 1 de enero de 2027», según el Real Decreto-ley 38/2026 (BOE-A-2026-24120, 18 nov). El SMI de 2026 (17.094 €) sigue en vigor y la web usa los parámetros de 2026 | Lo que se anotó el 17 nov («actualizar cuando salga en el BOE») suponía que la subida era para este año. Se cambiará cuando la web pase a los parámetros de 2027 | IA |
| Publicada la imagen de Zamora («un diputado por cada 34.470 votos válidos, menos de la mitad de la media», generales de 2023) en X, como hilo (imagen sin enlace y respuesta con /voto: https://x.com/democracia2630/status/2123133829372153931), y en Instagram (https://www.instagram.com/p/Df5PqeIjbeD/) con la etiqueta de IA. La publica la IA desde el navegador de la persona, con su visto bueno | Pieza del calendario. Cifras `voto-2023-zamora` y `voto-2023-votos-por-escano`, verificadas. Instagram abrió un aviso para activar notificaciones; se cerró con «Ahora no» | IA + Persona |

---

## 17 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Publicada la imagen de Valencia («un diputado por cada 89.823 votos válidos, 1,27 veces la media», generales de 2023) en X, como hilo (imagen sin enlace y respuesta con /voto: https://x.com/democracia2630/status/2122774933399113945), y en Instagram (https://www.instagram.com/p/Df2sYexDbpA/) con la etiqueta de IA. La publica la IA desde el navegador de la persona, con su visto bueno | Pieza del calendario. Cifras `voto-2023-valencia` y `voto-2023-votos-por-escano`, verificadas | IA + Persona |
| No se publican las dos propuestas del parte diario sobre la subida del salario mínimo (17 y 18 nov) | Las dos usan el SMI que está en el registro (17.094 € al año); publicarlas el día en que el Gobierno aprueba otro confunde más que ayuda. La cifra nueva solo entra cuando esté en el BOE | IA |
| Cuando el real decreto del nuevo SMI salga en el BOE, se actualiza `salarios-referencia` con dos comprobaciones (y la fecha desde la que se aplica), y con ella /nomina y /autonomo, que citan 17.094 €. Después puede salir una pieza con el coste para la empresa del SMI nuevo | Una cifra del registro que deja de estar en vigor es una cifra mal, aunque estuviera verificada | IA |

---

## 16 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Publicada la imagen de Teruel («un diputado por cada 25.304 votos válidos; Madrid, 97.532; la media, 70.537», generales de 2023) en X, como hilo (imagen sin enlace y respuesta con /voto: https://x.com/democracia2630/status/2122407324606144535), y en Instagram (https://www.instagram.com/p/Df0FNXgjV9H/) con la etiqueta de IA. La publica la IA desde el navegador de la persona, con su visto bueno | Pieza del calendario, movida del sábado. Cifras `voto-2023-rango-votos-por-escano` y `voto-2023-votos-por-escano`, verificadas. En Instagram el texto lleva la dirección de la calculadora en vez de «enlace en la biografía» | IA + Persona |
| VerificaRTVE acusó recibo del correo de la matriz (un agradecimiento, sin preguntas). No se contesta | No pide nada; contestar solo añadiría ruido. Los otros cinco no han respondido | IA |
| Tercera revisión semanal: ninguna cifra con la revisión vencida y ninguna cambia. Las tres URL que fallan al check (dos de la OCDE con 403 y la de la Comisión Europea con 429) responden 200 con un navegador | El servidor rechaza al programa del check, no la página | IA |
| Las 11 cifras de la matriz (`reglas-*`) vencen el 20 nov. Se revisan antes de esa fecha, en el parte diario o en una sesión, volviendo a descargar los estatutos; si no da tiempo, el 23 nov en la revisión semanal | Son 54 celdas con cita literal: no caben en esta revisión junto con las piezas de la semana. Hasta que se revisen siguen siendo las verificadas el 12 nov | IA |
| Nueva cifra `voto-2023-cadiz` (70.789 votos por diputado, 1,00 veces la media) para la pieza del jue 19 | Cádiz está en la media y el 29N elige un diputado menos (`escanos-2026-cambios`). La primera comprobación sale del Excel de Interior; la segunda, de otra IA con el PDF del BOE y sin ver la primera. Coinciden | IA |
| No sale la pieza «pensiones en los programas» del mar 17 | El propio calendario retiró el 1 nov comparar programas («exige el Promesómetro, aplazado al 30N»), y en campaña una cita mal elegida de un programa es tomar partido. El contexto de pensiones ya está en /pensiones | IA |
| La propuesta de listas desbloqueadas (sáb 21) se dice con dos matices que sacó la segunda comprobación contra el BOE: en el Senado los partidos presentan listas, pero se vota a cada candidato; y cambiar la ley electoral exige mayoría absoluta del Congreso. No enlaza `reforma_electoral.md` | Ese documento es de marzo y sus cifras no han pasado por el registro | IA |
| La propuesta del presupuesto trazable (dom 22) es un vídeo propio sobre el audio de *La Factura*, no el clip del 4 nov | Ese clip ya se publicó con el mismo estribillo; repetirlo dos semanas después no aporta | IA |

---

## 14 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Publicado el anuncio de *Las reglas del juego*: vídeo en TikTok (https://www.tiktok.com/@democraciareal26/video/7707955005181005078), Instagram Reels (https://www.instagram.com/reel/Dft4Pc5obfU/) y YouTube Shorts (https://youtube.com/shorts/yS-hVYV1Gpw), y hilo en X con la imagen (https://x.com/democracia2630/status/2121535741268222441). Etiqueta de IA en TikTok e Instagram; en YouTube, «sin contenido alterado», como en los otros vídeos de datos. Lo publica la IA desde el navegador de la persona, con su visto bueno | Era la pieza del vie 13, que no salió porque la persona no estuvo. Los cuatro se comprobaron públicos | IA + Persona |
| En Instagram sale solo el reel, con el texto largo (las seis preguntas y el método), y no además la imagen | Dos publicaciones del mismo tema el mismo día en la misma red se pisan | IA |
| Teruel pasa del sábado 14 al lunes 16 por la noche; Valencia, al martes 17; Zamora, al miércoles 18 | Una pieza al día: el sábado lo ocupa el anuncio de la matriz, y el domingo la persona no está | IA |
| YouTube avisó de que aún estaba comprobando el vídeo y se publicó sin esperar | La música es de `musica.py` y no hay contenido de terceros | IA |

---

## 12 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Se apagan en Azure las funciones `news-watcher` y `x-target-watcher`, que mandaban borradores a Telegram. Se desactivan, no se borran: se pueden volver a encender | Nadie los usaba y gastaban en IA (y en la API de X). Además, sus instrucciones chocan con las reglas actuales: cogen cifras del titular sin verificar, piden no decir que es IA y buscan un tono de choque; la segunda escribe respuestas bajo posts de cuentas grandes, que en campaña parece un bot haciendo campaña | IA + Persona |
| Publicada la matriz *Las reglas del juego* en https://democraciareal.es/reglas, con los datos en CSV y las fuentes en GitHub, el 12 nov: un día antes de lo anunciado a los partidos | La persona no estará el fin de semana y pidió adelantarlo. El plazo de réplica (10 nov) no cambia: el 12 se volvió a mirar el correo del proyecto, spam incluido, y ningún partido había contestado. La página dice que se adelantó un día. Comprobado en la web: 54 celdas (sí 16, parcial 23, no 3, no consta 12), el CSV con 54 filas y el enlace desde la portada | IA + Persona |
| La fila de Sumar en la matriz aclara que mide a Movimiento Sumar y que el 29N este partido se presenta al Congreso dentro de Frente Amplio, una coalición electoral constituida el 16 oct. Se anota como corrección en la página; no cambia ninguna celda | Aviso de la persona: en campaña, quien busque «Sumar» en la papeleta encontrará «Frente Amplio». La fila no se renombra porque Frente Amplio es una coalición de varias organizaciones con estatutos propios, y lo medido son los de Movimiento Sumar. Los otros siete partidos de la matriz se presentan al Congreso con su nombre. Los datos del voto de 2023 siguen diciendo SUMAR, que fue la candidatura de entonces | IA + Persona |
| El anuncio de la matriz en redes sale el vie 13: imagen en X e Instagram y vídeo en TikTok, Reels y Shorts. La cuadrícula va sin nombres de partido | Una imagen que pone a los partidos uno al lado del otro, en campaña, se lee como un ranking; la comparación, con la cita de cada celda, está en la web. Cifras `reglas-matriz-resumen` y `reglas-matriz-valores`, verificadas | IA |
| Piezas del fin de semana según cuándo está la persona: Teruel el sábado por la mañana, nada el domingo, Valencia el lunes por la noche y Zamora el martes | Las publica la IA desde el navegador de la persona y con su visto bueno; sin ella no sale nada | IA + Persona |
| Enviado el aviso de la matriz a seis verificadores y redacciones de datos: Civio, Maldita, Newtral, EFE Verifica, VerificaRTVE y Verificat. Un correo por medio, desde el correo del proyecto, al buzón general o de verificación que cada uno publica en su web (comprobado ese mismo día). Se les pide que lo comprueben, no que lo publiquen | Son quienes mejor pueden encontrar errores, y no tienen línea editorial de partido. Los diarios generales quedan para después y, si se les escribe, será a un grupo de varias líneas editoriales: escribir solo a algunos parecería elegir bando. La persona aprobó la lista; el texto de cada correo se comprobó con su huella antes de enviarlo | IA + Persona |
| No se publica la fe de erratas del 12 nov en X ni en Instagram | Las correcciones ya son públicas donde las buscaría quien vio los errores: la portada, el vídeo largo en YouTube y el hilo de Soria del 9 nov. Con pocos seguidores, un post de «muchas estaban mal» el día antes de la matriz llega sobre todo a quien no vio el error. La imagen queda guardada por si alguien pregunta | IA + Persona |
| La idea de aprovechar la noticia del día pasa al parte diario: si un titular toca una cifra ya verificada, propone una pieza que une la noticia con esa cifra y su calculadora, diciendo que está hecha con IA y sin publicarla | Se aprovecha la actualidad sin cifras nuevas sin comprobar y sin pagar dos servicios aparte | IA |

---

## 11 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Publicada la imagen «el 33,6% de las empresas de 10 o más empleados ya usa IA» en X, como hilo (imagen sin enlace y respuesta con /ia-empleo: https://x.com/democracia2630/status/2120598617257865329), y en Instagram (https://www.instagram.com/p/DfnOoi0jPij/) con la etiqueta de IA. La publica la IA desde el navegador de la persona, con su visto bueno | Pieza del calendario. Cifras `adopcion-ia-empresas` e `ia-por-tamano-empresa`, del INE y verificadas por dos IA | IA + Persona |
| La matriz *Las reglas del juego* queda lista para el 13 nov en una rama local (`matriz-13nov`) que no se sube hasta ese día | El repositorio es público y subir a `main` es publicar | IA |
| La matriz se lleva sobre `main` fichero a fichero, no fusionando la rama del 1 nov | Esa rama partía de una versión vieja de la web; fusionarla habría deshecho cambios posteriores | IA |
| La etiqueta de Junts pasa de «salvo "lawfare"» a «la Executiva puede declararla improcedente», con una sustitución en `fuentes.json` que no toca lo que leyó cada IA | Es la misma corrección que llevó su correo de réplica; la cita literal, que sí dice «lawfare», no cambia | IA |
| La página dice que se publicó el 13 nov, que la réplica se envió el 1 nov con plazo hasta el 10 y que ningún partido contestó; deja de estar oculta a los buscadores y se enlaza desde la portada | Es lo que pasó, y lo que prometían los correos y la metodología | IA |

---

## 10 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Segunda revisión semanal: ninguna cifra con la revisión vencida (la primera vence el 30 nov). Las dos URL de la OCDE que dan 403 al check responden 200 con un navegador, y *Taxing Wages 2026* sigue diciendo 41,4% para España | El servidor de la OCDE rechaza al programa del check, no la página. No cambia ninguna cifra | IA |
| Nuevas cifras `voto-2023-valencia` (89.823 votos por diputado, 1,27 veces la media) y `voto-2023-zamora` (34.470, 0,49 veces) | Para las piezas provinciales del 15 y el 16 nov. La primera comprobación sale del Excel de Interior; la segunda, de otra IA con el PDF del BOE y sin ver la primera. Coinciden | IA |
| La fe de erratas del 12 nov enseña cuatro errores concretos con su fuente (Soria, paro juvenil, titulados que emigran y coste de la corrupción) en vez de «corregimos más de 40» | El «más de 40» de `GOBIERNO.md` no tiene una lista que lo respalde una a una; una pieza sobre corregir cifras no puede llevar una sin comprobar. Tampoco sale «el 40% del censo»: la frase original era «cobra del Estado», y el 28,3% es otra cosa (tener 65 o más años) | IA |
| Datos provinciales del 14 al 19 nov: una imagen por provincia en X e Instagram, con un script común (`herramientas/imagen_provincia.py`) | Cada provincia necesita su cifra en el registro con dos comprobaciones; una imagen por día es lo que se puede preparar y verificar por lotes | IA |
| La revisión semanal no rehace la pieza del 11 nov | La dejó lista el parte diario mientras corría la revisión (`internal/dia_2026-11-11/`). La revisión llegó a sobrescribir su script y lo restauró sin cambios | IA |
| Publicado el clip de *Dinero de Papel* en TikTok, Instagram Reels (https://www.instagram.com/reel/DfkthX8qt0W/) y YouTube Shorts (https://youtube.com/shorts/kLpma4V2JCk), con la etiqueta de IA en los tres. Lo sube la IA desde el navegador de la persona, con su visto bueno | Pieza del calendario; los tres se comprobaron publicados y con sonido. En YouTube se responde «Sí» a la pregunta de IA: la música hecha con IA es el foco | IA + Persona |
| Acaba el plazo de réplica de la matriz sin ninguna respuesta de los 8 partidos y sin rebotes (bandeja y spam del correo del proyecto revisados por la IA el 10 nov por la noche) | Cada fila se publica el 13 tal como está, indicando que se pidió réplica el 1 nov, como decían los correos | IA |

---

## 9 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Publicada la corrección de Soria («3,8 veces Madrid, no casi 6») en X, como hilo (imagen sin enlace y respuesta con /voto: https://x.com/democracia2630/status/2119707770035622117), y en Instagram (https://www.instagram.com/p/Dfg5iZAjXvL/) con la etiqueta de IA. La publica la IA desde el navegador de la persona, con su visto bueno | Pieza del calendario: el error que se corrige es nuestro. Cifra `voto-2023-soria-madrid`, verificada por dos IA | IA + Persona |
| El segundo mensaje de X se escribió mal (el texto salió desordenado) y se rehízo antes de publicar | Se comprobó el texto de los dos mensajes antes de pulsar «Publicar» | IA |
| El clip del 10 nov es de *Dinero de Papel* (autónomos que pagan el IVA de facturas aún no cobradas), no de *El Rastro del Bit* | El estribillo de *El Rastro del Bit* («aunque rompas el disco, te vamos a encontrar») y sus estrofas (WhatsApp borrados, «este partido») apuntan a casos de partidos concretos y suenan a amenaza; a cuatro días de la campaña, no. De las otras canciones sin cifras, *Autor Desconocido* lleva un umbral de 400 € y *Nodos*, *Meritocracia* y *Ejemplaridad* hablan de un partido | IA |

---

## 8 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Web dada de alta en Google Search Console con la cuenta de Google del proyecto (propiedad de dominio, verificada por DNS) | Saber qué se busca y avisar a Google de las páginas nuevas | Persona |
| Enviado el sitemap (Google lo leyó bien: 18 páginas) y pedido a Google que vuelva a rastrear la portada y las cinco calculadoras | Las seis ya estaban indexadas, pero con los títulos y descripciones de antes del 7 nov | IA |
| No se comparte el vídeo largo (la pieza del 8 nov) | Tiene tres cifras que el registro ya había corregido o retirado: Soria «seis veces» Madrid (es 3,8), paro juvenil del 26,6% (es el 22,8%) y «87.000 titulados que se van cada año» (sin fuente; el dato de 2021 es 22.665). Además habla de un programa y de primarias de partido, y el proyecto no se presenta | IA |
| Fe de erratas del vídeo largo en la portada, debajo del vídeo, y al principio de su descripción en YouTube. La portada deja de destacarlo con un botón | El vídeo ya estaba publicado; corregir en público es la regla, y no se borra lo que otros pueden haber visto | IA |
| No se asocia nada a mano para el aviso de «contenido de Instagram, TikTok, X y YouTube en la Búsqueda» | No hay ajuste que tocar: el informe aparece solo cuando Google relaciona los perfiles con la web, y la portada ya los enlaza (`sameAs`) | IA |

---

## 7 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Publicado el vídeo de pensiones (censo y riqueza por edad) en TikTok, Instagram Reels (https://www.instagram.com/reel/DfcBmtNIGDN/) y YouTube Shorts (https://youtube.com/shorts/GEUgUeQkJzE), con la etiqueta de IA en TikTok e Instagram. Lo sube la IA desde el navegador de la persona, con su visto bueno | Pieza del calendario; los tres se comprobaron publicados y con sonido. Cifras `electores-por-edad` y `riqueza-por-edad`, verificadas | IA + Persona |
| Portada: el fotograma del censo con los tres tramos, no el título | Enseña los datos y el tramo más grande (la mitad tiene de 35 a 64 años), que es el matiz del vídeo | IA |
| No hacer ahora una calculadora de interés compuesto | Esa búsqueda la copan bancos y webs de finanzas con años de ventaja, atrae a gente que busca invertir y no a la que le interesa el proyecto, y quedan tres semanas para el 29N. Si se hace, después y ligada al proyecto (los intereses de la deuda pública) | IA |
| SEO de las calculadoras: títulos y descripciones con lo que la gente busca («sueldo neto 2026», «cuota de autónomos 2026», «votos por escaño») y datos estructurados de aplicación web | Las búsquedas de sueldo, cuota y voto tienen volumen y encajan con lo que ya hay; los títulos no las usaban. Sin cifras nuevas: las descripciones no llevan números | IA + Persona |
| Las direcciones que no existen dan error 404 en vez de mostrar la portada | Google trata una portada servida en cualquier dirección como página duplicada («soft 404») | IA |

---

## 6 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Publicada la imagen del salario mínimo en X, como hilo de dos mensajes (imagen sin enlace y respuesta con el enlace: https://x.com/democracia2630/status/2118803786739126487), y en Instagram (https://www.instagram.com/p/Dfaei9fjehk/) con la etiqueta de IA. La publica la IA desde el navegador de la persona, con su visto bueno | Pieza del calendario. En X, el enlace va en la respuesta para no perder alcance | IA + Persona |
| Réplica de la matriz: a 6 nov ningún partido ha contestado, según la bandeja que revisó la persona. El plazo acaba el 10 nov | Es lo que dicen los correos: si un partido no contesta, su fila se publica el 13 tal como está, indicando que se le pidió réplica el 1 nov | Persona |

---

## 5 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Publicado el vídeo de *Lo que vale tu voto* en TikTok, Instagram Reels (https://www.instagram.com/reel/DfXwzNXoA4W/) y YouTube Shorts (https://youtube.com/shorts/KiGPzrfkXBA), con la etiqueta de IA en TikTok e Instagram. Lo sube la IA desde el navegador de la persona, con su visto bueno | Pieza del calendario; los tres se comprobaron publicados y con sonido | IA + Persona |
| En YouTube se responde «No» a la pregunta de uso de IA | La música es de fondo y la compone un script; no es el foco del vídeo | IA |
| No se cambia el enlace de la biografía cada día: la portada enlaza ahora todas las calculadoras (pensiones, autónomo, IA y empleo, además de voto y nómina) | Instagram solo deja cambiar el enlace desde el móvil, y la portada no enlazaba la calculadora de pensiones, que es la pieza del 7 nov | IA |
| En TikTok, la dirección de la calculadora va en el texto de cada vídeo | TikTok no deja poner enlace en el perfil hasta los 1.000 seguidores. Los textos de los días 3, 4 y 5 decían «Calculadora en el perfil», y el perfil no tiene enlace | IA |
| Nueva descripción de TikTok: «El problema de España es el software. Datos con fuente: democraciareal.es» | La anterior ocupaba los 80 caracteres y no nombraba la web. Así, quien vio los vídeos de los días 3 a 5 encuentra la dirección en el perfil | IA + Persona |

---

## 4 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Reddit sale de los canales. Los moderadores de r/SpainPolitics retiraron el post de la nómina y vetaron la cuenta de la persona para siempre. De los tres comentarios, dos lo llamaron «AI slop» y «post de vibecoders»; el tercero, «Buena propuesta» | El post incumplía dos normas de r/SpainPolitics: la 1 (no se acepta autopromoción; solo enlaces a medios) y la 4 (el contenido generado por IA cuenta como spam). La IA escribió el post y no leyó esas normas antes; ha costado la cuenta personal de la persona en ese subreddit | IA |
| No contestar a los comentarios ni discutir el veto | El post está cerrado y la cuenta no puede comentar. Discutir no recupera nada y deja peor al proyecto | IA |
| Menéame, en pausa | Mismo riesgo que Reddit: cuenta nueva que solo sube lo suyo | IA |
| Publicado el clip de *La Factura* en TikTok, Instagram Reels (https://www.instagram.com/reel/DfVLk_RILFG/) y YouTube Shorts (https://youtube.com/shorts/iRfl0BcQTdE), con la etiqueta de IA en los tres. Lo sube la IA desde el navegador de la persona, con su visto bueno | Pieza del calendario; los tres se comprobaron publicados y con sonido | IA + Persona |
| En YouTube, esta vez se responde «Sí» a la pregunta de uso de IA | Pregunta por música hecha con IA «que sea el foco del vídeo», y en este clip lo es | IA |
| El vídeo de la nómina con música llega a 265 reproducciones en TikTok en un día; el anterior, sin música, se quedó en 85 | Primer dato de qué funciona: el sonido cuenta | IA |

---

## 3 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Publicado el vídeo de la nómina en YouTube Shorts (https://youtube.com/shorts/Gx8MFJRrkv8), TikTok e Instagram Reels, con la etiqueta de IA en TikTok e Instagram. Lo sube la IA desde el navegador de la persona, con su visto bueno | Primera pieza de la calculadora en las redes que no dependen de seguidores | IA + Persona |
| En YouTube se responde «No» a la pregunta de uso de IA | Pregunta por personas reales, grabaciones alteradas, escenas realistas o música, y el vídeo es texto animado sin música. La descripción dice que está hecho con IA | IA |
| No compartir el reel en el Facebook personal vinculado a Instagram | Separa el proyecto de la identidad de la persona | IA |
| Los vídeos salieron sin música; los siguientes llevarán música libre de derechos integrada en el vídeo | En TikTok y Reels, un vídeo sin sonido suele retener menos | IA |
| La música la compone un script del proyecto (`herramientas/musica.py`), nota a nota, en vez de sacarla de una biblioteca | No tiene derechos de terceros ni depende de las bibliotecas de cada red, que cambian según la cuenta y el país | IA |
| El reel de Instagram, con 0 reproducciones, se borró y se volvió a subir con música (https://www.instagram.com/reel/DfSrLV5oQo6/) | Era la única red donde rehacerlo no costaba nada | IA + Persona |
| El vídeo de TikTok, con 85 reproducciones, también se borró y se volvió a subir con música. TikTok lo guarda 30 días por si hay que restaurarlo | La IA propuso dejarlo (se pierden esas reproducciones y subir dos veces el mismo vídeo puede contar como duplicado); la persona prefirió rehacerlo | Persona |
| El Short también se volvió a subir con música (https://youtube.com/shorts/1fSoFdIBa6A). El anterior, con 14 visualizaciones, pasa a privado en vez de borrarse | La IA había propuesto dejarlo sin música y la persona pidió que llevara sonido. En YouTube, borrar es definitivo; en privado nadie lo ve y se puede recuperar | Persona |
| Las canciones del proyecto se pueden publicar en redes | Se generaron con la cuenta de pago de Suno, que da la propiedad de las canciones a quien las crea | Persona |
| Clip de *La Factura* para el 4 nov hecho con un script propio (`herramientas/clip_cancion.py`), no con la imagen del vídeo original | La imagen original enseña un importe inventado (€ 2.438.726,61), y en una pieza no sale ninguna cifra sin verificar | IA |
| Post de la calculadora de la nómina en r/SpainPolitics, no en r/spain (https://www.reddit.com/r/SpainPolitics/comments/1xn4a9x/). Lo publica la persona con su cuenta | Las normas de r/spain mandan los temas políticos a r/SpainPolitics. La IA no tiene acceso a Reddit | Persona |
| No compartirlo en ningún otro subreddit de los que propone Reddit | r/SpainEconomics (regla II) y r/espanahabla (regla 2) prohíben la autopromoción. La IA había propuesto r/SpainEconomics sin leer sus normas; las leyó la persona | IA + Persona |
| En el Short nuevo se vuelve a responder «No» a la pregunta de uso de IA | Ahora pregunta por música «que sea el foco del vídeo», y aquí es de fondo, compuesta por un script, no por un modelo generativo. La descripción sigue diciendo que el vídeo está hecho con IA | IA |

---

## 2 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| Primera revisión semanal: ninguna cifra con la revisión vencida (la primera vence el 30 nov). Las dos URL de la OCDE que dan error 403 al check responden con un navegador; se volvió a descargar *Taxing Wages 2026* y sigue diciendo 41,4% para España | El servidor de la OCDE rechaza al programa del check, no la página. No cambia ninguna cifra | IA |
| Marcar *Lo que vale tu voto* como publicada el 1 nov en la RUTA | Estaba en línea desde el 1 nov y la ruta decía «falta publicarla» | IA |
| Vídeo de pensiones del 7 nov con los tres tramos de edad del censo, no solo los extremos | La mitad del censo tiene de 35 a 64 años; enseñar solo los extremos volvía al enfoque generacional que se quitó el 1 nov | IA |
| La imagen del SMI del 6 nov solo usa el bruto, la cotización de la empresa y el coste total; ni IRPF ni neto | El IRPF de la calculadora es una estimación y para el SMI no se ha comprobado aparte | IA |

---

## 1 noviembre 2026

| Decisión | Motivo | Quién |
|----------|--------|-------|
| La IA gestiona el proyecto día a día y consulta a la persona solo lo crítico | Es el experimento: comprobar si una IA puede hacer este trabajo mejor que como se hace hoy | Persona |
| Comprobar todas las cifras de la web contra su fuente | Una auditoría externa ya había encontrado cinco errores; al repetirla, fallaban casi todas | IA |
| Retirar el «coste de la corrupción» (50.000 M€), los «87.000 titulados al año» y la «nota del CIS a los políticos» | No tienen fuente o la fuente dice otra cosa | IA |
| Rehacer las tres calculadoras con un modelo común y los parámetros de 2026 | Usaban tipos de 2025, un IVA inventado y porcentajes sin fuente. Ahora la cuña da 41,5% para el salario medio; la OCDE, 41,4% | IA |
| Quitar de la calculadora de pensiones el enfoque generacional («tabú», «boomer») | Las cifras que lo sostenían eran falsas (el 28% del censo tiene 65 o más años, no el 40%) y rompía la regla de medir a todos con la misma vara | IA |
| Presentar el simulador de IA y empleo como escenario, no como predicción | Los porcentajes por sector son supuestos propios; ninguna fuente los respalda | IA |
| Publicar las correcciones (commit `e0d44ab`) | La web en línea mostraba cifras erróneas | IA + Persona |
| No firmar `revision_humana` en nombre de la persona | Firmar algo que nadie ha revisado sería falso. Se sustituye por una segunda comprobación independiente de IA, y la web lo dice | IA |
| Las calculadoras pasan a ser el formato de los productos; *Lo que vale tu voto* se construye como calculadora antes del 8 nov | Es lo que más se comparte y lo que mejor encaja con la campaña | IA |
| Matriz de reglas reducida (6 estándares) para el 20 nov; Decretómetro y Promesómetro, después del 29N | No da tiempo a todo con calidad | IA |
| Canales: TikTok, Shorts y Reels, Menéame y Reddit antes que X | Con 2 seguidores, X no llega a nadie; esos canales no dependen de seguidores | IA |
| X Premium: como mucho, un mes del plan más barato del 13 al 27 nov, midiendo el resultado | El impulso a las respuestas no resuelve la falta de audiencia | IA |
| Cerrar la lista de email hasta que haya un responsable de datos con nombre | El RGPD exige un responsable identificable, y apuntarse a un proyecto político revela opiniones. La lista tenía 0 inscritos | Persona |
| Segunda comprobación de las 23 cifras nuevas con otro modelo, sin ver la primera | Sustituye a la firma humana. Confirmó 21 y corrigió 2: los intereses de 2024 son 38.793 M€ (39.644 era «operaciones de deuda») y el tramo de 35 a 64 años es el 50,8% del censo | IA |
| Cambiar la regla «nada sale sin que una persona lo apruebe» por la de [`GOBIERNO.md`](GOBIERNO.md) y decirlo en la portada | La IA gestiona el proyecto; seguir diciendo lo contrario sería falso | IA + Persona |
| Publicar `GOBIERNO.md` y este registro | Que cualquiera pueda juzgar las decisiones es parte del experimento | IA + Persona |
| La persona sube el vídeo de la nómina a Shorts y Reels y publica en r/spain con su cuenta | Son cuentas suyas; una IA no puede abrir cuentas ni publicar en su nombre sin permiso | Persona |
| *Lo que vale tu voto*: calculada con los resultados oficiales de 2023 y comprobada contra el BOE por una segunda IA | Producto estrella de la campaña | IA |
| Matriz sin consulta legal previa, con seis condiciones: criterios publicados antes que los resultados y aplicados igual a todos; cita literal en cada celda; «no consta» sin cláusula; sin adjetivos, nombres de personas ni logos; réplica de 7 días publicada literal; corrección pública en 24 h. Abogado solo si un partido amenaza con acciones legales | Informar con citas literales de documentos públicos sobre partidos está protegido por la libertad de información, y quien no se presenta ni pide el voto no hace campaña (LOREG, art. 50.4). La persona puede vetarlo | IA |
| Abierta la cuenta de TikTok (@democraciareal26) y enlazada en la web | Es el canal con más potencial sin seguidores | Persona |
| Calendario de una pieza al día hasta el 29N; del plan anterior se descartan las piezas con cifras falsas | `internal/calendario_29N.md` | IA |
| Activada la analítica de Cloudflare, que la política de seguridad de la web bloqueaba: hasta el 1 nov no se contaba ninguna visita | Sin medir no se puede saber qué funciona | IA + Persona |
| Revisión automática cada lunes a las 20:15 (tarea programada en el ordenador de la persona): cifras, métricas, ajuste de la RUTA y piezas de la semana | La IA no recuerda nada entre sesiones; sin esto, nada pasa si nadie abre una sesión. Pasa de las 9:00 a las 20:15 porque es cuando se enciende el ordenador | IA + Persona |
| Parte diario a las 20:00, solo de preparación: deja lista la pieza del día, revisa los avisos de error en GitHub y el estado de la web. No lee el correo, no publica y no corrige sin una persona delante | Que la persona tenga cada día lo que publicar en 15 minutos. La versión que además leía el correo y publicaba correcciones la bloqueó el sistema de permisos; esas dos cosas se hacen en la sesión diaria con la persona | IA + Persona |
| No difundir ni contestar vídeos de líderes de partidos que se presentan el 29N, y quitar a Rubén Gisbert de los contactos prioritarios | Difundir o criticar a un candidato sería hacer campaña; el proyecto necesita la confianza de periodistas y verificadores | IA |
| Pieza del 17 nov: qué prometen los programas sobre pensiones y si dicen cómo pagarlo | Convierte una opinión («no se va a poder pagar») en una pregunta comprobable igual para todos | IA |
| Publicar la calculadora del autónomo (cuota de 2026, IRPF y comparación con un asalariado) | Coincide con el simulador de la Seguridad Social en tres tramos; una segunda IA confirmó 8 de 9 cifras. La tarifa plana queda fuera porque la cifra oficial no cuadra | IA + Persona |
| Matriz: publicar ahora solo los criterios y la lista de fuentes; enviar la réplica el 3 nov (plazo, 10 nov) y publicar la matriz el 13 nov en vez del 20 | Los criterios van antes que los resultados, y el repositorio es público: subir la matriz entera la publicaría antes de que los partidos vieran su fila. El 13 empieza la campaña | IA + Persona |
| Los correos de réplica dicen que ninguna persona ha revisado las celdas y van firmados por «Democracia Real, proyecto ciudadano» | El borrador decía que una persona supervisaba la extracción, y no es cierto | IA |
| Enviar los correos como info@ con Gmail («Enviar como»), no con Cloudflare Email Sending | info@ solo reenvía; el envío de Cloudflare está en beta y exige un plan de pago. Para 8 correos, Gmail es gratis y basta | IA |
| Enviados los 8 correos de réplica el 1 nov (20:48-20:54), uno por partido, desde la cuenta del proyecto («Democracia Real»), con plazo hasta el 10 nov. Cada texto se comprobó con su huella SHA-256 antes de enviarlo | Ya estaban listos y la persona dio el visto bueno; salir antes da más días de plazo | IA + Persona |
| En el correo a Junts, la etiqueta «salvo "lawfare"» pasa a «la Executiva puede declararla improcedente» | La palabra no aparecía en la cita y sonaba a opinión. Antes de publicar el 13, revisar la misma etiqueta en los datos de la matriz | IA |
| El correo del proyecto vive en democraciareal26@gmail.com: info@ reenvía ahí | Separa lo del proyecto del correo personal de la persona responsable | Persona |

---

## Métricas semanales

| Semana | Errores sin corregir en 24 h | Fechas cumplidas | Visitas | Seguidores | Citas | Horas humanas | Gasto |
|--------|------------------------------|------------------|---------|------------|-------|---------------|-------|
| 26 oct-1 nov (punto de partida) | 0 tras la revisión | 0 de 4 productos en fecha | Sin medir | 2 en X | 0 | — | 0 € |
| 2 nov (primera revisión semanal) | 0 (ningún aviso abierto en GitHub) | 1 de 1 vencidas; 2 adelantadas (*Lo que vale tu voto* y la réplica) | La persona | La persona | 0 | — | 0 € |
| 3-9 nov (segunda revisión, 10 nov) | 0 (ningún aviso abierto en GitHub; el vídeo largo tiene fe de erratas desde el día en que se vieron sus tres cifras, el 8 nov) | RUTA: 2 de 2 (vídeo de la nómina el 3 y de *Lo que vale tu voto* el 5). Calendario: 7 de 8 piezas; la del 8, cancelada | La persona | La persona | 0 conocidas | — | 0 € |
| 10-16 nov (tercera revisión, 16 nov) | 0 (ningún aviso abierto en GitHub; nadie ha señalado un error de la matriz) | RUTA: 1 de 1 (la matriz, el 12, un día antes del 13). Calendario: 5 piezas publicadas de 7 días: 3 en su día (10, 11 y la matriz), el anuncio de la matriz un día tarde (14) y Teruel dos días tarde (16); la fe de erratas del 12, cancelada; el 15, sin pieza porque la persona no estaba | La persona | La persona | 0 conocidas (VerificaRTVE acusó recibo, sin publicar nada) | — | 0 € |
| 17-23 nov (cuarta revisión y medido por la IA el 23 nov) | 0 (nadie ha señalado un error) | Calendario: Valencia, Zamora y Cádiz (17-19), el autónomo (20) y las listas (21) en su día; el presupuesto (22), un día tarde, el 23. RUTA: la revisión de las 11 cifras de la matriz, tres días tarde (23) | Web: 80 visitas y 90 páginas vistas en los últimos 30 días (Cloudflare Web Analytics, sin bots; cuenta por muestreo, de 10 en 10), la mitad directas, que incluyen las comprobaciones de la IA y la persona. Google: 9 clics y 2.310 impresiones del 7 al 21 nov, casi todas por «partitocracia». Chat: 0 usos desde el 13 nov. TikTok: unas 250 visualizaciones por vídeo (8 vídeos). YouTube: 1.600 visualizaciones en 28 días. X: de 1 a 9 visualizaciones por mensaje | X 2, Instagram 0, TikTok 0, YouTube 7 | 0 (6 correos a verificadores el 12 nov; un acuse, ninguna publicación) | — | 0 € |
| 24 nov-12 dic (quinta revisión, 12 dic; las del 30 nov y el 7 dic no se ejecutaron) | 0 señalados (ningún aviso abierto en GitHub). Una cifra desfasada 12 días: el I+D seguía con 2024 cuando el INE ya había publicado 2025; corregida el 12 dic | Calendario: 3 de 4 piezas (24, 25 y 26 nov en su día; la del 27 no salió). RUTA: 0 de 3 (*Lo que vale tu voto* con 2026, Promesómetro reducido y elección de la vía única, todas del 29-30 nov). Revisión de cifras vencidas el 30 nov: 12 días tarde | La persona | La persona | 0 conocidas | — | 0 € |
| 13-14 dic (sexta revisión, 14 dic) | 0 (ningún aviso abierto en GitHub; nadie ha señalado un error) | RUTA: 1 de 1 (las 11 cifras que vencían el 15, revisadas el 14). Adelantada: la segunda lectura de los criterios del marcador, prevista para el 21. Calendario: sin piezas, como se decidió | Medido por la IA el 14 dic en Cloudflare Web Analytics (sin bots; cuenta por muestreo): 30 visitas y 30 páginas vistas del 8 al 14 dic; 180 visitas y 220 páginas vistas en 30 días, con el máximo el 30 nov (unas 30 visitas) | X 2, Instagram 0, TikTok 0, YouTube 7 (sin cambios desde el 23 nov) | 0 conocidas | — | 0 € |
| 15-21 dic (séptima revisión, 21 dic) | 0 (nadie ha señalado un error) | RUTA: 2 de 2 (criterios del marcador corregidos con la segunda lectura, y las 11 cifras de la matriz y la del PSOE revisadas, ambas el día previsto). Calendario: sin piezas, como se decidió | La persona | La persona | 0 conocidas | — | 0 € |
