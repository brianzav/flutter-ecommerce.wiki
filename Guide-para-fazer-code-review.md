👩🏻‍🏫 A ideia aqui é te mostrar como fazemos code review aqui, fique a vontade para nos trazer feedback para melhorar nosso jeito de fazer CR.


## A essência
Para que seja possível aproveitar ao máximo um Code Review, seja no papel de revisor, seja no papel de revisado, precisamos combinar algumas coisas antes. Uma delas, se não a mais importante, é o nosso estado mental durante o momento da revisão.

Aqui vão alguns pontos de atenção:

Mantenha o respeito :upside_down: 
Acima de tudo, respeito. Respeito é bom e todos gostam. Respeito é a base do time.

Se você identificar que alguém faltou com respeito, converse, explique seus pontos e tente entender o lado da pessoa. Se isso não resolver, escale o problema para sua liderança.

## Seja gentil :heartbeat: 
Já ouviu aquela famosa frase "gentileza gera gentileza"?

Pois bem, seja gentil na hora de fazer ou responder suas revisões. Você nunca saberá quando estará do outro lado. É muito fácil a comunicação escrita gerar ruídos, ainda mais para nós devs, que temos uma tendência a ser menos prolixos, abreviar coisas e misturar português com inglês.


## Tente ser o mais objetivo possível
Pense que outras pessoas vão ler seus comentários, por isso deixe bem claro onde você está querendo chegar, quais seus pontos e sugestões (se houver).

Ninguém quer ler #textao , muito menos comentários que não levam a lugar nenhum 👹

## Não leve para o lado pessoal ✌🏼
Mais uma vez, são apenas palavras. Se você achar que alguém passou dos limites (de forma respeitosa, é claro) busque entender o lado da pessoa, chame para conversar e dê feedbacks.

Não fique se preocupando com "o que fulano vai pensar de mim se eu comentar isso?" ou "o que vão pensar de mim se admitir que não sei X, Y, Z?". Estamos juntos nessa jornada de crescimento e aprendizagem.

## Guia para revisores
Um Code Reviewer deve olhar para as seguintes questões:

Design: O código está bem arquitetado e é apropriado para o seu sistema?

Funcionalidade: O código se comporta como o autor gostaria que se comportasse? É um jeito que funciona bem para os usuários?

Complexidade: O código poderia ser mais simples? Outro desenvolvedor será capaz de entender e usar o código quando precisar no futuro?

Testes: O código tem os adequados e bem arquitetados testes automatizados? 

Nomenclatura: O dev escolheu nomes claros para variáveis, classes, métodos, etc.?

Comentários: Os comentários são claros e úteis?

Style: O código segue nosso style guide?

Documentação: O desenvolvedor atualizou a documentação necessária?

(Referência: [Code Review Developer Guide da Google](https://github.com/google/eng-practices/blob/master/review/index.md#what-do-code-reviewers-look-for-look_for). Cada um dos pontos é aprofundado em [What to look for in a code review](https://github.com/google/eng-practices/blob/master/review/reviewer/looking-for.md))

Legendas
Nós notamos que existem alguns tipos "comuns" de comentários de reviews, por isso decidimos criar uma legenda para que não haja ruído entre o tom do comentário por parte do revisor e seu entendimento por parte do revisado.

### Code Style 🎩**(:top_hat:)**
Comentários relativos a estilo de código. Observou que alguém vacilou na indentação? Faltou uma , ou um ; ? A pessoa poderia ter deixado o código mais simples/legível? Ou quem sabe tem uma sequência muito complexa de if/else que poderia ser resolvido de forma mais simples? Utilize essa legenda:

### Reflexão / Pensamento 💭 (:thought_balloon:)
Tá pensando em alguma coisa que é incerta? Que você não domina muito ou não sabe como se expressar? Ou talvez você esteja com alguma coisa na cabeça e não sabe se isso tem muita importância? Tá tirando uma dúvida? Então esse aqui é a legenda que você está procurando.

### Ponto de atenção :warning: **(:warning:)**
Sabe aquela linha que dá vontade de torcer o nariz na hora que a gente lê? Ou quando nós batemos o olho e falamos "EEEEEEPA! PAROU PAROU!"? Pode ser tanto uma regra de negócio que foi violada quanto algum princípio SOLID (entre outros patterns acordados com o time).

Utilize essa legenda :warning:, para ressaltar algo que você considera perigoso, que pode prejudicar a saúde da nossa codebase.

### Mandou bem! 🎉 (:tada:)
Se você quer elogiar o seu coleguinha pela abstração, organização, implementação, correção de algum TODO ou qualquer outra coisa que você julga se encaixar nessa categoria, essa é a legenda que você busca. Atenção para não colocar dúvidas nem coisas importantes aqui. Essa legenda serve para reconhecer um feito, não para questionamentos.