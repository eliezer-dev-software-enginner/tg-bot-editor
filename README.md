# TG-bot Editor

![Ícone do TG-bot Editor](src/main/resources/icon.png)

Editor desktop para criar, testar e executar fluxos de bots do Telegram. Cada projeto guarda seus gatilhos em `bot.json` e suas regras Java em `scripts/`. O editor oferece um painel visual; o bot gerado também pode rodar sozinho no Linux ou no Termux, sem JavaFX.

## Começar

O editor requer JDK 25, com `javac`, e um ambiente gráfico. Na raiz deste repositório:

```sh
./gradlew test
./gradlew run
```

Por padrão, o Gradle inclui os checkouts de `megalodonte-components` e `megalodonte-theme` do workspace Megalodonte. Em outra estrutura de pastas, use `-PuseLocalSources=false` se as dependências Megalodonte já estiverem disponíveis no Maven Local ou em um repositório configurado:

```sh
./gradlew -PuseLocalSources=false run
```

## Criar e executar um projeto

1. Clique em **Novo projeto**, informe o nome e a pasta de destino. O editor cria `bot.json`, `diagrams.json`, `scripts/`, o código do runner, o Gradle Wrapper e `.env.example`.
2. Abra um card de diagrama e edite seus componentes em **Propriedades**. Use **+ Script** quando a ação precisar de uma classe própria. A criação visual de novos diagramas ainda está em desenvolvimento.
3. Clique em **Aplicar** para atualizar o fluxo e em **Salvar projeto** para gravá-lo. **Executar teste** roda a ação selecionada localmente com a entrada de exemplo, sem enviar mensagem ao Telegram.
4. Preencha `TG_BOT_TOKEN` em **Variáveis de ambiente do projeto** ou no `.env` do projeto. Clique em **Executar** para iniciar o bot; o mesmo botão passa a **Parar** enquanto ele estiver ativo. A saída fica em `data/bot-runner.log` na pasta do projeto.

**Abrir projeto** seleciona um `bot.json` existente. **Abrir pasta do projeto** mostra os arquivos para edição externa. **Construir bot** salva o projeto e o diagrama aberto, gera `comandos.txt`, executa o build Gradle e verifica os fluxos Java sem iniciar o bot. Também cria `build/distributions/bot-portatil.zip` com o JAR, `bot.json`, `diagrams.json` quando existir e os arquivos Java de `scripts/`. O pacote não inclui `.env`, dados, imagens ou outros recursos externos: transfira-os separadamente quando forem necessários. O resultado aparece no editor e o log fica em `build/tg-bot-editor-build.log`. O menu Telegram reúne comandos dos diagramas ativos e dos fluxos existentes. Reinicie o bot depois de alterar fluxos ou scripts.

Para usar o pacote em outra máquina com JDK 21 ou superior, extraia-o e execute `java -jar bot.jar --check bot.json`. Crie um `.env` na pasta extraída com `TG_BOT_TOKEN` e `TG_BOT_ADMIN_ID` e inicie com `java -jar bot.jar bot.json`. Use apenas uma instância por token, pois duas instâncias disputam o long polling.

Um projeto criado pelo editor tem esta estrutura:

```text
meu-bot/
├── bot.json                 # gatilhos, padrões e ações
├── diagrams.json            # diagramas visuais; os habilitados têm prioridade sobre bot.json
├── scripts/                 # classes Java do projeto
├── runtime/                 # runner e API genérica do bot
├── gradlew                  # build independente do editor
├── .env.example             # variáveis disponíveis, sem segredos
├── .env                     # configuração local, ignorada pelo Git
└── data/                    # estado e logs locais, ignorados pelo Git
```

A tela inicial mostra os diagramas do projeto em cards. Clique em **Abrir diagrama** para editar o fluxo visual; fluxos ainda não migrados continuam no `bot.json` e são executados pelo runner. Ao selecionar um componente no canvas, o painel mostra seu nome e suas propriedades: **Tipo de evento** e **Padrão** para o início ou **Texto da resposta** para a resposta síncrona. No componente **Timer**, informe o intervalo em minutos; o fluxo inicia com o bot e é repetido após cada intervalo. No diagrama `start`, selecione cada um dos dois componentes para editar esses campos e depois clique em **Salvar diagrama**. Ao selecionar um nó **Java**, edite sua **Action** no próprio diagrama. Para passar seu retorno à resposta síncrona, use `{{output}}` no campo de texto; isolado, ele também encaminha mensagens ou listas sem convertê-las em texto. A action pode chamar classes existentes em `scripts/`. Ao salvar, um diagrama habilitado tem prioridade sobre o fluxo legado do mesmo comando. O formato e as decisões em aberto estão em [proposta do editor de diagramas](docs/proposta-editor-diagramas.md).

