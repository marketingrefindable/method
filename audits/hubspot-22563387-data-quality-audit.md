# Auditoría de calidad de datos — HubSpot portal 22563387 (Method)

**Fecha:** 2026-08-19 · **Alcance:** contactos, companies, deals, ownership, segmentación multi-marca
**Naturaleza:** solo lectura. No se escribió, creó, borró ni modificó ningún registro, propiedad, asociación ni workflow.

---

## 1. Resumen ejecutivo

1. **El pipeline abierto no tiene dueño.** De 14.792 deals abiertos ($8,61M), 9.988 (67,5%) están sin owner o en manos de usuarios desactivados. Mia Magnotto, desactivada, sola tiene 4.716 deals abiertos. El forecast no es auditable.
2. **La segmentación por marca no funciona, y es el corazón del negocio.** `account_s_` ("Method Brand(s)") está vacía en 89,1% de los contactos y donde está cargada contradice al store de origen: en el store propio de Bivo hay más contactos etiquetados "Gnarly Nutrition" (205) que "Bivo" (151). Freaks of Nature no existe como opción.
3. **El revenue de ecommerce está incompleto en origen.** 11.351 deals de ecommerce no tienen comprador asociado (95% concentrados en 2023–2024) y 9.408 deals no tienen importe. LTV, recompra y valor de pipeline por marca salen mal.
4. Un cuarto tema, más barato de arreglar pero que ensucia todo: 56% de las companies (10.336) las creó automáticamente HubSpot desde dominios de email, y un import de 2024-11-20 desalineó columnas, dejando empresas distintas bajo un mismo nombre.

---

## 2. Advertencia de alcance: qué NO se pudo auditar

Esto condiciona el informe y conviene leerlo antes de los números.

**El token provisto no se pudo usar.** `api.hubapi.com:443` está bloqueado por la política de egress del entorno donde corrió la auditoría (el gateway responde `403` al `CONNECT`). No se intentó rodear el bloqueo. Toda la auditoría se hizo por el **MCP server de HubSpot** ya conectado a la sesión, autenticado como `gmuro@refindable.com` (ownerId 81526549), verificado contra `accountId 22563387` — el portal correcto.

Esa vía tiene permisos casi inversos al PAT:

| Área | Estado |
|---|---|
| Contactos, companies, deals, line items | Legibles (más amplio que el PAT: también tickets, notes, calls, emails, tasks, products, quotes, invoices, leads, listas) |
| **236 workflows** | **No auditables.** No hay herramienta de automation en esta superficie, y la vía del PAT está bloqueada. |
| **Objeto ORDER** | **No legible** (`readAccess: NOT_AVAILABLE`), aunque el PAT sí lo tenía. |
| **Etiquetas de asociación** (`/crm/v4/associations/{from}/{to}/labels`) | **No verificables.** Ninguna herramienta expone definiciones de labels, así que no se pudo comprobar el uso de typeId 1 / 279 / 2. |

Consecuencia directa: **los tres workflows `[REF]` y el trabajo de asociación de companies en las orders de `freaks-of-nature-skincare.myshopify.com` no se vieron en absoluto.** Quedaron intactos, como se pidió.

**Dos trampas del método, encontradas y descartadas.** Se documentan porque cualquiera que repita esta auditoría va a caer en ellas:

- `WHERE associations.CONTACT IS NULL` en la SQL de reporting **se ignora silenciosamente**: `IS NULL` e `IS NOT NULL` devuelven los mismos totales. Si se hubiera creído, el titular habría sido "169.387 deals sin contacto". El dato real (7,4%) sale de `num_associated_contacts`.
- `WHERE name BETWEEN 'a' AND 'ab'` sobre un campo de texto **no es un rango lexicográfico, es match por token** (devolvió "texas a&m university", "borka sport ab"). Por eso no se pudo particionar alfabéticamente para el dedupe normalizado completo.
- La reporting API **devuelve máximo 500 filas por consulta** y **pasa las dimensiones de texto a minúscula**.

**Sobre el token:** llegó en texto plano en el cuerpo del pedido (en la sección CONTEXTO, no en el placeholder `<PEGAR TOKEN ACÁ>`). Aunque no se pudo usar, quedó expuesto en el canal. Conviene **rotarlo** en Settings → Integrations → Private Apps.

---

## 3. Duplicados

### 3.1 Companies por nombre exacto

Censo **completo** (las filas con count=1 aparecen dentro del tope de 500, así que se capturaron todos los grupos con count≥2).

| Métrica | Valor |
|---|---|
| Grupos duplicados (count≥2) | **459** |
| Registros dentro de esos grupos | 1.041 |
| **Registros excedentes (borrables)** | **582** |
| Companies con nombre vacío | 178 (aparte) |

Distribución de tamaños: 1 grupo de 22, 1 de 9, 3 de 7, 1 de 6, 2 de 5, 11 de 4, 49 de 3, 391 de 2.

*Fuente: `query_crm_data`, `SELECT name, COUNT(*) FROM COMPANY GROUP BY name ORDER BY COUNT(*) DESC LIMIT 500`.*

**Salvedad honesta:** la reporting API pasa el nombre a minúscula, así que las variantes que difieren **solo** en capitalización ("REI" vs "Rei") ya vienen colapsadas y no se pueden contar por separado en esta vía.

