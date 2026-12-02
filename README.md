# Meta Ads com freio

[![Meta Ads com freio](guia/assets/banner.jpg)](https://inematds.github.io/meta-ads-com-freio/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

**Você quer que o Claude cuide dos anúncios do seu negócio no Facebook e no Instagram sem queimar o seu dinheiro.**
Este kit gratuito mostra como ligar o Claude ao Gerenciador de Anúncios do Meta com freio: antes de gastar, você
calcula o seu **número de corte** (quanto um cliente pode custar); o Claude só lê e sugere, tudo o que ele cria
nasce pausado, e um **juiz com regra fixa** diz o que pausar, vigiar ou escalar — sem achismo. Uma conferência com
o seu **caixa** mostra o que vendeu de verdade. Serve para quem tem loja, clínica, curso ou serviço e anuncia (ou
quer anunciar) no Meta. Precisa do Claude (o conector do Meta é oficial) e de uma conta de anúncios.

## 📖 Guia de uso

Guia completo (landing + passo a passo, sem comandos): **https://inematds.github.io/meta-ads-com-freio/guia/**

## Como começar (sem instalar nada à mão)

Abra o Claude Code ou o Codex numa pasta sua e cole:

> Leia o repositório https://github.com/inematds/meta-ads-com-freio (o README, a pasta `projeto-claude` e a pasta
> `pedidos`). Depois me faça as perguntas do `projeto-claude/NEGOCIO.md` sobre o meu negócio, uma por vez, e calcule
> comigo o meu número de corte com o `ferramentas/freio.py corte` (mostre a conta). Me diga, em linguagem simples,
> quanto um cliente pode me custar, quanto eu decidi pagar e quais são as regras de pausar, vigiar e escalar. Não
> mexa em nenhum anúncio e não instale nada antes do meu sim. Com o meu sim: preencha o `NEGOCIO.md` e as
> `INSTRUCOES.md` com os meus números e rode o juiz no relatório que eu exportar do Gerenciador.

## O que vem no kit

| Peça | Para que serve |
|---|---|
| `ferramentas/freio.py corte` | calcula o teto por cliente, o custo objetivo, as regras de corte e o orçamento mínimo |
| `ferramentas/freio.py juiz` | lê o relatório de anúncios (CSV) e dá o veredito por anúncio: PAUSAR, FADIGA, VIGIAR, VENCEDOR, CANDIDATO, MANTER ou CEDO |
| `ferramentas/freio.py funil` | mostra em que passo (clique, visita, pagamento, compra, atendimento) se perde mais gente e onde mexer primeiro |
| `ferramentas/freio.py caixa` | cruza o que o Meta diz que vendeu com o que entrou no seu caixa, por campanha |
| `ferramentas/freio.py relatorio` | junta juiz + caixa num relatório diário, sempre no mesmo formato |
| `ferramentas/freio.py diario` | anota cada mudança com o porquê e a data de olhar de novo (+72 h) |
| `projeto-claude/INSTRUCOES.md` | as regras e os freios para colar nas instruções de um projeto no Claude |
| `projeto-claude/NEGOCIO.md` | cliente ideal, oferta e caminho até a venda: o que o Claude precisa saber do seu negócio |
| `pedidos/` | os pedidos prontos para colar no Claude, um por etapa (00 número → 10 plano de 30 dias) |
| `CHECKLIST-ANTES-DE-ATIVAR.md` | as 7 conferências antes do único passo que gasta |
| `projeto-claude/aprendizados.md` | o que funcionou e o que foi rejeitado, para a próxima rodada não repetir erro |
| `exemplos/` | uma loja de cosméticos inventada: relatório de anúncios, caixa e o relatório diário que sai deles |

## As regras do juiz

| Regra | Valor padrão | Por quê |
|---|---|---|
| 72 h sagradas | nada muda nas primeiras 72 h | o Meta está aprendendo a quem mostrar; cada mudança recomeça do zero |
| Pausar sem conversão | gastou 2× o custo objetivo sem nenhuma | sem exceção: a ideia não funcionou e custou pouco descobrir |
| Pausar caro | custo acima de 2,5× o objetivo, com 4+ conversões | converte, mas dá prejuízo; com 2 ou 3 conversões ainda é ruído |
| Vigiar | custo acima de 2× o objetivo, sem dados para pausar | fica de olho, não mexe |
| Vencedor | 5+ conversões, custo ≤ objetivo e CTR > 1% | antes disso é candidato, e candidato não ganha mais verba |
| Fadiga | frequência > 3 em 7 dias | o público já viu demais: variações do mesmo ângulo, não mais verba |
| Escala | conjunto com 15–20 conversões → campanha de escala; +20% a cada 3 dias | subir de uma vez faz o Meta reaprender |
| Fim de semana | só anota; decide no dia útil | mudança no impulso, olhando um dia só, sai cara |

