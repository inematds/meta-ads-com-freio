# 00 · Seu número de corte (antes de conectar qualquer coisa)

Sem número, o Claude dá opinião. Com número, dá decisão.

## Cole no Claude
```
Me ajude a calcular quanto eu posso pagar por um cliente. Eu vendo ‹o quê› por ‹preço›.
Antes de calcular, me pergunte, uma de cada vez: quantas vezes em média um cliente compra,
quanto me custa servir cada cliente (sem custos fixos como aluguel) e que parte do lucro eu quero
investir para conseguir um cliente. Se eu não souber alguma, diga como descobrir.
Não faça a conta de cabeça: rode `python3 ferramentas/freio.py corte` com os meus números (ou mostre
cada operação numa tabela). No fim, me dê a tabela: valor de vida, custo de servir, teto e custo objetivo,
e as 3 regras (72 h, pausar, vencedor) já com os meus valores.
```

## O que guardar
- O `meu-numero.json` e as 3 linhas de regra vão para as instruções do projeto (`projeto-claude/INSTRUCOES.md`).
- Escreva também o evento que você otimiza: "otimizo a compra; se não houver dados suficientes, o passo anterior".
- Número provisório é melhor que nenhum: ajuste depois das primeiras vendas.
