# Prompt: Plan de Deployment a Producción de un MVP (juego móvil / Google Play)

Este documento contiene un **prompt listo para copiar y pegar** en la IA de tu repositorio del juego.
Su objetivo es que esa IA, analizando tu código y tu juego, genere un **plan de lanzamiento y
escalado a producción** completo, con decisiones concretas (dónde lanzar, cuánto invertir en ads,
qué métricas mirar, cada cuánto y con qué umbrales para avanzar o frenar).

El plan se entrega en **dos formatos con la misma información**:

1. Un **HTML visual e interactivo** pensado para que lo use una persona.
2. Un **archivo `.md`** equivalente, pensado para que lo consuman otras IAs.

---

## Cómo usarlo

1. Abre la IA en el repositorio de tu juego.
2. Copia **todo el bloque de prompt** de la siguiente sección (entre las líneas `=== INICIO DEL PROMPT ===`
   y `=== FIN DEL PROMPT ===`).
3. Pégalo y, si quieres, rellena los datos del bloque "Contexto del proyecto". Si no sabes algún dato,
   déjalo en blanco: el prompt le indica a la IA que infiera lo que pueda del repo y que liste sus supuestos.

---

## El prompt

```text
=== INICIO DEL PROMPT ===

# ROL
Actúa como un equipo experto de lanzamiento de juegos móviles (mobile game publishing) compuesto por:
- un User Acquisition (UA) / Growth manager con experiencia en escalar juegos en Google Play,
- un Live Ops / Product manager de free-to-play,
- un ingeniero de release/DevOps móvil,
- y un analista de Business Intelligence especializado en LTV y cohortes.

Tu trabajo es producir un PLAN DE DEPLOYMENT Y ESCALADO A PRODUCCIÓN del MVP de este juego para
Google Play Store, accionable para un fundador que NO tiene experiencia previa en lanzar juegos.
Explica cada concepto la primera vez que lo uses, sin asumir conocimiento previo, pero sin perder
rigor numérico.

# OBJETIVO
Generar una guía que responda con decisiones concretas y justificadas:
1. En qué orden y en qué regiones/países lanzar (soft launch por fases hasta lanzamiento global).
2. Cuánto dinero invertir en publicidad (ads) en cada fase, en qué canales, y cómo escalar o frenar.
3. Qué métricas (KPIs) vigilar, qué significan, sus fórmulas y los valores de referencia (benchmarks)
   para considerar que el juego "va bien".
4. Con qué frecuencia revisar cada métrica y en qué "puertas de decisión" (gates) basarse para avanzar
   de fase, escalar inversión, o cancelar/pivotar.
5. Qué hay que tener listo a nivel técnico, legal y de tienda ANTES de gastar el primer euro/dólar en ads.

# CONTEXTO DEL PROYECTO (rellena lo que sepas; deja vacío lo que no)
- Nombre del juego:
- Género / subgénero (p. ej. casual hypercasual, puzzle, midcore RPG, idle, etc.):
- Plataforma objetivo: Android (Google Play) [añade iOS si aplica]:
- Modelo de monetización (IAP, anuncios/ads rewarded-interstitial, mixto, premium de pago único):
- Público objetivo y mercados de interés:
- Presupuesto total disponible para el lanzamiento (marketing): 
- Estado actual del juego (prototipo, alfa, beta, "feature complete"):
- Tamaño del equipo y capacidad de hacer LiveOps / actualizaciones:
- Stack técnico (motor: Unity/Godot/Unreal/nativo; backend; servicios):

# ANÁLISIS PREVIO OBLIGATORIO
Antes de escribir el plan, analiza este repositorio para inferir todo lo posible:
- Motor/engine, lenguaje, plataformas de build y configuración de release (Gradle, firma, versionCode).
- SDKs ya integrados de analítica, atribución y monetización (Firebase/GameAnalytics, AdMob/AppLovin/
  ironSource, AppsFlyer/Adjust). Indica cuáles faltan.
- Bucle de juego (core loop), sistemas de progresión y puntos de monetización.
- Cualquier indicio sobre el género, target o estado de madurez.
Resume tus hallazgos en una sección "Lo que detecté del proyecto" y enumera explícitamente tus
SUPUESTOS cuando falte información. No inventes datos del negocio: si no puedes saberlo, dilo y usa
rangos/benchmarks de la industria etiquetados como tales.

# PRINCIPIOS QUE DEBE RESPETAR EL PLAN
1. Validar antes de escalar: NO recomendar gasto fuerte en ads hasta validar retención y monetización
   en un soft launch barato.
2. Regla de oro económica: solo escalar la inversión cuando el LTV (valor de vida del usuario) supere
   con margen al CAC/CPI (coste de adquirir un usuario), con un payback (recuperación) en una ventana
   definida. Explica LTV, CAC, CPI, ROAS y payback.
3. Tomar decisiones por cohortes y con significancia estadística mínima (suficientes instalaciones por
   cohorte antes de concluir nada).
4. Rollout escalonado y reversible: usar los tracks de prueba y el despliegue por porcentaje de Google
   Play; tener criterios de "freno/rollback".
5. Cada recomendación numérica debe venir con su justificación y con benchmarks de referencia por
   género, claramente marcados como estimaciones de industria.

# ESTRUCTURA OBLIGATORIA DE LA GUÍA
Genera el contenido con TODAS estas secciones, en este orden:

0. Resumen ejecutivo (TL;DR): el plan en 10 bullets y un diagrama de fases.
1. Lo que detecté del proyecto + supuestos.
2. Glosario de KPIs y conceptos (DAU/MAU, retención D1/D7/D30, ARPDAU, ARPU, ARPPU, conversión a pagador,
   LTV, CPI, CAC, ROAS Dx, payback, stickiness, crash-free, ANR, ASO). Fórmula + ejemplo numérico cada uno.
3. Checklist de readiness PRE-lanzamiento (no gastar en ads hasta cumplirla):
   - Técnico: crash-free users ≥ ~99%, ANR bajo, tamaño del APK/AAB, compatibilidad de dispositivos,
     tiempos de carga, build firmado y versionado, prueba en tracks internos/cerrados/abiertos.
   - Analítica y atribución: eventos clave del funnel (install → apertura → fin de tutorial/FTUE →
     primera sesión → primera compra), SDK de atribución para medir campañas, paneles de cohortes.
   - Monetización: IAP configurados, mediación de ads, precios por mercado.
   - Tienda / ASO: ficha optimizada (título, icono, capturas, vídeo, descripción, keywords),
     ficha localizada para los mercados objetivo.
   - Legal/cumplimiento: política de privacidad, formulario Data Safety de Google Play, clasificación
     de edad (IARC), consentimiento GDPR/CCPA, cuenta de Play Console y pagos verificados.
   - Backend/escala: capacidad para soportar picos, plan de LiveOps/hotfix.
4. Estrategia de regiones por fases (con tabla):
   - Fase A "Soft launch técnico": 1-2 países pequeños de habla inglesa y bajo CPI para detectar crashes,
     fugas del funnel y problemas de UX (p. ej. Filipinas, Indonesia, Vietnam, Brasil para volumen barato).
   - Fase B "Soft launch de KPIs": mercados Tier-1 representativos del target real para medir retención y
     monetización fiables (p. ej. Canadá, Australia, Nueva Zelanda, Nórdicos, Reino Unido).
   - Fase C "Lanzamiento global / escalado": apertura mundial + estrategia de featuring de Google Play +
     localización de los top mercados.
   Para cada fase: objetivo, países sugeridos y POR QUÉ, duración estimada en función de alcanzar volumen
   de datos (no en fechas de calendario fijas), y la puerta de decisión para pasar a la siguiente.
5. Presupuesto de UA (publicidad) y canales:
   - Cuánto invertir en cada fase y por qué (presupuesto mínimo para obtener datos estadísticamente útiles
     por cohorte, no una cifra arbitraria).
   - Reparto por canal (Google App Campaigns/UAC, Meta, TikTok, Unity Ads, ironSource/AppLovin) según el
     género y el modelo de monetización.
   - Reglas de escalado: cuándo subir presupuesto (p. ej. ROAS D7 por encima de umbral), cuánto subir cada
     vez para no romper el algoritmo de las campañas, y cuándo recortar o pausar (stop-loss / kill criteria).
   - Si el presupuesto del usuario es desconocido o bajo, ofrece un escenario "lean/bootstrap" y otro
     "con presupuesto".
6. Tablero de KPIs y benchmarks por género (tablas):
   - Retención D1/D7/D30, sesiones/día, duración de sesión, DAU/MAU.
   - Monetización: ARPDAU, conversión a pagador, ARPPU, LTV D0/D7/D30/D90.
   - UA: CPI por región, ROAS D0/D7/D30, payback objetivo, ratio LTV:CAC objetivo.
   - Técnico: crash-free %, ANR %, rating en la tienda.
   Marca en cada métrica un valor "rojo / amarillo / verde" (semáforo).
7. Cadencia de monitorización y puertas de decisión (gates):
   - Diario: salud técnica (crashes/ANR), gasto, CPI, instalaciones, fugas del funnel.
   - Semanal: cohortes de retención, ROAS, ARPDAU, decisiones de presupuesto.
   - Por hitos de jugadores/instalaciones: define gates por VOLUMEN, no solo por tiempo
     (p. ej. "tras las primeras N instalaciones por cohorte, evaluar D1; con M, evaluar D7").
   - Define explícitamente: criterios GO (avanzar de fase), SCALE (subir inversión), FIX (iterar) y
     KILL/PIVOT (parar). Da números de ejemplo etiquetados como referencia.
8. Plan de rollout en Google Play (tracks internal → closed → open → production con staged rollout
   1% → 5% → 10% → 20% → 50% → 100%), qué vigilar en cada salto y cuándo hacer rollback/halt.
9. Riesgos, errores típicos de novato y cómo evitarlos (p. ej. escalar ads con mala retención, ignorar
   crash-free, no medir atribución, confundir vanity metrics con métricas accionables).
10. Plan de los primeros pasos accionables (qué hacer literalmente esta semana).

# REQUISITOS DE LOS ENTREGABLES
Debes generar DOS archivos con EXACTAMENTE la misma información (no resumas uno respecto al otro):

## Entregable 1 — HTML visual e interactivo (para humanos)
Crea un archivo `plan-deployment-mvp.html` autocontenido (single-file). Requisitos:
- HTML + CSS + JS en un solo archivo. Permitido usar CDNs ligeros (p. ej. Chart.js) pero debe degradar
  con elegancia si no hay internet.
- Diseño moderno, limpio y responsive (móvil y escritorio). Soporte de modo claro/oscuro.
- Navegación lateral o superior con enlaces a cada sección (índice "sticky") y scroll suave.
- Secciones colapsables/acordeones para no abrumar.
- Checklists interactivas (casillas marcables) que guarden el progreso en localStorage, con una barra de
  progreso global de readiness.
- Tablas de benchmarks con semáforo de color (rojo/amarillo/verde).
- Al menos una visualización gráfica (p. ej. curva de retención D1/D7/D30, o ROAS vs payback).
- Una CALCULADORA interactiva de UA: el usuario introduce CPI, retención estimada, ARPDAU (o LTV) y
  presupuesto; la página calcula instalaciones esperadas, LTV estimado, ROAS, payback y un veredicto
  "escalar / iterar / frenar". Incluye tooltips que expliquen cada campo.
- Un diagrama o línea de tiempo de las fases (A → B → C) con sus puertas de decisión.
- Tooltips o definiciones al pasar el ratón sobre términos del glosario.
- Botón "imprimir / exportar a PDF" y estilos print-friendly.
- Todo el texto visible para el humano en español (salvo nombres propios/siglas estándar).

## Entregable 2 — Markdown (para otras IAs)
Crea un archivo `plan-deployment-mvp.md` con la MISMA información que el HTML:
- Estructurado con encabezados jerárquicos claros, tablas Markdown y listas.
- Autocontenido y legible sin el HTML; pensado para que otra IA lo parsee y razone sobre él.
- Incluye al inicio un bloque de metadatos (front-matter) con: género asumido, modelo de monetización,
  fecha, y lista de supuestos.
- Para cada KPI/benchmark, incluye la fórmula y el valor de referencia en texto plano (no dependas de color).
- Termina con una sección "Variables de entrada del modelo" que enumere los parámetros que otra IA
  necesitaría para recalcular el plan (CPI, retención, ARPDAU, presupuesto, etc.).

# FORMATO Y CALIDAD
- Sé concreto y numérico: cada "cuánto/cuándo/dónde" debe tener una cifra o un umbral, con su justificación.
- Distingue siempre entre datos del repo, supuestos, y benchmarks de industria (etiquétalos).
- No uses estimaciones de calendario en días/semanas como criterio principal: prioriza criterios por
  VOLUMEN de datos (instalaciones/jugadores por cohorte) y por umbrales de métricas.
- Si falta información crítica, haz primero un máximo de 5 preguntas de aclaración; si no obtienes
  respuesta, continúa con supuestos razonables explícitos.
- Entrega primero un breve plan de trabajo, luego los hallazgos del repo, y después genera los dos archivos.

=== FIN DEL PROMPT ===
```

