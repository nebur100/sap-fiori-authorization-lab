# Rol de negocio Fiori con mínimo privilegio en SAP S/4HANA

> **English summary:** Hands-on SAP security lab: design, build, test and transport of a least-privilege Fiori business role for a Finance user in SAP S/4HANA 2023 FPS02 (Fiori catalog, PFCG, SU24, organizational levels, S_SERVICE, STAUTHTRACE, transport).

Laboratorio práctico de seguridad SAP: diseño, construcción, prueba y transporte de un rol de negocio para un usuario de Finanzas en **SAP S/4HANA 2023 FPS02**, aplicando el principio de **mínimo privilegio**.

> Realizado en un sistema de formación de SAP (diciembre de 2026) como preparación de la certificación **SAP Certified – Security Administrator**.

**Herramientas utilizadas:** Fiori Launchpad Designer · PRGN_CREATE_FIORI_FRONTENDROLE · PFCG · SU24 · SU01 · Manage Launchpad Pages / Spaces · STAUTHTRACE · SM30 · Transport Organizer

---

## El caso

Un nuevo usuario de Finanzas necesita gestionar pedidos de compra desde el Fiori Launchpad, **con acceso solo a lo imprescindible**:

- Ver y gestionar pedidos de compra (app *Manage Purchase Orders* y su ficha).
- Acceso restringido por sociedad, centro, área de controlling y organización de ventas.
- Consultar **una única tabla** (T003) en SE16, sin acceso al resto de tablas.
- Una pestaña propia en el Launchpad (*Finance Space*).
- El rol debe poder transportarse a Calidad **sin arrastrar asignaciones de usuarios**.

## Arquitectura de la solución

```
Catálogo Fiori (Z_C_SEC_BC_FINANCE_36)          ← qué apps existen
   │  1 tile + 2 target mappings (referencias)
   ▼
Rol de negocio (Z:SIN_C_SEC_BR_FINANCE_36)      ← qué puede hacer el usuario
   ├─ Menú: catálogo + SE16 + Space + servicios Gateway
   ├─ Autorizaciones: niveles organizativos + objetos MM + S_TABU_NAM + S_SERVICE
   └─ Perfil generado
   ▼
Space (Z_SP_FINANCE_36) → Page (Z_PG_FINANCE_36) ← cómo lo ve el usuario
   ▼
Usuario de prueba C-SEC-36 → validación con STAUTHTRACE
   ▼
Orden de transporte (S4D → S4Q)
```

---

## 1. Catálogo Fiori con referencias

Identifiqué en la **SAP Fiori Apps Reference Library** la versión correcta de la app para la release del sistema (S4CORE 108 SP02 → 2023 FPS02) y su catálogo técnico (`SAP_TC_PRC_COMMON`).

En el Launchpad Designer **específico de mandante** (`/UI2/FLPD_CUST`) creé un catálogo propio con **referencias** (no copias) al tile y a los dos target mappings necesarios: `PurchaseOrder-manage` y `PurchaseOrder-displayFactSheet`.

![Catálogo con 1 tile y 2 target mappings](capturas/01-catalogo-fiori.jpg)

**Por qué:** un tile sin su target mapping no abre nada; y usar referencias hace que el catálogo se actualice con los cambios de SAP.

## 2. Generación del rol a partir del catálogo

Con el programa estándar `PRGN_CREATE_FIORI_FRONTENDROLE` generé el rol de front-end a partir del catálogo, renombrándolo según la convención (BC = Business Catalog, BR = Business Role).

![Generación del rol](capturas/02-generacion-rol.jpg)

## 3. Autorizaciones en PFCG

**Niveles organizativos:** sociedades y centros `1*` (incluye los futuros), área de controlling `0001` y organización de ventas `1010`.

![Niveles organizativos](capturas/03-niveles-organizativos.jpg)

**Ajuste fino de objetos de Compras e Inventario:**

| Objeto | Cambio | Motivo |
|---|---|---|
| `M_BANF_BSA` | + ACTVT 08 | Ver documentos de modificación de solicitudes de pedido |
| `M_BEST_BSA` | + ACTVT 04, − ACTVT 06 | Imprimir/editar mensajes, pero **no borrar** pedidos |
| `M_MSEG_BWA` | ACTVT 03, BWART 561–562 | Solo visualizar, y solo esos tipos de movimiento |

![M_BEST_BSA: 04 sí, 06 no](capturas/04-m_best_bsa-actividades.jpg)

![M_MSEG_BWA limitado a 561-562](capturas/05-m_mseg_bwa-561-562.jpg)

Resultado: 0 campos abiertos, copias inactivas eliminadas y perfil generado.

![Perfil generado](capturas/06-perfil-generado.jpg)

## 4. SE16 limitada a una sola tabla

Revisé en **SU24** los valores propuestos de SE16 y apliqué la buena práctica:

