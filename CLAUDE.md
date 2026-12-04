# CLAUDE.md — Memória do Projeto: Site 70ª RBras 2026

Este arquivo documenta tudo que Claude precisa saber sobre este projeto para trabalhar com eficiência sem precisar re-explorar os arquivos a cada sessão.

---

## 1. O que é este projeto

Site oficial da **70ª Reunião Anual da Região Brasileira da Sociedade Internacional de Biometria (RBras)**.

- **Tema:** "Dados que revelam vida: Estatística e Ciência de Dados na Biometria"
- **Data do evento:** 23–25 de novembro de 2026 (segunda a quarta)
- **Local:** dois prédios da Unicamp, Campinas, SP, a 700 m um do outro (12 min a pé)
  - **CDC**, Centro de Convenções da Unicamp: Avenida Érico Veríssimo, 500 · Cidade Universitária Zeferino Vaz - Barão Geraldo · CEP 13083-851 (credenciamento, abertura, conferências, sessões temáticas, concursos, encerramento)
  - **IMECC**, Instituto de Matemática, Estatística e Computação Científica: Rua Sérgio Buarque de Holanda, 651 — Cidade Universitária Zeferino Vaz, Campinas, SP · CEP 13083-859 (minicursos, pôsteres, parte das comunicações orais, assembleia; também o WASA)
  - Fonte: `data/config.js` (`evento.local_*` é o IMECC; `predios` e `trajeto` descrevem os dois prédios)
- **Domínio:** 70rbras.org
- **Contato:** 70rbras@unicamp.br
- **Repositório GitHub:** site-rbras-claude

---

## 2. Estrutura de arquivos

```
site-rbras-claude/
├── index.html            # Home: Hero, Sobre, teasers, Local, Datas, Submissões, Comissões, Patrocinadores, CTA
├── palestrantes.html     # Página dedicada: cards completos + modal de bios
├── programacao.html      # Página dedicada: grade completa dos 3 dias
├── inscricoes.html       # Página dedicada: tabela de valores, lotes, benefícios
├── apresentadores.html   # Instruções para Pôster e Comunicação Oral (modelos A0, sessões lidas de data/programacao.json)
├── comissoes.html        # Todas as comissões (render de COMMITTEE)
├── cientifico.html       # Apenas redireciona (#comissao → comissoes.html; demais → apresentadores.html); não editar
├── logistica.html        # Local, como chegar, hospedagem, gráficas (atalhos no topo)
├── local.html            # Apenas redireciona para logistica.html (preserva #ancora); não editar
├── faq.html              # Perguntas frequentes
├── premios.html          # Prêmios RBras: vitrine Premiados 2026 + Destaque + Concurso Tese/Dissertação/IC
├── premio.html           # Apenas redireciona para premios.html (preserva #ancora); não editar
├── fundo-estudante.html  # Fundo de Financiamento ao estudante
├── wasa.html             # WASA (evento satélite)
├── LEIAME.md             # Guia de manutenção em português
├── FONTES.md             # Onde se edita cada informação; regras de fonte única
├── TESTES.md             # Roteiros de conferência executados, com resultado e data
├── PENDENCIAS.md         # Pendências vivas do site (o que falta, quem destrava, onde editar)
├── CNAME                 # Configuração de domínio (70rbras.org)
├── CLAUDE.md             # Este arquivo de memória
├── padroniza_fotos.py    # Script Python para normalizar fotos de palestrantes
├── data/
│   ├── config.js         # Configurações gerais do evento
│   ├── dates.js          # Datas e prazos; Home mostra só os abertos/futuros (faixa #proximas-datas)
│   ├── pessoas.js        # Cadastro único de pessoas; GERADO da planilha, não editar
│   ├── speakers.js       # Palestras dos convidados; GERADO da planilha, não editar
│   ├── programacao.json  # Programação dos 3 dias (gerada da planilha; NÃO editar à mão)
│   ├── committee.js      # Comissões por identificador; GERADO da planilha, não editar
│   ├── sponsors.js       # Patrocinadores/apoiadores (grade única, sem tiers)
│   ├── premios.js        # Prêmios e premiados (premios.html + faixa #premios-home na Home)
│   ├── inscricoes.js     # Categorias e valores de inscrição, por lote (inscricoes.html)
│   ├── fundo.js          # Montantes e textos de estado do Fundo (fundo-estudante.html)
│   ├── apresentadores.js # Instruções de Pôster e Comunicação Oral (lista vazia = "Instruções em breve")
│   ├── submissions.js    # Modalidades e regras de submissão (prazos por id de dates.js)
│   ├── faq.js            # Perguntas frequentes por categoria
│   ├── hotels.js         # Hospedagem (logistica.html#hospedagem)
│   ├── graficas.js       # Gráficas para pôster (logistica.html#graficas)
│   └── wasa.js           # Dados do WASA (info, homenagem, inscrição, programação)
├── scripts/
│   ├── build_programacao.py  # Planilha publicada em CSV → data/programacao.json
│   ├── fontes.json           # URLs das abas publicadas
│   ├── checar_fontes.mjs     # Verificador de fontes únicas (Node, sem dependência)
│   ├── fontes-unicas.json    # Lista das pendências conhecidas, por tarefa
│   ├── gerar_meta.mjs        # Gera o bloco de metadados do <head> de cada página
│   ├── pessoas-oficiais.md   # Decisões da comissão sobre grafia e instituição
│   └── saida/                # Relatórios gerados (pessoas-divergentes.md)
└── assets/
    ├── style.css         # CSS compartilhado por TODAS as páginas
    ├── programacao.css   # Estilos da página de programação (prefixo pg-)
    ├── nav.js            # Navbar injetável (carregada por todas as páginas)
    ├── footer.js         # Rodapé injetável (carregado por todas as páginas)
    ├── programacao.js    # Lê data/programacao.json e desenha as três visões
    ├── pessoas.js        # Funções compartilhadas de cartão e iniciais de pessoa
    ├── logos/            # Arquivos de logo (baixados localmente, nunca hotlink)
    ├── documentos/       # PDFs e modelos de pôster e de apresentação oral (.zip)
    ├── imagens/          # Banners e cartazes
    └── fotos/            # Fotos dos palestrantes (400×400 px, JPG)
```