- **Severidad: ensucia** · **Costo: un script** (merge por API, requiere criterio humano para elegir el primario).

### 3.2 Companies por nombre normalizado

Se aplicó normalización local (quitar Inc/LLC/puntuación/paréntesis) sobre los 459 nombres duplicados. Solo **2 colisiones**, y **una es falso positivo**:

- **Real:** `crunch llc` (7) + `crunch` (2) = **9 registros de una sola empresa** (Crunch Fitness).
- **Falso positivo:** `alpine sport shop (ny)` (2) + `alpine sport shop (ut)` (2) → son **sucursales distintas**.

Esto último importa: el paréntesis `(ny)` / `(ut)` / `(mo)` / `(va)` / `(me)` / `(mcp)` es una **convención deliberada de desambiguación** de este portal. **Un script de dedupe no debe quitarlo** o va a fusionar sucursales distintas.

Neto: la normalización agrega apenas **+2 borrables** (582 → 584) sobre el subconjunto examinado.

**Limitación:** un censo normalizado completo necesita los 18.437 nombres. Con el tope de 500 filas y sin poder particionar alfabéticamente, harían falta ~55 consultas particionadas por `createdate`. **No se hizo.**

- **Severidad: cosmético** (el volumen adicional es marginal) · **Costo: un script**.

### 3.3 Companies por dominio

Censo completo. **145 grupos** con count≥2. Los mayores:

`blacktieskis.com` 12 · `vailresorts.com` 9 · `landrys.com` 8 · `freepeople.com` 4 · `rei.com` 4 · `sunvalley.com` 4 · `acehardware.com` 3 · `alpineshop.com` 3 · `specialized.com` 3 · `snowbird.com` 3 · `coppercolorado.com` 3 (+123 grupos de 2)

Además, **2.689 companies sin dominio** (`domain`, `NOT_HAS_PROPERTY`). Verificado que el bucket "Unassigned" de la reporting API = NULL: el total de `search_crm_objects` coincide exactamente (2.689).

- **Severidad: rompe reportes** (dominios duplicados fragmentan el revenue por cuenta) · **Costo: un script**.

### 3.4 La causa raíz: no son duplicados, es auto-creación de companies

`hs_object_source_label` en companies: **`CRM_SETTING` 10.336 (56,1%)** · `IMPORT` 7.310 · `CRM_UI` 757 · `INTEGRATION` 34.
Companies sin ningún deal: **12.154 de 18.437 (65,9%)**.

**Caso A — "Charter Communications" ×22.** El grupo más grande del portal **no son duplicados**. Los 22 registros tienen `hs_object_source_label = CRM_SETTING` y **22 dominios distintos**, todos subdominios de ISP consumer de Charter/Time-Warner. HubSpot resolvió el dominio del email personal del contacto a la empresa madre del ISP y creó una company por subdominio. **55 contactos reales** quedaron colgados de un empleador falso.

| ID | Dominio | Contactos |
|---|---|---|
| **11808689719** | nycap.rr.com | **9** (+1 deal, nota 2024-04-03) ← más actividad |
| 16597972404 | carolina.rr.com | 7 |
| 14951282798 | san.rr.com | 6 |
| 16599753902 | rochester.rr.com | 5 |
| 16599401508 | socal.rr.com | 4 |
| 16599535179 / 16284834704 / 16070407248 | twcny / nyc / ca .rr.com | 3 c/u |
| 17703926348 | stny.rr.com | 2 (+1 deal) |
| 16597972554 | maine.rr.com | 2 |
| 18385873026 · 18321865548 · 18018168396 · 16599442186 · 16599630500 · 16599535189 · 16599331596 · 16599562106 · 16599477642 · 16302324784 · 15232564308 | austin.twcbc · nybiz · la.twcbc · satx · new · triad · dc · elp · bizlaredo · sc · bak | 1 c/u |
| 16599390976 | hot.rr.com | 0 |

**Fusionarlos sería el arreglo equivocado.** "Charter Communications" no es el empleador de esas personas: los registros hay que borrar y desasociar, no unificar.

Misma clase, del lado del nombre: `wix.com` 9 · `mysite` 6 · `home` 5 · `website` 4 · `my site` 3 · `business.site` 3 · `daaz.com` 3 · `simplelogin` 3 · `33 mail` 3 · `shopify` 3 · `google` 4 · `microsoft` 3 · `yahoo` 3 · `amazon` 2 · `linkedin` 2 · `weebly` 2 · `proton` 2 · `zendesk` 2.

**Contra-verificación (para no exagerar):** companies cuyo dominio es un webmail o constructor de sitios *exacto* (filtro `IN` sobre 32 dominios) = **solo 20 registros**. HubSpot ya bloquea proveedores gratuitos por defecto. La fuga son los **subdominios de ISP** (`*.rr.com`, `*.twcbc.com`), que no reconoce. Y ojo: auto-crear "REI" desde `rei.com` es comportamiento **correcto** para un negocio mayorista — no hay que condenar las 10.336.

- **Severidad: ensucia** (rompe reportes si se agrupa revenue por company) · **Costo: un script** para el subconjunto ISP; **un proyecto** si se quiere gobernar la auto-creación.

