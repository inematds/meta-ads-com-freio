# 09 · Piloto com freio: o mesmo relatório todo dia

Uma tarefa agendada do Claude lê a conta, aplica as regras, escreve o relatório e deixa as propostas
esperando por você. **Não muda nada sozinha.**

- Onde: tarefas agendadas no app do Claude (aba Code) ou no Cowork. Locais = computador ligado e app aberto;
  na nuvem = rodam com o computador desligado (mínimo de 1 vez por hora). Precisam de plano pago do Claude.
- Permissões: leitura em "permitir sempre"; escrita em "perguntar". Primeira vez: "executar agora" e leia o
  histórico inteiro (ferramentas chamadas, permissões pedidas, relatório).

## Instrução da tarefa (cole e ajuste)
```
Todo dia às 8h, na pasta do projeto: aplique o meu regulamento à conta ‹nome›, olhando 3 e 7 dias.
Escreva o relatório SEMPRE no mesmo formato (gasto, compras, custo por compra, veredito por campanha,
propostas), começando pelo que pede ação; se não houver nada, uma linha dizendo isso.
Se tiver o relatorio-meta.csv do dia, rode `python3 ferramentas/freio.py relatorio relatorio-meta.csv caixa.csv`
e use os números dele. Proponha mudanças, mas NÃO execute. Se os dados não forem de hoje, só informe:
não proponha nada com dado velho. Anote no diário o que propôs.
```
- Reserve 20 minutos por semana: ler relatórios, aprovar/recusar, cruzar com o caixa, olhar o registro de atividade.
- Deixar agir sozinho é a última fase, não a primeira: só com regras provadas por semanas, teto diário de
  orçamento e as regras do servidor do Meta ligadas.