**Regra de ouro:** Todo conteúdo do site é controlado pelos arquivos em `data/`. As páginas HTML não devem ser editadas para mudanças de conteúdo — apenas para mudanças estruturais de layout ou estilo.

**Fonte única de verdade:** `FONTES.md` diz onde se edita cada informação do site. A regra é verificada por `scripts/checar_fontes.mjs`, que recusa a publicação quando um fato que já tem fonte em `data/` reaparece escrito à mão numa página. As pendências conhecidas ficariam em `scripts/fontes-unicas.json`, cada uma com a tarefa de `claude/plano-fontes-unicas-70rbras.md` que vai eliminá-la; desde 28/10/2026 esse arquivo está vazio, portanto qualquer fato reescrito à mão recusa a publicação de imediato. Antes de qualquer commit, rodar `node scripts/checar_fontes.mjs`. Os metadados do `<head>` não se editam à mão: o bloco entre `<!-- meta:inicio -->` e `<!-- meta:fim -->` é reescrito por `node scripts/gerar_meta.mjs`, que o monta a partir dos arquivos de `data/`.

**Arquitetura multi-página (desde mai/2026):**
- `assets/style.css` — único arquivo CSS, carregado por todas as páginas
- `assets/nav.js` — injeta a navbar no início do `<body>`; detecta a página ativa via `window.location.pathname` (normaliza URLs sem `.html`, ex.: `/logistica`) e marca o link com classe `.active`
- `assets/footer.js`: injeta o rodapé (colunas Evento, Participar, Logística, Contato)
- Navbar fixa: `assets/style.css` aplica `scroll-margin-top` em todo `[id]`, para que links `#ancora` não fiquem escondidos sob o menu
- Cada página carrega apenas os `data/*.js` de que precisa (ex.: `programacao.html` carrega `assets/programacao.js`, que lê `data/programacao.json`)
- Navbar usa links reais entre páginas; seções que permanecem na Home são referenciadas como `index.html#ancora`

---

## 3. Stack tecnológica

- **Frontend:** HTML5 + CSS3 + JavaScript ES6+ vanilla (sem frameworks)
- **Fontes:** Montserrat + Playfair Display + Inter, via Google Fonts CDN
- **Estilos:** `assets/style.css` (arquivo único externo, compartilhado por todas as páginas)
- **Navbar:** `assets/nav.js` (script injetável que detecta página ativa automaticamente)
- **Dados:** Objetos/arrays JavaScript em `data/*.js`, carregados via `<script>` em cada página
- **Build:** Nenhum processo de build — arquivos estáticos servidos diretamente
- **Deploy:** GitHub Pages (compatível) ou qualquer servidor estático
- **Teste local:** `npx serve .` na raiz do projeto

---

## 4. Paleta de cores (tokens CSS)

| Variável         | Valor     | Uso                        |
|-----------------|-----------|----------------------------|
| `--blue` (alias `--navy`) | #1A3870   | Cor primária escura |
| `--blue-mid`    | #2560AC   | Azul médio                 |
| `--teal`        | #2A9080   | Accent principal           |
| `--teal-light`  | #38AAAA   | Accent claro               |
| `--gold`        | #D6A818   | Ação / destaque            |
| `--gold-light`  | #EAC830   | Gold claro                 |
| `--olive`       | #5A9C28   | Verde                      |
| `--off-white`   | #F2F6FA   | Fundo claro                |
| `--text-dark`   | #0C1C3A   | Texto principal            |

---

## 5. Seções do site (navegação)

