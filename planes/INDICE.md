# Planes de estudio — UNAH

Recolección inicial: 2026-12-12 (Facultad de Ingeniería); Psicología agregada el 2026-12-13. Lista oficial de carreras tomada de la página de oferta académica de la UNAH (https://www.unah.edu.hn/oferta-academica). Cada plan se extrajo del PDF VOAE oficial más reciente localizado en dominios `unah.edu.hn` (descargado en `../fuentes/`), con lectura visual de la tabla y verificación de sumas y requisitos. Las anomalías de cada PDF (códigos truncados, requisitos textuales, totales que no cuadran) están en el campo `notas` de cada JSON; nada se inventó ni se corrigió en silencio.

Excluida por encargo: Ingeniería en Sistemas Computacionales (ya se tiene).

## Licenciaturas

| Carrera | Archivo | Asignaturas | UV | Revisión | Fuente |
|---|---|---:|---:|---|---|
| Ingeniería Civil | `ingenieria-civil.json` | 62 | 250 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Ingeneria-Civil-2026.pdf |
| Ingeniería Eléctrica Industrial | `ingenieria-electrica-industrial.json` | 56 | 175* | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Ingenieria-Electrica-2026.pdf |
| Ingeniería Mecánica Industrial | `ingenieria-mecanica-industrial.json` | 61 | 213† | marzo 2026 | https://ingenieriamecanica.unah.edu.hn/dmsdocument/10357-trifolio-del-plan-de-estudios-ingenieria-mecanica-industrial |
| Ingeniería Industrial | `ingenieria-industrial.json` | 62 | 209‡ | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Ingenieria-Industrial-2026.pdf |
| Ingeniería Química | `ingenieria-quimica.json` | 59 | 237 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Ingenieria-Quimica-2026.pdf |
| Ingeniería Química Industrial (plan anterior) | `ingenieria-quimica-industrial.json` | 56 | 213 | marzo 2024 | https://www.unah.edu.hn/assets/UNAH/plan-de-estudios/Ingenieria-Quimica-Industrial-2024.pdf |
| Licenciatura en Química Industrial | `licenciatura-quimica-industrial.json` | 46 | 193 | marzo 2024 | https://cas.unah.edu.hn/assets/UNAH/plan-de-estudios/UNAH-VS-Quimica-Industrial-2024.pdf |
| Ingeniería Agronómica | `ingenieria-agronomica.json` | 55 | 194‡ | marzo 2024 | https://www.unah.edu.hn/assets/UNAH/plan-de-estudios/CURLA-Ingenieria-Agronomica-2024.pdf |
| Ingeniería Forestal | `ingenieria-forestal.json` | 67 | 228 | marzo 2024 | https://www.unah.edu.hn/assets/UNAH/plan-de-estudios/CURLA-Ingenieria-Forestal-2024.pdf |

\* Eléctrica: 175 UV impresas en el tronco; las 8 optativas de orientación no traen UV en la tabla (se aprueban 7–8 con ≥23 UV), así que el total real es ≥198 UV sin práctica. Orientaciones completas en `notas`. Ojo: hay rediseño aprobado que la renombra "Ingeniería Eléctrica" (56 espacios, 224 créditos), pero el PDF VOAE enlazado en la oferta sigue siendo este de marzo 2026.
† Mecánica: total impreso 213 UV; la suma de UV explícitas es 202 porque 3 electivas no traen UV (diferencia de 11 sin asignar).
‡ Industrial y Agronómica: suma de UV impresas; hay electivas/optativas sin UV impresa excluidas de la suma (ver notas).

Ingeniería Química es el rediseño 2025 con cambio de denominación de Ingeniería Química Industrial, con plan VOAE 2026 propio y distinto; el JSON 2024 queda como plan anterior para estudiantes del plan viejo. Su PDF trae una inconsistencia: el octavo período suma 16 por filas pero imprime "CA Total 15" (total por filas 237, por totales impresos 236).

## Técnicos universitarios

| Carrera | Archivo | Asignaturas | UV | Revisión | Fuente |
|---|---|---:|---:|---|---|
| Técnico Universitario en Producción Agrícola | `tecnico-produccion-agricola.json` | 28 | 100§ | marzo 2023 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/CUROC-CURC-Produccion-Agricola-2023.pdf |
| Técnico Universitario en Tecnología de Alimentos | `tecnico-tecnologia-alimentos.json` | 28 | 117 | marzo 2024 | https://itst.unah.edu.hn/assets/Uploads/Tecnologia-de-Alimentos2.pdf |
| Técnico Universitario en Máquinas y Herramientas de Control Numérico | `tecnico-maquinas-control-numerico.json` | 31 | 118 | marzo 2025 | https://daft.unah.edu.hn/dmsdocument/19927-c-cortes-maquinas-herramientas-2025-cnc-pdf |
| Técnico Universitario en Seguridad e Higiene Industrial | `tecnico-seguridad-higiene-industrial.json` | 30 (+2 práctica) | 113 | junio 2025 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/15.-TU-Seguridad-e-Higiene-Industrial-2025.pdf |
| Técnico Universitario en Industrialización y Calidad de la Leche | `tecnico-industrializacion-calidad-leche.json` | 27 (+1 práctica) | 109 | julio 2025 | https://daft.unah.edu.hn/dmsdocument/19932-tecnico-universitario-en-calidad-de-la-leche-2025-pdf |
| Técnico Universitario en el Cultivo Sostenible de la Palma Aceitera | `tecnico-cultivo-palma-aceitera.json` | 28 (+1 práctica) | 115 | marzo 2025 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Tecnico-Cultivo-Sostenible-de-la-Palma-Aceitera-2025.pdf |
| Técnico Universitario en Agroforestería | `tecnico-agroforesteria.json` | 27 | 112 | julio 2025 | https://daft.unah.edu.hn/assets/Uploads/C-Atlantida-Tecnico-Universitario-Agroforesteria-2025.pdf |
| Técnico Universitario en Calidad de Café | `tecnico-calidad-cafe.json` | 27 | 106 | agosto 2025 | https://daft.unah.edu.hn/dmsdocument/20196-20-calidad-de-cafe-2025-pdf |

§ Producción Agrícola: el PDF imprime 28 asignaturas / 103 UV, pero la tabla lista 27 con código que suman 100 UV; faltan 1 asignatura y 3 UV no identificadas en la tabla (anotado, sin asumir).

Nota de criterio: en varios técnicos `total_asignaturas` cuenta solo asignaturas codificadas y la práctica va como registro extra sin código/UV; en otros la práctica sí se contó. El detalle está en `notas` de cada JSON y en la columna de esta tabla.

## Duplicado / renombre

`tecnico-control-calidad-cafe.json` y `tecnico-calidad-cafe.json` son el **mismo plan**: el rediseño 2025 renombró el Técnico en Control de Calidad del Café a Técnico en Calidad de Café (PDF byte-idéntico, misma fuente). La oferta académica lista ambos nombres. Recomendación: un solo plan canónico (`tecnico-calidad-cafe`) y el otro slug como alias.

## Excluidas por no pertenecer a la Facultad de Ingeniería (según oferta académica)

- Ingeniería Agroindustrial — Facultad de Ciencias Económicas Administrativas y Contables.
- Ingeniería en Ciencias Acuícolas y Recursos Marinos Costeros — Facultad de Ciencias.
- Técnico Universitario en Agroexportación — sin facultad asignada en la oferta.

## Sin plan localizado

Ninguna carrera de la facultad quedó sin plan. Todos los planes de la lista oficial se encontraron y extrajeron con confianza, con las anomalías documentadas en cada JSON.

## Facultad de Ciencias Sociales

Facultad completa agregada el 2026-12-13 según la lista oficial de la oferta académica (https://www.unah.edu.hn/oferta-academica): 7 licenciaturas + 1 técnico universitario. Psicología se había agregado antes ese mismo día. Las maestrías de la facultad (Demografía y Desarrollo, Estado y Políticas Públicas, Psicología Industrial y Organizacional) no se incluyeron, mismo criterio que en Ingeniería (solo licenciaturas y técnicos).

| Carrera | Archivo | Asignaturas | UV | Revisión | Fuente |
|---|---|---:|---:|---|---|
| Licenciatura en Antropología | `antropologia.json` | 40† | 180† | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Antropologia-2026.pdf |
| Licenciatura en Periodismo | `periodismo.json` | 50 | 239 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Periodismo-2026.pdf |
| Licenciatura en Psicología | `psicologia.json` | 53 | 235¶ | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Psicologia-2026.pdf |
| Licenciatura en Trabajo Social | `trabajo-social.json` | 51 | 246‡ | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Trabajo-Social-2026.pdf |
| Licenciatura en Historia | `historia.json` | 41 | 174§ | marzo 2023 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Historia-2023.pdf |
| Licenciatura en Sociología | `sociologia.json` | 51 | 211 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Sociologia-2026.pdf |
| Licenciatura en Desarrollo Local | `desarrollo-local.json` | 47 | 195 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Desarrollo-Local-2026.pdf |
| Técnico Universitario en Desarrollo Municipal | `tecnico-desarrollo-municipal.json` | 25 | 106 | sin revisión impresa | https://www.unah.edu.hn/assets/UNAH/plan-de-estudios/PLAN-DE-ESTUDIO-TECNICO-DESARROLLO-MUNICIPAL.pdf |

† Antropología: dos orientaciones tras tronco común (1.º–6.º, 27 asignaturas / 117 CA). `periodos` trae el recorrido completo de Antropología Sociocultural (40 asignaturas / 180 CA); Arqueología va detallada en `notas` (recorrido completo 40 / 188 CA). La tabla no cuadra con los mínimos de graduación declarados (181 Sociocultural / 191 Arqueología). Anomalías: AN-122 duplicado, AN215 sin guion citado como AN-215, AN-321 inexistente como requisito de Arqueología 7.º, códigos AN-xxxx2 de Arqueología tal cual.

¶ Psicología: créditos en CA según la tabla; el PDF no imprime totales, 53 asignaturas / 235 CA es la suma de la tabla (15 períodos, 5 años). Incluye 3 optativas sin código (`---` en el PDF) y la práctica integrada con código y CA (Práctica Integral Inicial e Intermedia, Práctica Profesional Supervisada I y II). Anomalía: el último bloque se titula "DECIMO SEGUNDO PERÍODO" por error de imprenta; corresponde al décimo quinto (ver `notas` del JSON).

‡ Trabajo Social: el 7.º período imprime Total 23 UV pero sus asignaturas suman 22; `total_uv=246` es suma de asignaturas (con totales impresos daría 247). La tabla de equivalencias plan actual/nuevo del trifolio quedó fuera de los períodos (mencionada en `notas`).

§ Historia: HH-910 Geografía Regional de Honduras trae la casilla UV en blanco (`uv=null`); el total 174 no la incluye. Bloques Optativa Metodológica y Optativa General transcritos en `notas`. Es el plan más viejo de la facultad (revisión marzo 2023, el enlazado en la oferta; no hay versión 2026 localizada). Práctica de 800 h solo como requisito de graduación.

Otras anomalías de la facultad (detalle en `notas` de cada JSON): Periodismo — optativa con código impreso "Varios códigos", requisito textual de PER-419; Sociología — requisitos huérfanos EG-011, LSO-130. (truncado) y LSO-2026, total 211 cuadra con lo impreso; Desarrollo Local — total 195 cuadra exacto, código DM.210 con punto, requisitos textuales "Nivel Técnico Completo" y salida lateral técnica en los primeros 5 períodos (25 asignaturas / 105 UV); Técnico en Desarrollo Municipal — la oferta lo marca "No Disponible" pero enlaza el PDF (sin fecha de revisión, metadatos 2012), requisito huérfano DM-105.

Ninguna carrera de grado de la facultad quedó sin plan.

---

Recolección del 2026-12-13: se agregan las 8 facultades restantes (55 carreras). Mismo criterio: lista oficial de la oferta académica, PDF VOAE más reciente en dominios unah.edu.hn, lectura visual y verificación de sumas/requisitos; anomalías en `notas` de cada JSON. Posgrados excluidos. Las carreras que pertenecen a una facultad aunque se impartan solo en centro regional sí se incluyeron (anotado en cada sección); quedan para luego las carreras de centros regionales no adscritas a una facultad (p. ej. Técnico Universitario en Agroexportación, sin facultad asignada en la oferta).

## Facultad de Ciencias Económicas, Administrativas y Contables

Facultad completa agregada el 2026-12-13 según la lista oficial de la oferta académica (https://www.unah.edu.hn/oferta-academica): 14 licenciaturas + 3 técnicos universitarios = 17 carreras. El Técnico en Administración de Empresas Cafetaleras aparece duplicado en la oferta (presencial y virtual); es la misma carrera con un solo plan. Posgrados y maestrías excluidos. Cada plan se extrajo del PDF VOAE oficial más reciente localizado en dominios `unah.edu.hn` (descargado en `../fuentes/` con el mismo slug), con transcripción de la tabla y verificación visual (pdftoppm) de las filas ambiguas, más verificación independiente de conteos, sumas UV, duplicados y requisitos huérfanos. Las anomalías están en el campo `notas` de cada JSON; nada se inventó ni se corrigió en silencio: códigos y requisitos se conservaron literales (incluidos los sin guion), UV en blanco van con `uv=null` y los requisitos textuales con prefijo `T:` en `requisitos`. Donde el PDF imprime créditos en CA/Cr, se registraron como `uv`.

| Carrera | Archivo | Asignaturas | UV | Revisión | Fuente |
|---|---|---:|---:|---|---|
| Licenciatura en Administración y Generación de Empresas | `administracion-generacion-empresas.json` | 50 | 199 | marzo 2026 | https://curla.unah.edu.hn/dmsdocument/21974-administracion-y-generacion-de-empresas-2026-pdf |
| Licenciatura en Administración Pública | `administracion-publica.json` | 50 | 205 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Administracion-Publica-2026.pdf |
| Licenciatura en Economía | `economia.json` | 55 | 227 | agosto 2026 | https://cienciaseconomicas.unah.edu.hn/dmsdocument/21884-plan-de-estudios-carrera-de-economia-pdf |
| Licenciatura en Contaduría Pública y Finanzas | `contaduria-publica-finanzas.json` | 55 | 220 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Contaduria-Publica-y-Finanzas-2026.pdf |
| Licenciatura en Banca y Finanzas | `banca-finanzas.json` | 53 | 213 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Banca-y-Finanzas-2026.pdf |
| Licenciatura en Administración Aduanera y Gestión Logística | `administracion-aduanera-gestion-logistica.json` | 51 | 203 | noviembre 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Administracion-Aduanera-y-Gestion-Logistica-2026.pdf |
| Licenciatura en Comercio Internacional | `comercio-internacional.json` | 49 | 196 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Comercio-Internacional-2026.pdf |
| Licenciatura en Informática Administrativa | `informatica-administrativa.json` | 51 | 206 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Informatica-Administrativa-2026.pdf |
| Licenciatura en Mercadotecnia | `mercadotecnia.json` | 50 | 199 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Mercadotecnia-2026.pdf |
| Ingeniería Agroindustrial | `ingenieria-agroindustrial.json` | 55 | 208 | marzo 2024 | https://tecdanli.unah.edu.hn/dmsdocument/18968-ingenieria-agroindustrial-2024-pdf |
| Licenciatura en Economía Agrícola | `economia-agricola.json` | 58 | 180 | marzo 2024 | https://www.unah.edu.hn/assets/UNAH/plan-de-estudios/CURLA-ECONOMIA-AGRICOLA-2024.pdf |
| Licenciatura en Ecoturismo | `ecoturismo.json` | 57 | 218 | marzo 2024 | https://cas.unah.edu.hn/assets/UNAH/plan-de-estudios/CURLA-ECOTURISMO-2024.pdf |
| Licenciatura en Comercio Internacional con Orientación en Agroindustria | `comercio-internacional-agroindustria.json` | 52 | 208 | marzo 2023 | https://curlp.unah.edu.hn/assets/Uploads/Comercio-Internacional-con-orientacion-en-Agroindustria-2023-CURLP-2.pdf |
| Licenciatura en Administración de Empresas Agropecuarias | `administracion-empresas-agropecuarias.json` | 45 | 178 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Administracion-de-Empresas-Agropecuarias-2026.pdf |
| Técnico Universitario en Microfinanzas | `tecnico-microfinanzas.json` | 25 | 101 | octubre 2025 | https://daft.unah.edu.hn/dmsdocument/20049-12-tu-microfinanzas-2025-pdf |
| Técnico Universitario en Alimentos y Bebidas (TUAB) | `tecnico-alimentos-bebidas.json` | 25 | 81 | marzo 2023 | https://daft.unah.edu.hn/dmsdocument/19444-alimentos-y-bebidas-2024-pdf |
| Técnico Universitario en Administración de Empresas Cafetaleras | `tecnico-administracion-empresas-cafetaleras.json` | 25 | 96 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Adminstracion-de-Empresas-Cafetaleras-2026.pdf |

Totales: donde el PDF imprime total de asignaturas/UV se usó el valor impreso (Economía 55/227, Contaduría 55/220, Informática 51/206, Comercio-Agroindustria 52/208 cuadran exactos con la tabla; ver anomalías de Administración y Generación de Empresas y Comercio Internacional). En el resto, asignaturas = conteo de registros de la tabla y UV = suma de UV explícitas (las filas con `uv=null` no suman).

### Anomalías principales (detalle en `notas` de cada JSON)

- **Administración y Generación de Empresas**: total impreso 50 asignaturas; la tabla tiene 51 registros porque la Práctica Profesional Supervisada (sin código ni UV) va como período final extra y no se contó en `total_asignaturas`. Décimo período partido en dos columnas, ambas tituladas «DECIMO PERÍODO», unidas en uno. Laboratorios LTE 5201–5208 detallados en `notas` (no son asignaturas). Huérfano `CPE0404`; códigos/requisitos sin guion literales (`CPE0304`, `AGE337`, `AGE4810`, `AGE133`, `AGE419`, `AGE449`…).
- **Administración Pública**: sin totales impresos (50/205 por conteo y suma). Huérfanos `CS-101` (existe SC-101) y `DT-103` (la asignatura es `DT103` sin guion). `TO-100` (8.º) exige `APF-109` (9.º, requisito hacia adelante). `SAP-002` con requisito textual por índice académico.
- **Economía**: plan nuevo revisión **agosto 2026** (sitio de la facultad), sustituye al trifolio 2023; totales impresos 55/227 cuadran con subtotales por período. Huérfanos `DE-610` y `CE-157` (existe CE-158). Optativas con código-lista/rango literales (`EO, AN, CP, SC, EV`, `RR150-RR196`).
- **Contaduría Pública y Finanzas**: totales impresos 55/220 cuadran con subtotales. Grafías literales «regualdas», «investigacíon».
- **Banca y Finanzas**: el bloque de la columna derecha titulado «DECIMO PERÍODO» (BF-280, Electiva III) sigue al Décimo y precede al Décimo Segundo; se registró como Décimo primer período (el seminario BF-500 indica «todos los demás espacios (52)», total 53). Electivas I–III sin código ni requisito; las 4 opciones electivas van en `notas`. `EI-130` Educación Ambiental (en otros planes BI-130); `AGE-245` rotulada «Análisis Cuantitativo II»; requisito de `CE-075` impreso truncado «CE-040/» (verificado visualmente).
- **Administración Aduanera y Gestión Logística**: plan con cambio de denominación, revisión **noviembre 2026**, la más reciente localizada. Códigos impresos con espacios (`DET -175`, `FF - 101`) normalizados sin espacios. La oferta indica 4.5 años; el PDF imprime 4.
- **Comercio Internacional**: totales impresos 49 asignaturas/196 UV, pero la tabla lista 50 registros (incluido `CI-755` Seminario sin UV ni requisito) y las UV explícitas suman 194; discrepancia de 1 asignatura y 2 UV sin explicación en el PDF, conservada con los valores impresos en `total_asignaturas`/`total_uv`. Huérfano `CE-94` (existe CE-094).
- **Informática Administrativa**: totales impresos 51 EMAS/206 CA cuadran con subtotales. Requisitos de graduación extra impresos: diplomado de inglés (4 módulos) y certificación de campo afín (150 h).
- **Mercadotecnia**: campos de formación general con código impreso `***` (duplicado); opciones de campo y electivas DMC-095 en `notas`. Requisitos alternativos con «ó» (`DET-175 ó MM-114`) registrados como ambos códigos; huérfanos `MM-114`, `MM-214` y `DAE 205` (con espacio). Un `CPE-0304` fantasma sobre el encabezado del segundo período (verificado visualmente) no se contó. `DMC-005` con reglas por índice; grafía literal «Investigar de Mercados I».
- **Ingeniería Agroindustrial**: **solo centros regionales** (Copán, El Paraíso, Comayagua, Choluteca, Olancho, Yoro; sin Ciudad Universitaria) según la oferta, aunque el trifolio imprime «Facultad de Ingeniería». Revisión marzo 2024; no se localizó versión 2025/2026. Segundo y octavo período con solo 3–4 asignaturas (verificado visualmente); la fila `EO-026` imprime dos líneas con UV/requisito distintos y se registró como dos filas, la segunda sin código. Huérfanos `IA-101`, `DQ-101`, `AG-222`, `AG-223` y las optativas `AG-510`–`AG-570` citadas como requisitos de `AG-333` (detalle en `notas`); `AG-329` exige `AG-331` del período siguiente.
- **Economía Agrícola**: **solo Campus Atlántida (CURLA)**. Revisión marzo 2024, es el PDF enlazado en la oferta; una versión «2025» indexada en feriavocacional-api.unah.edu.hn devolvió 404 al descargarla (2026-12-13). 9 filas sin UV impresa (`uv=null`): `MM-114`, `EA-204`, 4× Optativa General, 2× Optativa Profesional y la práctica `EA-412`; por eso el total UV (180) es solo suma de UV explícitas. Código `EA-414` duplicado entre la tabla (Agroindustrias) y las electivas (Moneda y Banca, en `notas`).
- **Ecoturismo**: **solo Campus Atlántida (CURLA)**; revisión marzo 2024, sin versión más reciente localizada. El título del trifolio imprime «LICENCIATURA EN ECOURISMO» [sic]. Períodos nombrados por año como impresos. Conteo 57 cuadra con el texto de graduación.
- **Comercio Internacional con Orientación en Agroindustria**: **solo centros regionales** (Copán, Comayagua, Choluteca, Olancho; PDF del CURLP). Revisión marzo 2023, sin versión más reciente localizada. Totales impresos 52/208 cuadran con subtotales (incluido el seminario `CIA-092`, que va sin título de período y se registró como período final «Seminario (sin período impreso)»). Códigos compuestos literales (`EO-021/EO-025/23`, `RR-150-070/RR-171-190`); huérfanos sin guion `CI728`, `CI739`. El PDF contiene «Lorem ipsum» al pie.
- **Administración de Empresas Agropecuarias**: modalidad a distancia (CRAED) según la oferta. Anomalías verificadas visualmente: `CP-027` Contabilidad II sin requisito impreso, mientras `ZO-635` exige `CP-026` y `DR-451` exige `ZO-632`; `ZO-631` rotulada «Filosofía Animal» [sic]; seminario con código truncado `AE-07`.
- **Técnico en Microfinanzas**: subtotales impresos 21+20+16+16+16+12=101 CA cuadran. Sexto período titulado «SEXTOPERÍODO» [sic] con 3 asignaturas. La oferta indica 2.5 años; el PDF imprime 2.
- **Técnico en Alimentos y Bebidas**: ITST (Tela) y Ciudad Universitaria según la oferta. Revisión impresa marzo 2023 (archivo 2024 en DAFT); sin versión más reciente localizada. `TAB-011` sin UV impresa (verificado visualmente, `uv=null`): las UV explícitas suman 81 y la DAFT declara 83 créditos, diferencia compatible con un valor de 2 no impreso, no asumido. Requisitos textuales por bloque («Aprobar I/II/III Período») en 18 asignaturas. Quinto período = Práctica Profesional de 3 meses sin código ni UV.
- **Técnico en Administración de Empresas Cafetaleras**: la URL oficial contiene la grafía «Adminstracion» [sic]. `TAC-051` Ingles Técnico sin UV impresa (verificado visualmente, `uv=null`; total UV 96 = suma explícita). Huérfanos `TCC-101` y `TCC-100` (existen TAC-101 y TAC-100). Sexto período con una sola asignatura.

Ninguna carrera de grado o técnico de la facultad quedó sin plan: las 17 de la lista oficial se encontraron y extrajeron. Planes sin versión reciente localizada (se usó la más reciente enlazada/indexada en dominios UNAH): Ingeniería Agroindustrial (2024), Economía Agrícola (2024; la 2025 indexada da 404), Ecoturismo (2024), Comercio Internacional con Orientación en Agroindustria (2023) y Alimentos y Bebidas (revisión 2023).

## Facultad de Ciencias Médicas

Facultad completa agregada el 2026-12-13 según la lista oficial de la oferta académica (https://www.unah.edu.hn/oferta-academica): 4 licenciaturas (Medicina y Cirugía, Enfermería, Nutrición, Fonoaudiología) + 3 técnicos universitarios (Terapia Funcional, Radiotecnologías, Salud Familiar). Posgrados, maestrías y especialidades médicas excluidos. Cada plan se extrajo del PDF VOAE enlazado en la página de la carrera en la oferta (descargado en `../fuentes/` con el mismo slug), con lectura visual de la tabla (pdftoppm) y verificación independiente de conteos, sumas, duplicados y requisitos huérfanos. Las anomalías están en el campo `notas` de cada JSON; nada se inventó ni se corrigió en silencio. Requisitos textuales van con `requisitos=[]` y el texto citado en `notas`.

| Carrera | Archivo | Asignaturas | UV | Revisión | Fuente |
|---|---|---:|---:|---|---|
| Medicina y Cirugía | `medicina-y-cirugia.json` | 68 | 409 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Medicina-y-Cirugia-2026.pdf |
| Licenciatura en Enfermería | `enfermeria.json` | 44 (43 + servicio social) | 207* | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Enfermeria-2026.pdf |
| Licenciatura en Nutrición | `nutricion.json` | 48 (+2 práctica/servicio) | 188 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Nutricion-2026.pdf |
| Licenciatura en Fonoaudiología | `fonoaudiologia.json` | 47 (+práctica 800 h) | 174† | marzo 2025 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Fonoaudiologia-2026.pdf |
| Técnico Universitario en Terapia Funcional | `tecnico-terapia-funcional.json` | 38 | 120‡ | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Terapia-Funcional-2026.pdf |
| Técnico Universitario en Radiotecnologías (Radiología e Imágenes) | `tecnico-radiotecnologias.json` | 21 (+3 tramos de práctica) | 117§ | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Radiotecnologia-Radiologia-e-Imagenes-2025.pdf |
| Técnico Universitario en Salud Familiar | `tecnico-salud-familiar.json` | 28 (+práctica 400 h) | 101 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/C.-Copan-Tecnico-Universitario-Salud-Familiar-2026.pdf |

\* Enfermería: total impreso 207 UV. La suma de UV explícitas es 222 incluyendo el Servicio Social EN-281 (20 UV) y 202 excluyéndolo; faltan 5 UV para 207, atribuibles a FH-116 y FH-051, cuyas casillas de UV quedan ocupadas por las UV partidas en dos renglones de EN-082 (12) y EN-221 (14), por lo que van con `uv=null`. Es decir, el total impreso excluye el servicio social e incluye esas dos asignaturas. Estructura mixta trimestral + periodos de 20 semanas que se reinician cada año (año añadido entre paréntesis en los nombres).

† Fonoaudiología: el PDF no imprime total de UV; 174 es la suma de UV explícitas (Nivel de Lengua I sin código ni UV, `uv=null`). El archivo enlazado es 2026 pero la revisión impresa es marzo 2025.

‡ Terapia Funcional: el PDF no imprime totales; 38/120 es conteo y suma de la tabla. La página DAFT de la carrera indica 119 créditos (1 menos, diferencia no ubicable en el PDF). Todos los requisitos son textuales secuenciales («Aprobar 1er periodo», «Aprobar 1er año», etc.), citados en `notas`.

§ Radiotecnologías: 21 asignaturas con código suman 87 UV; el total impreso 117 incluye la Práctica Hospitalaria de 1 año descrita en texto lateral (18+5+7=30 UV), registrada como último período con 3 registros sin código. El archivo enlazado es 2025 pero la revisión impresa es marzo 2026.

### Anomalías principales (detalle en `notas` de cada JSON)

- **Medicina y Cirugía**: estructura por años/bloques (noveno y décimo período juntos, onceavo y duodécimo juntos, internado rotatorio en séptimo año, servicio social en octavo sin fila). El bloque onceavo/duodécimo imprime «TOTAL 73» pero sus filas suman 67; el total general impreso 68/409 cuadra con las filas. Requisitos textuales por bloque («Todas hasta el IV año», etc.). Huérfanos tal cual: `CI-100` (en CL-200) y `PG-211` (en PS-112). La oferta indica duración 7.0 años y el PDF 8 años; existe un rediseño anunciado (7 años, 74 asignaturas) aún no reflejado en el PDF VOAE enlazado.
- **Enfermería**: ver nota \*. Huérfano `MMH-111` (la asignatura es MH-111); tres optativas con código impreso «Optativa» (duplicado); requisitos textuales de Ejercicio Profesional y Servicio Social.
- **Nutrición**: 50 registros en la tabla; el conteo impreso 48 excluye Práctica Institucional Supervisada (NUT-701) y Servicio Social Comunitario (NUT-801), ambas sin UV (`uv=null`). NUT-310 exige NUT-407 de su mismo período; código `RR-*` duplicado.
- **Fonoaudiología**: huérfanos literales sin guion `FAE1704`, `FAE3108`, `FAE3308`; optativa Arte o Deporte con código en tres renglones (`R-150-170; RR-171-190`); práctica de 800 horas como registro extra.
- **Terapia Funcional**: oferta la marca «No Disponible» (solo CU, compite por cupo). Código `TFP100` sin guion. Servicio social de 6 meses y monografía sin fila en la tabla.
- **Radiotecnologías**: oferta la marca «No Disponible» (solo CU). `QQ-111` rotulada «Física General» pero los requisitos citan `FS-104`, huérfano.
- **Salud Familiar**: **solo centro regional** — únicamente Campus Copán (Santa Rosa de Copán). Créditos en CA registrados como UV; sumas por período cuadran exactas con lo impreso (101). La pág. 1 dice «Número de periodos académicos: 28» (son 8 períodos, 28 asignaturas). Práctica de 400 horas en el octavo período sin código ni CA.

Ninguna carrera de grado o técnico de la facultad quedó sin plan: las 7 de la lista oficial se encontraron y extrajeron.

## Facultad de Humanidades y Artes

Facultad completa agregada el 2026-12-13 según la lista oficial de la oferta académica (https://www.unah.edu.hn/oferta-academica): 9 licenciaturas + 2 técnicos universitarios. Cada PDF es el VOAE enlazado en «Descargar Plan de estudios» de la ficha de la carrera (descargado en `../fuentes/` con el mismo slug). La Maestría en Didáctica de Lenguas y Culturas no se incluyó (solo licenciaturas y técnicos). Ninguna carrera de la facultad se imparte solo en centro regional: todas figuran en CU (Pedagogía y Letras también en UNAH Cortés). Danza y los dos técnicos figuran «No Disponible» en la oferta, pero enlazan su PDF; Artes Visuales y Danza son carreras nuevas con inicio anunciado para 2027.

| Carrera | Archivo | Asignaturas | UV | Revisión | Fuente |
|---|---|---:|---:|---|---|
| Licenciatura en Pedagogía y Ciencias de la Educación | `pedagogia.json` | 51† | 189† | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Pedagogia-y-Ciencias-de-la-Educacion-2026.pdf |
| Licenciatura en Letras | `letras.json` | 40‡ | 168‡ | marzo 2025 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Letras-2026.pdf |
| Licenciatura en Filosofía | `filosofia.json` | 60 | 200 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Filosofia-2026.pdf |
| Arquitectura | `arquitectura.json` | 66§ | 280.5§ | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Arquitectura-2026.pdf |
| Licenciatura en Educación Física | `educacion-fisica.json` | 56¶ | 184¶ | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Educacion-Fisica-2026.pdf |
| Licenciatura en Lenguas Extranjeras con Orientación en Inglés y Francés | `lenguas-extranjeras.json` | 46 | 211 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Lenguas-Extranjeras-Ingles-2026.pdf |
| Licenciatura en Música | `musica.json` | 64# | 194# | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Musica-2026.pdf |
| Licenciatura en Danza | `danza.json` | 58¤ | 204 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Danza-2026.pdf |
| Licenciatura en Artes Visuales | `artes-visuales.json` | 51** | 184** | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Artes-Visuales-2026.pdf |
| Técnico Universitario en Educación Básica para la Enseñanza del Español | `tecnico-educacion-basica-ensenanza-espanol.json` | 22†† | 95†† | sin revisión impresa | https://www.unah.edu.hn/assets/UNAH/plan-de-estudios/Plan-de-Estudios-Ensenanza-del-Espanol.pdf |
| Técnico Universitario en Intérprete de la Lengua de Señas Hondureñas | `tecnico-interprete-lengua-senas.json` | 30 | 100 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Lenguaje-de-senas-2026.pdf |

† Pedagogía: tronco común 1.º–4.º (27 asignaturas / 103 UV) + recorrido completo de Administración y Planeamiento en `periodos`; las otras tres orientaciones (Orientación Educativa 188 UV/47, Educación de Adultos 187/48, Educación Especial 196/53, totales impresos) van detalladas fila por fila en `notas`. Las 4 prácticas PA-601–PA-604 no traen UV (`uv=null`, requisitos «*BA»/«EGRESADO»); el total impreso de 47 asignaturas las excluye, el JSON cuenta las 51 filas. Requisito truncado PA-11; PA-120 cambia de nombre según orientación.

‡ Letras: tronco 1.º–6.º (27 / 106 UV) + Orientación en Lingüística en `periodos`; Literatura detallada en `notas` (41 filas, 160 UV impresas + 2 casillas UV en blanco LT-445/LT-815). El archivo se llama Letras-2026.pdf pero la revisión impresa es marzo 2025. Códigos DLT-145/DLT-425 y G-730 truncado tal cual.

§ Arquitectura: sin totales impresos; 280.5 CA es la suma incluyendo todas las electivas/selectivas listadas, así que un recorrido real puede sumar menos. 5 filas sin CA (`uv=null`): curso de inducción, 2 acreditaciones, curso de vida profesional y AQ-711 Práctica. «Sistemas Estructurales III» duplicado (AQ-614/AQ-605), requisito huérfano AQ-623.

¶ Educación Física: sin totales impresos y con orientaciones A/B/C + deportes a seleccionar; `periodos` es UN recorrido posible de la Orientación A con las elecciones documentadas en `notas`, donde van también las filas de B y C y todas las alternativas. «EG-O11» con letra O, EF-349 repetido con requisitos distintos.

Lenguas Extranjeras: la oferta la lista «Inglés y Francés» pero el PDF enlazado es solo el de Inglés (no se localizó PDF VOAE 2026 de Francés en unah.edu.hn); recorrido de Inglés con lengua optativa Francés suma los 211 UV impresos (vía Italiano/Japonés en `notas`, daría 203). El bloque de TE-306 no trae encabezado de período impreso.

# Música: recorrido de la orientación Orquestante (O); filas solo Piano (P)/Guitarra (G) en `notas`. Sin totales impresos; optativa de Arte/Deporte exigida pero sin código/UV en la tabla. Huérfanos HH-035 y EE-101, requisito textual PCTI*.

¤ Danza: 58 filas impresas; el recorrido real es 55 espacios + 2 prácticas de 0 UV = 204 créditos impresos, contando una sola electiva de 4 UV en 13.º (la segunda electiva trae la casilla UV en blanco, `uv=null`). No hay décimo cuarto período (salta al «décimo quinto»), requisito truncado DAE-431, bloque ELECTIVAS en `notas`.

** Artes Visuales: 49 clases declaradas + 2 prácticas sin código/CA/requisito (`uv=null`) = 51 filas; 184 es la suma de CA impresos. Fila duplicada «AVE-0101 Introducción a las» en 6.º (no incluida), AAVE-0902 con doble A, AVE-2003 duplicado, «Arte en la Re#d» tal cual.

†† Técnico en Enseñanza del Español: imprime 20 asignaturas / 81 UV pero la tabla lista 22 filas / 95 UV; la diferencia exacta son las dos prácticas (PA-601 4 UV y DM-300 10 UV), excluidas de los totales impresos. Sin fecha de revisión en el PDF.

Filosofía: 15 períodos (5 años × 3), suma exacta de los 200 UV declarados; Orientación I–VII sin código («--------») y sin detalle en el PDF («consultar en la carrera»), requisito huérfano FF-301, columnas desplazadas en dos períodos (asignación documentada en `notas`).

Técnico Intérprete de Lengua de Señas: totales por período impresos cuadran exactos (18+19+16+16+17+14=100 CA, 30 espacios); práctica solo como requisito de graduación.

Ninguna carrera de grado de la facultad quedó sin plan. Único faltante parcial: el PDF VOAE de la orientación en Francés de Lenguas Extranjeras, no localizado en dominios unah.edu.hn (la ficha enlaza solo el de Inglés).

## Facultad de Ciencias

Facultad completa agregada el 2026-12-13 según la lista oficial de la oferta académica (https://www.unah.edu.hn/oferta-academica): 6 licenciaturas + 7 técnicos universitarios. Cada plan se extrajo del PDF VOAE enlazado en la ficha de la carrera en la oferta académica (dominios `unah.edu.hn`, descargados en `../fuentes/` con el mismo slug), con lectura visual de la tabla renderizada y verificación independiente de conteos, sumas por período, duplicados y requisitos huérfanos. Las maestrías de la facultad (Forestería Comunitaria, Gestión del Riesgo y Manejo de Desastres, Matemática, Recursos Hídricos, Enfermedades Infecciosas y Zoonóticas, Física) no se incluyeron, mismo criterio que en Ingeniería y Ciencias Sociales (solo licenciaturas y técnicos). No se confundió con Ciencias Médicas, Ciencias Sociales, Ciencias Espaciales ni Química y Farmacia.

| Carrera | Archivo | Asignaturas | UV | Revisión | Fuente |
|---|---|---:|---:|---|---|
| Licenciatura en Matemática | `matematica.json` | 44† | 170† | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Matematica-2026.pdf |
| Licenciatura en Física | `fisica.json` | 45 | 184‡ | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Fisica-2026.pdf |
| Licenciatura en Microbiología | `microbiologia.json` | 40§ | 153§ | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Microbiologia-2026.pdf |
| Licenciatura en Biología | `biologia.json` | 49 | 183 | noviembre 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Biologia-2026.pdf |
| Licenciatura en Geología | `geologia.json` | 57 | 230¶ | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Geologia-2026.pdf |
| Ingeniería en Ciencias Acuícolas y Recursos Marinos Costeros (solo Campus Choluteca) | `ingenieria-ciencias-acuicolas.json` | 48 | 201 | marzo 2024 | https://www.unah.edu.hn/assets/UNAH/plan-de-estudios/CURLP-Ingenieria-en-Ciencias-Acuicolas-y-Recurso-Marino-Costero-2024.pdf |
| Técnico Universitario en Metalurgia | `tecnico-metalurgia.json` | 28 | 100 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Metalurgia-2026.pdf |
| Técnico Universitario en Meteorología | `tecnico-meteorologia.json` | 25 (+2 práctica) | 106 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Meteorologia-2026.pdf |
| Técnico Universitario en Gestión y Calidad del Agua (Campus Atlántida y El Paraíso) | `tecnico-gestion-calidad-agua.json` | 24 (+1 práctica) | 102 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/C.-Atlantida-El-Paraido-Tecnico-Universitario-en-Gestion-y-Calidad-del-Agua-2026.pdf |
| Técnico Universitario en Monitoreo Marino Costero (Campus Choluteca e ITST) | `tecnico-monitoreo-marino-costero.json` | 24 (+1 práctica) | 101 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/C.-Choluteca-Tecnico-Universitario-en-Monitoreo-Marino-Costero-2026-TUMMC.pdf |
| Técnico Universitario en Acuicultura (solo Campus Choluteca) | `tecnico-acuicultura.json` | 25 (+1 práctica) | 108 | marzo 2025 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/C-Choluteca-Tecnico-Universitario-en-Acuicultura-2026.pdf |
| Técnico Universitario en Gestión de la Economía Solidaria (solo Campus Atlántida) | `tecnico-gestion-economia-solidaria.json` | 23 (+1 práctica) | 90 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/C.-Atlantida-Tecnico-Universitario-en-Gestion-de-la-Economia-Solidaria-2026.pdf |
| Técnico Universitario en Guianza e Interpretación Turística (solo Campus Atlántida) | `tecnico-guianza-interpretacion-turistica.json` | 27 (+1 práctica) | 104 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/C.-Atlantida-Tecnico-Universitario-Guianza-e-interpretacion-Turistica-2025.pdf |

† Matemática: el plan no viene por períodos sino por bloques (obligatorias, optativas, formación básica, avanzada y orientada). `periodos` trae el tronco común (35 asignaturas / 134 UV); las 4 orientaciones (Ingeniería Matemática, Estadística, Informática, Sistemas de Operaciones; 9 asignaturas de 4 UV c/u) van detalladas en `notas`. 35+9=44 y 134+36=170 cuadran con el total impreso, pero el requisito de MM-700 dice "más 8 asignaturas de la orientación" (con 8 daría 43/166). Requisito huérfano en orientaciones: MM-407.

‡ Física: el PDF no imprime totales; 45/184 es conteo y suma de la tabla, sin Optativa II (UV y requisito en blanco, `uv=null`). El último bloque se rotula "NOVENO PERIODO" por segunda vez (es el décimo). 6 orientaciones de optativas (2 asignaturas de 5 UV c/u) detalladas en `notas`. Duración: PDF 5 años, oferta 4.0 años.

§ Microbiología: `periodos` y totales son el tronco común de 3 años (40 asignaturas, como dice la nota impresa en cada orientación; 153 UV suma de tabla, el PDF no imprime total general). Recorridos completos: Análisis Clínico 56/192, Industrial 48/185, Veterinaria 49/186, detallados período por período en `notas`, sin contar el año de Servicio Social (Clínica) ni la práctica de 800 h (Industrial/Veterinaria). Anomalías: requisito "MM-138" inexistente en MB-190 y "MB190" sin guion en MB-240.

¶ Geología: sin totales impresos; 57/230 es conteo y suma, sin GEO-246 Geomática ni Seminario de Tesis (UV en blanco, `uv=null`). El bloque 11 se rotula "DÉCIMO PERÍODO" por segunda vez. Optativas GEO-XX11/GEO-XX12 repetidas y requisito "*" con 4 orientaciones nombradas pero sin asignaturas detalladas en el PDF. Requisitos huérfanos: BI-211, GEO-255. Duración: PDF 4 años, oferta 5.0 años.

Otras anomalías (detalle en `notas` de cada JSON): Biología — requisitos huérfanos QQ-214, RR-174 y BI-410 (este último también requisito de varias optativas especializantes, detalladas por área en `notas`; BI-542 cita "BI-4010"), práctica sin UV en el décimo tercer período, duración PDF 5 años vs oferta 5.5; Ingeniería en Ciencias Acuícolas — totales impresos 48/201 pero la tabla lista 50 filas (3 electivas "**" sin nota al pie, 2 sin UV), requisito huérfano CF-104, es el plan más viejo de la facultad (marzo 2024, el enlazado en la oferta); Metalurgia — código "MM211" sin guion y requisito huérfano CME-0115; Meteorología — la oferta la marca "No Disponible" pero enlaza el PDF, práctica en dos tramos (150 h + 250 h) fuera del total impreso 25/106, que cuadra exacto; Gestión y Calidad del Agua — la pág. 1 declara 100 créditos pero la tabla suma 102; Acuicultura — el archivo se llama 2026 pero la revisión impresa es marzo 2025; Gestión de la Economía Solidaria — la tabla salta del cuarto al "SEXTO PERÍODO" sin quinto, pero los 90 CA cuadran con lo declarado; Guianza e Interpretación Turística — la pág. 1 declara 94 créditos pero la tabla suma 104 CA (27 asignaturas sí cuadran), el archivo se llama 2025 pero la revisión impresa es marzo 2026.

Nota de criterio: en los técnicos `total_asignaturas` cuenta solo asignaturas codificadas y la práctica va como registro extra sin código/UV en su período, igual que en varios técnicos de Ingeniería; en Matemática y Microbiología los totales son los del tronco común impreso/declarado con las orientaciones en `notas`. Requisitos textuales van con `requisitos=[]` y el texto en `notas`; UV en blanco va `uv=null` con nota. Nada se inventó ni se corrigió en silencio.

Ninguna carrera de grado de la facultad quedó sin plan. Los 13 planes de la lista oficial se encontraron y extrajeron con confianza, con las anomalías documentadas en cada JSON.

## Facultad de Ciencias Químicas y Farmacia

Facultad agregada el 2026-12-13 según la lista oficial de la oferta académica (https://www.unah.edu.hn/oferta-academica). En esa lista la facultad (registrada allí como «Química y Farmacia») tiene **una sola carrera de grado** y ningún técnico universitario: Licenciatura en Química y Farmacia (presencial, solo CU — Ciudad Universitaria —, 5.0 años, PHUMA 850, compite por cupo). Sus otras dos entradas en la oferta son posgrados y se excluyeron con el mismo criterio que en las demás facultades: Maestría en Farmacia Clínica y Maestría en Tecnología y Control de Medicamentos.

El plan se extrajo del PDF VOAE oficial enlazado en la oferta (descargado en `../fuentes/quimica-y-farmacia.pdf`), con lectura visual de la tabla (página 2 renderizada) y verificación de sumas, duplicados y requisitos huérfanos. El PDF no imprime totales por período ni de la carrera: todos los totales son sumas de la tabla.

| Carrera | Archivo | Asignaturas | UV | Revisión | Fuente |
|---|---|---:|---:|---|---|
| Licenciatura en Química y Farmacia | `quimica-y-farmacia.json` | 41† | 184† | junio 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Quimica-y-Farmacia-2026.pdf |

† 41 asignaturas / 184 UV es el **tronco común** (primer a décimo período, sumas por período 16+17+18+18+18+19+17+21+21+19), que es lo que trae `periodos`. Tras el tronco el estudiante sigue una de tres orientaciones de dos períodos, detalladas completas (código, asignatura, UV y requisito) en el campo `notas` del JSON. Recorridos completos sin optativas de orientación: **Farmacia** 50 asignaturas / 228 UV (orientación 9 / 44), **Tecnología de Alimentos** 50 / 224 UV (9 / 40) y **Química** 51 / 226 UV (10 / 42). Cada orientación lista además 2 optativas de 3 UV; el PDF no indica cuántas deben aprobarse, por lo que no se incluyeron en los recorridos. El título a obtener es Doctor(a) en Ciencias Químicas y Farmacia; en el PDF la carrera se titula «Licenciatura en Ciencias Químicas y Farmacia». La práctica profesional (800 horas de Práctica Profesional Supervisada) no aparece como asignatura ni como período en la tabla: es requisito de graduación junto con el Seminario de Investigación (TF-008, en el segundo período de cada orientación, con los requisitos por índice académico del Acuerdo CU-0-049-04-2009 transcritos en `notas`).

### Anomalías (detalle en `notas` del JSON)

- **Código duplicado** en la Orientación Química: QQ-512 figura para Química Inorgánica II (primer período) y para Fisicoquímica II (segundo período); se conservó tal como está impreso.
- Códigos con formato irregular impreso, normalizados y documentados: requisito `MM212` de QQ-218, `MB- 311` y `CQ- 321` con espacio, optativa `TF528` sin guion (Farmacia).
- Las 4 optativas del tronco común (Lenguas Extranjeras, Ciencias Naturales, Campo de Humanidades, Arte o Deporte) no traen código; se registraron con `codigo` vacío. Ninguna UV en blanco en todo el plan.
- MB-311 imprime su requisito como `QQ-213/BI-121` con barra, sin aclarar si es «y» u «o»; se registraron ambos códigos.
- CQ-414 Química Analítica IV (séptimo período) exige QQ-333 Química VI, del mismo séptimo período. Sin requisitos huérfanos en el tronco común.
- Grafías impresas conservadas: «Farmacotécnia II» con tilde frente a «Farmacotecnia I/III/IV» sin ella, «Calculo II», «Termodinamica Química», «TecnologíadelAzucar» sin espacios, «Industria Alimentaría» (Química) frente a «Alimentaria» (Tecnología de Alimentos), encabezado «ORIENTACIÓN TECNOLOGIA DE ALIMENTOS» sin tilde y la «ó» tras QQ-527 Química de los polímeros, que sugiere elegir entre esa optativa y QQ-520 Química Agrícola.
- La duración impresa es 5 años, pero la tabla lista 10 períodos de tronco común más 2 de orientación; el PDF no aclara la equivalencia.

### Carreras ya existentes relacionadas (no repetidas ni modificadas)

- `licenciatura-quimica-industrial.json` — Licenciatura en Química Industrial (46 asignaturas / 193 UV, revisión marzo 2024). Ojo: en la oferta académica pertenece a la **Facultad de Ingeniería** (centro C.Cortes), no a Ciencias Químicas y Farmacia.
- `ingenieria-quimica.json` — Ingeniería Química (59 / 237, marzo 2026), Facultad de Ingeniería.
- `ingenieria-quimica-industrial.json` — Ingeniería Química Industrial, plan anterior (56 / 213, marzo 2024), Facultad de Ingeniería.

Ninguna carrera de grado de la facultad quedó sin plan: la única licenciatura se encontró y extrajo completa, y no hay técnicos universitarios de la facultad en la oferta.

## Facultad de Ciencias Jurídicas

Oferta oficial consultada en https://www.unah.edu.hn/oferta-academica (2026-12-13): la facultad tiene **una sola carrera de grado** (Licenciatura en Derecho, presencial/virtual, centros CU y C.Cortes) y ningún técnico universitario. Las demás entradas de la facultad en la oferta son 6 maestrías (Derecho Marítimo y Gestión Portuaria, Derecho Mercantil, Derechos Humanos y Desarrollo, Ciencia Política y Gestión Estatal, Derecho Constitucional, Derecho Penal y Procesal Penal), excluidas por ser posgrados.

| Carrera | Archivo | Asignaturas | UV (CA) | Revisión | Fuente |
|---|---|---:|---:|---|---|
| Licenciatura en Derecho | `derecho.json` (PDF: `../fuentes/derecho.pdf`) | 63 | 216 | última revisión marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Derecho-2026.pdf |

### Anomalías y notas

- **Totales no impresos:** el PDF VOAE no imprime totales por período ni generales; 63 asignaturas y 216 CA son la suma de la tabla transcrita. Sumas por período: 23, 23, 23, 23, 20, 20, 20, 20, 20, 24, y sin CA impreso en el décimo primer período ni en los módulos 12–13.
- **UV en blanco (`uv: null`, 8 registros):** las 6 Prácticas Simuladas del décimo primer período (CDE-5611 a CDE-6111) y la Práctica Profesional Supervisada de los módulos décimo segundo y décimo tercero; el PDF no imprime CA ni horas para ellas.
- **Sin código (`codigo: ""`, 6 registros):** las 4 optativas (Lenguas extranjeras, Humanidades, Artes y Deportes, Ciencias Naturales; 3 CA c/u) y la Práctica Profesional Supervisada de ambos módulos.
- **Requisitos textuales** (registrados con `requisitos: []` y texto literal en `notas` del JSON): CDE-5210 Seminario de Investigación — «Según el acuerdo CU-0-049-04-2009.»; cada Práctica Simulada — «Haber cursado y aprobado todos los espacios de aprendizaje generales, optativas» (truncado así en el PDF). Los módulos de práctica no imprimen requisito.
- **Discrepancia oferta vs. PDF:** la oferta indica duración 5.0 años e índice PHUMA 800; el PDF dice 14 semestres / 5 años y medio (con vacacionales/intensivos), ingreso 900 puntos PAA y título «Licenciatura en Ciencias Jurídicas con el titulo de Abogado». La tabla muestra 11 períodos + 2 módulos de práctica. Disponible en UNAH Ciudad Universitaria y UNAH Cortés.
- **Grafías del PDF conservadas** (detalle en `notas`): p. ej. «Optativa de Lenguas extranjeras», «Derecho penal parte general», «MODULO» sin tilde, y «Consultoriojurídico» sin espacio en el módulo 12 (normalizado en el nombre). Los códigos CDE saltan el número de las optativas (no hay CDE-1202, CDE-1803 ni CDE-2404 impresos).
- **Verificación:** script independiente sobre el JSON — conteos y sumas por período coinciden con los totales declarados, sin códigos duplicados y sin requisitos huérfanos; cruce de códigos contra el texto extraído del PDF completo (CDE-4408 y CDE-6111 van pegados al nombre en el PDF, confirmados visualmente; EO-023 y BI-130 solo aparecen como optativas preferibles dentro del nombre).
- Ningún plan de grado/técnico quedó sin encontrar o sin extraer.

## Facultad de Odontología

Facultad completa recolectada el 2026-12-13 según la lista oficial de la oferta académica de la UNAH (https://www.unah.edu.hn/oferta-academica): **una sola carrera de grado** y ningún técnico universitario. La única entrada con facultad «Odontología» es la Licenciatura en Odontología (oferta-academica/carrera/28, presencial, compite por cupo, PHUMA 1000), impartida en Ciudad Universitaria (CU) y Campus Cortés (C.Cortes), con duración de 6.0 años según la oferta. No aparecen otras licenciaturas ni técnicos de la facultad (p. ej. no hay técnico en higiene/asistencia dental en la oferta); los posgrados/especialidades quedaron excluidos por encargo. El título a obtener según el trifolio VOAE es Doctor en Cirugía Dental (la carrera se lista como Odontología, no como «Cirugía Dental»).

| Carrera | Archivo | Asignaturas | UV | Revisión | Fuente |
|---|---|---:|---:|---|---|
| Licenciatura en Odontología | `odontologia.json` | 64 | 288 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Odontologia-2026.pdf |

PDF descargado en `../fuentes/odontologia.pdf` (trifolio VOAE de 2 págs., «última revisión marzo 2026»). Duración según el PDF: «5 Años y 1 año de Servicio Social»; la tabla trae 11 períodos. El año de Servicio Social es requisito de graduación y no viene como período ni asignatura en la tabla, así que no se agregó como período. El PDF no imprime total general: 64 asignaturas (60 con código + 4 optativas sin código del tercer período) y 288 UV son la suma de la tabla; los totales impresos por período (26, 21, 16, 31, 25, 22, 23, 28, 29, 34, 33) cuadran todos con la suma de sus filas.

Anomalías (detalle en `notas` del JSON; nada se corrigió en silencio):

- Requisitos textuales transcritos tal cual: CIE-579 «Asignaturas IX Periodo, MIE-315», CEE-589 «Asignaturas IX Periodo», GOE-621 y CIE-641 «Asignaturas X Periodo».
- Requisitos huérfanos/mal impresos, tal cual: PRE-387 pide «PE-326» (inexistente; presumiblemente OPE-326), OPE-397 pide «CBE356» (sin guion), ESE-407 pide «SEE-340» (inexistente; Semiología es SEE-346), ORE-539 pide «PRE-548» (inexistente; Prótesis Removible II es PRE-458), BQ-111 y HEE-234 piden «EL 111» (con espacio; existe EL-111).
- «Protesis Removible I» (PRE-387) sin tilde tal como se imprime; separadores irregulares (`;` en octavo período, `.` en «PAE-529.ORE-539») normalizados solo como separadores.

Ninguna carrera de grado de la facultad quedó sin plan.

## Facultad de Ciencias Espaciales

Facultad completa agregada el 2026-12-13 según la lista oficial de la oferta académica (https://www.unah.edu.hn/oferta-academica): 4 licenciaturas + 2 técnicos universitarios, todos en Ciudad Universitaria (CU), ninguno solo en centro regional. Excluidos por ser posgrado: Maestría en Ordenamiento y Gestión del Territorio (listada en la oferta) y Maestría en Astronomía y Astrofísica y Especialidad en Aplicaciones de Sistemas de Aeronaves de Pilotaje a Distancia (posgrados de la facultad). La oferta lista además "Licenciatura en Ciencia y Tecnología de la Información Geográfica" (singular) y "Licenciatura en Ciencia y Tecnologías de la Información Geográfica" (plural) como entradas separadas con la misma duración (4 años): es la misma carrera, un solo plan canónico (`ciencia-tecnologias-informacion-geografica`); el PDF VOAE usa el singular en el título del plan y el plural en el título a obtener.

| Carrera | Archivo | Asignaturas | UV | Revisión | Fuente |
|---|---|---:|---:|---|---|
| Licenciatura en Astronomía y Astrofísica | `astronomia-astrofisica.json` | 48 | 180 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Astronomia-y-Astrofisica-2026.pdf |
| Licenciatura en Astronomía Cultural | `astronomia-cultural.json` | 55 | 213† | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Astronomia-cultural-2026.pdf |
| Licenciatura en Ciencia y Tecnologías de la Información Geográfica | `ciencia-tecnologias-informacion-geografica.json` | 49 | 200 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Ciencia-y-Tecnologia-de-la-Informacion-Geografica-2026.pdf |
| Licenciatura en Operaciones Aeronáuticas | `operaciones-aeronauticas.json` | 49 (+1 práctica) | 184 | marzo 2026 | https://www.unah.edu.hn/assets/Admisiones/plan-de-estudios/Operaciones-Aeronauticas-2026.pdf |
| Técnico Universitario en Sistemas de Información Geográfica con Énfasis en Catastro | `tecnico-sistemas-informacion-geografica-catastro.json` | 24 | 98 | marzo 2024 | https://daft.unah.edu.hn/dmsdocument/19451-sistema-de-informacion-geografica-con-enfasis-en-catastro-pdf |
| Técnico Universitario en Operaciones de Vuelo | `tecnico-operaciones-vuelo.json` | 26 (+1 práctica) | 97 | marzo 2024 | https://daft.unah.edu.hn/dmsdocument/20144-operaciones-de-vuelo-2024-pdf |

† Astronomía Cultural: carrera nueva (inició III PAC 2026). El PDF no imprime total general; 55 asignaturas / 213 UV es la suma de filas. Inconsistencia del PDF: el segundo período imprime "Total de créditos 16" pero sus filas suman 18 (MM-211 Vectores y Matrices impreso con 5 UV; vale 3 en otros planes de la facultad), así que los totales impresos por período suman 211. Se transcribió tal cual, sin corregir.

Anomalías por carrera (detalle en `notas` de cada JSON; nada se inventó ni se corrigió en silencio):

- **Astronomía y Astrofísica**: totales impresos 48/180; la tabla lista 50 registros / 186 UV porque el décimo cuarto período ofrece 4 electivas de 3 UV de las que se eligen 2. Requisitos textuales ("Todas las asignaturas de período XII/XIII/XIV", "Deporte o Arte", "Inglés I"); códigos AFF-211 y AFF-321 (con FF); requisitos huérfanos EG-025 y FS-421, y "FS321" sin guion; columna UV del séptimo período desplazada hacia arriba (asignada por orden: 3, 4, 5, 4). Práctica de 800 h solo como requisito de graduación.
- **Astronomía Cultural**: optativas/electivas con código impreso "Variable" (codigo vacío); códigos AC de 4 dígitos desde el décimo período; requisitos sin guion AC164, AC215, AC4611, AC4812, AC4912; AC-5113 Práctica de Campo de 16 UV como único espacio del décimo tercer período; requisito textual de AC-5515 ("3 clases electivas por seleccionar"). Práctica supervisada de 800 h solo como requisito de graduación.
- **Ciencia y Tecnologías de la Información Geográfica**: totales impresos 49/200; la tabla lista 54 registros / 219 UV con todas las opciones de Electiva 1, 2, 3 y 4 (eligiendo una de cada grupo cuadra con lo impreso; la nota impresa solo menciona electivas I, II y III). Encabezado "NOVENO PRIMER PERÍODO"; grafías "Filisofía", "Catrasto II", "Intriducción al CAD", "Redación General"; requisito "cTE-132" con minúscula; HN-101 en la tabla pero CTE-311 pide HH-101 (huérfano). Práctica de 800 h solo como requisito de graduación.
- **Operaciones Aeronáuticas**: créditos en C.A; sin total general impreso, 49 asignaturas / 184 CA es suma de filas y de totales por período; práctica N/A de 0 CA en el décimo tercer período (50 registros en `periodos`); optativas "Variable"; requisito textual de OAE-2112 (170 CA cursados); "EspañolGeneral" sin espacio; la oferta dice 4.0 años y el PDF 4 ½ incluyendo práctica.
- **Técnico en Sistemas de Información Geográfica con Énfasis en Catastro**: totales impresos 24/98 cuadran exactos; "Filisofía", "Redación General"; HN-101 en la tabla pero CTE-311 pide HH-101 (huérfano, mismo error que la licenciatura). Práctica de 400 h solo como requisito de graduación. Plan más viejo de la facultad junto con Operaciones de Vuelo (revisión marzo 2024, el más reciente localizado; no hay versión 2025/2026).
- **Técnico en Operaciones de Vuelo**: créditos en C.A; sin total general impreso, 26 asignaturas / 97 CA es suma de filas y de totales por período; práctica N/A de 0 CA en el séptimo período (27 registros en `periodos`); requisitos textuales "Haber cursado 83 C.A." en TOV-026/036/046; la oferta dice 2.0 años y el PDF 2 ½ incluyendo práctica.

Ninguna carrera de grado o técnico de la facultad quedó sin plan. Verificación independiente con script: conteos, sumas UV por período y totales, duplicados (ninguno), requisitos huérfanos (solo los documentados arriba) y requisitos que no fueran de períodos anteriores (ninguno).

## Pendientes para luego

- Carreras de centros regionales no adscritas a una facultad (p. ej. Técnico Universitario en Agroexportación).
- Orientación en Francés de Lenguas Extranjeras: su PDF VOAE no se localizó en dominios unah.edu.hn; la ficha enlaza solo el de Inglés, que es el extraído.