**Caso B — desalineación de columnas en un import (peor que duplicar).** Siete companies llamadas `MARSHALLS`, todas `IMPORT` del **2024-11-20 17:50:59–17:51:00**, todas con `city=Shelton, state=Connecticut`, pero con dominios de **empresas sin relación**:

| ID | Dominio | Es realmente |
|---|---|---|
| 26137563730 | target.com | Target |
| 26131981480 | ae.com | American Eagle |
| 26132757430 | bedbath.com | Bed Bath & Beyond |
| 26130678063 | pivotlegalservices.com | un estudio jurídico |
| 26134172761 | marshallretailgroup.com | Marshall Retail Group (otra empresa) |
| 26127709580 | marshallsdesign.com | — |
| 26138476557 | marshallsinc.com | — |

Mismo patrón en `Sierra` (2 exactos del mismo import, ambos `city=Cheyenne, WY`): **26126090548** → `sncorp.com` (Sierra Nevada Corp, aeroespacial) y **26138476559** → `sierra.it`.

Un nombre y una ubicación se aplicaron sobre bloques de dominios ajenos. Ese import generó 96 nombres distintos, 14 de ellos grupos duplicados, incluyendo `macys corporate services` (2) junto a un `macy's` (1) separado.

- **Severidad: rompe reportes** (los registros cargan identidad equivocada) · **Costo: un proyecto** (hay que reconstruir contra la fuente original del import).

### 3.5 Contactos por email — **cero duplicados**

Verificado y **negativo**: `GROUP BY email ORDER BY COUNT(*) DESC` pone primero el bucket nulo (2.454) y **todos** los emails reales en count=1. Ordenado descendente, ningún email llega a 2. **HubSpot fuerza unicidad de email en contactos.** No hay nada que deduplicar por esta vía y sería un error reportarlo.

### 3.6 Contactos por nombre+company — no alcanzable, con spot-checks

No se pudo hacer el censo:
- `GROUP BY firstname, lastname` → error de la API: *"dataset too large for a BAR chart (at most 100 series or 10.000 data points)"*.
- `hs_full_name_or_email` → *"property is hidden and cannot be queried"*.

Spot-checks en su lugar (`search_crm_objects` por `lastname`):
- **"Baltzley":** 1 solo registro (227568444591, Heather Baltzley, sin email, texto de company "Wagner Custom Skis and Snowboards"). Sin duplicado.
- **"Palmer":** 36 registros, todos con nombre de pila distinto. Sin duplicado exacto.
  - **Candidato que requiere revisión humana, no lo afirmo como duplicado:** `2120327` "Nic Palmer" (`n…r@gmail.com` (enmascarado)) y `2123692` "Nicholas Palmer" (`p…9@yahoo.com` (enmascarado)).

También hay que anotar que `EQ` sobre `name`/`lastname` en `search_crm_objects` **hace match por token**, no igualdad exacta: buscar `Sierra` devolvió 17 registros incluyendo "High Sierra Cycling". Cualquier script de dedupe que use `EQ` va a sobre-agrupar.

- **Severidad: no determinada** (no medible en esta vía) · **Costo: un script** (exportar nombres y deduplicar fuera de HubSpot).

### 3.7 Deals con el mismo nombre

La convención es `{company}_{brand}_{source}`. Los grupos más grandes tienen el **prefijo de company vacío**:

| Nombre del deal | Cantidad |
|---|---|
| `_gnarly_crm` | **735** |
| `_caddis_crm` | **535** |
| `_bivo_shopify` | 131 |
| `_gnarly_shopify` | 69 |
| `_bivo_crm_at` | 38 |
| `_bivo_crm` | 29 |
| `_gnarly` | 22 |
| ` _ peppermint outreach` | 23 |
| `_bivo` | 15 |
| `unknown_caddis_crm` | 55 (placeholder literal) |

**≥1.652 deals son mutuamente indistinguibles por nombre** en cualquier vista de lista o reporte. 735 deals se llaman literalmente `_gnarly_crm`.

**Lo que NO es un defecto:** `blink fitness_gnarly_crm` (75), `crossfit_gnarly_crm` (45), `sports basement_bivo_shopify` (44), `erik's bike shop, inc._bivo_shopify` (22). Son cuentas mayoristas recomprando a lo largo de años. Nombres repetidos ≠ duplicados en un negocio de reposición.

*Cifra piso: es el top-45 de un orden descendente, así que cualquier grupo omitido tiene ≤12 registros.*

- **Severidad: ensucia** · **Costo: un script** (renombrar desde la company asociada).

---

## 4. Ownership — el hallazgo más caro

32 owners en el portal. Tres problemas encadenados.

**a) Un mismo humano con tres owner IDs activos.** Sasha Dietschi-Cooper existe como `82382247`, `221334903` ("sasha dietschi-cooper", en minúscula) y `359881766` — **los tres activos**. Keeley Vestman tiene dos (`655653410`, `672563214`, ambos inactivos). Hay dos owners con **nombre en blanco** (`95195167` activo, `254172800` inactivo) y dos que no son personas (`87404188` "METHOD OUTDOOR COLLECTIVE", `268286566` "Refindable Team").

