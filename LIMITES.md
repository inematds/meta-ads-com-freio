# LIMITES — o que este kit não testou

| Data | O que | Por quê | Contorno | Status |
|---|---|---|---|---|
| 2026-12-02 | Conector oficial do Meta Ads (`https://mcp.facebook.com/ads`) numa conta de anúncios real | o kit foi feito sem conta de anúncios ativa ligada ao Claude | os pedidos seguem a documentação pública e só leem ou criam em pausa; as contas do juiz rodam offline no `freio.py`, com 24 testes | aberto |
| 2026-12-02 | Exportação do Gerenciador com todos os nomes de coluna possíveis | o Meta muda rótulos por idioma e versão | o leitor aceita PT/ES/EN e "começa com"; coluna faltando → mensagem dizendo o que achou | aberto |
