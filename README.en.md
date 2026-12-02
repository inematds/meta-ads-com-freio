# Meta Ads with brakes

[![Meta Ads with brakes](guia/assets/banner-en.jpg)](https://inematds.github.io/meta-ads-com-freio/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

**You want Claude to run your business's ads on Facebook and Instagram without burning your money.**
This free kit shows how to connect Claude to Meta's Ads Manager with brakes: before you spend, you work out your
**cut-off number** (how much a customer can cost you); Claude only reads and suggests, everything it creates starts
paused, and a **judge with fixed rules** says what to pause, watch or scale, with no guesswork. A check against your
**cash register** shows what really sold. It works for anyone with a store, clinic, course or service who advertises
(or wants to advertise) on Meta. You need Claude (the Meta connector is official) and an ad account.

## 📖 User guide

Full guide (landing + step by step, no commands): **https://inematds.github.io/meta-ads-com-freio/guia/en/**

## How to start (no manual installing)

Open Claude Code or Codex in a folder of yours and paste:

> Read the repository https://github.com/inematds/meta-ads-com-freio (the README, the `projeto-claude` folder and
> the `pedidos` folder). The kit files are in Portuguese; talk to me in English. Then ask me the questions in
> `projeto-claude/NEGOCIO.md` about my business, one at a time, and work out my cut-off number with me using
> `ferramentas/freio.py corte` (show the math). Tell me, in plain language, how much a customer can cost me, how much
> I decided to pay, and what the rules are for deleting, keeping and scaling. Don't touch any ad and don't install
> anything before my yes. With my yes: fill in `NEGOCIO.md` and `INSTRUCOES.md` with my numbers and run the judge on
> the report I export from Ads Manager.

## What's in the kit

| Piece | What it's for |
|---|---|
| `ferramentas/freio.py corte` | works out the ceiling per customer, the target cost, the cut-off rules and the minimum budget |
| `ferramentas/freio.py juiz` | reads the ads report (CSV) and gives a verdict per ad: PAUSAR (pause), FADIGA (fatigue), VIGIAR (watch), VENCEDOR (winner), CANDIDATO (candidate), MANTER (keep) or CEDO (too early) |
| `ferramentas/freio.py funil` | shows at which step (click, visit, checkout, purchase, follow-up) you lose the most people and where to act first |
| `ferramentas/freio.py caixa` | matches what Meta says it sold with what came into your cash register, by campaign |
| `ferramentas/freio.py relatorio` | combines judge + cash check into a daily report, always in the same format |
| `ferramentas/freio.py diario` | logs each change with the reason and the date to look again (+72 h) |
| `projeto-claude/INSTRUCOES.md` | the rules and brakes to paste into a project's instructions in Claude |
| `projeto-claude/NEGOCIO.md` | ideal customer, offer and path to the sale: what Claude needs to know about your business |
| `pedidos/` | ready-made prompts to paste into Claude, one per stage (00 number → 10 30-day plan) |
| `CHECKLIST-ANTES-DE-ATIVAR.md` | the 7 checks before the only step that spends |
| `projeto-claude/aprendizados.md` | what worked and what was rejected, so the next round doesn't repeat mistakes |
| `exemplos/` | a made-up cosmetics store: ads report, cash register and the daily report that comes out of them |

## The judge's rules

| Rule | Default value | Why |
|---|---|---|
| 72 sacred hours | nothing changes in the first 72 h | Meta is learning who to show the ad to; every change starts over from zero |
| Pause with no conversion | spent 2× the target cost with none | no exceptions: the idea didn't work and it was cheap to find out |
| Pause expensive | cost above 2.5× the target, with 4+ conversions | it converts, but loses money; with 2 or 3 conversions it's still noise |
| Watch | cost above 2× the target, without enough data to pause | keep an eye on it, don't touch |
| Winner | 5+ conversions, cost ≤ target and CTR > 1% | before that it's a candidate, and candidates get no extra budget |
| Fatigue | frequency > 3 in 7 days | the audience has seen it too much: variations of the same angle, not more budget |
| Scaling | ad set with 15–20 conversions → scale campaign; +20% every 3 days | raising it all at once makes Meta relearn |
| Weekend | just take notes; decide on a business day | impulse changes, based on a single day, are costly |