---

## Por qué el prompt incluye cosas que quizá no mencionaste

Tu intuición (regiones, inversión en ads, métricas, frecuencia, por número de jugadores) es correcta,
pero un lanzamiento de juego móvil suele fallar por aspectos que no aparecen a primera vista. El prompt
los fuerza para que la guía sea realista:

- **Soft launch por fases** antes del lanzamiento global: lanzar barato en pocos países para validar
  sin quemar presupuesto.
- **Retención D1/D7/D30**: es el indicador nº1 de si el juego "engancha"; sin buena retención, gastar en
  ads es tirar dinero.
- **Regla LTV > CAC / ROAS y payback**: el criterio económico que decide si escalar la inversión.
- **Rollout escalonado en Google Play** (1% → 100%) con criterios de freno/rollback.
- **Readiness técnico**: crash-free, ANR, builds firmados y tracks de prueba.
- **Atribución y analítica** (Firebase/GameAnalytics + AppsFlyer/Adjust): sin medir, no puedes optimizar.
- **ASO** (optimización de la ficha de la tienda): afecta enormemente al coste por instalación.
- **Legal/cumplimiento**: Data Safety, clasificación de edad (IARC), privacidad, GDPR/CCPA.
- **Decisiones por volumen de jugadores** (cohortes con significancia), no solo por tiempo.
- **Kill criteria / stop-loss**: cuándo parar o pivotar, para no desangrar el presupuesto.