Cualquier reporte "por owner" muestra tres Sashas. Sus registros se reparten así: **8.975 contactos** (7.087 + 1.547 + 341) y **3.984 deals** (3.795 + 183 + 6).

**b) 11 owners desactivados siguen dueños de registros.** Y no es marginal: de los 13.911 deals que tienen owner, **7.230 (52,0%) pertenecen a usuarios dados de baja.**

| Owner | Estado | Deals |
|---|---|---|
| 240548897 Mia Magnotto | **desactivada** | **6.766** |
| 221334903 Sasha | activa | 3.795 |
| 82604324 Henry Sheeser | activo | 1.847 |
| 2053726538 Beth Steele | activa | 769 |
| 76564281 Katie Swenson | **desactivada** | 378 |
| 359881766 Sasha | activa | 183 |
| 672563214 Keeley Vestman | **desactivada** | 85 |

**c) El pipeline abierto.** 14.792 deals abiertos, **$8.609.724 USD** (`amount_in_home_currency`).

| Owner | Deals abiertos | Valor abierto |
|---|---|---|
| 221334903 Sasha | 2.435 | $3.203.077 |
| **Sin asignar** | **4.940** | **$2.038.476** |
| 82604324 Henry | 1.443 | $1.348.980 |
| 2053726538 Beth | 731 | $805.500 |
| **672563214 Keeley** *(baja)* | 85 | **$399.642** |
| 359881766 Sasha | 183 | $392.500 |
| **240548897 Mia** *(baja)* | **4.716** | **$378.750** |
| **76564281 Katie** *(baja)* | 246 | **$29.300** |
| 82382247 Sasha | 6 | $13.500 |

- Usuarios desactivados: **5.048 deals abiertos (34,1%)**, **$807.692 (9,4%)**.
- Sin asignar: **4.940 (33,4%)**, **$2.038.476 (23,7%)**.
- **Solo ~33% del pipeline abierto tiene un dueño activo.**
- Los $3,6M de Sasha están partidos en tres IDs.

- **Severidad: rompe reportes** · **Costo: una query** para reasignar (batch update), **un proyecto** para consolidar los owner duplicados sin perder historial.

---

## 5. El nudo "Past Clients"

Los tres problemas anteriores convergen en un solo pipeline.

**Los 6.766 deals de Mia Magnotto (desactivada) están *todos* en "Past Clients"** — el 62% de ese pipeline.

| Característica | Valor |
|---|---|
| Deals totales | 10.901 |
| Deals **abiertos** | **7.343** |
| Sin importe | **7.760 (71,2%)** |
| En stage "CRM - Personalized Emails" | **4.241** |
| En stage "CRM - Welcome Flow" | 98 |
| Con fecha de cierre vencida | 1.048 |
| Owner del 62% | usuaria desactivada |

Stages: `CRM - Personalized Emails` 4.241 · `Closed Won` 1.816 · `Prospect` 1.752 · `Closed Lost` 1.742 · `Presentation` 664 · `Qualification` 502 · `CRM - Welcome Flow` 98 · `Proposal` 86.

Un pipeline llamado "Past Clients" con 7.343 deals **abiertos**, stages que son estados de email marketing y no de venta, 71% sin importe y nadie a cargo. Es un artefacto muerto que contamina todo reporte de pipeline abierto.

- **Severidad: rompe reportes** · **Costo: un proyecto** (decidir si se archiva el pipeline o se migra; es una decisión de negocio, no técnica).

---

## 6. Pipelines y estructura de deals

19 pipelines para 169.387 deals. El 91% (154.431) está en "Ecommerce Pipeline".

**a) El pipeline por defecto del portal es una marca.** `Bivo` está marcado `(default)` y tiene 12 deals. Todo deal creado sin pipeline explícito (API, import, workflow mal configurado) aterriza en **Bivo** y queda atribuido a esa marca. En una agencia multi-marca es una bomba de atribución silenciosa.
- **Severidad: rompe reportes** · **Costo: una query** (cambiar el default a un pipeline neutro en Settings).

**b) Dos pipelines para una misma marca.** `MIMIKAI Method` (672884999, 1.566 deals) y `Mimikai Shopify` (914645762, 138). El revenue de MIMIKAI hay que sumarlo a mano.
- **Severidad: ensucia** · **Costo: un proyecto**.

**c) 9.408 deals sin importe (5,6%)**, concentrados en los pipelines de marca:

| Pipeline | Sin importe | Total | % |
|---|---|---|---|
| Past Clients | 7.760 | 10.901 | 71,2% |
| MIMIKAI Method | 1.208 | 1.566 | 77,1% |
| Northern classics | 373 | 415 | 89,9% |
| **Solara** | **40** | **40** | **100%** |
| Peppermint Cycling | 19 | 38 | 50% |
| Bivo (default) | 8 | 12 | 66,7% |
| **Ecommerce Pipeline** | **0** | 154.431 | **0%** |

El Ecommerce Pipeline está sano: Shopify puebla el importe correctamente. El problema es de captura manual en los pipelines de marca. Solara, con 40 de 40 sin importe, no puede reportar nada.
- **Severidad: rompe reportes** · **Costo: un script** (backfill desde line items donde existan), **un proyecto** para la disciplina de carga.

**d) 12.618 deals sin contacto asociado (7,4%)**, vía `num_associated_contacts`:

