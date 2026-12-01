# Sprint 3 — publicación y cierre técnico

[BARBEXA Web](https://barbexastyle.online) está reabierta después de la limpieza
autorizada de las seis cuentas de prueba y sus datos. Se verificaron cero usuarios,
barberías, reservas, pagos, referencias y archivos al corte; 36 migraciones,
estructura, dos buckets privados y controles originales conservados. Las altas
legítimas posteriores deben preservarse. No se repite la limpieza.

M01–M16 aceptados por declaración del responsable el 30/11/2026. No se especificaron
navegadores, resoluciones ni métricas. Observaciones responsive/UX aplazadas.

- [Commit documental del cierre 474d648](https://github.com/ErwinB23/barbexa/commit/474d648da4caf57a2358736473d2658a64580929).
- [CI/CD del cierre](https://github.com/ErwinB23/barbexa/actions/runs/46572529154).
- [CI/build/CD de la versión funcional d4f9a48](https://github.com/ErwinB23/barbexa/actions/runs/46525077941).
- [Índice Sprint 3](https://github.com/ErwinB23/barbexa/blob/main/docs/entrega/sprint3/INDICE.md).
- [Limpieza, integridad y reapertura](https://github.com/ErwinB23/barbexa/blob/main/docs/entrega/sprint3/CIERRE-P010.md).
- [C4 y arquitectura de despliegue](https://github.com/ErwinB23/barbexa/blob/main/docs/arquitectura/DESPLIEGUE-WEB.md).
- [Evidencias sanitizadas](https://github.com/ErwinB23/barbexa/blob/main/docs/evaluacion/evidencias/026-produccion-web/README.md).

Publicación documental autorizada: primero el producto, después este repositorio.
CI/CD de main y build-info.json identifican el SHA final publicado. Se conserva byte a byte el README previo a Sprint 3, incluido Sprint 1;
los apartados anteriores son evidencia histórica, no inventario productivo actual.

Cliente Expo/React Web, Supabase Auth/Edge/PostgreSQL/Storage privado, Pages Free
y Worker Free con cron único cinco minutos, reactivado y observado. Sin API Node
de negocio. Dos estrategias de caché: catálogo en memoria JavaScript Map con TTL
y Cloudflare CDN para assets versionados; HTML revalidable y callback Auth no-store.
Las protecciones de la zona no se atribuyen al dominio externo de Supabase.

k6 acredita 1.000 VU de lectura y mezcla 25/50/100 VU en laboratorio; no Cloud ni
2.000 VU. EQ-05: una hora local, no disponibilidad mensual ni pública. Se conservan
límites históricos EQ-02/08/09. Android y mejoras responsive/UX aplazados.

Temporales revocados: ambos HTTP 401; solo sus dos copias cifradas retiradas. Pages
CD, auditoría y demás credenciales conservadas. Responsable confirmó Dashboard y observabilidad y autorizó cierre de P010/026
y publicación documental. Sin datos personales, secretos ni respaldos en Git.

## Observabilidad y límites de cierre

[Valores y evidencias técnicas](https://github.com/ErwinB23/barbexa/blob/main/docs/entrega/sprint3/OBSERVABILIDAD.md).
Cloudflare RUM/Analytics (23 visitas/41 páginas), Workers Logs, Supabase Observability/
Logs y UptimeRobot Free están operativos según Dashboard del responsable. Son
estadísticas iniciales, no carga k6 ni cuentas registradas; no trazabilidad distribuida
completa. UptimeRobot UP/100 % inicial es una muestra breve del frontend HTTP,
no salud de todas las funciones ni disponibilidad mensual. Dos errores históricos
Worker y tasas históricas Supabase conservan causas desconocidas; no se inventan.

HTTP/3 habilitado, negociación no acreditada desde esta red. TLS 1.2 conectado,
rechazo de versiones inferiores no probado. TTL «Respect Existing Headers» sin
lectura directa, headers efectivos sí verificados. HSTS de Dashboard Off coexiste
con cabecera Pages existente. Sin cambios de configuración para cerrar casillas.
Token de auditoría ya no necesario para 026, revocable por titular; se conserva
hasta su revocación verificada. Pages CD y secretos operativos permanecen.

El informe final, mejoras responsive y oportunidades LCP/login y CLS/favoritos
quedan expresamente aplazados; no impiden el cierre de la etapa de despliegue 026.

## Actualización posterior — cierre 027

La aceptación y publicación Web de 027 sustituyen únicamente el aplazamiento
responsive/UX indicado en el registro histórico anterior. [Cierre 027](CIERRE-027.md):
producto b85c82d867a8db1f8c8d1feca5180fcc136c220c, [CI/CD 46582546190](https://github.com/ErwinB23/barbexa/actions/runs/46582546190) aprobada y versión pública verificada.
Se mantienen los límites LCP/CLS, Android aplazado y la prohibición de elaborar
todavía el informe final. Sin cambios backend, datos, configuración ni servicios.

## Actualización 028 — confirmación y conservación de datos

[Cierre 028](CIERRE-028.md): producto e84c7f4dd8f9bb5051f857c3fb4d8887768bde55, [CI/build/CD 46593490988](https://github.com/ErwinB23/barbexa/actions/runs/46593490988) aprobada. Toda limpieza posterior CANCELADA, incluida cualquier propuesta selectiva. Conservar todos los datos y enlaces existentes; sin correos a docente. Los recuentos de P010 son históricos, no estado actual. Sin informe final.