No painel **Propriedades**, use **Duplicar** para copiar a configuração do componente sem suas conexões, ou **Excluir** para removê-lo e retirar as conexões ligadas a ele; grave com **Salvar diagrama**. Componentes de início não podem ser duplicados. Um Splitter que já possui subfluxo ainda não pode ser duplicado; ao excluir um Splitter, seu subfluxo é preservado. A resposta síncrona exibe uma prévia do texto configurado; referências dinâmicas usam uma mensagem de exemplo.

O componente **Converter** transforma o valor recebido sem uma action Java. Em **Conversão**, escolha `JSON_PARSE` (texto JSON para dados), `JSON_STRINGIFY` (dados para texto JSON), `BASE64_ENCODE` ou `BASE64_DECODE` (texto UTF-8) ou `TEXT_TRIM` (remove espaços nas extremidades). Em **Valor de entrada**, use `{{output}}` para o resultado anterior ou uma referência como `{{output.body}}`. Por exemplo: **Rest HTTP → Converter** com `JSON_PARSE` e `{{output.body}}` entrega os dados JSON à próxima etapa. JSON ou Base64 inválido interrompe o fluxo.

Para criar um fluxo, clique em **+ Novo diagrama**, dê um nome e arraste um componente de início e as etapas desejadas para o canvas. O diagrama nasce como rascunho: conecte o início, marque **Diagrama ativo** e clique em **Salvar diagrama** para habilitá-lo. Para bot já em execução, reinicie-o após salvar para carregar as alterações.

O [contexto e andamento](docs/CONTEXT.md), as [decisões](docs/DECISIONS.md) e as [próximas etapas](docs/TODO.md) acompanham a evolução do projeto.

Na tela de um diagrama, arraste um item da paleta **Componentes** para posicioná-lo no canvas e clique em **Salvar diagrama** para guardá-lo. Cada diagrama admite um início. Os novos componentes começam sem conexão: arraste a alça direita da origem até a alça esquerda do destino. Componentes de início possuem somente saída; a resposta síncrona possui somente entrada. Para excluir uma ligação, clique na seta e use **Excluir conexão** nas propriedades. A seta também permite escolher ALWAYS, IF ou ELSE e editar uma comparação simples. Para criar outro ramo, primeiro configure a saída existente como IF e arraste novamente da origem até outro destino; a nova saída será ELSE. Conexões duplicadas ou que criariam ciclos são recusadas.

O **Rest HTTP** permite configurar URL, método (GET, POST, PUT, PATCH, DELETE ou HEAD) e corpo opcional em UTF-8. Opcionalmente, informe uma variável de ambiente que substitui a URL quando estiver preenchida. Conecte-o diretamente a um componente Java: a action recebe `input` como um mapa com `status` (inteiro), `body` (texto) e `headers` (mapa de listas). Exemplo:

```java
var resposta = (java.util.Map<?, ?>) input;
return resposta.get("body");
```

Também é possível informar cabeçalhos, um por linha, por exemplo `Content-Type: application/json` e `X-Usuario: {{output.usuario}}`. URL, corpo e valores dos cabeçalhos aceitam `{{input.campo}}` e `{{output.campo}}`; use valores já codificados para trechos de URL. Para autenticação Bearer, configure no painel somente o nome de uma variável, como `API_TOKEN`, e defina seu valor no `.env` do projeto. O token não precisa ser salvo no diagrama. Uma referência ausente ou uma variável de token vazia interrompe o fluxo.

Respostas HTTP de erro também são retornadas com seu status; falhas de conexão e URLs inválidas interrompem o fluxo. A conexão tem limite de 10 segundos e a requisição, 20 segundos. A codificação da resposta ainda não é configurável. Projetos antigos precisam atualizar os arquivos do runtime para executar esse componente.

Condições aceitam `EQ`, `NE`, `LT`, `GT`, `LE` e `GE`. Use `{{input.campo}}` para dados recebidos pelo subfluxo e `{{output.campo}}` para o resultado anterior; `''` representa texto vazio. Por exemplo, `{{input.image}} NE ''` segue o ramo IF quando há imagem; caso contrário, segue ELSE. Se mais de um IF corresponder, o primeiro na ordem do diagrama é escolhido. O editor ainda não altera grupos avançados existentes.

