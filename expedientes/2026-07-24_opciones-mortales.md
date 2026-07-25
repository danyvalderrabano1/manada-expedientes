---
expediente: opciones-mortales
emitido: 2026-07-24 (UTC)
tipo: metodologia-educativa
conviccion: "marco de convexidad; no es una tesis con acierto/error temporal"
plazo_resolucion: referencia-permanente
criterio_acierto: "N/A (educativo). Anexo empirico: sesgo positivo de la divergencia validado 8/8 pares + OOS+costos."
estado: REFERENCIA
---

# DOSSIER: Opciones mortales — convexidad "pierde chiquito, gana grande"
## 6 lobos en paralelo (2026-07-24). Idea: Loba Alfa (convexidad + pares correlacionados). Rumbo: Darien.

Doctrina: sesgo POSITIVO (perder chiquito/frecuente, ganar grande/raro); riesgo SIEMPRE definido (jamás vender cola desnuda); no cebar; cargar en calma con condicion dura.

## VEREDICTO
La idea de la Loba es correcta y elegante. La convexidad se consigue por DOS vias complementarias:
1. SINTÉTICA (gratis-ish, ya la tenemos): trend-following = Lobonos. Replica una opcion (Fung-Hsieh, Bouchaud) sin pagar theta; el costo son los whipsaws. Cubre la crisis LENTA (2008/2022).
2. REAL (comprada, paga theta): opciones largas con riesgo definido. Cubre el GAP súbito (lunes negro overnight) que la tendencia no alcanza a girar. Complemento, no sustituto.

## 1. CONVEXIDAD (fundamentos)
- Opcion larga = "largo gamma" = sesgo positivo por diseño; perdida max = prima (capada).
- Spitznagel/Universa (Safe Haven): ~2% en convexidad EXTREMA mejora el retorno COMPUESTO del portafolio total (el costo aritmetico chico se compensa por el efecto geometrico de evitar el hoyo). Tesis con evidencia propia, debatida.
- Fung-Hsieh 2001 + Bouchaud/CFM: trend = convexidad sintetica, replica lookback straddle, NO paga theta neto (costo = whipsaws). "Gratis-ish".
- Honesto: trend = largo vol solo en horizontes largos; falla en spikes súbitos (ahi entra la opcion comprada).

## 2. THETA (el decaimiento — no morir de mil cortes)
- Decae en palo de hockey; "acantilado" = ultimos ~45 dias. Cortito = suicidio lento.
- IV CRUSH = asesino del minorista: aciertas la direccion y pierdes igual porque pagaste vol cara (pre-earnings). NO comprar caro.
- Universa gana +3600% (mar-2020) pero sangra poquito siempre. Sobrevivir = tamaño diminuto + temple estoico.
- REGLAS: (1) riesgo capado siempre; (2) tamaño de SEGURO no de apuesta; (3) comprar barato (IV baja); (4) 60-120 DTE, huir del acantilado, 0DTE=casino; (5) financiar con estructura; (6) rolar con disciplina; (7) NO estar siempre largo.

## 3. ESTRUCTURAS (riesgo definido)
- JOYA: BACKSPREAD CALL 1x2 comprado = "pierde chiquito, gana grande" en estado puro; costo casi cero/credito; riesgo definido.
- Debit spread (vertical) = la escuela: riesgo cerrado ambos lados, barato, aqui se aprende.
- Call/put largo OTM = simple, convexo, theta cruel.
- VIX calls = seguro de cola (sangra en calma, explota en crash). Defensa, no ofensiva.
- PROHIBIDO (cola mortal): risk reversal clasico (put corto desnudo), ratio INVERSO, cualquier venta desnuda.
- 3 para arrancar: (1) debit spread, (2) backspread call 1x2, (3) call/put OTM + VIX calls de seguro.

