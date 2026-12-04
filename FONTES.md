# Fontes únicas de verdade do site da 70ª RBras

Este arquivo responde a uma pergunta: onde se edita cada informação que o site publica. Ele existe porque a mesma informação já esteve escrita em dois lugares, o que fez o site exibir horário, nome e endereço divergentes conforme a página. A regra que substitui esse estado é simples: cada fato mora em um arquivo só, enquanto as páginas apenas o exibem.

A verificação dessa regra é automática. O arquivo `scripts/checar_fontes.mjs` varre o repositório procurando fato escrito à mão em página, recusando a publicação quando encontra algo fora da lista de pendências conhecidas. O plano completo de correção está em `claude/plano-fontes-unicas-70rbras.md`, no projeto da comissão.

Quem mantém o site deve ler as seções 1 e 2. Quem apenas edita conteúdo durante o evento precisa das seções 1 e 4. A seção 5 interessa a quem for assumir o site na 71ª RBras.

---

## 1. Onde editar cada informação

| Informação | Onde editar | Quem exibe |
|---|---|---|
| Programação, salas, trabalhos, pessoas do programa | Planilha do Google, abas publicadas em CSV | `programacao.html`, `apresentadores.html` |
| Nome, tema, datas, endereço, e-mail, links externos | `data/config.js` | todas as páginas |
| Endereço do local, em campos separados | `data/config.js`, campos `local_logradouro` a `local_cep` | `logistica.html`, `wasa.html` |
| Destino usado no cálculo de rota | `data/config.js`, campo `endereco_rota` | `logistica.html`, `wasa.html` |
| Prazos, lotes de inscrição | `data/dates.js`, cada registro com `id` estável | home, `inscricoes.html`, `premios.html` |
| Valores de inscrição | `data/inscricoes.js` | `inscricoes.html` |
| Links dos modelos de pôster e de apresentação oral | `data/config.js`, campos `link_modelos_poster` e `link_modelos_oral` | `apresentadores.html` |
| Instruções de pôster e de apresentação oral | `data/apresentadores.js` | `apresentadores.html` |
| Ponto da previsão do tempo (dias vêm do prazo `evento`) | `data/config.js`, campo `clima` | Hero da Home, `logistica.html` (quadro Clima) |
| Restaurantes próximos, distâncias a pé até CDC e IMECC, limites "a pé" e "Uber" | `data/restaurantes.js` | `logistica.html#restaurantes` |
| Wi-Fi no evento: nome das redes, instruções de acesso além do contato da DETIC; a FAQ além da faixa de aviso só remetem à seção | `data/wifi.js` | `logistica.html#wifi` |
| Aproveite Campinas: bares, cafés, shoppings além de parques; quem já está em Restaurantes é citado pelo nome | `data/cidade.js`, lendo `data/restaurantes.js` | `logistica.html#aproveite-campinas` |
| Convidados além das palestras | Planilha: aba `convidados` diz quem é convidado (tipo, ordem); título e resumo vêm da atividade dele nas abas `atividades` e `resumos` (via `data/programacao.json`), com `tema`/`resumo` da aba `convidados` só como reserva; gera `data/speakers.js` | `palestrantes.html`, home |
| Pessoas: ficha única de cada uma | Planilha, aba `pessoas_cadastro`; gera `data/pessoas.js` | `comissoes.html`, `palestrantes.html`, `premios.html`, `programacao.html` |
| Comissões | Planilha, aba `comissoes`; gera `data/committee.js` | `comissoes.html`, `premios.html` |
| Prêmios além de premiados | `data/premios.js` | `premios.html`, faixa da home |
| Regras de submissão | `data/submissions.js` | `premios.html`, home |
| WASA | `data/wasa.js`, taxas e formulário em `wasaInscricao` | `wasa.html`, bloco da home |
| Sala do WASA | `data/wasa.js`, campo `wasaInfo.sala` (endereço segue em `data/config.js`) | `wasa.html`, bloco da home |
| Fundo de Financiamento | `data/fundo.js`, com o prazo em `data/dates.js` | `fundo-estudante.html` |
| Hospedagem, gráficas, perguntas frequentes | `data/hotels.js`, `data/graficas.js`, `data/faq.js` | `logistica.html`, `faq.html` |
| Livro de Resumos: caminho do PDF além do momento anunciado enquanto ele não sai | `data/config.js`, campo `livro_resumos` (`arquivo` vazio anuncia a publicação; preenchido oferece o download); o PDF fica em `assets/documentos/` | Hero da Home |
| Faixa de aviso no topo | `data/config.js`, campo `avisos`, com prazo por `fim_id`; dia, horário além de local por `atividade_id`, lidos de `data/programacao.json` | todas as páginas |
| Prédios do evento (nome, endereço, sigla explicada, orientação padrão de como chegar) além do trajeto entre eles | `data/config.js`, campos `predios` e `trajeto`; o que acontece em cada prédio vem da planilha | `logistica.html#local`, faixa de aviso, Home (Agora / A seguir), `premios.html` |
| Jantar de Confraternização: valores, Pix, formulário, interruptor `visivel` | `data/config.js`, campo `jantar`; prazo de adesão em `data/dates.js` (`jantar-adesao`); dia, horário além de mapa na atividade `PREMIACAO` da planilha | `index.html#jantar`, faixa de aviso, Próximas datas, cartão da programação |
| Finalistas dos concursos (nome, instituição, título, ordem de fala, resumo) | planilha, abas `trabalhos` e `resumos`, sessão indicada em `sessao_finalistas` de `data/premios.js` | `premios.html#concurso`, faixa da home |
| Metadados de prévia de link | `scripts/gerar_meta.mjs`, mapa `PAGINAS`; os fatos vêm de `data/` | bloco `meta:inicio` do `<head>` de cada página |
| Manifesto do aplicativo instalável | `scripts/gerar_meta.mjs`, objeto `APLICATIVO`; nome, nome curto além da descrição vêm de `data/config.js` | `manifest.webmanifest`, mais as três linhas do bloco `meta:inicio` |

