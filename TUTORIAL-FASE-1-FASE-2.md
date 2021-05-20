

TUTORIAL FASE 1:
------------------------------SERIALIZAÇÃO DE TEXTO----------------------------------------
-Criar variaveis JsonValue cujo key será um tipo do JSON (JsonString, JsonBoolean, etc);
-Adicionar essas variaveis a uma lista de JsonValue
-Criar um JsonObject e inserir essa lista
-Criar uma nova lista contendo JsonObject
-Criar uma variavel JSON que recebe a lista de JsonObject
-Fazer print da função writeText() (ex: json.writeText())
-Executor o main do PROJECTOFASE1
------------------------------FUNÇÕES DE PESQUISA----------------------------------------
-Para devolver todos os values de um JsonObject cujo tipo é JsonString fazer print da função findStrings(json)
-Para devolver todos os values cujo nome é igual ao fornecido fazer print da função findCertain(json, "NOME QUE QUER PROCURAR")

TUTORIAL FASE 2:
-Para conversão de tipos primitivos fazer um mapObject que recebe o tipo primitivo a converter
-Para conversão de mapas criar um MutableMap<String, Any>, inserir diversos valores nesse mapa e depois fazer o mapObject desse mapa juntamente com o writeText
-Para conversão de data class criar uma variavel com a class criada (ex: Student), preencher o seu construtor e no final fazer o mapObject juntamente com o writeText
-Para conversão de enumerados fazer o mapObject desse enumerado
-A função mapObject dependendo da complexidade dos elementos a refletir chama outras funções auxiliares que foram criadas
-No caso de querer excluir uma propriedade de uma data class poderá ser usada a anotação Deprecated no elemento a ignorar
-Executor o main do PROJECTOFASE2