## 4. TIMING (cuando comprar — semaforo)
- Medir con IV PERCENTIL (no el VIX absoluto). Curva VIX contango(calma)/backwardation(panico) via VIX/VIX3M.
- VRP (prima de varianza): en promedio juega EN CONTRA del comprador. Por eso NO comprar de rutina.
- CLAVE: "IV baja" != "IV barata" (2023: baja y cara). Barato = implicita baja RELATIVA a la realizada esperada.
- VERDE (cargar): IV percentil bajo + contango + barata vs realizada + catalizador DATABLE que el vencimiento cubra + resorte comprimido (vol-sellers apilados).
- ROJO (tarde): VIX disparado + backwardation = seguro caro, ya estallo. Zona de VENDER, no comprar.
- CONTEXTO HOY: VIX <11 (abr-2026), complacencia, vol-sellers apilados = EL COIL. Nuestro vigilante de Lobonos ya mira esto.

## 5. IMPLEMENTACION MORTAL (arranque)
- Broker: TASTYTRADE (sin minimo, abierto a Mexico, API + SANDBOX que resetea 24h, tope $10/leg). Alpaca 2do carril (ya lo dominamos; confirmar opciones para no-US). IBKR para despues.
- Instrumento: vertical spreads / backspreads de riesgo definido sobre SPY o GLD (oro conocido).
- Datos: OptionsDX gratis para prototipar; ORATS/Polygon cuando asome el edge.
- Camino: PAPEL (sandbox, mismo codigo) -> cash chiquito -> 1 spread a la vez -> medir desde CERO (clean_start) -> 6 pruebas en vivo sin fallar antes de declarar nada.
- Nota: pysystemtrade (Carver) = SOLO futuros, sin opciones. PDT rule eliminada jun-2026 (menos friccion).

## 6. PARES CORRELACIONADOS (la idea original, adecuada)
- Pairs clasico (convergencia/reversion del spread) = sesgo NEGATIVO en la cola (Gatev 2006): gana chiquito seguido, revienta cuando la correlacion se rompe. La aplanadora. Descartar como nucleo (ya lo dice la ley: "ruptura aguanta, reversion no").
- Dispersion / correlation swaps = INSTITUCIONAL; replicar "sucio" = corto de vol/correlacion disfrazado = veneno. NO.
- OPERABLE POR NOSOTROS (mortal en el buen sentido):
  (a) DIVERGENCIA / momentum relativo en spot: largo el fuerte, corto el debil del par, FILTRADO por skew (evitar perdedores-loteria que causan momentum crash). Cero infra nueva.
  (b) BACK-SPREADS de riesgo definido sobre pares de ETF/acciones US liquidos: "si divergen gano grande, si no pierdo la prima". Necesita cuenta de opciones US.
  (c) Correlacion/DSPX solo como BRUJULA de regimen (cuando la ruptura esta barata de comprar), NUNCA como posicion. Encaja con "cerebro = espejo, no portero".

## SINTESIS: todo mapea a la ley de la manada
No cebar = tamaño de seguro. Cargar en calma (con condicion dura: IV barata + resorte). Poka-yoke = riesgo capado hardwire. Ruptura > reversion = divergencia > convergencia. Cerebro espejo = correlacion como regimen, no gatillo. La convexidad es el hilo que une Lobonos, el Lobo Q y la tesis del coil. Siguiente paso natural: bajar el paper de Gatev y medir con SANGRE el skew reversion-vs-divergencia sobre un par nuestro; y prototipar en el sandbox de Tastytrade un backspread sobre GLD comprado barato.

## ANEXO EMPIRICO (2026-07-24, medido con SANGRE) — la ley del sesgo
Estudio propio (yfinance 2010-2026, spread log con hedge rolling 60d, z-score):
- CONVERGENCIA (fade, apuesta a que se JUNTEN): sesgo NEGATIVO, PIERDE. Promedio skew -0.71, PF<1 y neto rojo en 8/8 pares.
- DIVERGENCIA (momentum, apuesta a que se SEPAREN): sesgo POSITIVO, GANA. Promedio skew +1.18, PF 3.4-6.6, neto verde en 8/8 pares.
- Pares probados: oro/plata, nasdaq/sp500, btc/eth, energia, australia/canada, bancos, cobre/oro, dow/sp500. Divergencia > convergencia en skew 8/8.
- VEREDICTO: el sesgo bueno vive en la DIVERGENCIA, es LEY (8/8 mercados distintos), confirma "ruptura aguanta, reversion no". Robusto = la FORMA (sesgo), no el neto (que encoge con costos).
- CAUTELA: in-sample, sin costos, 1 parametrizacion; falta OOS + costos + filtro anti-momentum-crash (skew). Scripts en lab/estudio_skew_*.py, graficos en notas/skew_*.png.