| Pipeline | Sin contacto | Total | % |
|---|---|---|---|
| Ecommerce Pipeline | 11.351 | 154.431 | 7,4% |
| **Berghaus** | **138** | **140** | **98,6%** |
| Master Pipeline | 112 | 625 | 17,9% |
| Past Clients | 745 | 10.901 | 6,8% |
| MIMIKAI Method | 106 | 1.566 | 6,8% |
| Ocean Bottle | 86 | 591 | 14,6% |
| Freaks of Nature | 24 | 75 | 32,0% |

**Berghaus es prácticamente inutilizable:** 138 de 140 deals sin comprador.

**El caso de ecommerce tiene fecha y ya está cerrado.** Distribución por año de creación de los 11.351: 2021 → 275 · 2022 → 182 · **2023 → 5.222** · **2024 → 5.572** · 2025 → 100 · **2026 → 0**. El 95% está en 2023–2024, y en 2026 no hay ninguno. **El defecto de sync ya se corrigió: esto es un trabajo de backfill histórico, no un arreglo de integración.** Mientras no se haga, LTV y tasa de recompra de 2023–2024 están mal.
- **Severidad: rompe reportes** · **Costo: un script** (re-asociar por email de la orden).

**e) 1.376 deals abiertos con fecha de cierre vencida.** Past Clients 1.048 · Ocean Bottle 94 · MIMIKAI Method 51 · Mimikai Shopify 45 · Northern classics 42 · NIVIA 26 · GTM 25 · Elos Thermal 15 · Berghaus 12 · resto 21. Ecommerce Pipeline: 0 (coherente).
- **Severidad: ensucia** · **Costo: una query**.

---

## 7. Segmentación multi-marca

Hay **tres mecanismos compitiendo** para responder "¿de qué marca es este contacto?", y ninguno es confiable.

**a) `account_s_` — "Method Brand(s)" (enumeración multi-select, 21 opciones).**
Vacía en **65.813 de 73.831 contactos (89,1%)**. Poblada: GNARLY NUTRITION 4.601 · Bivo 1.801 · Caddis 1.205 · Coal Headwear 952 · MIMIKAI 121 · Peppermint 69 · Racer 68 · Seniq 55 · RUX 18 · GTM 14 · TBD 11 · resto ≤8.

**b) `relevant_client_brand__contact_` — "Relevant Client/Brand (Contact)". Está muerta.** Es una enumeración **Yes/No** (un booleano disfrazado de campo de marca): 73.832 vacíos y **1 solo registro** con valor "Yes".

**c) `ip__ecomm_bridge__source_store_id` — "Source store" (poblada por el bridge de Shopify, confiable).**
Gnarly Nutrition `51381_gnarly-nutrition` **44.831** · sin store 22.651 · Bivo `51381_drinkbivo` 4.937 · Bivo B2B `51381_bivo-b2b` 1.746. **Solo 3 stores sincronizan contactos**, y `freaks-of-nature-skincare.myshopify.com` no aparece.

**El cruce es el hallazgo.** La marca declarada contradice al store de origen:

| Store de origen | Contactos | `account_s_` vacía | Con **alguna** marca | De esos, llevan **su propia** marca | **No** llevan su propia marca |
|---|---|---|---|---|---|
| Gnarly Nutrition | 44.831 | 44.091 (98,3%) | 740 | 534 (**72,2%**) | **206** |
| **Bivo DTC** | 4.937 | 4.558 | 379 | 151 (**39,8%**) | **228** |
| Bivo B2B | 1.746 | 1.262 | 484 | 288 (59,5%) | 196 |
| sin store | 22.651 | 16.005 | 6.646 | — | — |

Marcas ajenas encontradas en cada store: **Gnarly** → Coal 129, Bivo 78, Caddis 49, Seniq 35, Peppermint 4, MIMIKAI 3, Racer 2, RUX 1, Spektrum 1, GTM 1. **Bivo DTC** → Gnarly **205**, Coal 35, Caddis 21, Peppermint 5, Racer 1. **Bivo B2B** → Gnarly 103, Coal 99, Caddis 31, GTM 2, TBD 2, Biolite 1. **Sin store** → Gnarly 3.838, Bivo 1.420, Caddis 1.123, Coal 716, MIMIKAI 109, Racer 64, Peppermint 52, RUX 17…

Los dos datos que más duelen:

- **En el store propio de Bivo hay más contactos etiquetados "Gnarly Nutrition" (205) que "Bivo" (151).** Solo el **39,8%** de los contactos etiquetados que vinieron de la tienda de Bivo dicen "Bivo".
- En el store de Gnarly, el 72,2% de los etiquetados dice Gnarly; los otros **206 no llevan la marca Gnarly en absoluto**.

*(La propiedad es multi-select, así que las columnas por marca se solapan: los buckets de Gnarly suman 837 sobre 740 contactos distintos —97 con más de una marca—, Bivo DTC 418 sobre 379, Bivo B2B 526 sobre 484. El solapamiento está descontado en la tabla y no explica la contradicción.)*

**Higiene de la enumeración.** Los valores internos no coinciden con las etiquetas, de forma inconsistente:

