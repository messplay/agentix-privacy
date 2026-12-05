# Play Console — Seguridad de los datos y contenido

## Seguridad de los datos (Data safety)

**¿Tu app recopila o comparte datos de usuario?** → **No**

Justificación: la app guarda la información únicamente en el almacenamiento privado del
dispositivo. No hay servidores del desarrollador, ni analítica, ni publicidad, ni SDK de terceros
que transmitan datos. El usuario puede exportar un reporte o un respaldo y compartirlo por su
cuenta con otra app; eso es una acción explícita del usuario, no una transmisión automática.

- Tipos de datos declarados: **ninguno**.
- ¿Los datos se cifran en tránsito? → No aplica (no hay tránsito).
- ¿El usuario puede solicitar la eliminación de sus datos? → **Sí**: puede borrar campañas y
  contactos dentro de la app y, al desinstalarla, se elimina todo.
- ¿Se comparten datos con terceros? → **No**.

> Si en el futuro se agrega sincronización en la nube o IA, esta sección debe actualizarse
> **antes** de publicar esa versión.

## Contenido de la app

| Pregunta | Respuesta |
|---|---|
| Política de privacidad | URL pública donde publiques `politica_privacidad.html` |
| ¿La app contiene anuncios? | No |
| Acceso a la app | Todas las funciones disponibles sin inicio de sesión |
| Clasificación de contenido | Cuestionario: categoría *Utilidad, productividad, comunicación u otras*; sin violencia, sexo, lenguaje soez, drogas, apuestas ni contenido generado por usuarios compartido |
| Público objetivo | **18 años o más** (herramienta de trabajo) |
| ¿App de noticias? | No |
| ¿App del gobierno? | No |
| ¿Funciones financieras? | No (no hay pagos, préstamos ni operaciones financieras dentro de la app) |
| ¿Funciones de salud? | No |
| ¿App de COVID-19? | No |

Resultado esperado de clasificación: **Para todos / 3+**.

## Permisos — texto de justificación

**CALL_PHONE**
> Es la función principal: el asesor inicia la llamada al contacto de su campaña desde la ficha
> del contacto. Sin este permiso la app no puede marcar.

**READ_PHONE_STATE**
> Se usa exclusivamente para detectar cuándo termina una llamada y mostrar el panel donde el
> asesor registra el resultado. No se lee el número del interlocutor ni el historial del sistema.

**POST_NOTIFICATIONS**
> Mostrar el aviso de "Sesión de llamadas activa" mientras hay una campaña en curso, para que el
> usuario sepa que el registro de fin de llamada está funcionando.

**FOREGROUND_SERVICE / FOREGROUND_SERVICE_SPECIAL_USE**
> Mantener estable el registro del final de la llamada durante la sesión de marcado. Android puede
> suspender el proceso mientras el usuario está en la pantalla de llamada; el servicio evita que se
> pierda el evento y que el panel quede incompleto.

## Declaración de exportación (EE. UU.)

La app no usa criptografía más allá de la del sistema operativo. Responde "No" a la pregunta de
exportación de software con cifrado fuerte, salvo que tu asesor legal indique lo contrario.
