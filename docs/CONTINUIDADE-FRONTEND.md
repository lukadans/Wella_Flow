# Wella Flow · Homologação do frontend

## Imagens dos cards

**Retomada · 28/12/2026 · homologação `testes/frontend` · base `7a22c88`**  
Fusion, lote 01A, SKU 410, máscara 150 ml. Capa 01 v01 em revisão. Conferidos o SKU e o EAN do manifesto com o catálogo, a foto de origem e o recorte 01.png do lote de 36. Tampa e base inteiras. Prévia privada desta conversa em 5:6, fundo nude rosado e sombra curta à direita. A geração reinterpretou detalhes do rótulo. Preservar o mestre original e recompor com o recorte intacto antes da entrega final. Nenhuma mudança no catálogo. Pendente: Lucas avaliar cor, sombra e escala, depois validar no card em celular e computador antes de derivar a 02. Sem aprovação em lote. Consultar a ficha privada e eventuais registros mais recentes.

### Padrão vigente

Os 195 SKUs presentes em `docs/testes/catalogo-publico.js` na revisão `bb7e23a` são apenas os produtos já catalogados. O catálogo continua em expansão. O total final de produtos e imagens permanece em aberto.

Sequência definida para a galeria. A aprovação visual é feita por versão e SKU.

1. **01 — Produto.** Usar a embalagem real recortada, inteira, com sombra para dar destaque e fundo de cor harmonizada com a linha.
2. **02 — Princípios ativos.** Reutilizar a imagem 01, mantendo produto, escala, posição, sombra e fundo. Traçar linhas que saem do produto e levam aos nomes dos ativos confirmados em fonte oficial para aquela formulação.
3. **03 — Benefícios e indicações.** Mostrar o que o produto oferece e para quem ou para qual necessidade é indicado. Validar as informações em fonte oficial. Composição visual a definir.

A numeração indica a ordem no card. Preservar o recorte transparente como arquivo-mestre e as artes anteriores com seus vínculos por SKU. A arte comercial separada e o modo de uso ficam fora desta proposta de galeria.


### Como continuar sem repetir trabalho

1. **Abrir.** Confirmar branch e SHA, ler este trecho e consultar a ficha no painel privado `Wella-Flow-Producao.html`. Antes de mudar de navegador, arquivo ou aparelho, exportar o JSON de progresso. Importar o último backup disponível no destino e verificar a ficha. O painel é local. Se o estado privado estiver inacessível, informar a lacuna e preservar o último registro conhecido.
2. **Identificar.** Filtrar por linha, lote e SKU. Cruzar EAN, nome, volume, tonalidade e embalagem com a origem. Preservar os vínculos comerciais no ambiente privado. Se houver divergência, marcar Corrigir e registrar a evidência. Conferência no salão, identificação e aprovação visual são decisões separadas.
3. **Produzir.** Guardar originais intactos. Na pasta de trabalho do SKU usar, por exemplo, `410-mestre-v01.png`, `410-01-capa-v01.webp`, `410-02-ativos-v01.webp` e `410-03-beneficios-v01.webp` para o mestre e as cópias de exibição. Incrementar a versão ao revisar. Preservar os editáveis. Registrar na ficha qual versão da 01 originou a 02 e conferir a 02 novamente se a capa mudar. Sem fonte oficial para uma afirmação, mantê-la pendente.
4. **Validar.** Conferir recorte em fundo claro e escuro, cor da embalagem, legibilidade e cortes no tamanho do card em celular e computador. Validar com Lucas o piloto da linha antes de ampliar o lote. Marcar Aprovado apenas com confirmação da versão. Separar aprovação da arte, teste em homologação e publicação. Alterar produção ou main só com autorização.
5. **Encerrar ou interromper.** Salvar a ficha e exportar o JSON privado. Em Ajustes e referências, registrar `data | etapa e versão | arquivo | fonte | decisão de Lucas | teste e resultado | pendência | próxima ação`. Atualizar a retomada acima após cada etapa relevante, citando commit e evidência quando houver. Em Obsidian, se disponível, referenciar a retomada e o último backup privado. Nunca publicar backups privados no GitHub.

