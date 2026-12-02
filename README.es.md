# Meta Ads con freno

[![Meta Ads con freno](guia/assets/banner-es.jpg)](https://inematds.github.io/meta-ads-com-freio/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

**Quieres que Claude cuide los anuncios de tu negocio en Facebook e Instagram sin quemar tu dinero.**
Este kit gratuito te muestra cómo conectar Claude al Administrador de anuncios de Meta con freno: antes de gastar, tú
calculas tu **número de corte** (cuánto puede costar un cliente); Claude solo lee y sugiere, todo lo que crea
nace en pausa, y un **juez con regla fija** dice qué pausar, vigilar o escalar — sin adivinar. Una comparación con
tu **caja** muestra lo que realmente vendió. Sirve para quien tiene tienda, clínica, curso o servicio y anuncia (o
quiere anunciar) en Meta. Necesitas Claude (el conector de Meta es oficial) y una cuenta de anuncios.

## 📖 Guía de uso

Guía completa (landing + paso a paso, sin comandos): **https://inematds.github.io/meta-ads-com-freio/guia/es/**

## Cómo empezar (sin instalar nada a mano)

Abre Claude Code o Codex en una carpeta tuya y pega:

> Lee el repositorio https://github.com/inematds/meta-ads-com-freio (el README, la carpeta `projeto-claude` y la carpeta
> `pedidos`). Después hazme las preguntas de `projeto-claude/NEGOCIO.md` sobre mi negocio, una por vez, y calcula
> conmigo mi número de corte con `ferramentas/freio.py corte` (muestra la cuenta). Dime, en lenguaje simple,
> cuánto me puede costar un cliente, cuánto decidí pagar y cuáles son las reglas de pausar, vigilar y escalar. No
> toques ningún anuncio y no instales nada antes de mi sí. Con mi sí: completa `NEGOCIO.md` e
> `INSTRUCOES.md` con mis números y corre el juez en el reporte que yo exporte del Administrador de anuncios.
> Los archivos del kit están en portugués; háblame en español.

## Qué trae el kit

| Pieza | Para qué sirve |
|---|---|
| `ferramentas/freio.py corte` | calcula el techo por cliente, el costo objetivo, las reglas de corte y el presupuesto mínimo |
| `ferramentas/freio.py juiz` | lee el reporte de anuncios (CSV) y da el veredicto por anuncio: PAUSAR (pausar), FADIGA (fatiga), VIGIAR (vigilar), VENCEDOR (ganador), CANDIDATO (candidato), MANTER (mantener) o CEDO (temprano) |
| `ferramentas/freio.py funil` | muestra en qué paso (clic, visita, pago, compra, atención) se pierde más gente y dónde tocar primero |
| `ferramentas/freio.py caixa` | cruza lo que Meta dice que vendió con lo que entró en tu caja, por campaña |
| `ferramentas/freio.py relatorio` | junta juez + caja en un reporte diario, siempre con el mismo formato |
| `ferramentas/freio.py diario` | anota cada cambio con el porqué y la fecha para volver a mirar (+72 h) |
| `projeto-claude/INSTRUCOES.md` | las reglas y los frenos para pegar en las instrucciones de un proyecto en Claude |
| `projeto-claude/NEGOCIO.md` | cliente ideal, oferta y camino hasta la venta: lo que Claude necesita saber de tu negocio |
| `pedidos/` | los pedidos listos para pegar en Claude, uno por etapa (00 número → 10 plan de 30 días) |
| `CHECKLIST-ANTES-DE-ATIVAR.md` | las 7 verificaciones antes del único paso que gasta |
| `projeto-claude/aprendizados.md` | lo que funcionó y lo que fue rechazado, para que la próxima ronda no repita errores |
| `exemplos/` | una tienda de cosméticos inventada: reporte de anuncios, caja y el reporte diario que sale de ellos |

## Las reglas del juez

| Regla | Valor por defecto | Por qué |
|---|---|---|
| 72 h sagradas | nada cambia en las primeras 72 h | Meta está aprendiendo a quién mostrar; cada cambio reinicia desde cero |
| Pausar sin conversión | gastó 2× el costo objetivo sin ninguna | sin excepción: la idea no funcionó y costó poco descubrirlo |
| Pausar caro | costo superior a 2,5× el objetivo, con 4+ conversiones | convierte, pero da pérdida; con 2 o 3 conversiones todavía es ruido |
| Vigilar | costo superior a 2× el objetivo, sin datos para pausar | se queda en observación, no se toca |
| Ganador | 5+ conversiones, costo ≤ objetivo y CTR > 1% | antes de eso es candidato, y el candidato no recibe más presupuesto |
| Fatiga | frecuencia > 3 en 7 días | el público ya vio demasiado: variaciones del mismo ángulo, no más presupuesto |
| Escala | conjunto de anuncios con 15–20 conversiones → campaña de escala; +20% cada 3 días | subir de golpe hace que Meta reaprenda |
| Fin de semana | solo anota; decide en día hábil | un cambio impulsivo, mirando un solo día, sale caro |