Alguns trechos nunca se editam à mão. Os quatro primeiros são gerados pelo fluxo horário a partir da planilha: `data/programacao.json`, `data/pessoas.js`, `data/committee.js` além de `data/speakers.js`, os três últimos escritos por `scripts/build_cadastro.mjs`, que abre cada um com o aviso correspondente. Também não se editam as páginas `.html`, que só mudam por alteração de estrutura ou de estilo, nem o bloco entre `<!-- meta:inicio -->` e `<!-- meta:fim -->` do `<head>`, que `scripts/gerar_meta.mjs` descarta e reescreve a cada execução.

A ficha responde quem a pessoa é; o papel dela pertence ao vínculo. Uma linha da aba `comissoes` diz que fulano integra certa comissão, uma linha da aba `convidados` diz que ele dá certa palestra, enquanto a coluna `pessoas_ids` da aba `atividades` diz que ele ministra certo minicurso. É o que permite a mesma pessoa aparecer nos três lugares sem o nome ser repetido em nenhum.

Alguns arquivos da tabela ainda estão sendo criados pelo plano de correção. Enquanto a tarefa correspondente não terminar, a informação continua no lugar antigo, registrada como pendência em `scripts/fontes-unicas.json`. A seção 5 mostra como ler esse arquivo.

---

## 2. Como conferir antes de publicar

A verificação roda com um comando, dentro da pasta do repositório. Ela não altera nada: apenas lê os arquivos, comparando o que as páginas escrevem com o que os arquivos de dados guardam. O resultado sai na tela, com arquivo, linha além da regra violada.

```
node scripts/checar_fontes.mjs
```

Existe um segundo modo, voltado às pessoas cadastradas. Ele agrupa os registros pelo currículo Lattes além da foto, mostrando quando a mesma pessoa aparece com nomes ou instituições diferentes. É o comando a rodar antes de mexer em comissões.

```
node scripts/checar_fontes.mjs --pessoas
```

Os metadados têm comando próprio. O robô que monta a prévia de um link não executa o JavaScript da página, portanto título, descrição além de imagem precisam estar escritos no HTML entregue pelo servidor. O mesmo comando grava `manifest.webmanifest`, que o sistema operacional lê para instalar o aplicativo na tela inicial, com o nome do evento vindo de `data/config.js` como em qualquer outro lugar.

```
node scripts/gerar_meta.mjs
```

Existe também o modo de conferência, que não grava nada. Ele compara o bloco publicado com o que o gerador produziria, saindo com erro quando alguma página estiver fora de dia. É o comando a rodar quando houver dúvida sobre ter regerado depois de mexer em `data/`.