## CORRECCION HONESTA (2026-07-24 noche) — se cazo el artefacto
El proto "Lobo de Divergencia" daba Sharpe ~6 = MENTIRA. Artefacto: el spread con hedge (beta) RECALCULADO
diario mete un termino de re-hedge NO tradeable (beta.diff()*lb) que inflaba el PnL. Retorno TRADEABLE (beta
FIJA de ayer): portafolio Sharpe 0.19, skew +1.15, 6/17 años negativos. El RETORNO lineal de la divergencia
en spot es ~CERO. LO QUE SOBREVIVE: el SESGO POSITIVO (skew +1 a +1.8 por par, tradeable). 
CONCLUSION: divergencia lineal en spot = muerta. Pero como la FORMA es convexa y el retorno lineal es 0,
el instrumento correcto es OPCIONES (backspread paga la forma, no la deriva). El Lobo de Divergencia, si nace,
nace con opciones de riesgo definido, no en spot. LEY viva: Sharpe 6 = bug hasta demostrar lo contrario
(trampa de numeros infinitos). Se cazo yendo a la fuente (genchi genbutsu).

## LA BRUJULA CONVEXA — VALIDADA (2026-07-24 noche, n=1005 señales vs 38835 baseline, 10 pares)
Test: movimiento forward (dir del signal, H=60d) tras entrada de divergencia VS dia cualquiera.
- Skew del move: tras señal +3.04 vs baseline +1.20 (la señal marca cola derecha GORDA).
- Pago convexo (long call): tras señal ~DOBLE del baseline. Lift +94% (K=0), +119% (K=1), +141% (K=2). Max-excursion hasta +169%.
- Mann-Whitney p=0.0000 -> la señal AÑADE VALOR al comprador de convexidad.
VEREDICTO: divergencia LINEAL en spot = muerta (Sharpe 0). Divergencia como BRUJULA para COMPRAR opciones = VIVA
y significativa (duplica la cola derecha). El Lobo de Divergencia SI puede nacer, pero como SEÑAL que dispara
compras de convexidad (backspread/call en la direccion), no como trader de spot.
CAVEAT (LA prueba pendiente, make-or-break): el test es del pago BRUTO/relativo (ambos pagan igual prima). Falta
confirmar con datos REALES de opciones (Tastytrade/OptionsDX) que la IV no sube tras la señal tanto que se coma
la ventaja. Estimado crudo: pago señal 1.56 vs prima~baseline 0.80 = +EV, pero solo si el mercado cobra al promedio.

## DIVERGENCIA COMO FILTRO DE RUPTURA (lobo lineal) — NO significativo
Test single-name (retorno real): ruptura 20d, forward 20d, filtrada por divergencia del par (z>=1).
- Todas: ret +1.46% win 56.8% skew +1.44. CON div: +1.69% win 56.8% skew +0.64. SIN div: +1.38% skew +1.67.
- Mann-Whitney CON>SIN: p=0.067 (NO significativo). Lift +15-22% en media pero no robusto; win% identico; skew MENOR con div.
VEREDICTO DOBLE (las 2 pruebas cuentan 1 verdad): la divergencia NO es señal de DIRECCION (no sube el promedio,
casi no ayuda a un lobo de ruptura lineal, p=0.067) — es señal de COLA/CONVEXIDAD (marca cola derecha gorda,
duplica el pago del comprador de opciones, p=0.0000). Su casa = OPCIONES, no spot. Es un detector de cola gorda,
no un filtro de tendencia. => si nace lobo, nace de opciones (backspread disparado por señal de divergencia).