Todas las reglas están en `meu-numero.json` (clave `regras`) y se pueden ajustar a tu negocio.

---

## Instalación técnica

### Requisitos previos

- Python 3.9+ (solo biblioteca estándar; nada que instalar).
- Para conectar Claude a los anuncios: el **conector oficial de Meta Ads** en Claude (servidor MCP de Meta,
  `https://mcp.facebook.com/ads`, lanzado en beta abierta en abril de 2026; inicio de sesión con Facebook, tú eliges el
  portafolio y las cuentas que habilitas). En el plan gratuito de Claude cabe un conector personalizado.
- Una cuenta de anuncios en el Business Manager (página, Instagram y píxel ya conectados).

### Correr con el ejemplo

```bash
git clone https://github.com/inematds/meta-ads-com-freio && cd meta-ads-com-freio
python3 ferramentas/freio.py corte --ticket 180 --custo-servir 81 --fatia 40 --vendas-dia 5 --saida exemplos/meu-numero.json
python3 ferramentas/freio.py juiz exemplos/anuncios.csv --numero exemplos/meu-numero.json --hoje 2026-12-02
python3 ferramentas/freio.py caixa exemplos/caixa.csv exemplos/anuncios.csv
python3 ferramentas/freio.py relatorio exemplos/anuncios.csv exemplos/caixa.csv --numero exemplos/meu-numero.json --hoje 2026-12-02
```

Salida esperada del reporte: [`exemplos/relatorio-exemplo.md`](exemplos/relatorio-exemplo.md) — 2 para pausar,
1 con fatiga, 1 en vigilancia, 1 ganador, 2 candidatos, 1 para mantener y 1 demasiado temprano.

```bash
python3 ferramentas/freio.py funil clique=10600 visita=3500 pagamento=500 compra=120
# más gente perdida entre clic y visita (7.100): revisa la velocidad de la página en el celular
```

### Con tus números

```bash
# 1. el número (¿no sabes el costo de servir? usa --margem 55 en lugar de --custo-servir)
python3 ferramentas/freio.py corte --ticket 300 --vida 600 --custo-servir 240 --fatia 50 --vendas-dia 5
#    si el anuncio mide lead/agenda y no compra: --fechamento 20 (20% de los leads se vuelven cliente)

# 2. exporta del Administrador de anuncios (nivel anuncio) un CSV con: nombre de la campaña, nombre del anuncio,
#    fecha de inicio, importe gastado, resultados, CTR (porcentaje de clics en el enlace) y frecuencia
python3 ferramentas/freio.py juiz relatorio-meta.csv

# 3. tu planilla de ventas en CSV con: fecha, valor, utm_campaign (el nombre de la campaña que trajo la venta)
python3 ferramentas/freio.py relatorio relatorio-meta.csv caixa.csv --saida relatorio-hoje.md

# 4. cada cambio que apruebes
python3 ferramentas/freio.py diario "pausei LAB_presente_video3" "custo 110 > 99 com 2 conversões"
```

El lector de CSV acepta encabezados del Administrador en portugués, español e inglés, separador `,` o `;` y números
`1.234,56` o `1,234.56`. Sin columna de CTR, lo calcula por clics ÷ impresiones; sin ninguno de los dos, ningún
anuncio pasa de candidato.

### Pruebas

```bash
python3 -m unittest discover -s testes -v     # 29 testes
```

Cubren: las cuentas del número (ejemplo de una escuela de inglés: 600 − 240 = 360 de techo, 180 de objetivo), los límites
exactos de cada regla (72 h, 2× sin conversión, 2,5× con 4 conversiones, vigilar sobre 2×, 5 conversiones + CTR > 1%),
fatiga, números `10.600`/`1.234,56`/`1.50`, encabezados en español con `;`, CTR calculado por clics ÷ impresiones,
embudo (las dos miradas: más gente perdida y paso más estrecho), cruce con la caja (cobertura sobre y
bajo 100%), reporte idéntico en dos rondas, aviso de fin de semana y el diario.

### Lo que el kit NO hace

- No habla con Meta por su cuenta: quien lee y crea (siempre en pausa) es Claude mediante el conector oficial; quien activa eres tú.
- No promete ventas: las reglas evitan perder dinero sin motivo y ayudan a guardar lo que aprendiste.
- El conector de Meta no fue probado en una cuenta real en este kit (ver [LIMITES.md](LIMITES.md)); los pedidos siguen la
  documentación pública y fueron escritos para funcionar en modo lectura y con aprobación.

## El proceso, de principio a fin