Todas as regras ficam no `meu-numero.json` (chave `regras`) e podem ser ajustadas ao seu negócio.

---

## Instalação técnica

### Pré-requisitos

- Python 3.9+ (só biblioteca padrão; nada a instalar).
- Para ligar o Claude aos anúncios: o **conector oficial do Meta Ads** no Claude (servidor MCP do Meta,
  `https://mcp.facebook.com/ads`, lançado em beta aberto em abril de 2026; login com o Facebook, você escolhe o
  portfólio e as contas que libera). No plano gratuito do Claude cabe um conector personalizado.
- Uma conta de anúncios no Business Manager (página, Instagram e pixel já ligados).

### Rodar com o exemplo

```bash
git clone https://github.com/inematds/meta-ads-com-freio && cd meta-ads-com-freio
python3 ferramentas/freio.py corte --ticket 180 --custo-servir 81 --fatia 40 --vendas-dia 5 --saida exemplos/meu-numero.json
python3 ferramentas/freio.py juiz exemplos/anuncios.csv --numero exemplos/meu-numero.json --hoje 2026-12-02
python3 ferramentas/freio.py caixa exemplos/caixa.csv exemplos/anuncios.csv
python3 ferramentas/freio.py relatorio exemplos/anuncios.csv exemplos/caixa.csv --numero exemplos/meu-numero.json --hoje 2026-12-02
```

Saída esperada do relatório: [`exemplos/relatorio-exemplo.md`](exemplos/relatorio-exemplo.md) — 2 para pausar,
1 com fadiga, 1 em vigilância, 1 vencedor, 2 candidatos, 1 manter e 1 cedo demais.

```bash
python3 ferramentas/freio.py funil clique=10600 visita=3500 pagamento=500 compra=120
# mais gente perdida entre clique e visita (7.100): confira a velocidade da página no celular
```

### Com os seus números

```bash
# 1. o número (sem saber o custo de servir? use --margem 55 no lugar de --custo-servir)
python3 ferramentas/freio.py corte --ticket 300 --vida 600 --custo-servir 240 --fatia 50 --vendas-dia 5
#    se o anúncio mede lead/agenda e não compra: --fechamento 20 (20% dos leads viram cliente)

# 2. exporte do Gerenciador de Anúncios (nível anúncio) um CSV com: nome da campanha, nome do anúncio,
#    data de início, valor usado, resultados, CTR (taxa de cliques no link) e frequência
python3 ferramentas/freio.py juiz relatorio-meta.csv

# 3. sua planilha de vendas em CSV com: data, valor, utm_campaign (o nome da campanha que trouxe a venda)
python3 ferramentas/freio.py relatorio relatorio-meta.csv caixa.csv --saida relatorio-hoje.md

# 4. cada mudança que você aprovar
python3 ferramentas/freio.py diario "pausei LAB_presente_video3" "custo 110 > 99 com 2 conversões"
```

O leitor de CSV aceita cabeçalhos do Gerenciador em português, espanhol e inglês, separador `,` ou `;` e números
`1.234,56` ou `1,234.56`. Sem coluna de CTR, ele calcula por cliques ÷ impressões; sem nenhum dos dois, nenhum
anúncio passa de candidato.

### Testes

```bash
python3 -m unittest discover -s testes -v     # 29 testes
```

Cobrem: as contas do número (exemplo de uma escola de inglês: 600 − 240 = 360 de teto, 180 de objetivo), os limites
exatos de cada regra (72 h, 2× sem conversão, 2,5× com 4 conversões, vigiar acima de 2×, 5 conversões + CTR > 1%),
fadiga, números `10.600`/`1.234,56`/`1.50`, cabeçalhos em espanhol com `;`, CTR calculado por cliques ÷ impressões,
funil (os dois olhares: mais gente perdida e passagem mais estreita), cruzamento com o caixa (cobertura acima e
abaixo de 100%), relatório idêntico em duas rodadas, aviso de fim de semana e o diário.

### O que o kit NÃO faz

- Não fala com o Meta sozinho: quem lê e cria (sempre pausado) é o Claude pelo conector oficial; quem ativa é você.
- Não promete venda: as regras evitam perder dinheiro à toa e ajudam a guardar o que você aprendeu.
- O conector do Meta não foi testado numa conta real neste kit (ver [LIMITES.md](LIMITES.md)); os pedidos seguem a
  documentação pública e foram escritos para funcionar em modo leitura e com aprovação.

## O processo, do início ao fim