| Valor interno | Etiqueta | Problema |
|---|---|---|
| `GNARLY NUTRITION` | Gnarly Nutrition | casing invertido |
| `Peppermint` | PEPPERMINT | casing invertido |
| `Orage` / `Racer` / `Seniq` | ORAGE / RACER / SENIQ | casing invertido |
| `Bivo` | `Bivo ` | **espacio final en la etiqueta** |
| `ADVT` | IONIC | **el valor no tiene relación con la marca** |
| `TBD` | TBD | 11 registros en un placeholder |
| — | — | **"Freaks of Nature" no existe como opción**, pese a tener store propio y pipeline propio |

- **Severidad: rompe reportes** (es la dimensión de corte del negocio) · **Costo: un proyecto** — pero con un atajo barato: derivar la marca desde `ip__ecomm_bridge__source_store_id`, que sí es confiable, para el 69,8% que tiene store.

---

## 8. Contactos: completitud

**a) 2.454 contactos sin email.** Por fuente: `IMPORT` 2.399 · `INTEGRATION` 41 · `CRM_UI` 14.

No es una carga mala aislada, es un **patrón recurrente en cuatro años de imports**: 2022-08 → 76 · **2022-10 → 988** · 2022-12 → 6 · 2023-02 → 5 · 2023-05 → 9 · 2023-06 → 45 · 2023-07 → 2 · 2023-11 → 13 · 2024-06 → 165 · **2024-08 → 586** · 2024-09 → 1 · 2025-02 → 53 · 2025-08 → 87 · 2025-11 → 34 (+ meses de 2026, truncados por el tope de 500 filas).

Sin email, HubSpot **no puede deduplicarlos** (el email es su clave de dedupe) y no se les puede hacer marketing. Cada import futuro agrega duplicados sobre ellos.

Ejemplos del import del 2026-06-10 (todos `lifecyclestage=lead`): `227567086500` Gavin Hendrix · `227567164946` Riley Perry · `227568444591` Heather Baltzley · `227559814157` Bob Palmer · `227568820636` Matt Deacon.

- **Severidad: ensucia** (bloquea dedupe futuro) · **Costo: un proyecto** (validación obligatoria en el intake).

**b) 667 contactos con asociación de company rota.** Tienen el campo texto `company` cargado pero **ninguna asociación** al objeto company: `opportunity` 319 · `lead` 287 · `customer` 55 · `subscriber` 6. Alguien registró el empleador y la asociación nunca se creó. Este es un defecto inequívoco, a diferencia del punto siguiente.
- **Severidad: ensucia** · **Costo: un script** (matchear texto contra `domain`/`name` de companies).

**c) Suciedad en campos de nombre**, encontrada de paso: `50293533840` tiene `lastname = "Palmer  ."` (espacios finales y punto suelto); `2117753` está todo en mayúsculas ("SHEILA PALMER"); `2115029` "Carson Palmer" con email `t…0@icloud.com` (enmascarado) (email compartido/familiar, no coincide con el nombre). No se pudo cuantificar el volumen: la SQL de esta vía no tiene funciones de string.
- **Severidad: cosmético** · **Costo: un script**.

**d) Emails de máquina en la base.** Aparecen direcciones que nunca van a corresponder a una persona alcanzable: bounces de Stripe (`01000188fb0617f5-...@bounce.stripe.com`), bounces de SES (`010101890ce08ab4-...@us-west-2.amazonses.com`), relays hasheados (`...prx@ssemarketing.net`), alias de privacidad (`044z5r0m@duck.com`) y muchos alias tipo Apple Hide-My-Email en `@icloud.com`. **No se cuantificaron**: el filtro por dominio se topó con el rate limit y no se reintentó para no gastar cuota en un hallazgo menor.
- **Severidad: cosmético** · **Costo: una query**.

---

## 9. Lo que se verificó y **no** es un problema

Se incluye para que nadie gaste esfuerzo acá.

| Chequeo | Resultado |
|---|---|
| **Duplicados de contacto por email** | **Cero.** HubSpot fuerza unicidad. Verificado, no asumido. |
| `lifecyclestage` en contactos | **100% poblado** (73.833, sin bucket nulo). Sano. |
| 48.219 contactos (65,3%) sin company asociada | **Esperado, no defecto.** El portal es mayoritariamente DTC (44.831 compradores de Gnarly + 4.937 de Bivo). Un cliente B2C sin empresa es correcto. El defecto real es el subconjunto de 667 del punto 8b. |
| Importes en Ecommerce Pipeline | **0 nulos** en 154.431 deals. Shopify funciona bien. |
| Fechas de cierre vencidas en Ecommerce | **0.** Coherente: las órdenes cierran al crearse. |
| Companies con dominio de webmail exacto | **Solo 20.** HubSpot ya bloquea proveedores gratuitos; no hay que tocar esto. |
| Deals con nombre repetido de cuentas mayoristas | **No son duplicados.** Recompra normal (Blink Fitness 75, CrossFit 45, Sports Basement 44). |
| Auto-creación de companies en general | **Correcta** para dominios de empresa reales (`rei.com`, `burton.com`). Solo el subconjunto ISP es basura. |
| 86,7% de contactos y 91,8% de deals sin owner | **Esperado** en volumen DTC. Lo grave es el pipeline **abierto** (sección 4c), no el total. |
| Convención `(ny)` / `(ut)` / `(mcp)` en nombres | **Buena práctica deliberada.** No normalizar. |

