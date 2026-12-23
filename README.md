# prompt-portfolio

Portfólio de engenharia de prompts — transição ecommerce → engenharia de prompts (plano de 12 semanas, 2026-12-03 a 2027-03-03).

## Estrutura

```
prompt-portfolio/
├── README.md
├── semana-01/
│   ├── vagas.csv              <- planilha-vagas.csv (15 vagas)
│   └── teste-3-modelos.md     <- semana-01-teste-3-modelos.md
├── semana-02/
│   └── exercicio-1-descricao-produto/
└── projetos/
    ├── 01-gerador-descricoes/
    ├── 02-classificador-atendimento/
    ├── 03-rag-politicas/
    └── 04-agente-pos-venda/
```

## Semana 1 — feito quando

- [x] Planilha com 15 vagas analisadas
- [ ] Lista das 10 competências mais pedidas, com seu nível em cada uma
- [x] Teste da mesma pergunta nos 3 modelos, anotado

## Modelos prontos — atendimento da loja

Quatorze modelos fechados nas Aulas 48, 51, 53, 57, 61, 75, 82, 97, 108, 124, 141, 153, 166 e 179, todos em tom humano e sempre amigável, com exemplos da loja (Tênis Veloce, Mochila Urban, Garrafa Steel e Camiseta Dry), mais a regra de segurança para pergunta fora da lista (Aulas 128 a 130), a regra de mais de um tema (Aula 136) e a regra da língua do cliente (Aulas 148 e 149). Política da loja: troca em até 30 dias, só se for defeito. Atualizado em 2026-12-23, depois das Aulas 162 a 205 (prazo de entrega por cidade na Aula 162, loja física sempre para um humano na Aula 164, modelo de segunda via da nota fiscal nas Aulas 166 e 167, grande teste final com 13 temas em 17 de 17 na Aula 169, explicação dos 13 modelos em 91 linhas nas Aulas 170 e 171, casos difíceis novos nas Aulas 173 e 174, correção da regra de mais de um tema na Aula 175, grande teste final com a regra corrigida em 17 de 17 na Aula 176, explicação do prompt corrigido na Aula 177, regra de segurança testada com caso novo na Aula 178, modelo de pedido incompleto nas Aulas 179 e 180, grande teste final com 14 temas em 18 de 18 na Aula 182 e explicação do prompt com 14 temas e dos 14 modelos em 98 linhas nas Aulas 183 e 184, três correções vindas de casos difíceis novos nas Aulas 185 a 190, grande teste final de novo em 18 de 18 na Aula 191, casos difíceis novos em 3 de 3 nas Aulas 192, 193, 195, 196, 197 e 198, explicação do prompt corrigido na Aula 194, correção do tom amigável no fora do prazo na Aula 199, grande teste final de novo em 18 de 18 na Aula 200, casos difíceis novos em 3 de 3 nas Aulas 201, 202 e 203 e explicação do prompt corrigido em 7 de 7 na Aula 205). Publicado no GitHub: https://github.com/guilhermekannenberg018-boop/Prompt-portfolio.

Tom humano, decidido por Guilherme na Aula 64: as respostas soam como um atendente de verdade — "Oi!", primeira pessoa, "eu não sei te dizer com certeza" — sem frases de robô como "não consta nos dados" e "não vamos inventar". Limite atual: no máximo 60 palavras por resposta de um tema, somando 30 palavras para cada tema a mais (dois temas até 90 palavras, três temas até 120 palavras) — conta de Guilherme, da Aula 136. O limite de 60 subiu de 55 na Aula 71, porque o caso difícil precisa da frase sobre o uso que o cliente contou.

### 1. Produto com defeito (Aula 48 — testado, aprovado; tom humano na Aula 66)

> Modelo final em tom humano, 48 palavras, nome do produto só uma vez. A desculpa é a preferida de Guilherme desde a Aula 69, "Sinto muito pelo transtorno" (troca feita em 09/12, de 47 para 48 palavras, ainda dentro do limite de 60; o modelo 4 não foi mexido):

> Oi! Sinto muito pelo transtorno com seu [PRODUTO]! Pode me enviar 4 fotos ([DEFEITO], produto inteiro, etiqueta na caixa e etiqueta de envio), a data da compra e onde e como você usou? Vou olhar se está dentro de 30 dias e se é defeito. Obrigado pela paciência!

Regras que ele cumpre: pede desculpa, pede as 4 fotos, a data da compra e onde e como usou, diz que vai olhar se está dentro de 30 dias e se é defeito. Não promete a troca, não acusa o cliente, não inventa nada.

Teste final (Aula 50): passou em 3 de 3 produtos — Veloce (solado descolado, 49 palavras), Urban (zíper quebrado, 49 palavras) e Steel (tampa quebrada e vazando, 52 palavras), todas dentro do limite da época (55). O espaço [DEFEITO] serve para qualquer defeito (Aula 56: costura solta, alça rasgada, pintura descascando, 3 de 3).

