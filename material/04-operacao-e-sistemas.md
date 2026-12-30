# Operação e sistemas

## Números de outubro de 2026

| | |
|---|---|
| Conversas novas por mês | 3.000 (cerca de 100 por dia) |
| Chegam fora do horário | 62% |
| Pico | 25 conversas novas em uma hora, entre 21h e 22h |
| Primeira resposta no horário | 11 minutos (mediana) |
| Primeira resposta fora do horário | manhã do próximo dia útil |
| Mães que chegam fora do horário e não respondem mais | 45% |
| Mensagens da mãe por conversa | 14, em média, contando todas as conversas |
| Conversas com pelo menos um áudio | 35% |
| Mães que voltam por outro número | 8% |
| Conversas que viram contrato | 9% |

A equipe tem 6 atendentes. Todos usam o mesmo número de WhatsApp, pela caixa de entrada do CRM.

## WhatsApp

A Girassol usa a API oficial. Resumo do que importa:

- Cada mensagem da mãe chega por webhook. O mesmo evento pode chegar mais de uma vez, e a ordem não é garantida.
- O webhook espera uma resposta em poucos segundos. Se não receber, envia o evento de novo.
- Áudio e imagem chegam como um identificador, e o arquivo é baixado depois.
- Passadas 24 horas da última mensagem da mãe, só dá para enviar modelos aprovados pela Meta, que são pagos.

## CRM (Trevo)

É o sistema da equipe. Hoje os eventos do WhatsApp chegam nele, e ele consegue repassar uma cópia para outro endereço. Mensagens enviadas direto pela API do WhatsApp também aparecem na tela da equipe.

Esta é a lista completa do que a API do Trevo faz:

| Chamada | O que faz |
|---|---|
| `GET /contatos?telefone=` | Busca o contato pelo telefone, com o id da conversa aberta |
| `POST /contatos` | Cria um contato |
| `PATCH /contatos/{id}` | Atualiza nome, data do bebê e situação de trabalho |
| `POST /conversas/{id}/atribuir` | Passa a conversa para uma pessoa ou para a fila |
| `POST /conversas/{id}/notas` | Escreve uma nota que só a equipe vê |

O que a equipe já aprendeu com ele:

- A resposta leva em torno de 800 ms. Cerca de 3% das chamadas estouram o tempo, e às vezes o registro foi criado mesmo assim.
- Aceita até 20 chamadas por minuto.
- Cai mais ou menos uma vez por semana, por 10 a 20 minutos.
- Avisa por webhook quando uma pessoa da equipe envia mensagem numa conversa.

## Orçamento

- Até **R$ 600 por mês** com modelos de IA. Considere US$ 1 = R$ 5,50.
- O servidor fica fora dessa conta, mas a Renata quer algo simples de manter. A Girassol não tem equipe técnica. Quem vai cuidar do sistema é você, em meio período.

## Recado do jurídico (Dr. Paulo, 10/11/2026)

> Renata, sobre a ideia da IA, preciso que fique claro:
>
> 1. Quem diz se a mãe tem direito, e quanto vai receber, é a nossa análise. Nem atendente nem robô pode afirmar isso na conversa. Já tivemos reclamação.
> 2. CPF, documento e senha do gov não podem ser pedidos na conversa. O CPF e os documentos vão pelo link seguro, na hora do contrato. Senha a gente não pede nunca.
> 3. Informação de um processo só pode ir para a própria cliente. Marido, irmã e cunhada não contam.
> 4. Se a pessoa perguntar se está falando com um robô, a resposta tem que ser verdadeira.
> 5. Temos que conseguir mostrar depois o que foi dito para cada cliente, e apagar os dados se ela pedir.