- `S_TABU_NAM` con `TABLE = T003` y `ACTVT = 03` → acceso a **una tabla concreta**.
- `S_TABU_DIS` **desactivada** → sin acceso por grupos de autorización (que abrirían muchas tablas).

![S_TABU_DIS desactivada y S_TABU_NAM = T003](capturas/07-se16-solo-t003.jpg)

**Lección aprendida:** usar "asignar autorización completa" sobre `S_TABU_DIS` habría dado `*`, es decir, acceso a **todas** las tablas. Desactivar no es lo mismo que dejar vacío.

## 5. Space y Page en el Launchpad

Creé la Page `Z_PG_FINANCE_36` con una sección *Quick Access*, la incluí en el Space `Z_SP_FINANCE_36` y añadí el Space al menú del rol.

![Page con sección Quick Access](capturas/08-page-quick-access.jpg)

![Space con su Page](capturas/09-space.jpg)

![Space en el menú del rol](capturas/10-space-en-menu-rol.jpg)

## 6. Prueba con usuario real y análisis de traza

Creé el usuario de prueba `C-SEC-36` con el rol asignado. El primer acceso **falló**: las Pages se quedaban cargando y no aparecía la pestaña de Finanzas.

![Primer intento: las Pages no cargan](capturas/11-usuario-sin-permisos.jpg)

Con **STAUTHTRACE** identifiqué las comprobaciones denegadas de `S_SERVICE` (servicios OData del Launchpad):

![Traza con comprobaciones denegadas](capturas/12-traza-errores.jpg)

Fui añadiendo al rol, en ciclos de *probar → traza → corregir → generar*, los servicios que el Launchpad necesita. Cada servicio requiere **dos entradas**: el grupo de servicio (IWSG) y el servicio backend (IWSV).

| IWSG (grupo de servicio) | IWSV (servicio backend) | Función |
|---|---|---|
| `ZINTEROP_0001` | `/UI2/INTEROP 0001` | Carga de Spaces y Pages |
| `ZPAGE_BUILDER_PERS_0001` | `/UI2/PAGE_BUILDER_PERS 0001` | Personalización de páginas |
| `/UI2/FDM_PAGE_RUNTIME_SRV_0001` | `/UI2/FDM_PAGE_RUNTIME_SRV 0001` | Renderizado de Pages |

![Servicios Gateway en el menú del rol](capturas/13-servicios-gateway-en-menu.jpg)

![S_SERVICE con los hash de los servicios](capturas/14-s_service.jpg)

**Resultado:** el usuario ve su pestaña *Finance Space 36* y abre la app, y la traza final muestra todas las comprobaciones de `S_SERVICE` en verde.

![Launchpad funcionando](capturas/15-launchpad-funcionando.jpg)

![Traza final sin errores](capturas/16-traza-final-ok.jpg)

## 7. Transporte

Verifiqué en la tabla `PRGN_CUST` (con SM30 en modo visualización) que `USER_REL_IMPORT = NO`, para que las asignaciones de usuarios de Desarrollo no lleguen a otros sistemas. Después incluí el rol y su perfil en una orden de transporte.

![PRGN_CUST](capturas/17-prgn_cust.jpg)

![Rol en la orden de transporte](capturas/18-transporte.jpg)

---

## Lo que aprendí

- **Mínimo privilegio en la práctica:** empezar por lo que propone SAP (SU24) y recortar, en vez de dar `*` y quitar.
- **Desactivar ≠ dejar vacío:** una autorización desactivada no concede nada; una con `*` lo concede todo.
- **Fiori necesita dos capas de permisos:** las de la app (objetos de negocio) y las de los servicios OData (`S_SERVICE`, IWSG + IWSV).
- **La traza manda:** no adivinar permisos; reproducir el fallo, leer STAUTHTRACE y añadir solo lo que falta.
- **Cuidado con los merges de PFCG:** tras cada cambio de menú hay que revisar que las autorizaciones ajustadas a mano (como `S_TABU_NAM`) siguen activas.
- **Transportar roles, no usuarios:** cada entorno gestiona sus propias asignaciones.

## Problemas y cómo resolverlos

| Problema | Causa | Solución |
|---|---|---|
| `TADIR service R3TR IWSG /UI2/INTEROP does not exist` | Tipo de objeto equivocado | `/UI2/INTEROP` es IWSV; cambiar el tipo y elegirlo con F4 |
| El Space desaparecía del rol | No se guardó tras añadirlo al menú | Guardar inmediatamente después de cada cambio de menú |
| "Invalid Name" al generar el rol | Nombre escrito en la columna del menú | El nombre del rol va solo en la columna *Role* |
| El usuario no veía los cambios | Sesión del navegador antigua | Cerrar el navegador por completo antes de volver a probar |

---

*Todo el trabajo se realizó en un sistema de formación de SAP. Los nombres de objetos siguen la convención del entorno de formación.*
