# Teste técnico LexVita: Engenharia de IA

Oi! Neste teste queremos ver **como você pensa e desenha software**.

Use IA à vontade, em tudo: Claude Code, Cursor, o que preferir. Não vamos dar nota para o código. Vamos olhar as decisões que você tomou, o que pediu para a IA e como soube que o resultado estava certo.

## O problema

A **Assessoria Girassol** ajuda mães a pedir o salário-maternidade. As mães chegam por anúncio e conversam pelo WhatsApp. A fundadora, Renata, quer colocar IA nesse atendimento.

Ela mandou um áudio com o que quer, e juntamos o material que existe hoje. Está tudo na pasta `material/`:

| Arquivo | O que é |
|---|---|
| `01-audio-da-renata.md` | Transcrição do pedido da fundadora |
| `02-conversas.md` | Sete atendimentos feitos por pessoas |
| `03-base-de-conhecimento.md` | O que a equipe consulta para responder |
| `04-operacao-e-sistemas.md` | Números, sistemas, orçamento e regras do jurídico |

O material é como o de um cliente de verdade: tem lacunas, opiniões e coisas que não batem. Lidar com isso faz parte do teste.

A Girassol, as pessoas e as regras foram inventadas. Use só o que está no material, mesmo que você conheça regras diferentes do INSS.

## O que entregar

Coloque tudo dentro de `entrega/`:

```
entrega/
├── ARQUITETURA.md
├── fatia/
│   └── README.md
└── ia/
    └── DIARIO.md
```

### 1. A arquitetura: `ARQUITETURA.md`

Até 4 páginas, com pelo menos um diagrama. Escreva para alguém técnico que vai construir isso com você. Queremos entender:

- qual problema você decidiu resolver, e o que deixou de fora;
- as partes do sistema, o que cada uma faz e como uma mensagem passa por elas;
- como o agente conversa: o que o modelo decide e o que o código decide;
- o que acontece quando algo dá errado;
- as decisões mais importantes, com a alternativa que você descartou e o motivo;
- quanto custa por mês, com a conta;
- o que você assumiu por falta de informação;
- o que entra primeiro no ar e o que fica para depois.

### 2. Uma fatia funcionando: `fatia/`

Escolha **a parte da sua arquitetura que você acha mais arriscada** e construa só ela. O objetivo é provar que a ideia para em pé. Não precisa ser o sistema inteiro.

- Use **LangChain e/ou LangGraph** com um modelo **Claude**. A linguagem é escolha sua.
- Simule o WhatsApp, o CRM e qualquer outro serviço como achar melhor. Não precisa integrar nada de verdade.
- Precisamos conseguir **conversar com ela**, pelo terminal ou por uma página simples. Se a parte que você escolheu não for a conversa em si, coloque uma conversa básica por cima para a gente ver funcionando.
- Poucos casos de teste bem escolhidos bastam. Preferimos cinco difíceis a trinta fáceis.
- No `README.md` da fatia, conte por que escolheu essa parte, como rodar, como você testou e o que descobriu. Mostre também o que não funcionou.

### 3. Seu trabalho com a IA: `ia/`

- As **especificações** que você escreveu para a IA construir a fatia: planos, prompts principais, arquivos de regras. Pode ser do jeito que você usou, sem passar a limpo.
- **Uma sessão completa** com a IA, exportada ou copiada, à sua escolha. Ela vai ficar pública, então remova a chave e dados pessoais antes.
- Um `DIARIO.md` de até 1 página: o que você delegou, o que fez questão de decidir, onde a IA errou ou sugeriu algo ruim e como você percebeu.

## Como entregar

1. Faça um **fork** deste repositório.
2. Trabalhe no seu fork, com commits normais. Deixe o histórico como aconteceu.
3. Copie `.env.example` para `.env` e coloque a chave ali. O `.env` já está no `.gitignore`.
4. Quando terminar, abra um **pull request** para a branch `main` deste repositório e preencha o modelo que aparece.

O fork e o pull request são **públicos**. Se quiser guardar o trabalho para você até o fim, faça os commits no seu computador e envie tudo no dia da entrega. O pull request não será aceito no repositório: ele serve para a avaliação, e o código continua seu.

## Regras do jogo

- **Tempo:** até 8 horas de trabalho. O prazo de entrega está na mensagem que você recebeu. Se o tempo acabar, pare e escreva o que faria a seguir. Cortar escopo bem conta a favor. Esperar nossas respostas não entra nas 8 horas.
- **Perguntas:** você pode mandar **uma rodada de perguntas** para a Renata, quantas quiser na mesma mensagem, respondendo ao contato que te enviou o teste. Respondemos em até 1 dia útil. Para o que ficar sem resposta, assuma algo e registre.
- **Chave da Anthropic:** você recebe em separado. Ela é só para este teste, tem limite de US$ 20 e vale até a conversa ao vivo. Ela só dá acesso aos modelos Claude, e a Anthropic não oferece modelo de embeddings. Nunca envie a chave para o GitHub. Se ela vazar, avise na hora e trocamos.
- **Seu trabalho é seu:** não vamos usar o que você entregar em produção.

## Como vamos avaliar

| O que olhamos | Peso |
|---|---|
| Entendimento do problema: o que você resolveu, o que cortou, o que questionou | 15 |
| Arquitetura do software: partes, estado, dados e falhas | 20 |
| Arquitetura do agente de conversação | 20 |
| Autonomia e qualidade do que você pediu para a IA | 15 |
| Como você provou que funciona, incluindo custo | 10 |
| Conversa ao vivo | 20 |

A fatia precisa rodar e combinar com a arquitetura. Ela serve de prova para os itens acima. Capricho visual e funcionalidade extra não somam pontos.

## Depois da entrega

Fazemos uma conversa de 75 minutos por vídeo. Você mostra a fatia, explica suas decisões e resolvemos juntos um problema novo em cima da sua arquitetura, com a sua IA aberta na tela. Não precisa preparar slides.

Bom trabalho!
