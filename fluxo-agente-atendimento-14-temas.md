# Fluxo do agente de atendimento — 14 temas

Uma página para mostrar como meu prompt de atendimento funciona, da mensagem do cliente até a passagem para um humano. Também mostra, com honestidade, o que eu já sei e o que ainda preciso aprender para vagas como a da Asaas (Prompt Engineer / AI Automation Engineer Pleno, publicada em 16/12/2026).

## O fluxo

### 1. Entrada da mensagem
O cliente manda a mensagem do jeito dele: com erro de português, bravo, em outro idioma ou com vários assuntos juntos.
- **Já sei:** testar esses casos difíceis na prática (Aulas 185–197, casos difíceis 3/3).
- **A vaga pede:** agentes ligados aos canais reais da empresa.
- **Preciso aprender:** como a mensagem entra no sistema (n8n e APIs).

### 2. Classificação do tema
O prompt descobre o tema entre 14: defeito, atraso, elogio, fora do prazo, dúvida, troca de tamanho, produto errado, cancelamento, produto danificado na entrega, endereço errado, reembolso, cupom que não funciona, segunda via da nota fiscal e pedido incompleto. Se tiver mais de um tema, ele reconhece e cuida de todos, mencionando cada um pelo nome.
- **Já sei:** escrever e testar o prompt que classifica e decide (grande teste final 18/18).
- **A vaga pede:** prompts para interpretação de dados, decisão e conversa.
- **Preciso aprender:** montar esse passo dentro de um fluxo no n8n.

### 3. Resposta no modelo certo, coletando provas
Cada tema tem seu modelo, em tom humano e amigável, na língua do cliente, até 60 palavras por tema. A IA junta as provas (fotos, número do pedido, data, uso) e quem decide é o humano — ela não promete troca, cancelamento ou reembolso antes de confirmar.
- **Já sei:** os 14 modelos, as regras e os testes de cada um.
- **A vaga pede:** escrever, testar e manter instruções, exemplos e regras de cada agente.
- **Preciso aprender:** buscar dados reais do pedido por API, em vez de só usar os dados colados no prompt.

### 4. Fora da lista: passa para um humano
Se o assunto não é nenhum dos 14 temas, ou a resposta não está nos dados, ele não inventa: "Essa eu não sei responder, irei passar o atendimento para um humano e logo te retornamos."
- **Já sei:** a regra de segurança e os testes dela (desconto fora dos dados, loja física, prazo de cidade sem dado).
- **A vaga pede:** olhar crítico para saber quando e por que a resposta do agente falhou.
- **Preciso aprender:** como essa passagem acontece no sistema real (fila de atendimento humano).

### 5. Teste e melhoria
Cada correção vira teste novo: caso difícil, correção escolhida, grande teste final de novo. Foi assim que o prompt chegou a 18/18.
- **Já sei:** testar, achar a falha, corrigir uma coisa de cada vez e retestar.
- **A vaga pede:** cuidar da qualidade dos agentes no dia a dia, com boa escrita e organização.
- **Preciso aprender:** medir qualidade com números (avaliação/evals) e noções de arquitetura de agentes — como eles se conectam e usam contexto.

## Resumo honesto
- **Já tenho:** engenharia de prompts na prática, com portfólio testado.
- **Em construção:** avaliação de respostas e regras de segurança.
- **Ainda não tenho:** n8n, APIs, Python/JavaScript e arquitetura de agentes. São meus próximos estudos.

Teoria é uma coisa. Papel aceita tudo. Prática, não.
