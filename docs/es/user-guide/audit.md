# Trazas de auditoría y verificación

Cada respuesta de EpidBot lleva la traza detrás: la pregunta, los datos
usados (fijados por hash de contenido), cada llamada a herramientas con sus
argumentos y salida exactos, cuándo se ejecutó y quién la revisó. La
mayoría de los productos de IA ocultan ese camino; en salud pública, una
respuesta que no puedes abrir es una respuesta en la que no puedes
confiar.

Este capítulo muestra cómo **leer** la traza, **verificar** que nada fue
modificado, **repetir** un análisis para ver si la respuesta sigue en pie,
**exportar** todo como un repositorio Git, **revisar** — dentro de EpidBot
o fuera de línea con nada más que Git — e **importar** una auditoría
producida en otro lugar.

## Abrir la traza

Abre cualquier sesión de conversación y haz clic en **Auditoría** en la
barra sobre la conversación. El panel de auditoría se abre sobre el chat;
es de solo lectura, así que navegarlo nunca cambia la sesión.

En la parte superior verás:

- la **etiqueta de captura** — `Trazas completas` (todos los turnos
  grabados), `Trazas parciales` (algunas respuestas son anteriores a la
  traza) o `Sin trazas` (sesión antigua; solo se muestran los conteos de
  uso de herramientas);
- una línea de resumen — turnos, llamadas a herramientas, conjuntos de
  datos, mensajes;
- el **hash raíz** — la huella digital de todo lo grabado. Haz clic para
  copiarlo. Cada exportación, revisión y repetición queda vinculada a ese
  hash: si un solo byte grabado cambia, el hash cambia con él.

!!! tip
    El idioma del panel sigue el idioma de tu EpidBot. Los resúmenes y
    hallazgos se muestran en español, portugués, inglés, chino o árabe; la
    evidencia en sí siempre se muestra tal como se grabó.

## El cuadro de evaluación

Bajo el encabezado, cinco categorías resumen la salud de la traza:

| Categoría | Qué evalúa |
|---|---|
| **Traza** | ¿Cada respuesta está cubierta por un turno grabado? |
| **Integridad** | ¿Los hashes grabados aún coinciden con el contenido almacenado? |
| **Datos** | ¿Algún conjunto de datos usado cambió o desapareció desde entonces? |
| **Reproducibilidad** | ¿El código grabado puede repetirse y produce la misma salida? |
| **Revisión** | ¿Se revisó la sesión? ¿La revisión está al día? |

Cada línea muestra un estado (ok / atención / problema) con una explicación
de una línea.

## Hallazgos

En **Hallazgos**, el panel enumera todo lo que un auditor debe examinar
antes de confiar en la respuesta — cada uno con un título y los detalles:

- *Los datos cambiaron desde su uso* / *Los datos ya no existen* — los
  datos detrás de una respuesta cambiaron después (la respuesta puede
  seguir siendo correcta; la traza nombra el conjunto de datos y los turnos
  afectados);
- *La repetición produjo una salida distinta* — el código grabado se
  repitió y ya no reproduce la respuesta;
- *Llamadas a herramientas que fallaron*, *Resultados que el modelo nunca
  vio* — qué revisar dos veces en la respuesta;
- *Contenido almacenado modificado*, *Cadena de registros rota* —
  problemas de integridad (nunca deberían aparecer; si aparecen, trata la
  sesión como sospechosa);
- *Sin revisar*, *Revisión anterior a turnos más nuevos*, *Revisado por el
  autor* — el estado de la conformidad humana.

## Evidencia de los turnos

Expande cualquier turno en **Turnos** para ver todo lo que hay detrás de
esa respuesta:

- **Pregunta** y **Respuesta** tal como se grabaron;
- **Números en la respuesta** — cada número citado en la respuesta y si se
  encontró en las salidas de herramientas de ese turno. Un número marcado
  *no encontrado en ninguna salida (¿calculado por el modelo?)* merece una
  segunda mirada;
- **Llamadas a herramientas** — expande una para ver sus argumentos exactos
  y la salida que el modelo vio (y la salida sin truncar, cuando se
  guardó);
- **Datos usados** — cada conjunto de datos con su hash de contenido (md5)
  y si está sin cambios, cambió o desapareció desde el turno;
- **Modelo y entorno** — qué modelo respondió, versión de la aplicación,
  commit, hashes del prompt y del registro de herramientas, imagen del
  sandbox.

## Comprobar que nada fue modificado

La traza es una cadena de hashes: cada turno sella el anterior. El panel
coteja el contenido almacenado con sus hashes en cada carga; marca
**Re-hash del contenido** en el encabezado para recalcular también el hash
de cada salida de herramienta almacenada (más lento, pero demuestra que
nada se modificó después del turno). Una línea verde de **Integridad**
significa que todos los hashes coincidieron.

## Repetir un análisis (replay)

