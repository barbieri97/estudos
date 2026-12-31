
Você irá criar essa minha pasta, que, hoje, é feita através de agentes de IA, em uma aplicação.

Essa aplicação irá rodar localmente via docker.

Essa pasta já tem muitas informações e dados, pode consultá-los para ter mais contexto. Em resumo, se trata de uma aplicação para melhorar a escrita dos usuários, com métricas e dados do avanço ou retrocesso da leitura.

Hoje, as soluções de IA vem pelo agente, mas na aplicação você irá usar uma biblioteca para conseguir usar a vercel ai gateway.

O usuário deverá cadastrar a própria chave da vercel e ainda escolher o modelo que quer usar. 

Deve ter cadastro de usuários.

O texto que será avaliado deve vir ou de um doc feito upload ou de colar o texto na area dele.

Além de um texto com a avaliação, quero que seja mostrado, em uma area editável, onde foram encontrado os erros e com as sugestões, visualmente aparentes, das correções.

O dashboard deve ter os filtros, por exemplo, da média das ultimas x avaliações. E lá constar as métricas do usuário.

Os tipos de textos devem ser editáveis e com possibilidades de colocar outros, caso o usuário escreva textos específicas.

Precisa ter uma página com a fundamentação teórica do método utilizado para a forma que você vai avaliar o texto. Antes de fazer isso, quero que julgue a forma de avaliação e se ela está adequada. 

Após isso, você irá escrever um artigo, que será exposto na própria aplicação explicando como funciona a avaliação. Nesse artigo deverá constar as lacunas do método utilizado.

O usuário deverá poder dar instruções personalizadas, e filtrar se aquela instrução vale para todos os tipos de textos, ou se somente para alguns específicos.

Comece com um brainstorm, para esclarecer todas as duvidas que possa ter do projeto.

## Pontos que precisamos decidir

1. qual banco de dados usar? Estou com duvida entre usar um relacional ou um não relacional com base no estilo dos dados que vamos trabalhar.
2. Qual a stack? Acho que para o frontend, usar nuxt mas o backend fico na duvida se usar o o próprio do nuxt, uma outra stack ou usar o supabase local.
3. A IA será usada somente para avaliar o texto, ou teria outras funcionalidades? Se tiver, quais? E se tiver, o usuário deverá poder escolher qual modelo da Vercel usar para cada função. Por exemplo: pode ser legal ter um leitor do texto e até mesmo um leitor das avaliações. Ou seja, ter um motor de leitura geral e poder aplicar em diversos textos.
4. Como importar as skills na mensagem enviada para a IA e evitar mandar tudo desnecessáriamente e fazer a IA pedir mais infos caso precise, isso de forma automátizada, simulando o que os agentes fazem.
5. Qual nome dar a esse projeto?

No final, crie um repositório no github com um readme.md completo explicando como fazer funcionar. De preferência, crie um actions para deixar as imagens já disponíveis no local do github para os usuários interessados conseguirem baixar.