# 01 · Ligar o Claude ao Meta Ads (só leitura no começo)

O conector é um **servidor do próprio Meta** (não é programa no seu computador), no padrão MCP, que qualquer
IA compatível usa. Saiu em beta aberto em 29/04/2026 e o Meta vai liberando conta por conta: se algo não
aparece, pode não ser erro seu.

**Antes:** conta de anúncios, página do Facebook e Instagram dentro de um portfólio de negócios (Business
Manager), e você já consegue entrar no Gerenciador de Anúncios.

## Como ligar
1. No Claude: **Personalizar → Conectores → + → Adicionar conector personalizado**. Nome: `Meta Ads`.
   Endereço: `https://mcp.facebook.com/ads`. No plano gratuito cabe **um** conector personalizado; em plano de
   equipe, quem adiciona é o dono da conta.
2. **Conectar** → login normal do Facebook. Sem token, sem chave, sem app de desenvolvedor.
3. Libere **só** os portfólios que vai usar. Permissão mínima: gestão do conector + leitura (ou gestão) de
   anúncios. Catálogo, páginas e Instagram dão mais ferramentas (Instagram é preciso para impulsionar posts).
4. Gerencia contas de clientes? O conector herda o acesso do seu usuário a TODAS elas: escolha só os
   portfólios necessários.
5. No Claude Code os conectores da conta aparecem sozinhos; desligue o do Meta nos projetos que não precisam.

## Cole no Claude (primeira conversa)
```
Que contas de anúncio você enxerga? Use sempre a conta ‹nome› e me avise se não for ela.
Que ferramentas do Meta você tem disponíveis na minha conta?
```
```
Me dê o relatório dos últimos 7 dias desta conta: gasto, compras e custo por compra, por campanha,
e qual anúncio sai mais barato. Diga de qual ferramenta e de qual janela de datas veio cada número.
```
Compare com o Gerenciador. Número diferente? Não jogue fora: pergunte o porquê (quase sempre é a janela de datas).

## O que ele faz e o que não faz
- Mais de 90 ferramentas em 7 famílias: relatórios · criar e gerir (campanhas, conjuntos, anúncios, públicos) ·
  catálogo · sinais (pixel e API de conversões) · ajuda · testes A/B e de lift · registro de atividade.
- **Tudo o que cria nasce pausado.** Gastar só depois de ativar, e quem confirma é você.
- **Não tem ferramenta de apagar campanha, conjunto ou anúncio** (só públicos personalizados). Para tirar, pausa.
- Leads: o Meta costuma contar mais contatos que o seu sistema. Cruze sempre com o caixa (pedido 07).

## Se não funcionar
1. O conector está na lista mas não na conversa → ligue o interruptor dele no menu da caixa de texto (é por conversa).
2. Conectou e o Claude diz que não vê → saia e entre de novo.
3. Erro de acesso → o Meta ainda não liberou a sua conta, ou faltou permissão no login. Pergunte que
   ferramentas ele tem; se nenhuma, espere uns dias ou refaça o login com as permissões.