### Acervo e histórico

- Base conferida em `e0a0ac2` com `docs/testes/catalogo-publico.js` e `docs/testes/index.html`. Os pacotes de 20/12 e o painel cobrem os mesmos 195 SKUs em 22 linhas e 64 lotes. A fila principal reúne 36 vínculos e a automática 159, sem sobreposição. Não presumir aprovação de imagens pela fila. Reconciliar novos SKUs por identificador antes de atualizar a base privada.
- Preservar os ZIPs e suas instruções como histórico. No padrão antigo, 01 é candidato a mestre, 02 é referência para a nova 01, 03 fornece material para revisar na 02 e 04 para revisar na 03. Arquivar 05 fora da galeria. As capas antigas 410, 1177 e 149 não aprovam versões novas. A única imagem extra configurada na galeria pública desta revisão é o banner 1177.
- Alertas do acervo privado a reconferir antes de usar: 411, perda da base branca. 722, frasco incompleto. 1235, origem identificada como condicionador 1236 em vez do shampoo. Esses alertas históricos não comprovam defeito na versão publicada.
- Auditoria: correspondência de SKU, EAN, nome, linha, tamanho e tonalidade entre catálogo, painel e manifestos. Conferidos os hashes dos 411 arquivos declarados nos dois lotes. A inspeção visual individual permanece pendente.
- Painel privado atualizado no mesmo arquivo. Testes Chromium a 1366 e 390 px: tarefa do lote, alteração de ficha, recarga, exportação e importação, conversão de registro antigo e busca de alerta. Sem alteração na interface do catálogo ou nas imagens. Os registros abaixo são históricos.

## Correção da visibilidade das setas · 25/12/2026