All rules live in `meu-numero.json` (key `regras`) and can be adjusted to your business.

---

## Technical setup

### Prerequisites

- Python 3.9+ (standard library only; nothing to install).
- To connect Claude to your ads: the **official Meta Ads connector** in Claude (Meta's MCP server,
  `https://mcp.facebook.com/ads`, launched in open beta in April 2026; you log in with Facebook and choose the
  portfolio and accounts you allow). Claude's free plan allows one custom connector.
- An ad account in Business Manager (page, Instagram and pixel already connected).

### Run with the example

```bash
git clone https://github.com/inematds/meta-ads-com-freio && cd meta-ads-com-freio
python3 ferramentas/freio.py corte --ticket 180 --custo-servir 81 --fatia 40 --vendas-dia 5 --saida exemplos/meu-numero.json
python3 ferramentas/freio.py juiz exemplos/anuncios.csv --numero exemplos/meu-numero.json --hoje 2026-12-02
python3 ferramentas/freio.py caixa exemplos/caixa.csv exemplos/anuncios.csv
python3 ferramentas/freio.py relatorio exemplos/anuncios.csv exemplos/caixa.csv --numero exemplos/meu-numero.json --hoje 2026-12-02
```

Expected report output: [`exemplos/relatorio-exemplo.md`](exemplos/relatorio-exemplo.md): 2 to pause,
1 with fatigue, 1 being watched, 1 winner, 2 candidates, 1 keep and 1 too early.

```bash
python3 ferramentas/freio.py funil clique=10600 visita=3500 pagamento=500 compra=120
# most people lost between click and visit (7,100): check the page speed on mobile
```

### With your own numbers

```bash
# 1. the number (don't know the cost to serve? use --margem 55 instead of --custo-servir)
python3 ferramentas/freio.py corte --ticket 300 --vida 600 --custo-servir 240 --fatia 50 --vendas-dia 5
#    if the ad measures leads/appointments and not purchases: --fechamento 20 (20% of leads become customers)

# 2. export from Ads Manager (ad level) a CSV with: campaign name, ad name,
#    start date, amount spent, results, CTR (link click-through rate) and frequency
python3 ferramentas/freio.py juiz relatorio-meta.csv

# 3. your sales spreadsheet as CSV with: date, amount, utm_campaign (the name of the campaign that brought the sale)
python3 ferramentas/freio.py relatorio relatorio-meta.csv caixa.csv --saida relatorio-hoje.md

# 4. every change you approve
python3 ferramentas/freio.py diario "pausei LAB_presente_video3" "custo 110 > 99 com 2 conversões"
```

The CSV reader accepts Ads Manager headers in Portuguese, Spanish and English, `,` or `;` as separator, and numbers
like `1.234,56` or `1,234.56`. With no CTR column, it calculates clicks ÷ impressions; with neither, no ad gets past
candidate.

### Tests

```bash
python3 -m unittest discover -s testes -v     # 29 tests
```

They cover: the number's math (an English school example: 600 − 240 = 360 ceiling, 180 target), the exact limits of
each rule (72 h, 2× with no conversion, 2.5× with 4 conversions, watch above 2×, 5 conversions + CTR > 1%),
fatigue, numbers `10.600`/`1.234,56`/`1.50`, Spanish headers with `;`, CTR calculated from clicks ÷ impressions,
funnel (both views: most people lost and narrowest step), matching with the cash register (coverage above and
below 100%), identical report across two runs, weekend warning and the log.

### What the kit does NOT do

- It doesn't talk to Meta on its own: Claude reads and creates (always paused) through the official connector; you
  turn things on.
- It doesn't promise sales: the rules keep you from losing money for nothing and help you keep what you learned.
- The Meta connector was not tested on a real account in this kit (see [LIMITES.md](LIMITES.md)); the prompts follow
  the public documentation and were written to work in read mode and with approval.

## The process, start to finish

