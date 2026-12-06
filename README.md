# Portal Pacto · Prototipo

Prototipo navegable del portal de gestión de **Pacto**, una red de acompañantes terapéuticos y pedagógicos en Uruguay ([pactored.uy](https://www.pactored.uy)).

Sirve para validar pantallas, flujos y reglas con el equipo antes de construir el producto real. **Todos los datos son ficticios.** Se generan al abrir la página y nada se guarda al recargar.

Versión actual: **0.8.0** · ver [CHANGELOG.md](CHANGELOG.md)

## Cómo verlo

Es un archivo HTML sin dependencias de build, más la carpeta `assets/` con el logo, el favicon y la ilustración.

- **En tu computadora:** descargá el repo (Code → Download ZIP) y abrí `index.html` en el navegador.
- **Publicado con GitHub Pages:** Settings → Pages → Source: *Deploy from a branch* → `main` / `root`. Queda en `https://pazsocialmedia.github.io/pacto-portal/`.

En la pantalla de entrada hay accesos directos para probar cada rol sin usuario ni contraseña. La demo está encadenada: la coordinadora coordina a la acompañante, la familia 1 es caso de esa acompañante y la familia 2 es caso de la coordinadora.

## Qué incluye

Dos portales con cuatro roles. Acceso con Google, link al email o contraseña propia (administración invita, nunca define contraseñas).


| Rol | Portal | Qué hace |
| --- | --- | --- |
| Acompañante | Equipo | Ve sus casos (N), registra jornadas con bitácora (lugar por defecto de la ficha, cambio de lugar, objetivo, actividades, participación, situaciones significativas, comentario), marca “Necesita revisión”, carga informes, ve sus horas e instancias, usa la biblioteca |
| Coordinación | Equipo | Lo anterior + su equipo, alertas de revisión, supervisión de jornadas, aprobación de horas, publicación de comentarios e informes a la familia, solicitudes de cambio de ficha, instancias grupales con asistentes, seguimiento privado y evaluación de cierre de cada acompañante |
| Administración | Equipo | Todo + alta de casos e invitaciones, panel general, edición y aprobación de fichas, edición y eliminación de jornadas, informes, documentos e instancias, aprobación de horas de instancias, facturación a familias, recibos de sueldo, reporte mensual y detalle diario de horas |
| Familia | Familias | Perfil del acompañado, comentarios e informes compartidos, jornadas, facturas y envío de comprobante de pago |

La documentación completa (roles, permisos, reglas de negocio, modelo de datos propuesto y pasos para producción) está **dentro de la app**: menú del avatar → *Documentación del prototipo*.

## Estructura del archivo

`index.html` contiene todo:

- `assets/`: `logo.png`, `iso.png` (favicon) y `acompanando.webp` (ilustración del inicio).
- `assets/demo/`: PDF de prueba con datos ficticios (facturas, comprobantes, recibos, informes, actas y material). Los que llevan id (`factura-F0001.pdf`, `recibo-p1-2026-11.pdf`…) coinciden con los datos de la demo; el resto usa los `*-ejemplo.pdf`. `ejemplo-recibos/` tiene recibos para probar la carga masiva.
- `<style>`: estilos con la línea visual de pactored.uy (Fraunces, Hanken Grotesk, Caveat; crema, teal y ámbar). Diseño responsive con navegación inferior en celular.
- `<script>`:
  - `DOCS`: versión e historial de cambios.
  - *datos ficticios*: generador con semilla fija (usuarios, casos, jornadas, informes, solicitudes, facturas, instancias, biblioteca).
  - *permisos y alcance*: quién ve y puede hacer qué (`supervises`, `canSeeCase`, `canSeeDoc`…).
  - *vistas*: una función por pantalla (`vCasos`, `vCaso`, `vRegistros`, `vAprob`, `vFacturas`, `vFamilia`…).
  - *modales* y *acciones*: formularios y manejo de eventos.

## Para pasar a producción

- Stack sugerido: Next.js + Supabase (Postgres, autenticación, Row Level Security, Storage) en Vercel.
- Los datos del portal real son **datos de salud** (datos sensibles, Ley 18.331): registro ante la URCDP, consentimiento informado, doble factor para coordinación y administración, registro de accesos y respaldos. Validar con asesoría legal.
- No subir a este repositorio datos reales de personas, planillas ni informes.

## Cómo mantener este repo

1. Cambiar `index.html`.
2. Subir la versión en `DOCS.version` y agregar la entrada al principio de `DOCS.changelog` (y en `CHANGELOG.md`).
3. Commit con un mensaje que describa el cambio.

## Notificaciones (v0.6)

Campana y centro de notificaciones para todos los perfiles, avisos emergentes, push del navegador, recordatorios de jornadas sin registrar, informes pedidos con vencimiento, recordatorios de instancias (al crearse, 7 días, 1 día y 1 hora antes) y comunicados con aprobación de administración. Link directo de aprobación: `#comunicado-ID` (en la demo: `#comunicado-cm4`).

## Sueldos y facturación (v0.7)

Valores hora por colaborador y tarifa por familia (con valor propio por caso), liquidación mensual con CSV para el contador y carga masiva de recibos, generación de facturas con horas aprobadas × tarifa, registro de instancias con familias e instituciones también por acompañantes, y buscadores en las listas largas.