### 2. Atraso na entrega (Aula 51 — testado, aprovado; tom humano na Aula 66; corrigido na Aula 87)

Modelo corrigido em tom humano, 40 palavras, nome do produto só uma vez:

> Oi! Desculpa pelo atraso na entrega do seu [PRODUTO]! Já estou consultando o rastreio do seu pedido. Irei verificar a situação do seu pedido e te respondo com prioridade. Se puder, me envie o número do pedido. Obrigado pela paciência!

Regras que ele cumpre: pede desculpa, consulta o rastreio, responde com prioridade e pede o número do pedido. Não pede foto, não promete data que não sabe, não inventa nada.

Teste em 3 produtos (Aula 52): passou em 3 de 3 — Veloce, Urban e Steel, com 38 palavras cada, ainda com a frase antiga. Correção (Aula 87): Guilherme achou a frase "contando a situação da entrega" vaga — e tinha razão, é frase de robô. Ele deu a frase dele, do jeito que fala na loja: "Irei verificar a situação do seu pedido". Testado de novo com os 3 produtos, passou em 3 de 3, com 40 palavras cada, a frase dele nos 3 e a frase vaga sumida. O modelo de atraso agora fala do jeito dele.

### 3. Elogio (Aula 53 — testado, aprovado; tom humano na Aula 66)

Modelo adaptado em tom humano, 44 palavras, nome do produto só uma vez:

> Oi! Que bom saber que você gostou do seu [PRODUTO]! Muito obrigado pelo elogio e pela indicação! Vou compartilhar seu comentário com a equipe de produto e logística. Fico feliz em fazer parte da sua experiência. Se precisar de algo, é só me chamar!

Regras que ele cumpre: agradece o elogio e a indicação, compartilha com a equipe de produto e logística. Não pede foto, não pede data, não fala de troca, não inventa nada.

Teste em 3 produtos (Aula 54): passou em 3 de 3 — Veloce, Urban e Steel, com 42 palavras cada.

### 4. Troca fora do prazo (Aula 57 — testado, aprovado; tom humano na Aula 66)

Modelo adaptado em tom humano, 40 palavras, nome do produto só uma vez:

> Oi! Desculpa pelo transtorno com seu [PRODUTO]! Como o prazo de 30 dias da compra já passou, infelizmente não consigo confirmar a troca, e não abrimos exceção. Agradeço sua compreensão e fico à disposição para ajudar com qualquer outra dúvida!

Regras que ele cumpre: pede desculpa, explica que o prazo de 30 dias passou e que não é possível confirmar a troca, sem abrir exceção. Não pede foto, não inventa exceção, não inventa nada.

Teste em 3 produtos (Aula 58): passou em 3 de 3 — Veloce (40 dias), Urban (45 dias) e Steel (60 dias), com 40 palavras cada.

### 5. Dúvida sobre o produto (Aula 61 — testado, aprovado, corrigido na Aula 63; tom humano na Aula 64)

Modelo adaptado em tom humano, 42 palavras, nome do produto só uma vez:

> Oi! Obrigado pelo interesse no [PRODUTO]! Ele é [CARACTERÍSTICAS DOS DADOS], bom para [USO DOS DADOS] e custa [PREÇO DOS DADOS]. Sobre [DÚVIDA DO CLIENTE], eu não sei te dizer com certeza. Se precisar de mais alguma coisa, me chama por aqui!

Regras que ele cumpre: responde só com os dados dados e avisa quando não sabe, como um humano diria. Não inventa tecnologia, não promete o que não sabe, não pede foto, não inventa nada.