| # | Step | Command / where | Who |
|---|---|---|---|
| 1 | Work out the cut-off number and write the rules | `pedidos/00-numero.md` + `freio.py corte …` | 🧠 you + Claude |
| 2 | Fill in the business and create the project in Claude | `projeto-claude/NEGOCIO.md` + `INSTRUCOES.md` | 🧠 you |
| 3 | Connect the Meta Ads connector (read) and set the brakes | `pedidos/01-conectar.md`, `02-freios.md` | 🧠 you + Claude |
| 4 | First funnel diagnosis, without changing anything | `pedidos/03-diagnostico.md` + `freio.py funil` | 🤖 Claude + ⚙️ script |
| 5 | Build test lab, scale and retargeting (all paused) | `pedidos/04-estrutura.md` | 🤖 Claude → 🧠 you turn on |
| 6 | Creatives by angle and upload ads paused | `pedidos/05-criativos.md`, `06-subir.md` + `CHECKLIST-ANTES-DE-ATIVAR.md` | 🤖 Claude → 🧠 you turn on |
| 7 | Measure against the cash register | `freio.py caixa` + `pedidos/07-medir.md` | ⚙️ script + 🤖 Claude |
| 8 | Judge: pause, watch, scale | `freio.py juiz` + `pedidos/08-juiz.md` | ⚙️ script → 🧠 you approve |
| 9 | Scheduled daily report + change log | `pedidos/09-piloto.md` + `freio.py relatorio/diario` | ⚙️ scheduled task → 🧠 you |
| 10 | 30-day plan: test, learn, scale, don't tinker out of boredom | `pedidos/10-plano-30-dias.md` | 🧠 you |

## More free INEMA projects about Meta

This kit handles your ad money after the ad exists: how much to spend, what to pause, and what to scale. The others cover what comes before and around it. An order that works: understand the algorithm, create the ad, put the brake on spending, and keep your content going out.

| Project | What it is | Type | Use it when |
|---|---|---|---|
| [hack7meta](https://inematds.github.io/hack7meta/) (in Portuguese) | How the Instagram and Facebook algorithm chooses what to show, and how to plan and produce content for it. | Course | You want reach without paying for ads. |
| [viralads](https://inematds.github.io/viralads/en/) | Find ads that are already selling, understand why they work, and recreate your own with AI. | Course | You don't know what to advertise or from what angle. |
| [curso-videos-ads](https://inematds.github.io/curso-videos-ads/en/) | Three AI video tracks: cinematic scenes, ads in the style of regular people talking about the product, and video production systems. | Course | You want to learn how to make the ad video. |
| [anunciostop](https://inematds.github.io/anunciostop/guia/en/) | Four skills for Claude Code: research what works, write scripts, check the generated video, and deliver the finished piece for Meta. | Kit | You want the ad video ready with AI, without spending credits blindly. |
| [meta-ads-com-freio](https://inematds.github.io/meta-ads-com-freio/guia/en/) (this one) | Cutoff number, everything created paused, a judge with fixed rules, and a check against the cash. | Kit | The ad is live and you want to decide with rules, without wasting money. |
| [carrossel-inema](https://inematds.github.io/carrossel-inema/guia/en/) | Claude Code skill that makes carousels and stories for Instagram and Facebook, in the right size and checked before posting. | Kit | You post content often and don't want to open a design program. |
| [timesmkt](https://github.com/inematds/timesmkt) (in Portuguese) | Five AI agents that research the market, write, generate images and videos, and prepare the campaign for social media. | System (code) | You want the whole campaign produced by agents and you know how to run a Node project. |
| [redessociais](https://inematds.github.io/redessociais/) (in Portuguese) | Publishes and schedules on 6 networks and gathers messages and comments into a single inbox. | System (code) | The content already exists and you need to publish and reply without opening each network. |
| [muse-wonder](https://inematds.github.io/muse-wonder/guia/en/) | Muse Wonder, Meta's own AI model, compared to Claude and GPT in charts, with how to use and test it. | Guide | You want to understand the AI Meta makes, not the ads. |

Course = tracks for learning. Kit = ready-to-use files for Claude or Codex. System = code to run on your computer or server. Guide = a page to read. All free and open.

## License

MIT. Free kit from [INEMA.CLUB](https://inema.club).