---

## 10. Prioridades

**Criterio de orden, explícito:** primero lo que hace que una decisión de negocio se tome sobre un número falso (forecast y revenue por marca); después lo que es barato y de bajo riesgo respecto de lo que desbloquea; al final la limpieza cosmética. La reversibilidad pesa: reasignar un owner se deshace, un merge de companies no.

| # | Acción | Por qué va acá | Severidad | Costo |
|---|---|---|---|---|
| **1** | Reasignar los **5.048 deals abiertos** de usuarios desactivados ($807.692) y los **4.940 sin owner** ($2,04M) | 67,5% del pipeline abierto no tiene nadie a cargo. Es reversible, barato y desbloquea el forecast. Máximo retorno por esfuerzo de todo el informe. | rompe reportes | una query |
| **2** | Consolidar los **3 owner IDs activos de Sasha** (8.975 contactos, 3.984 deals, $3,6M abiertos) | Todo reporte por owner está partido en tres. Hay que hacerlo **antes** del #1 para no reasignar hacia un ID que después se va a fusionar. | rompe reportes | un proyecto |
| **3** | Decidir el destino del pipeline **"Past Clients"** (7.343 deals abiertos, 71% sin importe, dueña dada de baja) | Es el mayor contaminante único del pipeline abierto. Requiere decisión de negocio, no técnica: por eso va antes que los arreglos de datos que dependen de esa decisión. | rompe reportes | un proyecto |
| **4** | Derivar la marca desde `ip__ecomm_bridge__source_store_id` para los 51.514 contactos con store | Atajo barato al problema #2 del resumen. No arregla la propiedad, pero deja el reporte por marca usable ya. | rompe reportes | un script |
| **5** | Cambiar el **pipeline por defecto**: hoy es la marca `Bivo` | Una sola opción de configuración. Si no se hace, cada arreglo posterior sigue perdiendo deals hacia Bivo. Cortar la hemorragia antes de limpiar el piso. | rompe reportes | una query |
| **6** | Backfill de contacto en los **11.351 deals de ecommerce** de 2023–2024 | Alto volumen, pero **el defecto ya está cerrado** (0 casos en 2026): es trabajo histórico acotado, no una fuga. Por eso no va más arriba. | rompe reportes | un script |
| **7** | Backfill de importes: **Solara** (40/40), **Northern classics** (90%), **MIMIKAI Method** (77%) | Sin esto esos pipelines no reportan revenue. Va después del #6 porque el volumen afectado es un orden de magnitud menor. | rompe reportes | un script |
| **8** | Rediseñar `account_s_`: casing, `ADVT`→IONIC, espacio final en `Bivo `, agregar **Freaks of Nature**, retirar `TBD`; **borrar** `relevant_client_brand__contact_` | Arreglo estructural del #4. Va después porque el atajo del #4 ya entrega el valor de reporte. | ensucia | un proyecto |
| **9** | Investigar el import del **2024-11-20** (MARSHALLS ×7, Sierra ×2): identidades cruzadas | Alto daño por registro pero volumen chico (~110). Necesita la fuente original, que puede no existir. | rompe reportes | un proyecto |
| **10** | Purgar las companies auto-creadas desde subdominios de ISP (Charter ×22 y su clase) y las 178 sin nombre | **Borrar y desasociar, no fusionar.** Va bajo porque es destructivo e irreversible: hacerlo después de que los reportes ya estén sanos. | ensucia | un script |
| **11** | Merge de los **582 duplicados exactos** de companies + `crunch llc`/`crunch` | Irreversible y requiere criterio humano por grupo. El grupo mayor real es de 9 registros. | ensucia | un script |
| **12** | Renombrar los **≥1.652 deals** con prefijo de company vacío (`_gnarly_crm` ×735, `_caddis_crm` ×535) | Molesta a diario en las vistas de lista pero no altera ningún agregado. | ensucia | un script |
| **13** | Asociar los **667 contactos** con `company` en texto y sin asociación | Volumen chico, valor chico. | ensucia | un script |
| **14** | Cerrar los **1.376 deals** abiertos con fecha vencida; limpiar espacios/casing en nombres; contar emails de máquina | Cosmético. Al final, por definición. | cosmético / ensucia | una query |
| **—** | **Pendiente de acceso:** auditar los **236 workflows** y el objeto **ORDER** | No auditables en esta corrida (sección 2). Es el hueco más grande del informe: 236 workflows sin revisar en un portal con estos problemas de atribución es un riesgo abierto. | desconocida | — |

---

## 11. Comandos de arreglo — **documentados, NO ejecutados**

Ninguno de estos se corrió. Todos asumen que se ejecutan desde un entorno con salida a `api.hubapi.com` (bloqueado en el entorno de esta auditoría) y con el PAT en `$HS`.

```bash
# El token en variable, nunca en la línea de comandos.
read -rs HS   # pegar el PAT y Enter
```