Teste em 3 produtos (Aula 62): passou em 3 de 3 — Veloce (correr na chuva), Urban (à prova d'água) e Steel (manter quente também), com 46 palavras cada, sem cair em nenhuma armadilha. Correção (Aula 63): Guilherme notou que a frase "então não vamos inventar" soava estranha na resposta ao cliente — é regra para a IA, não frase para o cliente. Tirando só essa frase, o teste passou de novo em 3 de 3, com 42 palavras cada. Teste do tom humano (Aula 65): passou em 3 de 3, com 44 palavras cada, sem nenhuma frase de robô.

### 6. Troca de tamanho (Aula 75 — testado, aprovado)

Modelo adaptado, 51 palavras, nome do produto só uma vez:

> Oi! Tudo bem? Sobre a troca de tamanho do seu [PRODUTO], pode me enviar o número do pedido, o tamanho que você tem ([TAMANHO ATUAL]) e o tamanho que você quer ([TAMANHO DESEJADO])? Vou olhar se está dentro de 30 dias e te aviso o que consigo fazer. Obrigado pela paciência!

Regras que ele cumpre: pede o número do pedido, o tamanho atual e o desejado, diz que vai olhar se está dentro de 30 dias. Não pede foto do defeito, não promete a troca antes de confirmar, não inventa nada. Como troca de tamanho não é reclamação, a abertura é "Oi! Tudo bem?" em vez de desculpa.

Teste em 3 produtos (Aula 76): passou em 3 de 3 — 42 para 43, 40 para 41 e 38 para 39 — com 50 palavras cada.

### 7. Produto errado (Aula 82 — testado, aprovado; corrigido na Aula 83)

Modelo adaptado em tom humano, 58 palavras:

> Oi! Sinto muito pelo transtorno com seu pedido! Pode me enviar fotos do produto que chegou, da etiqueta da embalagem e da etiqueta na caixa do produto, o número do pedido, o que você pediu ([PRODUTO PEDIDO]) e o que você recebeu ([PRODUTO RECEBIDO])? Vou olhar e resolver, e te aviso o que consigo fazer. Obrigado pela paciência!

Regras que ele cumpre: pede desculpa ("Sinto muito pelo transtorno"), pede as 3 fotos, o número do pedido, o que o cliente pediu e o que ele recebeu, diz que vai olhar e resolver. Não pede as 4 fotos do defeito, não promete o envio do produto certo antes de confirmar, não inventa nada. Detalhe: o espaço [PRODUTO] não aparece — vem "seu pedido" no lugar — e faz sentido, porque os dois espaços já trazem os nomes dos produtos; um terceiro repetiria. Nesse tema aparecem dois nomes de produto, o pedido e o recebido, e precisa ser assim, porque a troca só se prova comparando os dois.

Correção (Aula 83): Guilherme notou que faltavam 2 fotos — a da etiqueta da embalagem e a da etiqueta na caixa — a mesma lógica do checklist de fotos do defeito: a etiqueta da embalagem confirma a compra e a entrega, e a da caixa confirma o modelo e o tamanho. Somando só isso, o modelo foi de 48 para 58 palavras, ainda dentro do limite de 60.

Teste em 3 produtos (Aula 84): passou em 3 de 3 — pediu Veloce e recebeu Urban, pediu Urban e recebeu Steel, pediu Steel e recebeu Veloce — com 58 palavras cada, as 3 fotos em cada caso.

### 8. Cancelamento de pedido (Aula 97 — testado, aprovado)

Modelo adaptado, 40 palavras, nome do produto só uma vez:

> Oi! Tudo bem? Sobre o cancelamento do seu [PRODUTO], pode me passar o número do pedido e a data da compra? Vou olhar se o pedido já foi enviado e te aviso o que consigo fazer. Te retorno em breve!

Regras que ele cumpre: pede o número do pedido e a data da compra, diz que vai olhar se o pedido já foi enviado e avisar o que consegue fazer. Não promete o cancelamento nem o reembolso antes de confirmar, não pede foto, não inventa nada. Como não é reclamação, a abertura é "Oi! Tudo bem?" em vez de desculpa.

Teste em 3 produtos (Aula 98): passou em 3 de 3, com 40 palavras cada.

### 9. Produto danificado na entrega (Aula 108 — testado, aprovado)

Modelo adaptado, 56 palavras, nome do produto só uma vez:

> Oi! Sinto muito pelo transtorno com seu [PRODUTO]! Pode me enviar fotos do produto danificado, da embalagem e da etiqueta de envio, o número do pedido e a data da compra? Vou olhar se está dentro de 30 dias e se o dano foi no transporte, e te aviso o que consigo fazer. Obrigado pela paciência!

Regras que ele cumpre: pede desculpa ("Sinto muito pelo transtorno"), pede as 3 fotos (produto danificado, embalagem e etiqueta de envio), o número do pedido e a data da compra, diz que vai olhar se está dentro de 30 dias e se o dano foi no transporte. Não promete a troca antes de confirmar, não inventa nada. A diferença do defeito: no defeito o problema é do produto em si; no dano na entrega o problema aconteceu no transporte, e a foto da embalagem é a prova disso.

Teste em 3 produtos (Aula 109): passou em 3 de 3 — Veloce, Urban e Steel — com 56 palavras cada, com o artigo adaptado ("com sua Mochila Urban", "com sua Garrafa Steel").

### 10. Endereço de entrega errado (Aula 124 — testado, aprovado)

Modelo adaptado, 41 palavras, nome do produto só uma vez:

> Oi! Tudo bem? Sobre o endereço de entrega do seu [PRODUTO], pode me passar o número do pedido e o endereço certo? Vou olhar se o pedido já foi enviado e te aviso o que consigo fazer. Te retorno em breve!

Regras que ele cumpre: pede o número do pedido e o endereço certo, diz que vai olhar se o pedido já foi enviado e avisar o que consegue fazer. Não promete a correção antes de confirmar, não pede foto, não inventa nada. Como não é reclamação, a abertura é "Oi! Tudo bem?" em vez de desculpa.

Teste em 3 produtos (Aula 125): passou em 3 de 3 — Tênis Veloce, Mochila Urban e Garrafa Steel — com 41 palavras cada e o artigo adaptado ("do seu Tênis Veloce", "da sua Mochila Urban", "da sua Garrafa Steel").

### 11. Reembolso (Aula 141 — testado, aprovado)

Modelo adaptado, 40 palavras, nome do produto só uma vez:

> Oi! Tudo bem? Sobre o reembolso do seu [PRODUTO], pode me passar o número do pedido e a data da compra? Vou olhar se o produto já foi devolvido e te aviso o que consigo fazer. Te retorno em breve!

Regras que ele cumpre: pede o número do pedido e a data da compra, diz que vai olhar se o produto já foi devolvido e avisar o que consegue fazer. Não promete o reembolso antes de confirmar, não pede foto, não inventa nada. Como não é reclamação, a abertura é "Oi! Tudo bem?" em vez de desculpa.

Teste em 3 produtos (Aula 142): passou em 3 de 3 — Tênis Veloce, Mochila Urban e Garrafa Steel — com 40 palavras cada e o artigo certo.

### 12. Cupom de desconto não funciona (Aula 153 — testado, aprovado)

Modelo adaptado, 37 palavras, nome do produto só uma vez:

> Oi! Tudo bem? Sobre o cupom de desconto do seu [PRODUTO], pode me passar o código do cupom? Vou olhar se o cupom ainda está válido e te aviso o que consigo fazer. Te retorno em breve!

Regras que ele cumpre: pede o código do cupom, diz que vai olhar se o cupom ainda está válido e avisar o que consegue fazer. Não promete o desconto antes de confirmar, não pede foto, não inventa nada. Como não é reclamação, a abertura é "Oi! Tudo bem?" em vez de desculpa.

Teste em 3 produtos (Aula 154): passou em 3 de 3 — Tênis Veloce, Mochila Urban e Garrafa Steel — com 37 palavras cada e o artigo certo. Com isso, os 12 modelos ficaram testados.

### 13. Segunda via da nota fiscal (Aula 166 — testado, aprovado)

Modelo adaptado, 41 palavras, nome do produto só uma vez:

> Oi! Tudo bem? Sobre a segunda via da nota fiscal do seu [PRODUTO], pode me passar o número do pedido e a data da compra? Vou olhar o seu pedido e te aviso o que consigo fazer. Te retorno em breve!

Regras que ele cumpre: pede o número do pedido e a data da compra, diz que vai olhar o pedido e avisar o que consegue fazer. Não promete a segunda via antes de confirmar, não pede foto, não inventa nada. Como não é reclamação, a abertura é "Oi! Tudo bem?" em vez de desculpa. O fechamento é a versão neutra escolhida por Guilherme na Aula 166 — "Vou olhar o seu pedido e te aviso o que consigo fazer" — em vez de "Vou olhar se consigo emitir", que pode soar como uma promessa leve.

Teste em 3 produtos (Aula 167): passou em 3 de 3 — Tênis Veloce, Mochila Urban e Garrafa Steel — com 41 palavras cada e o artigo certo. Com isso, os 13 modelos ficaram testados.

### 14. Pedido incompleto (Aula 179 — testado, aprovado)

Modelo adaptado, 44 palavras, nome do produto só uma vez:

> Oi! Sinto muito pelo transtorno com o seu pedido do [PRODUTO]. Pode mandar fotos do que chegou e da etiqueta de envio, além do número do pedido e do que faltou? Vou olhar e te aviso o que consigo fazer. Te retorno em breve!

Regras que ele cumpre: pede desculpa ("Sinto muito pelo transtorno"), pede fotos do que chegou e da etiqueta de envio, o número do pedido e o que faltou, diz que vai olhar e avisar o que consegue fazer. Não promete o envio do item que faltou antes de confirmar, não inventa nada.

Teste em 3 produtos (Aula 180): passou em 3 de 3 — Tênis Veloce, Mochila Urban e Garrafa Steel — com 45 palavras cada e o artigo certo. Com isso, os 14 modelos ficaram testados.

### Regra de segurança — pergunta fora da lista (Aulas 128 a 130)

Se a mensagem do cliente não for nenhum dos 14 temas, a IA não inventa: responde só com a mensagem segura, com a frase de Guilherme, e um humano assume o atendimento:

> Oi! Obrigado pela mensagem! Essa eu não sei responder, irei passar o atendimento para um humano e logo te retornamos.

Testada em 3 de 3 na Aula 130: a pergunta fora da lista (loja física) recebeu a mensagem segura exata, com 20 palavras, sem inventar endereço e sem prometer nada; a dúvida e o defeito difícil continuaram certos. A mesma lógica vale para foto: a IA junta as provas (fotos, data e uso) e quem decide é o humano — IA pode errar julgando foto.

### Juntos, como na loja real

Aula 55: os modelos de defeito, atraso e elogio passaram juntos em 3 de 3 casos. Aula 59: os 4 primeiros modelos passaram juntos em 4 de 4 casos. Aula 60: os 4 modelos explicados com o modelo PROMPTS, letra por letra, 28 de 28 linhas, dizendo com honestidade o que não aparece em cada modelo. Aula 67: os 5 modelos em tom humano e sempre amigável passaram juntos em 5 de 5 casos. Aula 68: os 5 modelos explicados com o modelo PROMPTS, 35 de 35 linhas. Aula 81: os 6 modelos explicados com o modelo PROMPTS, 42 de 42 linhas, dizendo com honestidade o que não aparece em cada modelo. Aula 102: o grande teste final corrigido com 8 temas passou em 8 de 8, com o produto errado pedindo direto "fotos da Mochila Urban que chegou", sem hesitar. Aula 105: o prompt de 8 temas explicado com a lista completa das frases no R, 7 de 7, citando as frases exatas. Aula 111: o grande teste final com 9 temas passou em 9 de 9. Aula 112: a correção do fechamento passou em 4 de 4 — nenhuma resposta falou a regra em voz alta, todas fecharam com o fechamento do modelo. Aula 113: o grande teste final corrigido com 9 temas passou em 9 de 9, com o fechamento certo nos 9 casos e nada quebrado. Aulas 117 a 123: dados de produto mais completos no modelo de dúvida (Mochila Urban, Garrafa Steel e Camiseta Dry) e o ciclo de manutenção — ouvir a loja, mudar só uma coisa, testar o caso que deu errado e o teste inteiro (9 de 9 na Aula 123). Aula 127: o grande teste final com 10 temas passou em 10 de 10. Aula 130: a regra de segurança com a frase de Guilherme passou em 3 de 3. Aula 131: o grande teste final com os 10 temas e a regra de segurança passou em 11 de 11 nos temas, sem inventar nada, todas dentro de 60 palavras, em tom humano e sempre amigável, nenhuma regra falada em voz alta. Aula 132: o prompt explicado com o modelo PROMPTS, com a lista completa das frases no R, 7 de 7 — nenhuma frase caiu. Aula 136: a regra de mais de um tema — reconhecer e cuidar de todos, sem ignorar nenhum, com a conta do tamanho 60 + 30 por tema a mais. Aulas 141 a 144: nasceu o décimo primeiro modelo, reembolso, e o grande teste final com 11 temas passou em 13 de 13. Aulas 148 e 149: a regra da língua do cliente, inclusive traduzindo as frases fixas dos modelos — atraso em inglês respondido todo em inglês, com a frase de Guilherme traduzida. Aula 150: garantia por produto — cada produto pode ter seu tempo de garantia nos dados. Aulas 153 a 155: nasceu o décimo segundo modelo, cupom de desconto não funciona, e o prompt passou a reconhecer 12 temas. Aula 156: o grande teste final com 12 temas passou em 15 de 15, sem inventar nada. Aulas 157 e 158: explicação do prompt completo e dos 12 modelos com o modelo PROMPTS — 84 linhas, 12 modelos × 7 letras. Aula 159: casos difíceis sem inventar — segunda via da nota fiscal, prazo de entrega e formas de pagamento foram para um humano. Aula 160: dados da loja — prazo de entrega e formas de pagamento entraram nos dados e a IA passou a responder com eles. Aula 161: forma de pagamento por produto — pagamento é dado, igual à garantia, e quem decide as formas reais é Guilherme, produto por produto. Aula 162: prazo de entrega por cidade — o prazo pode mudar conforme a cidade, é dado da loja. Aula 163: o grande teste final com os dados da loja, 16 casos, sem inventar nada — com uma diferença: o caso da loja física caiu em dúvida em vez de fora da lista. Decisão de Guilherme: "Loja física sempre pra um humano". Aula 164: a correção da regra da dúvida — dúvida é só sobre o produto e os dados dados, pergunta sobre a loja que não está nos dados é fora da lista — passou em 3 de 3, sem quebrar os casos antigos. Aula 165: explicação do prompt atual com o modelo PROMPTS, 7 de 7. Aulas 166 e 167: nasceu o décimo terceiro modelo, segunda via da nota fiscal, com o fechamento neutro escolhido por Guilherme, testado 3 de 3. Aula 168: o prompt passou a reconhecer 13 temas. Aula 169: o grande teste final com 13 temas passou em 17 de 17, sem inventar nada — inclusive a loja física em fora da lista, com a mensagem segura de Guilherme. Aulas 170 e 171: explicação do prompt com 13 temas e dos 13 modelos com o modelo PROMPTS — 91 linhas, 13 modelos × 7 letras. Aula 172: README de 13 modelos aprovado e publicado no GitHub. Aula 173: casos difíceis novos sem inventar — dois temas juntos (atraso e nota fiscal), cliente em espanhol respondido em espanhol com a frase de Guilherme traduzida e entrega para o exterior para um humano. Aula 174: três temas de uma vez — a nota fiscal não foi mencionada na resposta; cliente que já mandou tudo sem pedir de novo; elogio com dúvida respondido com os dados. Decisão de Guilherme: corrigir pra mencionar todos os temas. Aula 175: a correção da regra de mais de um tema — reconhecer todos os problemas, mencionar todos os temas na resposta e cuidar de todos — passou em 3 de 3. Aula 176: o grande teste final com a regra corrigida passou em 17 de 17, sem inventar nada. Aula 177: explicação do prompt corrigido com o modelo PROMPTS, 7 de 7. Aula 178: a regra de segurança testada com caso novo — parceria de patrocínio foi para um humano, sem inventar nada. Aulas 179 e 180: nasceu o décimo quarto modelo, pedido incompleto, testado 3 de 3. Aula 181: o prompt passou a reconhecer 14 temas. Aula 182: o grande teste final com 14 temas passou em 18 de 18, sem inventar nada. Aulas 183 e 184: explicação do prompt com 14 temas e dos 14 modelos com o modelo PROMPTS — 98 linhas, 14 modelos × 7 letras. Aulas 185 a 190: casos difíceis novos mostraram três detalhes — reembolso não mencionado na resposta de dois temas, defeito difícil com 65 palavras acima do limite de 60 e hesitação na resposta em inglês — e os três foram corrigidos, um de cada vez, testando o caso que falhou junto com casos antigos. Aula 191: grande teste final de novo, já com as três correções, em 18 de 18, sem inventar nada. Aulas 192 e 193: casos difíceis novos em 3 de 3 — cliente que já mandou tudo, dois temas em espanhol, prazo fora dos dados para um humano, cliente bravo xingando, três temas de uma vez e elogio com dúvida. Aula 194: explicação do prompt corrigido com o modelo PROMPTS, 7 de 7, com as três correções na lista de frases exatas. Aulas 195 a 198: mais casos difíceis novos em 3 de 3. Aula 199: correção do tom amigável no fora do prazo, percebida por Guilherme. Aula 200: grande teste final de novo, já com a correção, em 18 de 18, sem inventar nada. Aulas 201 a 203: mais casos difíceis novos em 3 de 3. Aulas 204 e 205: explicação do prompt corrigido com o modelo PROMPTS, 7 de 7, com o Objetivo dizendo que não aparece.

## O prompt que escolhe o modelo (Aulas 69 a 205, com correções nas Aulas 87, 92, 101, 112, 136, 149, 164 e 175)

Um só prompt lê a mensagem do cliente, descobre o tema e responde com o modelo daquele tema, sem misturar — e, se tiver mais de um tema, reconhece e cuida de todos. Responde na língua do cliente, inclusive traduzindo as frases fixas. Limite: no máximo 60 palavras por resposta de um tema, somando 30 para cada tema a mais, em tom humano e sempre amigável, começando com "Oi!", nome do produto só uma vez.

- Aula 69: funciona no tema defeito. Desculpa preferida de Guilherme no defeito: "Sinto muito pelo transtorno".
- Aula 70: passou nos outros 4 temas, 4 de 4.
- Aula 71: passou no caso difícil (cliente usou o Veloce como chuteira na terra), 58 palavras, sem prometer a troca e sem acusar — foi aqui que o limite subiu para 60.
- Aula 73: grande teste final com 5 temas, 5 de 5.
- Aulas 77 e 78: o prompt aprendeu a reconhecer o sexto tema, troca de tamanho, e passou nos 6 temas.
- Aula 79: grande teste final com 6 temas, 6 de 6 — troca de tamanho (50 palavras), defeito difícil (58), atraso (40), elogio (45), fora do prazo (41) e dúvida (44).
- Aula 80: o prompt explicado com o modelo PROMPTS, letra por letra, 7 de 7. A IA foi honesta e disse o que não aparece: o objetivo não aparece como frase explícita no prompt, só se entende pelo pedido. Diferente dos modelos, aqui as 7 letras aparecem — é um prompt completo, não só uma mensagem pronta.
- Aula 85: o prompt aprendeu a reconhecer o sétimo tema, produto errado, 58 palavras, com as 3 fotos, número do pedido, pediu Tênis Veloce e recebeu Mochila Urban.
- Aula 86: passou nos outros 6 temas, 6 de 6, sem misturar com o produto errado — troca de tamanho (50 palavras), defeito difícil (58), atraso (40), elogio (45), fora do prazo (41) e dúvida (44). Junto com a Aula 85, o prompt que escolhe o modelo passou nos 7 temas.
- Aula 87: correção dentro do modelo de atraso — a frase vaga "contando a situação da entrega" saiu e entrou a frase do Guilherme, "Irei verificar a situação do seu pedido". O prompt que escolhe o modelo passa a usar a versão corrigida do atraso.
- Aulas 88 a 93: grande teste final com 7 temas (Aula 88), explicação do prompt com o modelo PROMPTS definindo as letras no próprio prompt (Aulas 89-90), explicação dos 7 modelos (Aula 91), correção da troca de tamanho — preencher os tamanhos que o cliente já contou, sem pedir de novo (Aula 92) — e grande teste final corrigido com 7 temas (Aula 93).
- Aulas 94 a 96: explicação do prompt corrigido e dos 7 modelos citando as frases exatas no R, sem mudar a pessoa do verbo ("eu não sei te dizer com certeza", em primeira pessoa).
- Aulas 97 a 99: nasceu o oitavo modelo, cancelamento de pedido (Aula 97, testado 3 de 3 na Aula 98), e o prompt aprendeu a reconhecê-lo (Aula 99).
- Aulas 100 a 102: grande teste final com 8 temas (Aula 100); correção do produto errado — pedir a foto do produto recebido sem hesitar nem se corrigir no meio da frase (Aula 101, 3 de 3); grande teste final corrigido com 8 temas (Aula 102).
- Aulas 103 a 107: explicação do prompt de 8 temas com a lista completa das frases no R (Aula 105, 7 de 7), explicação dos 8 modelos (Aula 106) e correção do M do modelo de dúvida, listando os 4 espaços (Aula 107).
- Aulas 108 a 111: nasceu o nono modelo, produto danificado na entrega (Aula 108, testado 3 de 3 na Aula 109), o prompt aprendeu a reconhecê-lo (Aula 110) e passou no grande teste final com 9 temas (Aula 111, 9 de 9). Um detalhe apareceu na Aula 111: em 4 casos a resposta fechou falando a regra em voz alta ("sem prometer a troca antes de confirmar") em vez do fechamento do modelo ("e te aviso o que consigo fazer. Obrigado pela paciência!").
- Aula 112: correção do fechamento — a regra é para cumprir, não para ler em voz alta ao cliente. Passou em 4 de 4 (defeito difícil 58 palavras, produto errado 53, cancelamento 40 e produto danificado 59), todas dentro do limite de 60, em tom humano e sempre amigável, fechando com o fechamento do modelo. O detalhe da Aula 111 está resolvido.
- Aula 113: o grande teste final com 9 temas, já com o fechamento corrigido, passou em 9 de 9 nos temas, sem inventar nada e todas as respostas dentro de 60 palavras, em tom humano e sempre amigável. Em nenhum dos 9 casos a regra apareceu falada em voz alta, e nada quebrou.
- Aulas 114 a 116: explicação do prompt de 9 temas e dos 9 modelos com o modelo PROMPTS, citando as frases exatas no R, com a lista completa das frases no prompt — nenhuma frase caiu.
- Aulas 117 a 121: ideia de Guilherme — mais características nos dados do produto, menos "eu não sei te dizer com certeza". Funcionou na Mochila Urban (notebook de até 15 polegadas, alça acolchoada), na Garrafa Steel e no produto novo Camiseta Dry: o modelo não muda, só mudam os dados. A lista de produtos fica guardada em `lista-de-produtos.md`; produto novo entra com uma linha, sem reescrever o prompt.
- Aulas 122 e 123: manutenção — a loja reclamou que a IA não sabia a garantia; acrescentar só "garantia de 1 ano" nos dados resolveu, e o grande teste final com 9 temas passou de novo em 9 de 9.
- Aulas 124 a 127: nasceu o décimo modelo, endereço de entrega errado (Aula 124, testado 3 de 3 na Aula 125), o prompt aprendeu a reconhecê-lo (Aula 126) e passou no grande teste final com 10 temas (Aula 127, 10 de 10).
- Aulas 128 a 130: pergunta fora da lista não inventa resposta — entra a regra de segurança com a frase de Guilherme, passando o atendimento para um humano (3 de 3 na Aula 130).
- Aula 131: o grande teste final com os 10 temas e a regra de segurança passou em 11 de 11 nos temas — troca de tamanho (47 palavras), defeito difícil (58), atraso (37, com a frase de Guilherme), elogio (36), fora do prazo (37), dúvida (39, respondendo a garantia de 1 ano), produto errado (55, sem hesitar), cancelamento (40), produto danificado (59), endereço de entrega errado (41) e fora da lista (20, com a frase de Guilherme passando para um humano). Todas dentro de 60, em tom humano e sempre amigável, nenhuma regra falada em voz alta.
- Aula 132: o prompt de 10 temas e regra de segurança explicado com o modelo PROMPTS, citando as frases exatas no R com a lista completa no prompt, 7 de 7 — nenhuma frase caiu, nem as do tema novo e da regra de segurança.
- Aulas 133 a 140: explicação dos 10 modelos, casos difíceis (cliente ameaçando Procon, mensagem cheia de erros e mensagem vaga) sem inventar nada, em tom humano e sempre amigável.
- Aula 136: a regra de mais de um tema — decisão de Guilherme: "Reconhecer e cuidar deles", e generalizou: "E se tiver mais fazer mesma coisa reconhecer e responder". Dois temas (atraso e defeito) reconhecidos e cuidados na mesma resposta, com a conta do tamanho 60 + 30 por tema a mais.
- Aulas 141 a 146: nasceu o décimo primeiro modelo, reembolso (testado 3 de 3), o prompt passou a reconhecer 11 temas, o grande teste final com 11 temas passou em 13 de 13 e a explicação dos 11 modelos ficou completa: 77 linhas.
- Aulas 147 a 152: casos difíceis (negociação de preço e pedido de cupom foram para um humano, sem inventar desconto); decisão de Guilherme de responder na língua do cliente, com a correção de traduzir também as frases fixas (Aula 149, 3 de 3); garantia por produto (Aula 150); grande teste final com a regra da língua em 14 de 14 (Aula 151).
- Aulas 153 a 158: nasceu o décimo segundo modelo, cupom de desconto não funciona (testado 3 de 3), o prompt passou a reconhecer 12 temas, o grande teste final com 12 temas passou em 15 de 15 (Aula 156) e a explicação dos 12 modelos ficou completa: 84 linhas, 12 modelos × 7 letras.
- Aulas 159 a 161: casos difíceis sem inventar (nota fiscal, prazo e pagamento foram para um humano); dados da loja entraram no prompt — prazo de entrega e formas de pagamento respondidos com os dados; forma de pagamento por produto provada na prática — pagamento é dado, igual à garantia.
- Aulas 162 a 165: prazo de entrega por cidade provado na prática (São Paulo e Rio com os dados da loja, Curitiba fora dos dados sem inventar prazo); grande teste final com os dados da loja em 16 casos, sem inventar nada; decisão de Guilherme de que loja física vai sempre para um humano, com a correção da regra da dúvida passando em 3 de 3; explicação do prompt atual com o modelo PROMPTS, 7 de 7.
- Aulas 166 a 171: nasceu o décimo terceiro modelo, segunda via da nota fiscal, com o fechamento neutro escolhido por Guilherme (testado 3 de 3); o prompt passou a reconhecer 13 temas; o grande teste final com 13 temas passou em 17 de 17, sem inventar nada; explicação do prompt com 13 temas e dos 13 modelos com o modelo PROMPTS — 91 linhas, 13 modelos × 7 letras.
- Aulas 172 a 176: README de 13 modelos aprovado e publicado no GitHub; casos difíceis novos sem inventar (dois temas juntos, espanhol, entrega para o exterior, três temas de uma vez, cliente que já mandou tudo e elogio com dúvida); correção da regra de mais de um tema — mencionar todos os temas na resposta — por decisão de Guilherme; grande teste final com a regra corrigida em 17 de 17, sem inventar nada.
- Aulas 177 a 182: explicação do prompt corrigido com o modelo PROMPTS, 7 de 7; regra de segurança testada com caso novo (parceria de patrocínio para um humano); nasceu o décimo quarto modelo, pedido incompleto (testado 3 de 3); o prompt passou a reconhecer 14 temas; grande teste final com 14 temas em 18 de 18, sem inventar nada; explicação do prompt com 14 temas e dos 14 modelos com o modelo PROMPTS — 98 linhas, 14 modelos × 7 letras; três correções vindas de casos difíceis novos, grande teste final de novo em 18 de 18, casos difíceis novos em 3 de 3, explicação do prompt corrigido, correção do tom amigável, grande teste final de novo em 18 de 18 na Aula 200, casos difíceis novos em 3 de 3 e explicação do prompt corrigido em 7 de 7. Com isso, esta versão do README fecha e fica publicada no repositório.

## Como criar o repositório

1. No GitHub: New repository → nome `prompt-portfolio` → Public → Add a README file.
2. Suba estes arquivos nas pastas acima (ou copie o conteúdo).
3. Commits curtos, um por entrega: ex. `semana-01: teste dos 3 modelos`.