O componente **Composição** monta uma mensagem sem código de apresentação. Em suas propriedades, adicione ou remova elementos `TEXT`, `IMAGE`, `LINK` e `BUTTON`; os valores podem conter referências como `{{input.title}}`. Em um botão, escolha `URL` ou `CALLBACK` e informe o destino. Para colocar botões lado a lado, informe o mesmo número positivo em **Linha do botão**; deixe em branco para uma linha própria. A prévia acompanha a composição e usa uma imagem do aplicativo e um texto de exemplo para dados dinâmicos, sem executar o fluxo. Uma composição aceita uma imagem; a legenda longa é reduzida para caber no Telegram, preservando o último link.

Para incluir uma lista de botões produzida por outra etapa, adicione um elemento `BUTTONS` e informe uma referência como `{{input.buttons}}`; cada item deve ser um `BotButton`. A opção **Interpretar texto como HTML do Telegram** ativa o formato HTML na mensagem. No subfluxo do Splitter, actions após outras etapas podem consultar `originalSplitterItem` para acessar o item original; `input` continua sendo o resultado da etapa anterior.

O **JsonDB** lê e altera dados em um arquivo JSON. Em **Arquivo JSON**, informe um caminho `.json`, absoluto ou relativo ao projeto, ou uma variável como `${TG_BOT_DATABASE_FILE}`. Em **Caminho dos dados**, indique os campos separados por pontos: `user.name` obtém o nome dentro de `user` e `products.fixes_id` reúne os identificadores dos produtos de uma lista. Deixe o caminho vazio para ler todo o documento. Se um campo simples não existir, a leitura retorna `null`; ao atravessar uma lista, campos ausentes são ignorados e listas encontradas são reunidas.

As operações `SET` e `REMOVE` definem ou removem um valor em um caminho dentro de objetos, como `user.name`. Em `SET`, informe o valor recebido da etapa anterior; `REMOVE` não precisa de valor.

Para inserir, atualizar ou excluir, indique o caminho da lista, o registro recebido (por exemplo `{{output.record}}`) e seus campos de identificação, como `id`. O caminho pode conter uma referência dinâmica em um segmento, por exemplo `destinos.{{output.usuario}}`. As gravações atravessam objetos até a lista; para modificar elementos dentro de uma lista, selecione primeiro o registro apropriado. Após a alteração, a etapa encaminha os dados recebidos; em uma inserção, também informa se o registro foi incluído.

Para inspecionar um Splitter existente, selecione-o e clique em **Criar ou abrir subfluxo**; o subfluxo abre em um popup sobre o diagrama atual. Use **Salvar diagrama** para gravar as alterações e **Fechar** para retornar ao diagrama que o contém. O caminho `{{output}}` percorre a lista devolvida pela etapa anterior; use, por exemplo, `{{output.result.items}}` para uma lista dentro de mapas aninhados. No subfluxo, a primeira action Java recebe cada item em `input` e sua posição (começando em zero) em `index`; nas actions seguintes, `input` recebe o resultado da etapa anterior. O Splitter devolve as respostas em ordem. Nas propriedades, `list` mantém os resultados, `concat` reúne textos e `flatten` reúne os itens das listas retornadas.

Os editores Java destacam os tipos comuns, a API do bot e as classes encontradas pelos nomes dos arquivos `.java` em `scripts/`. Ao criar um script pelo editor ou abrir novamente o diagrama, a lista é atualizada para o projeto atual.

![Diagrama start no editor, com entrada e resposta ligadas](docs/images/diagrama-start-editor.png)

Para validar ou executar o projeto sem abrir o editor, use JDK 21 ou superior dentro da pasta criada:

```sh
./gradlew clean build
java -jar build/libs/*.jar --check bot.json
java -jar build/libs/*.jar bot.json
```

`--check` compila e valida os fluxos sem conectar ao Telegram nem exigir token. Antes da execução real, copie `.env.example` para `.env` e configure o token. O README gerado no projeto explica o uso no Termux.

## Gatilhos e botões

O campo **Padrão** depende do gatilho:

| Gatilho | Exemplo de padrão | Quando executa |
| --- | --- | --- |
| `COMMAND` | `/menu` | Comando recebido, inclusive com argumentos ou `@nome_do_bot`. |
| `TEXT` | `pedido:*` | Texto que começa com `pedido:`. |
| `CALLBACK` | `menu:detalhes` | Clique em botão que envia esse dado. |
| `PHOTO` ou `DOCUMENT` | `*` | Qualquer mensagem do tipo correspondente. |
| `INTERVAL` | `10` | A cada 10 minutos. |
| `DAILY` | `09:00,18:30` | Nos horários indicados. |

