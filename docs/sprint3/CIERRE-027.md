# 027 — Publicación responsive, UX e imágenes Web

01/12/2026, America/Lima. **Especificación 027 cerrada en su alcance Web**, tras
aceptación visual/funcional local expresa del responsable y publicación verificada.
No se especificaron navegadores/dispositivos/métricas en la aceptación humana.

## Versión y publicación real

| Verificación | Resultado |
| --- | --- |
| Producto main | [`b85c82d867a8db1f8c8d1feca5180fcc136c220c`](https://github.com/ErwinB23/barbexa/commit/b85c82d867a8db1f8c8d1feca5180fcc136c220c) |
| CI/build/CD | [46582546190](https://github.com/ErwinB23/barbexa/actions/runs/46582546190), tres trabajos satisfactorios para ese mismo SHA |
| Versión pública | [BARBEXA](https://barbexastyle.online), build-info.json coincide con el SHA |
| Transporte | HTTPS validado normalmente; dominio canónico y redirecciones conservados |
| Navegación pública | Portada/acceso a 320, 390, 768 y 1440 px; controles visibles, sin overflow detectado; recarga directa y /technical → / |
| SPA | Siete rutas HTTP 200 con meta del SHA; callback sin credenciales no completa un OAuth |
| Imágenes | Cuatro WebP HTTP 200, MIME correcto y SHA256 idénticos al candidato |
| Caché | HTML no-cache, Auth no-store, JS versionado immutable; HIT observado y 304 observado |
| Analytics/RUM | Inyección HTML presente y 2 respuestas de red del beacon; no nueva comparación de métricas |
| Datos | Contexto anónimo nuevo; sin usuarios ni registros de negocio generados |

[CI/CD sanitizada](evidencias-027/ci-cd.json) · [HTTP/hash/caché](evidencias-027/public-http.json) · [Navegador público](evidencias-027/public-browser.json).

## Implementación y evidencia conservada

Menú móvil y contexto accesibles, pestañas/iconos, calendario, cabecera de barbería
y galería ajustados. Diagnóstico técnico retirado de la Web productiva; ausencia
de su texto verificada en 32 bundles públicos con hashes comprobados.
Sin cambios de reglas de negocio, API, Auth/RLS o infraestructura backend.

Se conservan **87 pruebas focalizadas aprobadas y 594 combinaciones de vista/anchura**
locales: 320, 360, 390, 430, 768, 1024, 1280, 1440 y 1920 px, sin overflow detectado
en los estados inspeccionados. No equivalen a 594 páginas distintas ni certificación
de todos los estados/navegadores. CI ejecutó sus controles normales; no se repitió
la campaña visual local ni k6.

Cuatro recursos: 3.007.359 → 661.298 bytes (**78,01 % menos en conjunto**), originales
y dimensiones conservados. No es el ahorro de una página completa ni una mejora
LCP demostrada. Fotografías privadas/QR y procesamiento Storage no se modificaron.

[SDD y aceptación](https://github.com/ErwinB23/barbexa/tree/main/specs/027-responsive-ux-rendimiento-web) · [Resultados locales](https://github.com/ErwinB23/barbexa/blob/main/specs/027-responsive-ux-rendimiento-web/resultados.md) · [JSON agregado](https://github.com/ErwinB23/barbexa/blob/main/specs/027-responsive-ux-rendimiento-web/resultados.json).

## Capturas públicas del cierre

Contexto anónimo automatizado, distinto de la aceptación humana; sin datos personales.

[Portada a 320 px](evidencias-027/portada-320.png) · [Acceso a 1440 px](evidencias-027/acceso-1440.png).

## Límites y preservación

- CLS histórico de favoritos 0,131 (una observación): no reproducido ni declarado resuelto.
- Muestras LCP/CLS del export con perfil local: descartadas; las guardas productivas rechazan ese perfil. No se debilitaron ni se extrapoló a RUM.
- Beacon/RUM compatible y observado; no se inventan mejoras, percentiles o periodos nuevos. Las propias visitas técnicas pueden aparecer en Analytics.
- Navegación autenticada y permisos reutilizan evidencia local/aceptación; la comprobación pública no inicia sesión ni crea fixtures. No Android.
- 36 migraciones, datos reales, Supabase, Worker/secretos, DNS y configuración Cloudflare intactos. Se utilizó el CD existente, sin nuevos tokens ni servicios de pago.
- Históricos 026, Sprint 2/3 y originales locales conservados. 1.000 VU lectura/100 VU mixtos son laboratorio; 2.000 VU pendientes. EQ-05 es una hora local, no disponibilidad mensual/publicada.
- Sin informe final; se elaborará posteriormente según el modelo académico del responsable.

Los intentos iniciales de comprobación se conservaron localmente: Node necesitó
usar las CA de confianza de Windows y un selector debía limitarse a la portada
visible, porque Expo retiene pantallas ocultas. Se ajustaron las herramientas,
sin desactivar TLS ni modificar el candidato. Los doce checks públicos ya
completados se reutilizaron al terminar la verificación de redirección.

El SHA de este documento pertenece al repositorio académico y es independiente del
producto. Ambos main se verifican después del push; el documento no intenta incluir
su propio hash. [Índice de Sprint 3](https://github.com/ErwinB23/barbexa/blob/main/docs/entrega/sprint3/INDICE.md).