```
node scripts/gerar_meta.mjs --verificar
```

O mesmo verificador roda sozinho no GitHub, em duas situações. A primeira é a cada envio de alteração, pelo fluxo `fontes.yml`. A segunda é a cada atualização horária da programação, dentro do fluxo `programacao.yml`, antes da publicação do JSON.

---

## 3. Quando a verificação recusar a publicação

A recusa não derruba o site. O fluxo da programação só grava `data/programacao.json` depois de a verificação passar, portanto uma recusa deixa a última versão boa no ar. O prejuízo é o atraso da atualização, nunca a queda da página.

A primeira coisa a fazer é ler a mensagem na aba Actions do repositório. Ela diz qual arquivo, qual linha além de qual regra foi violada. Quando a causa estiver na planilha, a correção é feita na planilha, com nova execução pelo botão Run workflow.

Quando a causa estiver no repositório, existem dois caminhos. O primeiro é corrigir, movendo o fato para o arquivo de dados que lhe corresponde na tabela da seção 1. O segundo, válido apenas para pendência conhecida, é registrar a entrada em `scripts/fontes-unicas.json`, com a tarefa do plano que vai resolvê-la.

Existe um terceiro caso, que tem solução de um comando. Quando a mensagem citar a regra R9, o bloco de metadados de alguma página ficou diferente do que o gerador produziria, em geral porque um dado de `data/` mudou sem que o gerador tenha sido executado depois. A correção é rodar `node scripts/gerar_meta.mjs`, conferir o que mudou, depois comitar junto o arquivo de dados além da página regerada.

Essa regra alcança também o fluxo horário da programação, que roda o verificador antes de publicar o JSON. Um bloco de metadados fora de dia passa então a recusar a atualização da programação, mesmo sem relação com a planilha. O contorno é o mesmo comando acima, enviado ao repositório, seguido do botão Run workflow para publicar na hora.

A regra R10 guarda o cadastro único de pessoas. Ela recusa a publicação quando uma comissão ou um convidado aponta para identificador sem ficha em `data/pessoas.js`, além de quando a programação publica alguém com nome diferente do que a ficha registra. A correção é sempre na planilha: ou o identificador está errado na aba `comissoes` ou `convidados`, ou a ficha correspondente não existe na aba `pessoas_cadastro`.

---

## 4. Como reverter uma publicação ruim

Cada alteração publicada é um commit próprio, com identificador da tarefa na mensagem. A reversão desfaz apenas aquela alteração, sem tocar nas demais. O site volta ao estado anterior no minuto seguinte, pois o GitHub Pages publica o ramo principal.

```
git log --oneline -10
git revert <código do commit>
git push
```

Durante o evento a comissão altera a planilha, não o repositório. Qualquer correção de sala, de horário ou de aviso entra na planilha, aparecendo no site na atualização seguinte. Para publicar na hora, use o botão Run workflow do fluxo "Atualizar programação", na aba Actions.

Quem tem acesso de escrita ao repositório além da planilha deve ser registrado aqui pela comissão. Essa informação não está no código, portanto precisa ser escrita por alguém. Sem ela, uma emergência durante o evento vira busca por quem tem a senha.

---

## 5. Estado das pendências

**A lista está vazia desde 28/10/2026.** O arquivo `scripts/fontes-unicas.json` guarda hoje um array sem nenhum item, o que significa que cada informação publicada no site tem uma fonte só. O verificador continua rodando a cada envio, agora com a função de impedir o retrocesso: qualquer fato que reapareça escrito à mão numa página recusa a publicação de imediato, sem exceção para onde recorrer.

O formato continua documentado para o caso de ser preciso de novo. Cada entrada registra o arquivo, a regra violada, o limite de ocorrências toleradas além da tarefa que vai eliminá-las. Registrar uma pendência conhecida é o caminho legítimo quando a correção não couber na mesma mudança, desde que a entrada nasça com a tarefa que a resolve.