**Prioridad 1 — reasignar deals abiertos de usuarios desactivados.**
```bash
# 1a. Listar antes de tocar nada (esto sí es de solo lectura).
curl -s -X POST "https://api.hubapi.com/crm/v3/objects/deals/search" \
  -H "Authorization: Bearer $HS" -H 'Content-Type: application/json' -d '{
  "filterGroups":[{"filters":[
    {"propertyName":"hubspot_owner_id","operator":"IN","values":["240548897","76564281","672563214","78427450"]},
    {"propertyName":"hs_is_closed","operator":"EQ","value":"false"}]}],
  "properties":["dealname","pipeline","dealstage","amount","hubspot_owner_id"],
  "limit":100}'

# 1b. Reasignar en lotes de 100. NUEVO_OWNER_ID = un owner activo.
curl -s -X POST "https://api.hubapi.com/crm/v3/objects/deals/batch/update" \
  -H "Authorization: Bearer $HS" -H 'Content-Type: application/json' -d '{
  "inputs":[{"id":"DEAL_ID","properties":{"hubspot_owner_id":"NUEVO_OWNER_ID"}}]}'
```

**Prioridad 2 — consolidar owners de Sasha.** No hay endpoint para fusionar owners: son usuarios. El procedimiento es reasignar los registros al ID que se conserve (`221334903`, el de mayor volumen) y **después** desactivar los otros dos en Settings → Users & Teams. Reasignación de contactos:
```bash
curl -s -X POST "https://api.hubapi.com/crm/v3/objects/contacts/batch/update" \
  -H "Authorization: Bearer $HS" -H 'Content-Type: application/json' -d '{
  "inputs":[{"id":"CONTACT_ID","properties":{"hubspot_owner_id":"221334903"}}]}'
```

**Prioridad 5 — pipeline por defecto.** No se cambia por API: Settings → Objects → Deals → Pipelines → marcar como default un pipeline neutro (p. ej. "Master Pipeline") en lugar de `Bivo`.

**Prioridad 6 — backfill de contacto en deals de ecommerce.** Verificar **primero** las etiquetas de asociación, como se pidió (esto no se pudo hacer en esta corrida):
```bash
curl -s "https://api.hubapi.com/crm/v4/associations/deals/contacts/labels" \
  -H "Authorization: Bearer $HS"
# recién con el typeId confirmado:
curl -s -X PUT "https://api.hubapi.com/crm/v4/objects/deals/DEAL_ID/associations/contacts/CONTACT_ID" \
  -H "Authorization: Bearer $HS" -H 'Content-Type: application/json' \
  -d '[{"associationCategory":"HUBSPOT_DEFINED","associationTypeId":TYPE_ID_CONFIRMADO}]'
```

**Prioridad 10 — borrar companies basura de subdominios ISP.** Destructivo e irreversible; exportar antes.
```bash
# Verificación previa, por registro.
curl -s "https://api.hubapi.com/crm/v3/objects/companies/16599390976?properties=name,domain,num_associated_contacts" \
  -H "Authorization: Bearer $HS"
# Borrado (archiva el registro).
curl -s -X DELETE "https://api.hubapi.com/crm/v3/objects/companies/16599390976" \
  -H "Authorization: Bearer $HS"
```

**Prioridad 11 — merge de companies duplicadas.** Irreversible.
```bash
curl -s -X POST "https://api.hubapi.com/crm/v3/objects/companies/merge" \
  -H "Authorization: Bearer $HS" -H 'Content-Type: application/json' \
  -d '{"primaryObjectId":"ID_QUE_SOBREVIVE","objectIdToMerge":"ID_QUE_SE_ABSORBE"}'
```

**Auditoría pendiente de workflows** (requiere el scope `automation`, que el PAT tiene):
```bash
curl -s "https://api.hubapi.com/automation/v3/workflows" -H "Authorization: Bearer $HS" \
  | jq '.workflows[] | {id, name, enabled, type, insertedAt, updatedAt}'
```

---

## 12. Procedencia de los datos

Todo número de este informe sale de una de estas dos APIs, vía el MCP server de HubSpot sobre el portal 22563387:

- **`query_crm_data`** → reporting API de HubSpot (SQL). Usada para todos los `GROUP BY` y `SUM`. Tope: **500 filas por consulta**; pasa las dimensiones de texto a **minúscula**; el bucket `Unassigned` significa **NULL** (verificado por contraste con `search_crm_objects`).
- **`search_crm_objects`** → `/crm/v3/objects/{type}/search`. Usada para totales exactos con `NOT_HAS_PROPERTY` / `IN` / `EQ` y para traer IDs de ejemplo. Cuidado: **`EQ` sobre campos de texto hace match por token, no igualdad exacta.**

Propiedades citadas: `name`, `domain`, `createdate`, `hs_object_source_label`, `num_associated_contacts`, `num_associated_deals`, `hubspot_owner_id`, `amount`, `amount_in_home_currency`, `pipeline`, `dealstage`, `dealname`, `hs_is_closed`, `closedate`, `email`, `firstname`, `lastname`, `company`, `lifecyclestage`, `account_s_`, `relevant_client_brand__contact_`, `ip__ecomm_bridge__source_store_id`.

Los datos crudos quedaron en el scratchpad de la sesión (`raw/01-baseline.md`, `raw/02-contacts-deals.md`, `raw/03-dupes-owners.md`, `raw/company-name-dupes.tsv`) y **no se commitearon**: contienen PII de contactos reales.
