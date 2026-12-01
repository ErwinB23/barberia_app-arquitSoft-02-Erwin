# 028 — Cierre de registro y confirmación Web

01/12/2026. El responsable aprobó las correcciones locales y autorizó su publicación.
**Toda limpieza de producción CANCELADA**, global o selectiva. Conservar cuentas,
perfiles, invitaciones, sesiones, registros y Storage, incluidos el registro docente
y la cuenta personal. No se invalidaron enlaces ni se reenviaron correos. La revisión
previa y la limpieza histórica P010 no conceden autorización actual para borrar.

## Publicación verificada

| Componente | Resultado |
| --- | --- |
| Producto main | [`e84c7f4dd8f9bb5051f857c3fb4d8887768bde55`](https://github.com/ErwinB23/barbexa/commit/e84c7f4dd8f9bb5051f857c3fb4d8887768bde55) |
| CI/build/CD | [46593490988](https://github.com/ErwinB23/barbexa/actions/runs/46593490988), tres trabajos satisfactorios para ese SHA |
| Sitio | [barbexastyle.online](https://barbexastyle.online), manifiesto coincide con SHA |
| Transporte/caché | Siete rutas SPA, HTTPS/redirecciones, HTML no-cache/Auth no-store, JS immutable; HIT/304 comprobados |
| Confirmación pública | Pantalla BARBEXA, sin formulario duplicado, fallback a login y recarga directa; contexto anónimo a 390/1440 px |
| Seguridad | Public settings: correo obligatorio y Google activo; no se modificó PKCE/RLS/permisos |
| Datos | Sin login en cuentas existentes, revocación de sesiones, envío de correos, creación/eliminación de registros ni operaciones Storage |
| Formulario de registro | Archivos de formulario y estilos originales sin cambios |
| Correo | Nombre BARBEXA, misma dirección, asunto/plantilla españoles; guardados por el responsable en Dashboard |

[CI/CD](evidencias-028/ci-cd.json) · [HTTP/SPA/caché](evidencias-028/public-http.json) · [Navegador y public settings del candidato](evidencias-028/public-browser.json) · [Versión documental final y paridad de assets](evidencias-028/final-release.json) · [Correo: fuente y límites](evidencias-028/email-configuration.json).

Los checks completos de navegador/HTTP pertenecen al SHA de implementación 9aed3d1 y CI46592161713. El cierre documental posterior conserva exactamente los 32 paths/hashes de assets de la aplicación; su SHA público y rutas se comprobaron por separado, sin repetir el recorrido ni atribuirle una ejecución nueva de navegador.

## Correcciones y pruebas

GetUser verificado recupera nombre/teléfono del registro; metadata solo aporta datos
personales y nunca permisos. El coordinator crea únicamente el perfil propio si
falta, usando el contrato existente. Tras autenticación verificada redirige a
/account; no segundo formulario Web. Registro visual sin cambios.

Propósito signup persistente, snapshot pública estable al reanudar, deduplicación y
fences/deadlines activos. Continúan refresh, revalidación y bloqueo de identidad no
verificada. Otro navegador no recibe el verificador PKCE: login normal cuando el
correo ya esté confirmado. Plantilla preserva ConfirmationURL y no añade tracking.

Se conservan 76 pruebas unitarias de autenticación, 139 de integración/presentación
focalizadas, 243 de presentación y 22 controles posteriores (ejecuciones solapadas,
no sumar). Ocho escenarios reales locales: registro, buzón local, PKCE tras recarga,
perfil automático, idempotencia, sesión, login/logout/recovery y login seguro desde
un contexto sin verificador. Los fixtures locales de esa etapa anterior se retiraron
entonces; **no se ejecutó limpieza alguna en esta publicación**. CI repitió solo
sus controles establecidos. Sin k6, nuevas dependencias ni campañas Playwright.

[SDD/aceptación](https://github.com/ErwinB23/barbexa/tree/main/specs/028-registro-confirmacion-web) · [Resultados locales y límites](https://github.com/ErwinB23/barbexa/blob/main/specs/028-registro-confirmacion-web/resultados.md).

[Confirmación pública a 390 px](evidencias-028/confirmacion-390.png) · [1440 px](evidencias-028/confirmacion-1440.png). Capturas anónimas, no representan una cuenta confirmada.

## Límites conservados

- Aplicación de nombre/asunto/HTML acreditada por declaración del responsable; se conserva la plantilla versionada y su hash. No se presenta como lectura administrativa independiente ni entrega SMTP real.
- No se envió correo nuevo a la docente ni a otra persona. No se consumieron sus enlaces. Un recorrido real completo de nueva cuenta/email/Google no se repitió en producción: preservación de datos, ausencia de credenciales personales y verificación pública anónima delimitadas. No afirmar aceptación de ese recorrido ni entrega/recepción de un mensaje nuevo.
- Estabilidad de foco/visibilidad/PKCE probada en local; smoke público anónimo conserva pantalla en foco. No certificación de todos los navegadores/dispositivos. Android aplazado.
- Supabase conserva las 36 migraciones, RLS, funciones, Edge, datos y buckets. Worker, DNS, infraestructura y planes gratuitos intactos. Solo se autorizó presentación del correo y frontend.
- Evidencias históricas 026/027, k6 local (1.000 VU lectura/100 VU mixtos), EQ05 local de una hora y límites académicos permanecen. No nuevas mejoras LCP/CLS ni 2.000 VU acreditados.
- Sin informe final. No ejecutar scripts históricos de limpieza.

El SHA académico es independiente del producto; ambos main se verifican tras el push.
[Índice Sprint 3](https://github.com/ErwinB23/barbexa/blob/main/docs/entrega/sprint3/INDICE.md).
