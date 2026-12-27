# Agente de anúncios

Sou sênior em marketing (11 anos) e estou em transição para engenheiro de IA júnior. Este é o agente que estou construindo com o que aprendi no marketing. Ele já funciona e está sendo testado em trabalhos reais. Aqui está a história; o código é fechado.

## O problema

Anúncio que traz conversa barata nem sempre traz venda. O custo por conversa, sozinho, não diz onde o dinheiro está se perdendo: no anúncio, no público ou no atendimento.

Isso aconteceu comigo: numa campanha minha, teve gente achando que o anúncio era vaga de emprego. O número de conversas sozinho não mostrava isso. Quis um agente que olhasse o caminho inteiro e me deixasse decidir.

## O que o agente faz

1. Lê os totais da campanha.
2. Faz as contas com regras, sem adivinhar número. O que não se sabe fica em branco.
3. Aponta o que precisa de atenção e propõe um próximo passo.
4. Espera uma pessoa dizer sim ou não. Ele não altera a conta, não publica e não fala com cliente.

Em volta dele há uma equipe no modelo de agência: um coordenador, especialistas (tráfego, criativo, dados, atendimento, comercial) e um revisor. Hoje os especialistas são regras em Python.

## Em teste com uma campanha real

Campanha de uma assessoria de vistos para a Espanha, da qual sou dono, de 15/10 a 26/12/2026:

- R$ 910,49 em anúncios
- 725 conversas, a R$ 1,26 cada
- Na semana de 17 a 23/12, a conversa subiu para R$ 5,06 e o programa marcou a semana para revisão

Esses números mostram o que o agente lê. Eles não são um resultado causado por ele.

## Onde está hoje

| Parte | Situação |
|---|---|
| Contas, regras e aprovação humana | Funcionando, 111 testes automatizados passando (27/12/2026) |
| Casos de avaliação no modo sem IA | 15 de 15 casos de regras |
| Explicação e estudo com modelo de linguagem | Escrito, ainda não medido com a API real |
| Página para outras pessoas testarem | Protótipo privado |

## Quem faz

Felipe Aguiar. Construo com apoio de IA e estudo para escrever e explicar cada parte.
[LinkedIn](https://www.linkedin.com/in/felipe-aguiar-a03539117/) · felipe.aguiar.marketing@gmail.com