Em `TEXT`, `CALLBACK`, `PHOTO` e `DOCUMENT`, `*` aceita qualquer valor e um asterisco final cria um prefixo, como `menu:*`. Um padrão exato tem prioridade sobre prefixos; `*` serve como fallback. `COMMAND` não usa asterisco.

Para montar um menu visual, adicione uma **Composição** com um elemento `TEXT` com o valor `Escolha uma opção:` e dois elementos `BUTTON`:

- Para **Detalhes**, informe o texto `Detalhes`, o tipo `CALLBACK` e o destino `menu:detalhes`.
- Para **Site**, informe o texto `Site`, o tipo `URL` e o destino `https://example.com`.

O clique em **Detalhes** envia `menu:detalhes` ao bot. Crie outro diagrama com início `CALLBACK` e esse padrão e conecte uma resposta com o texto desejado. Use `menu:*` para receber vários callbacks da mesma família; `context.text()` contém o dado recebido. O botão **Site** abre a URL. Cada botão aparece em sua própria linha. Fluxos legados ainda podem retornar `BotReply` enquanto são migrados para a composição.

As respostas, permissões, assinaturas de canais e regras de anúncios pertencem aos scripts do **projeto do bot**. O editor fornece os gatilhos, a persistência e o transporte Telegram; ele não define os comandos particulares de um bot.

## Configuração e dados

O `.env` é local e ignorado pelo Git. Variáveis do processo prevalecem sobre ele. O token do bot é `TG_BOT_TOKEN`; `TG_BOT_ADMIN_ID` e `YOUTUBE_API_KEY` ficam disponíveis para scripts que precisem deles. O banco JSON do runner fica, por padrão, em `data/bot-database.json` dentro do projeto. Defina `TG_BOT_DATABASE_FILE` para usar outro arquivo `.json`; um caminho relativo é resolvido a partir da pasta do projeto.

O editor guarda a lista de projetos recentes na configuração do usuário, fora dos projetos. Ao abrir, restaura o projeto principal configurado, o mais recente ou cria um projeto inicial. Se precisar indicar explicitamente o projeto principal, use a propriedade de sistema `tg.bot.editor.canonicalBot` com o caminho de seu `bot.json`.

## Empacotar

O empacotamento usa Python 3 e a biblioteca separada `megalodonte-packaging`, instalada no ambiente ou indicada por `MEGALODONTE_PACKAGING_HOME`:

```sh
python3 scripts/package.py build appimage
```

O [workflow de empacotamento](.github/workflows/package.yml) produz pacotes para Linux e Windows em execução manual ou tag `v*`.

Exemplo de action Java dentro do subfluxo de um Splitter:

```java
return "Item " + (index + 1) + ": " + input;
```

Uma Resposta síncrona seguinte pode enviar esse resultado com `{{output}}`.

## Aviso de Propriedade Intelectual e Restrições de Uso

Este software é protegido por direitos de propriedade intelectual. Sua utilização
não implica a transferência de quaisquer direitos sobre seu código-fonte,
arquitetura, identidade visual, funcionalidades ou demais materiais que o compõem.

Salvo mediante autorização expressa do autor ou nas hipóteses permitidas pela
legislação aplicável, é estritamente proibido:

- Realizar engenharia reversa, descompilação ou desmontagem do software;
- Extrair, modificar ou reproduzir seu código-fonte indevidamente;
- Replicar, copiar, clonar ou distribuir, total ou parcialmente, seus materiais proprietários;
- Remover, alterar ou ocultar os créditos de autoria e avisos de propriedade intelectual;
- Apropriar-se de seus materiais ou reivindicar indevidamente a autoria sobre eles.

Qualquer reprodução ou utilização autorizada deverá preservar os devidos créditos
ao autor original. A simples atribuição de autoria não substitui a necessidade
de autorização prévia.

O descumprimento destas disposições poderá resultar nas medidas legais cabíveis.

### Autoria e Créditos

**Autor e desenvolvedor:** Eliezer Assunção de Paulo

**GitHub:** [eliezer-dev-software-enginner](https://github.com/eliezer-dev-software-enginner)

---

© 2026 Eliezer Assunção de Paulo. Todos os direitos reservados.