Dentro de un turno que ejecutó Python o SQL, la sección **Replay** tiene el
botón **Repetir ahora**. EpidBot vuelve a ejecutar el código grabado, en el
orden grabado, en su sandbox — en un espacio de trabajo privado, así que
los archivos de tu sesión jamás se tocan — y compara cada salida con la que
el modelo vio en su momento. Solo lo que *no puede* coincidir se normaliza
(tiempos de ejecución, rutas del espacio de trabajo, nombres de figuras
generadas); todo lo demás debe ser idéntico.

Cada repetición termina en uno de estos estados:

| Resultado | Significado |
|---|---|
| **idéntica** | La salida coincide tras la normalización — evidencia de que la respuesta sigue en pie |
| **diferente** | La salida difiere; se muestra la comparación línea por línea |
| **falló** | La repetición generó un error |
| **rechazada** | Las reglas de seguridad actuales no permiten el código grabado |
| **omitida** | La llamada no grabó nada ejecutable, o se agotó el tiempo de la repetición |

La repetición también indica el estado de cada conjunto de datos usado:

| Estado de los datos | Significado |
|---|---|
| **datos actuales** | El hash del archivo aún coincide con el pin grabado |
| **versión fijada** | Los datos cambiaron; la repetición leyó la copia que guardó una exportación |
| **los datos cambiaron desde entonces** | Sin copia guardada; el código corrió sobre los datos de hoy — una diferencia puede venir de los datos, y los hallazgos lo dicen |
| **los datos ya no existen** | Lo mismo, pero el archivo desapareció |

Las repeticiones quedan grabadas como parte de la traza: quién la ejecutó,
cuándo y qué salió — viajan con las exportaciones y alimentan la nota de
Reproducibilidad.

!!! note
    Repetir consume cómputo, así que requiere **acceso de escritura** a la
    sesión (ver [Sesiones](sessions.md)), una repetición por usuario a la
    vez, y solo en el sandbox del servidor.

## Revisar en la aplicación

Al final del panel, la sección **Revisión** registra la conformidad
humana:

1. Elige un veredicto — **Aprobado**, **Cambios solicitados** o
   **Rechazado**.
2. Escribe qué verificaste en el campo de nota.
3. Haz clic en **Dar conformidad**.

La conformidad se registra contra el estado exacto de la sesión (conteo de
turnos y hash raíz). Si se añaden turnos nuevos después, el panel marca la
revisión con *turnos más nuevos desde esta revisión* — la aprobación no se
extiende silenciosamente a trabajo que nadie revisó. Una revisión hecha por
el propio autor de la sesión se marca como *revisado por el autor*.

!!! note
    La revisión en la aplicación requiere **acceso de escritura** a la
    sesión y la función **human review** (plan Team o superior).

## Exportar como repositorio Git

La sección **Exportar como repositorio Git** crea un repositorio
autocontenido con las preguntas, las respuestas, cada llamada a
herramientas, el código que se ejecutó, los conjuntos de datos por hash de
contenido, los artefactos y el registro de revisión — **un commit por
turno**, con la autoría de quien preguntó y la fecha en que ocurrió el
turno. El `git log` se lee como la cronología del análisis.

Opciones:

| Opción | Elecciones |
|---|---|
| **Formato** | Git bundle (un archivo, conserva el historial) o Zip (solo el árbol) |
| **Historial** | Un commit por turno, o un único commit de instantánea |
| **Usuarios** | Nombres reales, o seudónimos (`User-A`, …) |
| Casillas | Incluir los conjuntos de datos usados · Incluir salidas completas · Incluir figuras y archivos · Incluir el prompt de sistema · Enmascarar credenciales |

Las exportaciones muy grandes descartan primero los datos, luego los
artefactos más grandes — cada eliminación aparece como advertencia en la
tarjeta de la exportación. Cuando la creación termina, **Descargar** te
entrega el archivo (un `.bundle` se clona con `git clone x.bundle`; el zip
se descomprime en cualquier parte).

Una exportación seudónima tiene un hash raíz distinto al del servidor — el
servidor guarda el original junto a él, así que ambos siguen pudiendo
vincularse.

## Verificar una exportación fuera de línea

El repositorio incluye un verificador. Nada de esto requiere EpidBot:

```bash
git clone sesion-42-auditoria.bundle auditoria-42
cd auditoria-42
python3 verify.py
```

`verify.py` recalcula el hash de cada archivo contra `MANIFEST.json` y
recomputa el hash raíz del manifiesto. Compara ese hash con el que EpidBot
muestra para la exportación — si coinciden, el repositorio es exactamente
lo que el servidor grabó, byte a byte.

Dentro encontrarás `transcript/` (un registro humano y uno completo por
turno), `evidence/tools/` (argumentos y salidas), `code/runs/` (el Python y
el SQL que corrieron), `data/` (conjuntos de datos por hash, los datos en
sí cuando se incluyeron), `artifacts/`, `environment/` (versión de la
aplicación, commit, hash del prompt), `review/`, `replay/`, `README.md`,
`MANIFEST.json` y `ro-crate-metadata.json` (un descriptor RO-Crate 1.2 para
herramientas de archivo).

## Publicar en un archivo Git