| # | Paso | Comando / dónde | Quién |
|---|---|---|---|
| 1 | Calcular el número de corte y escribir las reglas | `pedidos/00-numero.md` + `freio.py corte …` | 🧠 tú + Claude |
| 2 | Completar el negocio y crear el proyecto en Claude | `projeto-claude/NEGOCIO.md` + `INSTRUCOES.md` | 🧠 tú |
| 3 | Conectar el conector de Meta Ads (lectura) y poner los frenos | `pedidos/01-conectar.md`, `02-freios.md` | 🧠 tú + Claude |
| 4 | Primer diagnóstico por embudo, sin cambiar nada | `pedidos/03-diagnostico.md` + `freio.py funil` | 🤖 Claude + ⚙️ script |
| 5 | Armar laboratorio, escala y retargeting (todo en pausa) | `pedidos/04-estrutura.md` | 🤖 Claude → 🧠 tú activas |
| 6 | Creativos por ángulo y subir anuncios en pausa | `pedidos/05-criativos.md`, `06-subir.md` + `CHECKLIST-ANTES-DE-ATIVAR.md` | 🤖 Claude → 🧠 tú activas |
| 7 | Medir con la caja | `freio.py caixa` + `pedidos/07-medir.md` | ⚙️ script + 🤖 Claude |
| 8 | Juez: pausar, vigilar, escalar | `freio.py juiz` + `pedidos/08-juiz.md` | ⚙️ script → 🧠 tú apruebas |
| 9 | Reporte diario programado + diario de cambios | `pedidos/09-piloto.md` + `freio.py relatorio/diario` | ⚙️ tarea programada → 🧠 tú |
| 10 | Plan de 30 días: probar, aprender, escalar, no tocar por aburrimiento | `pedidos/10-plano-30-dias.md` | 🧠 tú |

## Otros proyectos gratis de INEMA sobre Meta

Este kit se ocupa del dinero del anuncio una vez que ya existe: cuánto gastar, qué pausar y qué escalar. Los otros cubren el antes y lo que rodea. Un orden que funciona: entender el algoritmo, crear el anuncio, ponerle freno al gasto y mantener el contenido saliendo.

| Proyecto | Qué es | Tipo | Úsalo cuando |
|---|---|---|---|
| [hack7meta](https://inematds.github.io/hack7meta/) (en portugués) | Cómo el algoritmo de Instagram y Facebook elige qué mostrar, y cómo planificar y producir contenido para él. | Curso | Quieres alcance sin pagar anuncios. |
| [viralads](https://inematds.github.io/viralads/es/) | Encontrar anuncios que ya están vendiendo, entender por qué funcionan y recrear el tuyo con IA. | Curso | No sabes qué anunciar ni con qué enfoque. |
| [curso-videos-ads](https://inematds.github.io/curso-videos-ads/es/) | Tres rutas de video con IA: escena de cine, anuncio al estilo de gente común hablando del producto y sistemas de producción de video. | Curso | Quieres aprender a hacer el video del anuncio. |
| [anunciostop](https://inematds.github.io/anunciostop/guia/es/) | Cuatro skills para Claude Code: investiga lo que funciona, escribe guiones, revisa el video generado y entrega la pieza armada para Meta. | Kit | Quieres el video del anuncio listo con IA, sin gastar crédito a ciegas. |
| [meta-ads-com-freio](https://inematds.github.io/meta-ads-com-freio/guia/es/) (este) | Número de corte, todo creado en pausa, juez con regla fija y conciliación con la caja. | Kit | El anuncio está al aire y quieres decidir con reglas, sin gastar de más. |
| [carrossel-inema](https://inematds.github.io/carrossel-inema/guia/es/) | Skill de Claude Code que hace carruseles y stories para Instagram y Facebook, en el tamaño correcto y revisados antes de publicar. | Kit | Publicas contenido con frecuencia y no quieres abrir un programa de diseño. |
| [timesmkt](https://github.com/inematds/timesmkt) (en portugués) | Cinco agentes de IA que investigan el mercado, escriben, generan imágenes y videos y preparan la campaña para las redes. | Sistema (código) | Quieres la campaña completa producida por agentes y sabes ejecutar un proyecto Node. |
| [redessociais](https://inematds.github.io/redessociais/) (en portugués) | Publica y programa en 6 redes y reúne mensajes y comentarios en una sola bandeja de entrada. | Sistema (código) | El contenido ya existe y falta publicar y responder sin abrir cada red. |
| [muse-wonder](https://inematds.github.io/muse-wonder/guia/es/) | Muse Wonder, el modelo de IA de la propia Meta, comparado con Claude y GPT en gráficos, con cómo usarlo y probarlo. | Guía | Quieres entender la IA que hace Meta, no los anuncios. |

Curso = rutas para aprender. Kit = archivos listos para usar con Claude o Codex. Sistema = código para ejecutar en tu computadora o servidor. Guía = una página para leer. Todos gratis y abiertos.

## Licencia

MIT. Kit gratuito de [INEMA.CLUB](https://inema.club).