As tarefas D0.1 a D0.3, que instalaram o verificador além deste registro, foram concluídas em 23/10/2026. As tarefas D1.1, que deu fonte única aos horários de `apresentadores.html`, além da D1.2, que removeu a página de prévia congelada, foram concluídas em 24/10/2026. No mesmo dia foram concluídas a D1.3 além da D2.1, que levou a identidade do evento para os componentes compartilhados. A D2.2, que separou o endereço do IMECC em campos próprios, além da D2.3, que unificou a redação do tema, foram concluídas em 25/10/2026. No mesmo dia a D1.4 fechou a fase 1, acrescentando ao relatório do fluxo a contagem de trabalhos sem sessão alocada, por modalidade; ela não remove entrada da lista de exceções, portanto não aparece na tabela abaixo. O retrato inicial, de 23/10/2026, tinha 103 ocorrências distribuídas em 26 entradas; depois da D2.3 restam 82 ocorrências em 13 entradas. Duas entradas de `index.html` tiveram o limite reduzido em vez de removidas, pois as ocorrências restantes são metadados, que só saem com o gerador da D5.1. As maiores são os dezoito valores de inscrição escritos em `inscricoes.html`, as dezessete pessoas repetidas em `data/committee.js`, além das nove datas somadas a nove valores em `fundo-estudante.html`. Cada tarefa concluída remove as suas entradas.

A D5.1 foi concluída em 27/10/2026, com o gerador `scripts/gerar_meta.mjs`. O bloco de metadados das quatorze páginas passou a ser montado a partir de `data/config.js`, `data/dates.js`, `data/premios.js`, `data/fundo.js` além de `data/wasa.js`, portanto nenhum título, descrição ou imagem de compartilhamento é digitado na página. A lista não esvaziou com ela: ficaram oito entradas, com vinte e duas ocorrências, todas dentro do bloco gerado.

A permanência dessas entradas era esperada. O verificador lê o HTML entregue pelo servidor, sem meio de distinguir texto gerado de texto digitado, portanto acusava a data do evento na descrição da home do mesmo modo que acusaria uma data escrita à mão. A D5.2 resolveu isso em 28/10/2026: as regras de texto deixaram de valer dentro do trecho entre os marcadores, substituídas pela regra R9, que executa o gerador em memória para comparar o resultado com o arquivo.

A D6.1 conferiu o site inteiro em 28/10/2026, com o roteiro de sete passos registrado em `TESTES.md`, sem encontrar divergência de conteúdo. A D6.2 então removeu as oito entradas restantes, fechando o plano. Nenhuma exceção permaneceu, portanto não há justificativa a registrar aqui.

| Tarefa do plano | O que ela elimina | Estado |
|---|---|---|
| D1.3 | contagem de trabalhos escrita em `programacao.html` | concluída em 24/10/2026 |
| D2.1 | ligação repetida do botão Área do Inscrito, nome do evento no rodapé | concluída em 24/10/2026 |
| D2.2 | endereço do IMECC repetido em `logistica.html` além de `wasa.html` | concluída em 25/10/2026 |
| D2.3 | tema além das datas escritas na home e em `logistica.html` | concluída em 25/10/2026 |
| D3.1 | datas repetidas na descrição do próprio prazo | concluída em 25/10/2026 |
| D3.2 | datas de lote escritas em `inscricoes.html`, além das funções de apoio sem consumidor | concluída em 25/10/2026 |
| D3.3 | valores de inscrição escritos em `inscricoes.html` | concluída em 27/10/2026 |
| D3.4 | dados sem consumidor em `data/submissions.js`, prazos repetidos na faixa de aviso | concluída em 27/10/2026 |
| D3.5 | prazos além de valores do Fundo e do WASA | concluída em 27/10/2026 |
| D4.2 | pessoas repetidas em `data/committee.js` | concluída em 27/10/2026 |
| D4.3 | dados do WASA sem consumidor, datas escritas em `wasa.html` | concluída em 27/10/2026 |
| D4.4 | funções de iniciais repetidas em três páginas | concluída em 27/10/2026 |
| D5.1 | metadados escritos à mão em todas as páginas | concluída em 27/10/2026 |
| D5.2 | regra R9, que confere o bloco gerado e dispensa as oito entradas acima | concluída em 28/10/2026 |
| D6.1 | conferência cruzada dos sete passos, registrada em `TESTES.md` | concluída em 28/10/2026 |
| D6.2 | remoção das oito entradas restantes da lista | concluída em 28/10/2026 |

Com a lista vazia, o site tem uma única fonte para cada informação publicada. O verificador continua rodando a cada envio além de a cada atualização horária da programação, com a função de impedir que o problema volte. É o que permite à próxima comissão assumir o repositório sem repetir este trabalho.
