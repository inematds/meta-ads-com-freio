# 03 · Primeiro diagnóstico: onde o dinheiro se perde

Antes, crie o projeto no Claude com `projeto-claude/NEGOCIO.md` e cole as `INSTRUCOES.md` com os seus números.

## Cole no Claude
```
Me dê o diagnóstico por funil dos últimos 30 dias, do clique no anúncio até a compra, com o número de
pessoas em cada passo e onde se perde mais gente. Use os meus passos: ‹clique, visita, carrinho, pagamento, compra›.
Não mude nada. Diga de onde saiu cada número e com quais datas.
```
Depois rode a conta fora do modelo: `python3 ferramentas/freio.py funil clique=… visita=… pagamento=… compra=…`

## Como ler
- Pouca gente clica → o problema é o **anúncio** (CTR abaixo de 1% costuma ser ângulo, não verba).
- Clica e não chega na página → **página** (velocidade no celular).
- Chega e não começa a pagar → **oferta ou página**.
- Começa e não termina → **pagamento**.
- Lead chega e ninguém liga → **atendimento** (responda em minutos).

## Perguntas de seguimento
```
Ordene as perdas pelo dinheiro perdido e diga o que você arrumaria primeiro e por quê.
Que dados faltam para você ter certeza?
Use também o contexto do anunciante, a pontuação de otimização e a comparação com o setor;
para cada recomendação do Meta, me diga o que eu ganharia e o que arriscaria.
```
Guarde o diagnóstico com a data nos arquivos do projeto e repita a mesma pergunta, com as mesmas palavras,
daqui a 30 dias. Conta nova, sem dados? Peça um plano de ataque: o que testar, com que verba, o que medir.
