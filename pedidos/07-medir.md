# 07 · Medir com o caixa: o que entrou de verdade

O Meta conta o que consegue atribuir a si; o seu caixa conta tudo o que entrou (inclusive o que veio sem
anúncio). Decida com os dois lado a lado: **se não está na planilha, não existe**.

## Toda semana
1. Exporte as vendas pagas do período (gateway, banco ou sistema): data, valor e utm_campaign. Tire nomes e e-mails.
2. Exporte do Gerenciador o relatório no nível anúncio (mesmo período!).
3. Rode `python3 ferramentas/freio.py caixa caixa.csv relatorio-meta.csv`.

## Cole no Claude
```
Cruze o gasto do Meta desta semana com as vendas do meu caixa (arquivo anexo). Some os pagamentos,
descarte estornos e me diga quantas vendas não têm origem conhecida. Confira se as datas batem.
Depois me diga como estão chegando as compras no meu pixel: a nota de qualidade dos eventos e o que falta.
E se mudou a configuração de atribuição de alguma campanha nas últimas semanas.
```
- Cobertura = quanto das vendas reais o Meta enxergou: é **piso**, não teto. Em serviço, o contrário também
  acontece: o Meta pode contar mais leads do que chegaram ao seu sistema — compare com o lead real e com a venda.
- Menos conversões no Meta ≠ menos vendas: antes de se assustar, veja a atribuição.
- A conexão do pixel pelo servidor (API de Conversões) depende da sua plataforma; o conector lê a qualidade,
  não instala.
