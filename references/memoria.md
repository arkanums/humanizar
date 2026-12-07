# Memória do projeto

Este ficheiro diz como guardar as regras de escrita na memória de um projeto, para o agente escrever melhor logo à primeira, mesmo quando a skill não é chamada.

## Quando oferecer

Na primeira vez que usas a skill num projeto, seja para escrever ou para reescrever, verifica se o agente consegue guardar memória ou um ficheiro de instruções do projeto (por exemplo `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, as regras do projeto ou as memórias da conta), mesmo que esse ficheiro ainda não exista. Se conseguir, e se as regras de escrita ainda lá não estiverem, faz primeiro o que te pediram e, no fim da mesma resposta, faz ao autor estas perguntas numa só mensagem. Nunca atrases o texto pedido por causa delas:

1. Quer que eu guarde regras de escrita na memória deste projeto?
2. Em que tom ou tons escreve neste projeto? (conversacional, ensaio, filosófico, científico, divulgação ou narrativa)
3. Mais ou menos quantas palavras quer por parágrafo?
4. Há mais alguma coisa que queira nas regras? Por exemplo, expressões a evitar, a forma de tratar o leitor, a pessoa gramatical ou uma amostra da sua escrita.

Guarda só se o autor disser que sim. Se disser que não, não voltes a perguntar nesta conversa. Se o agente não conseguir guardar memória de projeto, não perguntes nada e segue com a tarefa.

## O que guardar

Escreve as regras nas tuas palavras, de forma curta (até umas 250 palavras), mas mantém todos estes pontos:

- **Escrever sem comprimir:** com artigos, verbos e «que», dizendo quem faz o quê, uma ideia por frase.
- **Não escrever em séries de três:** ideias, exemplos ou situações em grupos de três, e listas disfarçadas na prosa, soam a esquema e não a escrita. Desenvolver um exemplo em vez de enumerar vários.
- **Escrever no tom pedido:** para cada tom que o autor escolheu, escreve uma regra curta, tirada da secção certa do `references/registos.md`, e um exemplo teu. Marca o exemplo assim: «Exemplo (só ilustra o tom; não é modelo de conteúdo)». Escolhe para o exemplo um tema diferente do projeto, para nunca o copiares.
- **Comprimento dos parágrafos:** o número de palavras que o autor indicou.
- **Português de Portugal**, salvo pedido em contrário.
- **O que o autor pediu na pergunta 4**, nas palavras dele.
- **Usar a skill `humanizar`** para escrever e rever os textos do projeto.

Não copies o texto deste ficheiro para a memória. Depois de guardar, mostra ao autor o que ficou escrito e diz onde.

## Mudar as regras

Quando o autor pedir para mudar as regras, atualiza a memória e mostra a versão nova. Uma regra do autor vale mais do que uma regra da skill.