- **Relato:** responsável não percebeu a atualização das setas nos outros cards após a publicação de homologação.
- **Diagnóstico:** a implementação anterior existia e o HTML público correspondia ao commit `8d9145c8` segundo o workflow #51812411875; porém os cards com imagem única usavam setas desabilitadas com opacidade de 0,48, o que poderia deixá-las pouco perceptíveis. Não há evidência de falha de deploy naquela execução. O usuário também havia relatado necessidade de atualizar a página para visualizar mudanças anteriores.
- **Correção pontual:** commit [`aa5ca45`](https://github.com/lukadans/Wella_Flow/commit/aa5ca4506d4216d254798bd8528bfa23d29916a6), arquivo `docs/testes/index.html`, aumento da opacidade de 0,48 para 0,82 nas setas desabilitadas. Mantidos botões em todos os cards, setas sem fundo, imagens e regras de navegação inalteradas; as setas dos SKUs com uma única arte continuam desabilitadas.
- **Publicação:** workflow de homologação [#51813076773](https://github.com/lukadans/Wella_Flow/actions/runs/51813076773) iniciado. Conferir conclusão e correspondência do SHA público antes de chamar a revisão de validada.
- **Produção:** `main` permanece sem catálogo; não foi atualizado nem promovido todo o conjunto de alterações da branch de testes. A primeira liberação do catálogo requer revisão isolada de escopo e segurança.
- **Próximo passo:** conferir visualmente o SKU 1189 (uma imagem) e o SKU 1177 (duas imagens) no mesmo endereço de homologação em celular e computador, após confirmar o deploy.

## Setas nos 195 cards e avaliação de promoção · 25/12/2026

- **Pedido:** exibir as setas em todos os cards, preservando o visual sem fundo já aprovado. O responsável também autorizou levar **esta alteração** à produção, não autorizou promover automaticamente todos os experimentos.
- **Implementado em homologação:** [`ae820c46`](https://github.com/lukadans/Wella_Flow/commit/ae820c460d667be1d7ae475df519cc6df8c492f6), em `docs/testes/index.html`. Os dois botões ficam presentes em todo card. Quando há só uma imagem, permanecem visualmente discretos e **desabilitados**, com título explicativo e contador `1 / 1`; não repetem nem inventam fotos. SKU `1177` mantém navegação `1 / 2` ↔ `2 / 2`. Área de toque preservada em 44 × 44 px; fotos, preços, busca, filtros, carrinho e toolbar não foram alterados.
- **Teste:** [`8d9145c8`](https://github.com/lukadans/Wella_Flow/commit/8d9145c80abe11e77472513079680393f86efbca) atualiza o verificador. [Deploy #51812391863](https://github.com/lukadans/Wella_Flow/actions/runs/51812391863) **success**. A primeira execução da [verificação #51812411875](https://github.com/lukadans/Wella_Flow/actions/runs/51812411875) começou antes do deploy e falhou por HTML público antigo; repetida após deploy, concluiu **success**. Confirmou HTML público igual ao da branch `8d9145c8`, 24 cards e 48 controles por tela, galeria do `1177` funcionando, setas desabilitadas no `1189`, zero erros no Chromium 1440 × 900 e 390 × 844. [Checks #51812411779](https://github.com/lukadans/Wella_Flow/actions/runs/51812411779) também passaram. Não houve teste físico nesta atualização.
- **Produção não alterada (bloqueio de escopo):** em 25/12, `main` seguia em `8a37a4f`, **sem `docs/testes/`**; `/producao/` é apenas a página de reserva da primeira versão. A comparação `main...testes/frontend` tinha **145 commits e 214 arquivos** divergentes. Mesclar toda a branch para publicar apenas as setas extrapolaria o pedido e levaria um frontend ainda não promovido, com simulação de pedidos e sem backend/autenticação operacional. Não foi feito PR amplo, merge nem deploy da `main`.
- **Próximo passo de produção:** preparar primeira liberação delimitada do catálogo na `main`, revisar segurança e separação entre os dados de testes e produção, homologar seu conteúdo e publicar por PR específico. As setas já estão prontas para integrar a essa liberação. A revisão visual do novo estado de imagem única pelo responsável ainda está pendente.

## Setas por contexto · 25/12/2026

- **Pedido visual:** a galeria de imagens dos produtos usa apenas as setas, sem placa/fundo atrás. Na faixa horizontal de categorias, as setas preservam o fundo, mas reduzido e translúcido (30 × 30 px dentro de uma área clicável de 44 × 44 px); ambas as decisões valem em desktop e mobile.
- **Implementação (somente homologação):** [`480ea371`](https://github.com/lukadans/Wella_Flow/commit/480ea37136cec7057db46744d533feb4174c4e52) retirou as placas das setas em ambos os locais; [`0443aa05`](https://github.com/lukadans/Wella_Flow/commit/0443aa0596524314e409863213263f154eb4ea7b) restaurou um fundo **somente** nas setas das categorias, com opacidade menor e raio discreto. Mudança limitada ao CSS em `docs/testes/index.html`; fluxo, produtos, filtros e dados preservados.
- **Verificações:** [`32322ba7`](https://github.com/lukadans/Wella_Flow/commit/32322ba785400faf577187ac51530dc18f748b14) atualizou o teste da faixa e da galeria; [`3c0e88a6`](https://github.com/lukadans/Wella_Flow/commit/3c0e88a60f76c0d5541f237620c41c2f52e85c31) corrigiu uma expressão regular do teste. A execução [#51811608266](https://github.com/lukadans/Wella_Flow/actions/runs/51811608266) falhou na comparação do HTML público enquanto o deploy ainda estava em andamento, antes de executar o teste visual. Não deve ser interpretada como falha de CSS nem aprovação da alteração.
- **Validação concluída:** deploy [#51811588028](https://github.com/lukadans/Wella_Flow/actions/runs/51811588028) com **success**. O teste inicialmente falhou [#51811630475](https://github.com/lukadans/Wella_Flow/actions/runs/51811630475) porque mediu a opacidade normal da seta após o clique (hover: 0,48 em vez de 0,32); o CSS estava correto. Verificador ajustado no commit [`d503a9f4`](https://github.com/lukadans/Wella_Flow/commit/d503a9f4c8057bba62e0587c82ac675a810fe1df). [Teste público corrigido #51811790087](https://github.com/lukadans/Wella_Flow/actions/runs/51811790087) **success**: URLs/HTML idênticos ao código homologado, filtros e navegação da galeria verificados em desktop e celular simulado, sem erros apontados.
- **Pendências:** testar por toque em dispositivo físico e obter aprovação estética do responsável. `main` e produção não alteradas. Acer e Obsidian não verificados nesta sessão.


## Carrossel dos filtros e setas da galeria · 25/12/2026

- **Ambiente:** somente homologação, branch `testes/frontend`. A `main` e `/producao/` não foram alteradas.
- **Implementação:** [`e1c5dfa`](https://github.com/lukadans/Wella_Flow/commit/e1c5dfa796942d3ef721fac3140fe4e6abd42256) em `docs/testes/index.html`. A faixa dos tipos (Todos, Coloração, Condicionador e demais tipos reais) deixou de quebrar em várias linhas e passou a rolar horizontalmente: botões anterior/próximo, rolagem nativa por gesto no celular, teclado e itens sem quebra de linha. Os filtros originais e o estado `aria-pressed` foram preservados. As setas da galeria do card receberam contorno mais visível, formato com cantos arredondados e ícone 19 × 19 px; a área clicável continua 44 × 44 px. Imagens, dados dos produtos, toolbar e lógica do carrinho não foram alterados.
- **Testes:** [`bb8ac395`](https://github.com/lukadans/Wella_Flow/commit/bb8ac3959af0966a3ce86e7d028ec8c3b04e4f8e) atualizou `.github/workflows/verificar-previa-publica.yml` para verificar carrossel, navegação horizontal quando houver transbordamento, seleção real de Condicionador e retorno a Todos, dimensões das setas e avanço/retorno das imagens do SKU 1177. [Verificação publicada #51811239360](https://github.com/lukadans/Wella_Flow/actions/runs/51811239360): **success**; verificações adicionais [#51811239396](https://github.com/lukadans/Wella_Flow/actions/runs/51811239396): **success**. Deploy do HTML [#51811164209](https://github.com/lukadans/Wella_Flow/actions/runs/51811164209): **success**.
- **Link para avaliação:** https://lukadans.github.io/Wella_Flow/?catalogo=real&sku=1177 — o SKU 1177 possui duas imagens; os demais permanecem com uma, sem setas de galeria.
- **Pendente:** aprovação estética dos dois conjuntos de setas, validação por toque em aparelho físico, conferência visual das categorias na largura real do dispositivo. Não houve verificação do Acer ou Obsidian.

## Publicação de homologação e produção · 24/12/2026

**Correção aplicada ao fluxo**, sem promoção de código do catálogo para `main`. O catálogo de testes continua na raiz do GitHub Pages; um segundo caminho está reservado para a versão aprovada da `main`. Ambos são publicados como **diretórios separados dentro do mesmo site GitHub Pages**, não como domínios nem backends independentes.

| Destino | URL | Origem do conteúdo |
| --- | --- | --- |
| Homologação | [Abrir testes](https://lukadans.github.io/Wella_Flow/?catalogo=real) | `testes/frontend:docs/testes/` |
| Produção | [Abrir produção](https://lukadans.github.io/Wella_Flow/producao/) | `main:docs/testes/`, **quando existir uma versão aprovada** |

**Estado real da produção:** `main` não contém `docs/testes/index.html` nem outro frontend publicado. Por segurança, `/producao/` mostra uma página informando que a primeira versão está pendente. É **incorreto** mostrar o catálogo de `testes/frontend` nesse endereço ou chamar a página de reserva de um catálogo funcional.

**Implementação.** O arquivo `.github/workflows/frontend-preview.yml` foi instalado na `main` e atualizado em `testes/frontend`. Em push para uma dessas branches com mudanças em `docs/testes/**` ou nesse workflow, são feitos dois checkouts explícitos, copiados para destinos separados do mesmo artefato, e publicado o resultado de forma serializada. Isso permite manter a produção baseada apenas na `main` e a homologação apenas em `testes/frontend`; uma alteração de testes reconstrói o site, mas **não muda o código servido em `/producao/`**. O conteúdo do catálogo, das artes e da interface não foi modificado nesta correção. O workflow `verificar-previa-publica.yml` recebeu uma etapa para conferir HTTP 200, metadados de ambiente e as duas URLs.

**Rastreabilidade:**
- `main`: commit de infraestrutura [`8a37a4f`](https://github.com/lukadans/Wella_Flow/commit/8a37a4f5a2c22f8728c2d0a6983772b81adf4ec4), sem promoção de frontend.
- `testes/frontend`: [`f33cdb7`](https://github.com/lukadans/Wella_Flow/commit/f33cdb716a885eae8d302705c699bfdc065ba8d0) (workflow) e [`ec89de6`](https://github.com/lukadans/Wella_Flow/commit/ec89de60f2fd18785b7f289dc4c9872bcf9ab6dd) (verificador).
- Deploy [iniciado pela main](https://github.com/lukadans/Wella_Flow/actions/runs/51677694968) e [iniciado pelos testes](https://github.com/lukadans/Wella_Flow/actions/runs/51677707647): conclusões `success`. O build registrou produção `aguardando_primeira_versao_aprovada`.
- Verificação final: [GitHub Actions #51678034132](https://github.com/lukadans/Wella_Flow/actions/runs/51678034132), **success**. Confirmou HTTP 200 nos dois links, marcadores de branch/SHA, cópia exata do HTML público de homologação e teste Chromium de carrinho nas vistas de moldura móvel, celular e desktop. A tentativa anterior [#51677875216](https://github.com/lukadans/Wella_Flow/actions/runs/51677875216) falhou por usar um seletor de botão oculto no desktop; o teste foi corrigido (sem mudar a interface) no commit [\`0bd7dc2\`](https://github.com/lukadans/Wella_Flow/commit/0bd7dc24044a221d7987f48619721191ce274080). Não houve teste em aparelho físico.

**Limitações e próximos passos:** Endereços distintos no mesmo domínio compartilham a origem do navegador (incluindo `localStorage`). Antes de transformar a primeira versão em produção operacional, separar o armazenamento/serviços de testes e produção e auditar segurança. Confirmar a interface nos dois links, inclusive no celular. Após a aprovação expressa de uma versão, promover somente o catálogo homologado via PR para `main`, com validação de CI, e verificar o deploy da produção. O Acer, alterações locais e o Obsidian não foram verificados/sincronizados nesta etapa. Não foram feitos testes em dispositivo físico.

## Galeria de imagens dos cards · 24/12/2026

- **Escopo:** somente `docs/testes/index.html` em `testes/frontend`. Navegação por setas e contador no card quando existirem duas ou mais imagens validadas, sem controles sem função em cards de imagem única.
- **Inventário confirmado no repositório:** 195 SKUs com 196 arquivos de imagem; apenas o SKU **1177** (Oil Reflections - Óleo Capilar 100ml) tem `1177.webp` e `1177-banner.webp`. Não inventar outras artes nem usar repetição da mesma foto.
- **Implementação:** commit [`8aea072e`](https://github.com/lukadans/Wella_Flow/commit/8aea072e3809105e6b6e0c2420c183bc272b63c0); link direto por `?catalogo=real&sku=1177`, commit [`e82256e6`](https://github.com/lukadans/Wella_Flow/commit/e82256e69d5881c57aeb8d190c1b91e7696295ed). Os outros produtos continuam com foto única e sem setas.
- **Validação:** [deploy `e82256e6`](https://github.com/lukadans/Wella_Flow/actions/runs/51678579176) `success`; [teste Chromium desktop e mobile](https://github.com/lukadans/Wella_Flow/actions/runs/51678602460) executado após o deploy com acesso direto via SKU, navegação entre as duas artes e ausência de setas em produtos de foto única. Não validado em aparelho físico nem aprovado visualmente pelo responsável.
- **Refinamento visual das setas:** [commit `b315793`](https://github.com/lukadans/Wella_Flow/commit/b315793413bd006d07d86eba1a92bcaa0876a6d7) alterou somente os controles de navegação do card no HTML. A área clicável permanece 44 × 44 px, mas o círculo visível é 32 × 32 px e o ícone SVG mede 17 × 17 px. O restante do catálogo, as imagens e as barras de navegação foram preservados.
- **Validação pós-publicação:** [GitHub Actions #51679117622](https://github.com/lukadans/Wella_Flow/actions/runs/51679117622) concluiu com sucesso: HTML servido idêntico ao da branch, dimensões de setas em 1440 × 900 e 390 × 844, avanço/retorno das imagens do SKU 1177, ausência de setas em SKU com uma só imagem e zero erros de página. Aprovação estética do responsável e teste em aparelho físico continuam pendentes.
- **Destaque do card inteiro (solicitação de 24/12):** [commit `3769615`](https://github.com/lukadans/Wella_Flow/commit/376961502547a7d951dd76075494627a96dfd283) alterou **somente** o CSS preexistente `wella-card-highlight`: contraste de borda ouro branco e sombra maior nos cards do modo `glass`; em hover, realce de borda e elevação de 2 px respeitando redução de movimento. Setas, fotos, dados, toolbar e layout dos cards não mudaram. Validação por navegador: workflow `verificar-previa-publica.yml`, incluindo checagem de borda e sombra antes/depois do hover no desktop e mobile. Aprovação estética e teste físico pendentes.
- **Ambientes:** a `main` e `/producao/` não receberam o catálogo nem a galeria. O próximo lote de artes deve seguir a validação por SKU antes de entrar nesse componente.

## Catálogo real · 19/12/2026

- [Homologação com catálogo real](https://lukadans.github.io/Wella_Flow/?catalogo=real) abre automaticamente os 195 SKUs mapeados com nomes, marcas, tipos, linhas, tamanhos, identificadores públicos e URLs de fotos oficiais da coleta. A fonte `docs/testes/catalogo-publico.js` contém apenas referências públicas dos produtos e valores do site na coleta, sem preços, códigos, linhas ou vínculos comerciais do salão. Não representa estoque ou preço atual. O acervo de artes finais permanece pendente.
- O endereço normal também abre os produtos reais. Para exercício com as seis amostras históricas, usar `?catalogo=demo` explicitamente. O estado de pedidos, favoritos e rascunhos da prévia pública é isolado do modo demonstração.
- **Usar preços comerciais (opcional)** permite importar localmente o JSON privado **Wella_Flow_Catalogo_Para_App.json** (esquema `wella-flow-catalog/1.1`) sem publicar o arquivo. A sessão privada usa o preço da tabela comercial (`price_cents`), separado do preço do site, preserva descrições e campos técnicos e mantém os dados exclusivamente na aba. Recarregar preserva a sessão; encerrar a sessão privada limpa esses dados após confirmação. Não é autenticação nem backend real.
- Busca por SKU, EAN, marca, linha e tonalidade; filtros pelos 10 tipos; 24 cards iniciais, com **Ver mais produtos** para o restante. A pesquisa opera no conjunto inteiro. O fluxo do carrinho e dos pedidos existente permanece.
- Commit [`4af9dd1`](https://github.com/lukadans/Wella_Flow/commit/4af9dd11d78817b448296a8ef041f91b827c149c). Validação da fonte pública e privada com 195 SKUs únicos, associação correta dos preços de cada origem, isolamento dos três modos e sintaxe do módulo. [Teste Chromium publicado](https://github.com/lukadans/Wella_Flow/actions/runs/50533775930): 1440 × 1000 e 390 × 844, 195 SKUs únicos, 24 cards na abertura, 48 após Ver mais, busca e filtros aprovados, zero erros de página. Não valida aparelho físico, qualidade visual das futuras artes ou autorização no backend. A aprovação visual segue separada da publicação de homologação.

## Retomada

**14/12/2026 · Conferir pedidos · Em validação.** Priorizar o desktop e preservar a experiência móvel aprovada. Usar [a mesma prévia](https://lukadans.github.io/Wella_Flow/) nos dois dispositivos. A moldura de celular exibe o [mesmo aplicativo](testes/index.html).

**Próxima decisão** — Como o profissional corrige um pedido devolvido pela superior?

1. Enviar um pedido de demonstração. Em **Conferir pedidos**, preencher a nota e selecionar **Solicitar ajuste**.
2. Em **Meus pedidos**, conferir a justificativa. A revisão fica desabilitada.
3. Usar **Copiar para o carrinho** e enviar. Surge outro número. Após recarregar, o original permanece em **Ajuste solicitado**.

**Proposta para aprovação** — Permitir que o profissional corrija o original e reenvie com o mesmo número, preservando justificativa e versão anterior. Deve voltar uma única entrada à fila. Copiar continua criando um pedido independente.

## O que funciona hoje

| Ação | Resultado verificado |
| --- | --- |
| Profissional solicita revisão | Enquanto aguarda análise, pode pedir uma mudança com descrição opcional. O original permanece intacto. Nova solicitação e decisão sobre o pedido ficam bloqueadas até a resposta. |
| Superior responde à revisão | Autorizar retira o pedido da fila durante a edição. O carrinho recupera itens e notas. Reenviar devolve o mesmo número com histórico. Recusar a mudança mantém o pedido em análise. |
| Superior solicita ajuste | A nota é obrigatória. Falta um caminho para corrigir o original. |
| Superior decide o pedido | Cancelar a recusa preserva o pedido. Confirmar registra **Recusado**. Aprovar encerra a revisão pelo profissional. A simulação não envia ao fornecedor. |

## Evidência e conclusão

- [Aplicação `5eecfe1`](https://github.com/lukadans/Wella_Flow/commit/5eecfe1013e14d8a3bd5d3e9e3397076ed98f1e9) · [Prévia publicada](https://github.com/lukadans/Wella_Flow/actions/runs/49349498064) · [Verificações Python concluídas](https://github.com/lukadans/Wella_Flow/actions/runs/49349498198).
- Chromium 141 isolado com pedidos fictícios em 1440 × 1000 (mouse) e 390 × 844 (toque simulado). Verificados os comportamentos acima, filtros, busca por nome e número e, no desktop, avanço ao próximo pendente. O caso de ajuste ocorreu nos dois tamanhos.
- Para fechar, validar a solução escolhida nos dois tamanhos e registrar a avaliação visual da versão publicada. O teste em aparelho físico continua pendente.

## Como continuar

Consultar [AGENTS.md](../AGENTS.md) e verificar a branch/commit remoto de `testes/frontend`, a origem do artefato publicado e o estado local antes de editar. Confirmar se alguma branch de tarefa relevante existe antes de compará-la ou integrá-la; não presumir `tarefa/wella-frontend` disponível. Antes de considerar a homologação independente, resolver e validar a pendência de publicação descrita acima. Se o HTML ou os assets mudaram, repetir as verificações afetadas em desktop/mobile; registrar evidência e aprovação visual da versão/commit realmente servidos. O Git guarda a cronologia. Aprovação visual, integração em `main` e implantação de produção são decisões separadas.