1. **Hero** — Logo, countdown regressivo, informações do evento, botão de inscrição
2. **Sobre (about)** — Descrição do evento, cards de estatísticas
3. **Palestrantes (speakers)** — Cards clicáveis com modal de bio completa
4. **Programação (schedule)** — Grade dos 3 dias
5. **Datas (dates)** — Cards de datas importantes com status (próxima/ativa/passada)
6. **Local (venue)** — Detalhes do local, placeholder para mapa
7. **Comissões (committees)** — Comissão organizadora e científica
8. **Patrocinadores (sponsors)** — Logos por tier (Ouro, Prata, Bronze/Apoio)
9. **Inscrições (CTA)** — Chamada para inscrição
10. **Footer** — Links, redes sociais, copyright

**Menu principal (ordem, nov/2026):** Evento (Sobre, Convidados, Comissões, 🏆 Prêmios RBras, Apoiadores) · Programação (item próprio desde 16/11/2026) · Inscrições · Logística (Local e Como Chegar, Hospedagem, e o subgrupo "Para Apresentadores": Pôster, Apresentação Oral, Onde imprimir o pôster) · FAQ · botão Área do Inscrito · WASA. "Apoio" saiu do menu principal em 21/10/2026 (virou "Apoiadores" dentro de Evento e no rodapé; seção #patrocinadores segue na Home). O menu "Científico" foi aposentado em 21/10/2026 (datas e submissões vencidas). Fundo de Financiamento fica fora do menu: link no rodapé (coluna Participar) e em inscricoes.html; quando houver resultado, pôr bloco "Resultado" no topo de fundo-estudante.html e item temporário com selo "Novo" no Evento.

**Rodapé:** Evento (inclui Apoiadores) · Participar (Inscrições, Fundo) · Logística (Local e Como Chegar, Hospedagem, Para Apresentadores, Onde imprimir o pôster) · Contato.

**Para Apresentadores (18/11/2026):** o item "Apresentadores" saiu do menu principal e virou subgrupo de Logística (rótulo não clicável `.nav-dropdown-label`); `apresentadores.html` continua página própria, com trilha "Logística › Para Apresentadores". No menu, a parte oral se chama "Apresentação Oral" (vale para todas as modalidades); "Comunicação Oral" segue apenas como nome de modalidade (tempos, programação, submissões). Em `logistica.html`, Local e Como Chegar são uma seção só (`#local`); `#como-chegar` continua como âncora do sub-bloco "Chegando a Campinas". O botão de um dropdown recebe a classe `active` por `dropdownActive()` em `assets/nav.js`.

---

## 6. Datas importantes (data/dates.js)

Exibidas na Home, faixa "Próximas datas" (#proximas-datas, logo após a faixa de Prêmios): só itens com `fim` >= hoje, em ordem de início; o que passou some sozinho.

| Evento | Período |
|--------|---------|
| Inscrições com Desconto (1º Lote) | 11 mai a 2 out 2026 |
| Inscrições sem Desconto (2º Lote) | 3 a 31 out 2026 |
| Inscrições Tardias (3º Lote, valor cheio) | 1 a 23 nov 2026 |
| **70ª RBras (Evento Principal)** | **23 a 25 nov 2026** |
| VIII WASA (satélite) | 26 nov 2026 |

Prazos já encerrados (submissões, concurso, aceites, Fundo) seguem no arquivo, mas não aparecem.

---

## 7. Convidados (planilha → data/speakers.js)

Os convidados vêm da aba `convidados` da planilha, que guarda o identificador da pessoa, o tipo e a ordem. Título e resumo da palestra vêm da programação (desde 18/11/2026): `scripts/build_cadastro.mjs` procura em `data/programacao.json` a única atividade de Conferência, Mini-Conferência ou Palestra com a pessoa em `pessoas_ids`, tira o prefixo "Conferência N - " do título e usa o resumo da aba `resumos`. As colunas `tema` e `resumo` da aba `convidados` ficam só como reserva (sem atividade, com mais de uma, ou atividade sem texto), com aviso no log. O `scripts/build_cadastro.mjs` gera `data/speakers.js` a partir dela, enquanto nome, instituição, foto além do Lattes vêm da ficha em `data/pessoas.js`, gerada da aba `pessoas_cadastro`. Nenhum dos dois se edita à mão: a próxima geração desfaz a alteração.

`palestrantes.html` agrupa os convidados por dia (desde 18/11/2026), em ordem de horário, lendo dia, horário e sala da mesma atividade em `data/programacao.json`: cartão com horário e sala, selo "Simultânea" para falas sobrepostas no mesmo dia, selo "Hoje" no dia corrente, fala já encerrada esmaecida, diálogo com dia, sala e botão "Ver na programação". Sem a programação, a página cai na grade única na ordem da aba `convidados`. A faixa de convidados da Home não mudou.

A lista de quem é convidado não é repetida aqui de propósito, pois ela muda na planilha. Para saber quem está publicado, abra `palestrantes.html` ou leia `data/speakers.js`.

O resumo é texto comum, sem marcação: parágrafos são separados por linha em branco, enquanto a quebra simples vira `<br>` na hora de exibir. A página escapa o conteúdo antes de montar o HTML, pois a origem é a planilha, editada pela comissão.

**Padrão das fotos:** 400×400 px, JPG, fundo neutro, processadas com `padroniza_fotos.py`. O caminho de cada foto fica na coluna `foto` da aba `pessoas_cadastro`.

---

## 8. Programação (planilha → data/programacao.json)

A programação vem de uma planilha do Google, não de um arquivo editado à mão. A cadeia é:

1. **Planilha do Google**, publicada em CSV aba por aba (atividades, trabalhos, locais, pessoas, config, resumos). As URLs ficam em `scripts/fontes.json`. A aba `resumos` guarda todo texto longo do evento numa fonte só, com as colunas `ref`, `resumo` além de `obs_interna`; o `ref` aceita identificador de atividade, como `MC-2`, ou de apresentação, como `39`.
2. **`scripts/build_programacao.py`** lê as abas, valida (horário final anterior ao inicial, local inexistente, conflito de sala, trabalho apontando para sessão inexistente) e gera **`data/programacao.json`** além de **`data/resumos-trabalhos.json`**. Com erro, não grava nada e sai com código 1; avisos (ex.: local a definir, ou `descricao` acima de `LIMITE_DESCRICAO`, que são 140 caracteres) não bloqueiam. Um `ref` da aba `resumos` que não encontra atividade nem apresentação é erro, pois costuma ser digitação trocada que deixaria o texto invisível; `ref` apontando para linha existente porém não publicada apenas avisa.

   A aba `trabalhos` traz ainda `ordem`, que define a sequência de fala dentro da sessão, além de `pessoa_id`, que resolve nome além de instituição pela ficha de `pessoas_cadastro` quando o apresentador for convidado. Ordem repetida dentro da mesma sessão apenas avisa, pois o desempate pelo número do trabalho é determinístico; autor de trabalho submetido segue em texto livre, já que nenhum dos 360 apresentadores de pôster tem ficha.

   A coluna `descricao` é a frase curta do cartão, limitada a 140 caracteres, enquanto o texto longo vem da aba `resumos` e só aparece no diálogo. O resumo dos pôsteres sai no segundo arquivo, consumido apenas pela busca, porque trezentos e sessenta textos levariam o `data/programacao.json` de algo próximo de 150 KB para mais de 600 KB, e esse arquivo é pedido à rede a cada visita, pela estratégia rede primeiro. O segundo arquivo também entra no casco do service worker, porém ele é baixado uma vez só, na instalação, sendo servido do cache dali em diante: sem isso o resumo de pôster só abriria, no campus sem rede, para quem já o tivesse aberto antes. Cada trabalho leva `tem_resumo`, que permite à busca oferecer o botão sem baixar o arquivo grande. A coluna `resumo` da aba `atividades` segue aceita como origem de transição, com aviso, podendo ser removida da planilha: desde 09/11/2026 ela está vazia.
3. **`assets/programacao.js`** (estilos em `assets/programacao.css`, prefixo `pg-`) lê o JSON e desenha as três visões: visão geral (só atividades com `destaque = SIM`), dia a dia (filtro por prédio, aviso de troca de prédio) e busca de trabalhos (número, autor, título, área). Quem apresenta sai em linha própria, a partir de `pessoas_ids`, com rótulo derivado do tipo da atividade. Âncoras: `#geral`, `#dia`, `#busca`, `#busca=P1` para a busca filtrada por sessão, o `id` de cada atividade (ex.: `#CO-5`) além do de cada apresentação (ex.: `#T-39`). Cada item da visão geral é botão que leva ao bloco correspondente na visão dia a dia, sem abrir o diálogo: bloco agrupado reúne atividades simultâneas, portanto abrir o resumo da primeira esconderia as outras.

   A busca aceita filtro por sessão, que é o caminho das sessões de pôster: elas passam do limite de doze apresentações que cabe num diálogo, portanto o cartão delas leva à busca já restrita, onde a lista sai inteira em vez de cortada no limite de quarenta. Cada resultado com resumo ganha botão próprio, que abre a lista da sessão quando ela é pequena ou a apresentação sozinha quando não é. O resumo que vive em `data/resumos-trabalhos.json` é buscado na primeira abertura, ficando em memória dali em diante; sem rede o diálogo diz que o texto não está guardado no aparelho.
4. **Diálogo de detalhes**: elemento `<dialog>` nativo em `programacao.html`, preenchido por `assets/programacao.js` na abertura com tipo, título, apresentador, dia, horário, local além do resumo. Dia, horário além de local entraram em 09/11/2026, pois o diálogo é alcançado por endereço compartilhado, não só pelo botão do cartão. O botão "Ver resumo" só aparece no cartão quando a atividade tem resumo; abrir grava o `id` no endereço por `replaceState`, fechar devolve o endereço da página.

**Atualização automática:** `.github/workflows/programacao.yml` roda de hora em hora no minuto 17 e também pelo botão **Run workflow** (aba Actions). Commita os cinco arquivos gerados só quando há diferença, conferida por `git status --porcelain`, que enxerga tanto arquivo modificado quanto arquivo novo ainda não rastreado. Quando a validação encontra erro, o fluxo falha e recusa a publicação; o site continua com a última versão boa.

**Rodar localmente:** `python3 scripts/build_programacao.py --csv scripts/fontes.json -o data/programacao.json`. Para ver a página, servir com `python3 -m http.server` (o `fetch` não funciona em `file://`).

**Sigilo:** a atividade especial da tarde de 24 nov não deve mencionar o CNPEM publicamente antes do evento. Vale também para a planilha publicada e para `data/programacao.json`, que são públicos.

---

## 9. Comissões (planilha → data/committee.js)

As seis comissões vêm da aba `comissoes` da planilha, com uma linha por vínculo: `comissao_id`, `comissao_titulo`, `secao`, `icone`, `ordem`, `pessoa_id` além de `coordenacao`. O `scripts/build_cadastro.mjs` gera `data/committee.js` a partir dela, portanto o arquivo não se edita à mão. A Comissão Organizadora é a primeira delas, sendo a única inteiramente da UNICAMP.

O papel pertence ao vínculo, nunca à ficha. A mesma pessoa integra mais de uma comissão, podendo ainda ser convidada ou ministrar minicurso, de modo que a ficha responde quem ela é enquanto cada vínculo responde o que ela faz ali. A coordenação segue a mesma lógica: quem coordena uma comissão pode ser membro simples de outra.

A lista de membros não é repetida aqui, pois ela muda na planilha. Para saber quem integra cada comissão, abra `comissoes.html` ou leia `data/committee.js`.

---

## 10. Comissão Científica

Ela é a segunda comissão da aba `comissoes`, portanto vale tudo o que a seção 9 descreve. Ao contrário da Organizadora, reúne pessoas de várias instituições, brasileiras além de estrangeiras.

As grafias oficiais além das instituições oficiais das pessoas com registro divergente estão em `scripts/pessoas-oficiais.md`, decididas pela comissão em out/2026. Desde 07/11/2026 a decisão é aplicada direto na aba `pessoas_cadastro`, que é a fonte do cadastro.

---

## 11. Patrocinadores (data/sponsors.js)

Grade única, sem tiers visíveis; `quebraAntes: true` força nova linha.

| Linha | Apoiadores |
|-------|------------|
| 1 (fomento) | FAPESP, CNPq, FAEPEX |
| 2 | IBS, CONRE-3, CONRE-4, Equifax |

## 11b. Logística (data/hotels.js, data/graficas.js)

- **Hospedagem:** Hotel Matiz Barão Geraldo Express, Unibarão Hotel, Casa do Professor Visitante, Casa Pirâmide de Vidro (Airbnb)
- **Gráficas:** Connect Print (selo "Parceira", preços promocionais no tamanho A0 desde nov/2026: sulfite 120g R$ 54,90, gloss paper 180g R$ 75,40, lona R$ 86,00, todos com canaleta e cordinha; arquivos preferencialmente via WhatsApp) e Cromarte Gráfica Digital (selo "Parceira", 2 WhatsApp, pôster 0,90×1,20 m em 5 materiais de R$ 35,90 a R$ 239,90, prazo 1 a 2 dias úteis; não trabalha com lona, oferece papéis promocionais recicláveis)
- **Restaurantes próximos** (`data/restaurantes.js`, `logistica.html#restaurantes`, 18/11/2026): 31 restaurantes (lista de partida do WVC 2026/Congresso do IMECC), em ordem da menor distância a pé até CDC ou IMECC, em três faixas por minutos de caminhada (`a_pe_ate_min` 10, `uber_a_partir_min` 20, ao ritmo de `CONFIG.caminhada_m_por_min` = 60 m/min, que também dá o tempo do trajeto CDC ↔ IMECC; os mapas supõem passo mais rápido); acima do limite, link do Uber com destino preenchido; todos com link do Google Maps (avaliações ficam lá, sem copiar nota). Distâncias calculadas por OSRM a pé sobre posições do OpenStreetMap; item novo exige medir de novo.
- Pôster oficial: A0 retrato (841×1189 mm); a Connect Print passou a oferecer o próprio A0 (e-mail da gráfica, nov/2026), no lugar dos banners 0,80 e 0,90 × 1,20 m
- Links para `#graficas`: menu Logística, rodapé, botão "Onde imprimir" em `cientifico.html`, FAQ "Onde posso imprimir meu pôster?"

---

## 11c. Prêmios (data/premios.js)

Todos os prêmios centralizados em `premios.html` (decisão out/2026). `premiado: null` = card "A anunciar"; preenchido = card revelado + faixa dourada `#premios-home` na Home (logo após o Hero, oculta se nenhum premiado).

| Prêmio | Premiado(a) |
|--------|-------------|
| Destaque RBras 2026 | Prof. Dr. Dalton Francisco de Andrade (UFSC), anunciado em 21/10/2026; Lattes 8698702467925654; foto assets/fotos/dalton-andrade-400.jpg (recorte de foto 2072×1354 enviada pela organização) |
| Melhor Tese de Doutorado | a anunciar |
| Melhor Dissertação de Mestrado | a anunciar |
| Melhor Trabalho de IC | a anunciar |

Página organizada em dois blocos desde 18/11/2026: `#destaque` (caixa do premiado, sobre o prêmio, linha do tempo do processo, sem a entrega) e `#concurso` (convite, uma categoria por prêmio com finalistas e comissão avaliadora no pé). Âncoras antigas (`#premiados`, `#finalistas`, `#finalistas-tese`, `#premiado-tese`...) são redirecionadas por script na própria página. Finalistas lidos das sessões `CONC-TESE`, `CONC-DISS` e `CONC-IC` da programação (campo `sessao_finalistas` em `data/premios.js`); nome, instituição, título e resumo se corrigem na planilha (abas `trabalhos` e `resumos`, `ref` = id do trabalho, ex.: `CONC-TESE-1`). Texto do convite em `FINALISTAS_CONVITE`; o convite some depois da sessão. Ao anunciar o vencedor, preencher `premiado` (nome obrigatório; `trabalho_id` opcional puxa título, instituição e resumo da programação): a categoria passa a mostrar só o vencedor.

Entrega dos prêmios: por decisão da organização (18/11/2026), o site não informa quando os prêmios são entregues. Menu: "🏆 Prêmios RBras", sem selo "Novo".

---

## 12. Status atual do projeto (atualizado nov/2026)

**Pendências abertas: ver `PENDENCIAS.md`** (atualizar ao concluir cada item).

- ✅ Estrutura e design do site concluídos
- ✅ Conteúdo de palestrantes, programação e comissões populados
- ✅ Fotos padronizadas (400×400 px)
- ✅ Apoiadores: FAPESP, CNPq, FAEPEX, IBS, CONRE-3, CONRE-4, Equifax (out/2026)
- ✅ Página Logística com hospedagem e gráficas; menu Logística separado de Evento (out/2026)
- ✅ Links de inscrição, submissão e Área do Inscrito apontam para app.ciente.studio (data/config.js)
- ✅ Instagram configurado (data/config.js → redes_sociais)
- ✅ Mapa do local (iframe Google Maps em logistica.html)
- ✅ Prêmios centralizados, menu Científico aposentado, página Apresentadores, faixa "Próximas datas" (out/2026)
- ✅ Links internos não abrem mais em nova aba (só links externos usam target="_blank")
- ✅ `programacao-previa.html` removida (23/10/2026): era cópia congelada do JSON, publicada em paralelo a `programacao.html`
- ✅ Verificador de fontes únicas instalado (23/10/2026), ligado aos fluxos `fontes.yml` e `programacao.yml`; retrato inicial de 103 ocorrências em 26 entradas
- ✅ `apresentadores.html` lê horários e salas de `data/programacao.json`; `data/schedule.js` foi removido (24/10/2026)
- ✅ Identidade do evento, prazos, valores de inscrição, Fundo e WASA em arquivos de `data/` (fases 2 e 3 do plano de fontes únicas, 24 a 27/10/2026)
- ✅ Cadastro único de pessoas em `data/pessoas.js`; funções de cartão e iniciais em `assets/pessoas.js` (27/10/2026)
- ✅ Metadados do `<head>` gerados por `scripts/gerar_meta.mjs` nas 14 páginas (27/10/2026)
- ✅ Verificador confere o bloco gerado contra o gerador, pela regra R9 (28/10/2026)
- ✅ Conferência cruzada dos sete passos registrada em `TESTES.md` (28/10/2026)
- ✅ **Plano de fontes únicas concluído (28/10/2026): `scripts/fontes-unicas.json` está vazio, portanto cada informação publicada tem uma fonte só**
- ⏳ Local do credenciamento: a pendência passou para a planilha, na atividade de id `INSCRICOES`
- ⏳ Nenhum dos 392 trabalhos tem o campo `painel` preenchido na planilha
- ✅ Apresentador em linha própria no cartão da programação, com rótulo derivado do tipo da atividade: Ministrante, Conferencista, Coordenação ou Participação (06/11/2026)
- ✅ Coluna `resumo` da planilha publicada no JSON, exibida num diálogo aberto pelo botão "Ver resumo" do cartão (06/11/2026)
- ✅ `programacao.html#CO-5` abre a atividade em qualquer dia, selecionando o dia, rolando até o cartão e abrindo o diálogo quando houver resumo (06/11/2026; defeito registrado em `TESTES.md`, seção 1.9)
- ✅ **Cadastro de pessoas unificado na planilha (07/11/2026): as abas `pessoas_cadastro`, `comissoes` e `convidados` geram `data/pessoas.js`, `data/committee.js` e `data/speakers.js` por `scripts/build_cadastro.mjs`, dentro do fluxo horário**
- ✅ Regra R10 no verificador: membro de comissão e convidado precisam ter ficha; a programação precisa publicar o mesmo nome que a ficha (07/11/2026)
- ✅ Texto vindo da planilha é escapado antes de virar HTML nas páginas que exibem pessoas (07/11/2026)
- ✅ Visão geral virou índice: cada item leva ao bloco na visão dia a dia, e o diálogo passou a trazer dia, horário além de local (09/11/2026, tarefa P15)
- ✅ Aba `resumos` como fonte única do texto longo, com o resumo dos pôsteres em `data/resumos-trabalhos.json`, fora do pacote pré-carregado (09/11/2026, tarefa P12)
- ✅ Diálogo da sessão lista as apresentações que a compõem, com âncora `#T-39` por apresentação (09/11/2026, tarefa P14)
- ✅ Coluna `ordem` define a sequência de fala além de `pessoa_id` resolver o apresentador pela ficha (09/11/2026, tarefa P13)
- ✅ Busca com filtro por sessão, botão de resumo no resultado além de carga sob demanda do segundo arquivo (09/11/2026, tarefa P16)
- ✅ Modelos de apresentação oral (PowerPoint e Beamer) e manual publicados em `apresentadores.html#modelos-oral`, com instruções, FAQ e CTA da Home atualizados (16/11/2026)
- ✅ Service worker: `data/*.js` passaram a rede primeiro (limite de 3 s, cache como reserva) e a versão nova assume ao instalar (`skipWaiting`), depois que o cache serviu a visitantes antigos o prazo do jantar vencido; `VERSAO` em 17 (18/11/2026)
- ✅ Regra R11 no verificador: arquivo do casco do service worker alterado sem somar um a `VERSAO` em `sw.js` recusa a publicação; o fluxo horário da programação usa `--sem-casco` e ignora os arquivos gerados (16/11/2026)
- ✅ `data/resumos-trabalhos.json` no casco do service worker, com `VERSAO` em 3, além de duas validações novas no build (09/11/2026, tarefa P17)
- ✅ Dois prédios em `logistica.html#local` (CDC e IMECC, endereço, o que acontece em cada um lido da programação, rota a pé, credenciamento), Hero e metadados citam os dois (16/11/2026)
- ✅ Finalistas dos concursos de Tese, Dissertação e IC publicados em `premios.html#finalistas` (cartões com instituição, título e resumo, convite para as sessões), vitrine e faixa da Home com chamada; sem número de ordem nos cartões, para não sugerir colocação; `VERSAO` em 10 (17/11/2026)
- ✅ `premios.html` reorganizada em dois blocos (Destaque e Concurso), sem a vitrine "Premiados 2026" nem a caixa de documentação exigida; comissão avaliadora no pé de cada categoria; um vencedor por modalidade, que substitui os finalistas daquela categoria; `VERSAO` em 12 (18/11/2026)
- ✅ Modo evento na Home (Agora / A seguir), Programação como item próprio do menu, botões "Encontre seu trabalho" e "Como chegar" no Hero, realce do "agora" na programação com correção de fuso, avisos ligados a atividades, entrega do Destaque lida da programação, seção do Jantar; `VERSAO` em 5 (16/11/2026)
---

## 13. Como fazer alterações comuns

Antes de editar, consultar `FONTES.md`: ele lista onde mora cada informação. Depois de editar, rodar `node scripts/checar_fontes.mjs`.

### Adicionar/editar palestrante
Editar `data/speakers.js` — cada palestrante é um objeto no array `speakers`.

### Alterar datas importantes
Editar `data/dates.js` — formato ISO `YYYY-MM-DD`.

### Adicionar patrocinador
Editar `data/sponsors.js`: inserir item no array `SPONSORS` (grade única). Baixar o logo para `assets/logos/logo-<nome>.png|svg` (não usar URL externa) e recortar margens brancas se houver.

### Adicionar hotel ou gráfica
Editar `data/hotels.js` ou `data/graficas.js` (campos documentados no topo de cada arquivo). Campo omitido não aparece no card.

### Atualizar programação
A programação agora se altera na planilha do Google (ver seção 8). Nunca editar `data/programacao.json` à mão: o próximo ciclo do fluxo o sobrescreve. Para publicar na hora, usar o botão Run workflow.

### Adicionar membro de comissão
Cadastrar a pessoa em `data/pessoas.js`, depois acrescentar o identificador dela à comissão correspondente em `data/committee.js`, separado em `organizing` e `scientific`. Nome, instituição, foto e Lattes nunca se repetem fora de `data/pessoas.js`.

### Alterar valor de inscrição, do Fundo ou do WASA
Editar `data/inscricoes.js` (categorias e os três lotes), `data/fundo.js` (montantes e textos de estado) ou `data/wasa.js` (taxas, formas de pagamento, formulário e e-mail). Os valores são números, não texto: a formatação em reais acontece na página.

### Alterar título, descrição ou imagem de prévia de link
Não editar o `<head>`. Ajustar o dado de origem em `data/`, ou a prosa da página no mapa `PAGINAS` de `scripts/gerar_meta.mjs`, depois rodar `node scripts/gerar_meta.mjs` e commitar o resultado. O modo `--verificar` confere sem gravar.

### Modelos de pôster e de apresentação oral
Arquivos em `assets/documentos/`: `modelos-poster-70rbras.zip`, `manual-poster-70rbras.pdf`, `modelos-apresentacao-oral-70rbras.zip`, `manual-apresentacao-oral-70rbras.pdf`. Os links ficam em `data/config.js` (`link_modelos_poster`, `link_modelos_oral`; vazio oculta o bloco em `apresentadores.html`). Instruções em `data/apresentadores.js`. O pacote oral vale para qualquer apresentação oral (comunicação oral, sessão temática, concursos, conferências e mini-conferências); o envio do arquivo segue o e-mail da organização "Envio da sua Apresentação para a 70a RBRas", com instruções por sessão e link de upload. Tela do evento: decisão de manter 16:9 (16/11/2026); o site e o manual afirmam isso. Tempos (16/11/2026), em `data/apresentadores.js` → `oral.tempos`: Comunicação Oral 15 min, Sessão Temática 20, Concursos de Tese e de Dissertação 15, Concurso de IC 10, Mini-Conferência 25, Conferência 55 (16/11/2026), mais 5 min de perguntas em todas. Uso dos modelos é recomendado, não obrigatório.

### Modo evento (Home e Programação)
De 23 a 25/11 o contador da Home dá lugar ao bloco "Agora / A seguir", lido de `data/programacao.json`; a programação realça o cartão em andamento e rola até ele. O relógio é sempre o de Brasília (`Agenda.agora()` em `assets/nav.js`). Para conferir um momento, acrescente `?agora=2026-11-23T14:10` ao endereço de qualquer página. Depois do fim do 3º Lote, os convites à inscrição saem da Home.

### Previsão do tempo
`assets/clima.js` busca no Open-Meteo (gratuito, sem chave, licença CC BY 4.0 que exige o crédito exibido) a previsão diária dos dias do prazo `evento` de `data/dates.js`, no ponto `CONFIG.clima` (CDC). Aparece no Hero da Home (faixa `#hero-clima`, dia corrente realçado) e no quadro Clima de `logistica.html` (o texto de novembro fica como reserva). Hora a hora: tocar num dia abre as horas do evento (7h a 20h, constantes `HORA_INICIAL`/`HORA_FINAL` em `assets/clima.js`); no dia corrente, o Hero mostra antes a linha "Próximas horas" (6 horas, a atual realçada). Só existe até 16 dias à frente e some depois do evento; resposta guardada no aparelho por 1 h, e sem rede vale a última guardada (18/11/2026).

### Jantar de Confraternização
Tudo em `data/config.js` → `jantar`. **Para ocultar tudo (seção, aviso, card de datas, link na programação): `visivel: false`.** As instruções de pagamento somem sozinhas depois do prazo `jantar-adesao` de `data/dates.js`; no último dia do prazo a seção mostra o chip vermelho "Último dia" e um alerta acima de "Como aderir" (prazo estendido para 18/11 em 18/11/2026); a seção some depois do dia do jantar. Agência e conta bancária ficam de fora de propósito (decisão de 16/11/2026): só chave Pix além de favorecido.

### Livro de Resumos
Tudo em `data/config.js` → `livro_resumos`. Com `arquivo` vazio, a faixa do Hero da Home anuncia o momento de `publicacao` (horário de Brasília) e remete à busca da programação; passado esse momento sem arquivo, diz que o livro será publicado em breve. Para publicar, copiar o PDF para `assets/documentos/` e preencher `arquivo` com o caminho: a faixa passa a mostrar o botão de download, com o tamanho lido do servidor, além da instrução para guardar o arquivo no celular. O PDF fica fora da lista CASCO do `sw.js` por causa do peso; `data/config.js` está nela, então a publicação soma um a `VERSAO`. Bloco ausente oculta a faixa.

### Mudar links de inscrição/submissão
Editar `data/config.js`, campos `link_inscricoes`, `link_submissao` e `link_area_inscrito`.

### Faixa de aviso no topo do site
Editar `data/config.js` → `avisos` (id, texto, link, link_texto, inicio, fim em horário de Brasília; ou `inicio_id`/`fim_id` de dates.js; ou `atividade_id` da programação, com `{dia}`, `{horario}`, `{local}` no texto; `requer: "jantar"` some com `CONFIG.jantar.visivel: false`). Com `texto_ultimo_dia`, no último dia do período a faixa fica vermelha, usa esse texto e reaparece para quem fechou a versão anterior (chave própria no localStorage). Quem fecha um aviso passa a ver o seguinte da lista. Aparece o primeiro aviso dentro do período; some sozinho após `fim`; quem fecha não vê de novo (localStorage por `id`). Renderizada por `assets/nav.js` no DOMContentLoaded (nav.js carrega antes de config.js).

---

## 14. Sobre a RBras

A **RBras (Região Brasileira da Sociedade Internacional de Biometria)** é a associação brasileira filiada à International Biometric Society (IBS). Promove o desenvolvimento e uso de métodos estatísticos e matemáticos nas ciências biológicas, agrárias e da saúde. A reunião anual é o principal evento científico da sociedade no Brasil.

---

*Arquivo gerado em 24/04/2026; atualizado em 28/10/2026 (plano de fontes únicas concluído: lista de exceções vazia, conferência cruzada registrada em TESTES.md).*