Una auditoría que vive solo en el servidor puede archivarse: con una
exportación en bundle completada, la tarjeta de la exportación muestra
**Publicar en** — elige uno de los remotos configurados por el
administrador y haz clic en **Enviar**. El envío manda exactamente los
bytes registrados a una rama dedicada a esa exportación
(`audit/session-…`), y cada intento queda registrado en la exportación.

Siempre puedes publicar en **tu propio** servidor Git — haz clic en *O
envíelo a su propio servidor Git* para recibir los comandos listos:

```bash
git clone epidbot-audit-session-42-1a2b3c4d.bundle auditoria
cd auditoria
git remote add origin <URL_DE_TU_REPOSITORIO>
git push -u origin main --tags
```

Los remotos los configura un administrador (ver la [sección de
configuración](#configuracion-del-administrador)); EpidBot nunca contacta
una URL suministrada por un usuario.

## Revisar sin una cuenta de EpidBot

Un colega sin cuenta puede revisar directamente en el repositorio
exportado:

1. Clona el bundle y abre `review/reviews.jsonl` — el `review/REVIEW.md`
   explica el formato.
2. Añade una línea JSON con tu veredicto:

   ```json
   {"verdict": "approved", "note": "Cotejé el SQL con el layout del SINAN", "reviewer": "Bia"}
   ```

   Los veredictos aceptados son `approved`, `changes_requested` y
   `rejected`. El registro es **solo de adición** — nunca edites ni elimines
   líneas existentes.
3. Haz el commit (una firma criptográfica se honra si usas una:
   `git commit -S`) y devuelve tus commits como un bundle Git:

   ```bash
   git bundle create revision.bundle audit/<id-de-la-exportacion>..main
   ```

4. Quien tiene la cuenta de EpidBot abre el panel de auditoría de la
   sesión, hace clic en **Importar commits de revisión…** y sube el
   bundle.

EpidBot solo acepta commits que extienden una exportación conocida de esa
sesión, no tocan nada más que el registro de revisión y solo añaden. Un
commit con firma inválida se rechaza; cada revisión importada conserva el
hash del commit, el autor y el veredicto de la firma junto al nombre de
revisor que la línea declara — así la línea de tiempo muestra exactamente
quién firmó, en qué condición y si la firma verificó.

## Importar una auditoría de otro lugar

¿Recibiste una auditoría de otro equipo u otra instancia de EpidBot? Abre
**Repositorios de auditoría** en el menú lateral y haz clic en **Importar
repositorio** — un Git bundle o la exportación en zip. EpidBot verifica el
árbol completo con la misma regla que aplica el `verify.py` que incluye.

- **Verificado:** todos los archivos coinciden con su hash — el panel lo
  abre en solo lectura, como la traza de cualquier sesión.
- **No verifica:** el repositorio se *acepta y etiqueta* — el panel te dice
  qué archivos fueron modificados, cuáles faltan y cuáles no figuran en el
  manifiesto. Establecer que un repositorio fue adulterado es un resultado
  legítimo, y EpidBot lo declara claramente en vez de rechazar el archivo.

Nada en un repositorio importado se ejecuta ni se trata como código de
confianza; las importaciones son privadas de quien importó (un
administrador puede abrirlas, y eso queda registrado), y cada usuario
mantiene una cantidad limitada — elimina las antiguas en la misma página.

## Quién puede hacer qué

| Acción | Propietario | Compartido (escritura) | Compartido (lectura) | Admin |
|---|---|---|---|---|
| Ver la traza | ✓ | ✓ | ✓ | ✓ (registrado) |
| Dar conformidad en la aplicación | ✓ | ✓ | — | ✓ |
| Repetir un turno | ✓ | ✓ | — | ✓ |
| Exportar | ✓ | ✓ | ✓ | ✓ |
| Publicar en un remoto | ✓ | ✓ | — | ✓ |
| Importar commits de revisión | ✓ | ✓ | — | ✓ |

La revisión en la aplicación, la importación de revisiones y las demás
acciones de revisión requieren además la función **human review** (plan
Team o superior). Un admin que abre la auditoría de otra persona siempre
queda registrado.

## Configuración del administrador

Los remotos de archivo se configuran en `config.yaml` bajo `audit`:

```yaml
audit:
  archive_remotes:
    - name: archive
      url: https://git.example.org/health-audits/epidbot.git
      token_env: GIT_ARCHIVE_TOKEN   # el token vive en el entorno, nunca en el archivo
      auth: basic                    # o: bearer
      # token_user: x-access-token   # usuario de basic auth (convención GitHub/GitLab)
      # admin_only: true             # restringe este remoto a administradores
  import_max_bytes: 268435456        # mayor carga de auditoría aceptada (256 MiB)
  imports_max_per_user: 50           # cuántas auditorías conserva un usuario
```

La credencial se lee de `token_env` en el momento del envío y se entrega a
Git mediante variables de entorno — nunca se almacena, se registra en un
log ni se coloca en una URL, y un token pegado directamente en el YAML se
descarta al cargar. Los remotos sin `admin_only` están disponibles para
todo usuario con acceso de escritura a la sesión que se archiva.
