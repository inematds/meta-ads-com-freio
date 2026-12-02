# Meu negócio (anexe este arquivo ao projeto no Claude)

> Preencha com os seus dados reais. O que você não souber, escreva "não sei" — o Claude pergunta ou propõe
> como descobrir. Sem isso, ele não consegue dizer onde o dinheiro se perde.

## 1. Para quem eu vendo (cliente ideal)
- Quem é (idade, situação, onde vive): ‹mulheres de 35 a 55 anos, pele seca, compram pela internet›
- O que dói / o que ela quer: ‹pele repuxando no inverno; quer um cuidado simples que funcione›
- O que ela já tentou e não deu certo: ‹creme de farmácia, que resseca de novo›
- Palavras que ela usa (copie de comentários, mensagens, avaliações): ‹"repuxa", "descasca", "não quero 10 passos"›
- O que faz ela desistir da compra: ‹frete caro, medo de alergia›

## 2. O que eu vendo (oferta)
- Produto/serviço principal e preço: ‹kit pele seca, R$ 180›
- Por que comprar de mim e não de outro: ‹fórmula vegana, devolução em 30 dias›
- Garantia, bônus, condição: ‹frete grátis acima de R$ 150›
- Quanto custa servir cada cliente (produto, frete, taxa, atendimento — sem aluguel): ‹R$ 81›
- Quantas vezes um cliente costuma comprar: ‹1,4 vez por ano› (se não souber: "não sei")

## 3. Caminho até a venda (pipeline)
- Onde a pessoa entra: ‹anúncio → página do produto›
- Passos até pagar: ‹página → carrinho → pagamento›
- O que acontece depois: ‹e-mail de uso, cupom para a 2ª compra em 45 dias›
- Onde eu registro as vendas (a "caixa"): ‹planilha `caixa.csv` com data, cliente, valor e utm_campaign›
- Como eu sei de qual anúncio veio: ‹UTM no link: utm_campaign = nome da campanha›

## 4. Como eu nomeio as coisas
- Campanha: `‹LAB|ESC|RET›_‹produto›` (LAB = laboratório de testes, ESC = escala, RET = retargeting)
- Conjunto: `‹tipo›_‹público›`
- Anúncio: `‹tipo›_‹ângulo›_‹formato›‹n›` (ex.: `LAB_dor-pele-seca_video1`)