| # | Passo | Comando / onde | Quem |
|---|---|---|---|
| 1 | Calcular o número de corte e escrever as regras | `pedidos/00-numero.md` + `freio.py corte …` | 🧠 você + Claude |
| 2 | Preencher o negócio e criar o projeto no Claude | `projeto-claude/NEGOCIO.md` + `INSTRUCOES.md` | 🧠 você |
| 3 | Ligar o conector do Meta Ads (leitura) e pôr os freios | `pedidos/01-conectar.md`, `02-freios.md` | 🧠 você + Claude |
| 4 | Primeiro diagnóstico por funil, sem mudar nada | `pedidos/03-diagnostico.md` + `freio.py funil` | 🤖 Claude + ⚙️ script |
| 5 | Montar laboratório, escala e retargeting (tudo pausado) | `pedidos/04-estrutura.md` | 🤖 Claude → 🧠 você ativa |
| 6 | Criativos por ângulo e subir anúncios em pausa | `pedidos/05-criativos.md`, `06-subir.md` + `CHECKLIST-ANTES-DE-ATIVAR.md` | 🤖 Claude → 🧠 você ativa |
| 7 | Medir com o caixa | `freio.py caixa` + `pedidos/07-medir.md` | ⚙️ script + 🤖 Claude |
| 8 | Juiz: pausar, vigiar, escalar | `freio.py juiz` + `pedidos/08-juiz.md` | ⚙️ script → 🧠 você aprova |
| 9 | Relatório diário agendado + diário de mudanças | `pedidos/09-piloto.md` + `freio.py relatorio/diario` | ⚙️ tarefa agendada → 🧠 você |
| 10 | Plano de 30 dias: testar, aprender, escalar, não mexer por tédio | `pedidos/10-plano-30-dias.md` | 🧠 você |

## Outros projetos grátis do INEMA sobre o Meta

Este kit cuida do dinheiro do anúncio depois que ele existe: quanto gastar, o que pausar e o que escalar. Os outros cobrem o antes e o em volta. Uma ordem que funciona: entender o algoritmo, criar o anúncio, pôr o freio no gasto e manter o conteúdo saindo.

| Projeto | O que é | Tipo | Use quando |
|---|---|---|---|
| [hack7meta](https://inematds.github.io/hack7meta/) | Como o algoritmo do Instagram e do Facebook escolhe o que mostrar, e como planejar e produzir conteúdo para ele. | Curso | Você quer alcance sem pagar anúncio. |
| [viralads](https://inematds.github.io/viralads/) | Achar anúncios que já estão vendendo, entender por que funcionam e recriar o seu com IA. | Curso | Você não sabe o que anunciar nem com que ângulo. |
| [curso-videos-ads](https://inematds.github.io/curso-videos-ads/) | Três trilhas de vídeo com IA: cena de cinema, anúncio no estilo de gente comum falando do produto e sistemas de produção de vídeo. | Curso | Você quer aprender a fazer o vídeo do anúncio. |
| [anunciostop](https://inematds.github.io/anunciostop/guia/) | Quatro skills para o Claude Code: pesquisa o que funciona, escreve roteiros, confere o vídeo gerado e entrega a peça montada para o Meta. | Kit | Você quer o vídeo do anúncio pronto com IA, sem gastar crédito às cegas. |
| [meta-ads-com-freio](https://inematds.github.io/meta-ads-com-freio/guia/) (este) | Número de corte, tudo criado pausado, juiz com regra fixa e conferência com o caixa. | Kit | O anúncio está no ar e você quer decidir com regra, sem gastar à toa. |
| [carrossel-inema](https://inematds.github.io/carrossel-inema/guia/) | Skill do Claude Code que faz carrossel e stories para Instagram e Facebook, no tamanho certo e conferidos antes de postar. | Kit | Você posta conteúdo com frequência e não quer abrir programa de design. |
| [timesmkt](https://github.com/inematds/timesmkt) | Cinco agentes de IA que pesquisam o mercado, escrevem, geram imagens e vídeos e preparam a campanha para as redes. | Sistema (código) | Você quer a campanha inteira produzida por agentes e sabe rodar um projeto Node. |
| [redessociais](https://inematds.github.io/redessociais/) | Publica e agenda em 6 redes e junta mensagens e comentários numa caixa de entrada só. | Sistema (código) | O conteúdo já existe e falta publicar e responder sem abrir cada rede. |
| [muse-wonder](https://inematds.github.io/muse-wonder/guia/) | O Muse Wonder, modelo de IA da própria Meta, comparado ao Claude e ao GPT em gráficos, com como usar e testar. | Guia | Você quer entender a IA que a Meta faz, não os anúncios. |

Curso = trilhas para aprender. Kit = arquivos prontos para usar com o Claude ou o Codex. Sistema = código para rodar no seu computador ou servidor. Guia = uma página para ler. Todos grátis e abertos.

## Licença

MIT. Kit gratuito do [INEMA.CLUB](https://inema.club).
