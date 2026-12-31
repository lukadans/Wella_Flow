# Wella Flow — contexto vigente e plano de limpeza

**Atualização: 31/12/2026.** Este é o ponto único de retomada técnica e de decisões vigentes para a homologação. Leia [AGENTS.md](../AGENTS.md) para regras de trabalho e [README.md](../README.md) para comandos e estrutura. Consulte o HEAD remoto antes de qualquer alteração; o commit abaixo é a base auditada, não o HEAD presumido de uma sessão futura. A [versão integral anterior](https://github.com/lukadans/Wella_Flow/blob/b7062af5a41298f617527bf22d6d5018570470de/docs/CONTINUIDADE-FRONTEND.md) contém a cronologia, decisões anteriores e evidências. Não trate os experimentos históricos como instruções atuais.

## Agora: ambiente e dados

| Elemento | Referência vigente |
| --- | --- |
| Repositório | `lukadans/Wella_Flow` |
| Homologação | `testes/frontend`, [catálogo](https://lukadans.github.io/Wella_Flow/?catalogo=real) |
| Celular | [Moldura do mesmo frontend](https://lukadans.github.io/Wella_Flow/visualizacao-celular.html?catalogo=real) |
| Produção | `main`, [endereço reservado](https://lukadans.github.io/Wella_Flow/producao/); sem promoção autorizada do catálogo |
| Frontend existente | `docs/testes/index.html` |
| Base pública | `docs/testes/catalogo-publico.js`, 195 SKUs já catalogados, não o catálogo final. Preço de referência da coleta no site, não preço comercial nem estoque atual. |
| Base comercial | JSON privado `Wella_Flow_Catalogo_Para_App.json`, esquema `wella-flow-catalog/1.1`; importado na sessão via “Usar preços comerciais (opcional)”. Não publicar preços internos, códigos comerciais ou planilhas privadas no GitHub. |
| Imagens publicadas | `docs/testes/imagens/` (196 arquivos, um deles adicional para SKU 1177), com referência por SKU. |
| Demonstração | `?catalogo=demo`: seis amostras antigas, separadas da base pública. `docs/testes/README.md` descreve esse roteiro histórico, NÃO o catálogo de 195. |
| Persistência | Simulação no navegador; base comercial armazenada na sessão. Não há autenticação, banco de dados ou pedidos compartilhados validados para produção. Links de teste e produção compartilham origem; não confundir caminhos separados com isolamento operacional. |

**Base auditada:** [b7062af](https://github.com/lukadans/Wella_Flow/commit/b7062af5a41298f617527bf22d6d5018570470de). Foram removidos cinco protótipos em `previews/` e o CSS experimental em `patches/`. 229 → 223 arquivos; comparação de árvore confirmou que nenhum outro arquivo foi alterado. Em 31/12, o site já publicado abriu no navegador desktop e na moldura móvel com 195 produtos; pesquisa por Oil Reflections na moldura retornou oito. Não houve novo deploy nesse commit, teste físico, envio de pedido nem aprovação comercial. As duas vistas estavam acessíveis; isso não valida todas as imagens nem o fluxo integral de pedidos.

## Pendências separadas

- Galeria: somente um SKU (1177) tem duas imagens configuradas; 194 têm uma. Não promover a coleção ou presumir aprovação. Retomar Fusion 410 no padrão abaixo.
- Pedidos: conferência de dois pedidos empilhados, aprovar um sem sobrescrever o outro, persistência após recarga, filtro Pendentes/Todos e edição do mesmo pedido. Validar em navegador isolado com dados sintéticos. CSV deve ser conferido quanto ao código comercial, não apenas SKU.
- Banco de dados, autenticação, backend e integração efetiva entre coleta, dados comerciais e pedidos: pendentes. Não apresentar como operacionais.
- Acer: verificar a pasta/branch real e preservar alterações locais antes de qualquer sincronização. Obsidian é referência complementar; não presumir atualização.
- Desempenho: medir 3 carregamentos frios em mobile e validar galeria na largura de 390 px quando incorporar artes. Não reutilizar Lighthouse de demonstração como evidência de catálogo final.

## Imagens dos cards

**31/12/2026 · revisão de fundos · testes/frontend sobre 08cd5f4**  
Comparados os 199 registros candidatos e os manifestos 36 + 159. Os 195 da grade coincidem por SKU e EAN. As fotos candidatas 130, 142, 414 e 994 têm fundo branco. Aguardar confirmação dos vínculos antes de integrar. Não representam catálogo final.

Em docs/testes/index.html, referências para imagens/{411,722,149,1235}-recorte.webp. Máscaras sobre fotos inteiras de 411 e 722, recorte do lote 36 para 149 e foto corrigida do shampoo de 1 L para 1235. Originais e interface preservados. Revisão dos arquivos ativos identificou 193 transparentes e 2 capas integrais aprovadas. Mantidos os 9 grupos de fotos compartilhadas. Em Chromium local, busca por EAN e decodificação de 195/195 imagens em 390 e 1536 px. Fileiras conferidas nos quatro casos. Busca parcial 406 não mostrou o card na primeira verificação, revisar a paginação da busca separadamente. Pendente aprovação visual dos quatro, teste físico e validação comercial. Sem promoção para main.


**31/12/2026 · correção da grade sobre 32aee94** — A aprovação das artes 410 e 1177 permanece. A altura 5:6 aplicada apenas aos pilotos esticava a fileira em grades mistas. Em docs/testes/index.html restauramos a altura compartilhada e estendemos apenas o fundo nas laterais. Teste local Chromium com busca por linha e vizinhos reais em 360, 390, 1440, 1536 e 1920 px. Alturas de foto iguais em cada fileira (155, 168, 270, 270 e 270 px, respectivamente). Rever grade em homologação antes de prosseguir com a 02. Sem teste físico ou promoção.

**31/12/2026 · piloto em testes/frontend sobre 5ced483** — Substitui o estado da galeria registrado na auditoria anterior. Em docs/testes/index.html, os cards públicos 410 e 1177 usam somente imagens/410-01.webp e imagens/1177-01.webp, respectivamente (600 × 720, sombra reforçada). Arte promocional retirada da galeria, arquivos antigos e banner preservados. Chromium local com catálogo público, busca por linha e capturas individuais. Em 390 px (3 sessões), fotos de 174 × 209. Em 1440 px, 348 × 417. Área preenchida em ambos. Lucas aprovou em 31/12/2026 as capas 01 dos dois SKUs nas capturas de celular e desktop do commit `b757a83`. Aprovação visual restrita ao piloto. Sem teste em aparelho físico ou autorização de produção. Próximo passo — preparar a imagem 02 com ativos e funções confirmados em fontes oficiais.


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
- Painel privado atualizado no mesmo arquivo. Testes Chromium a 1366 e 390 px: tarefa do lote, alteração de ficha, recarga, exportação e importação, conversão de registro antigo e busca de alerta. Sem alteração na interface do catálogo ou nas imagens. O histórico integral permanece no Git, no link do início deste documento.



## Plano de limpeza — executar uma etapa por vez

Para cada etapa: verificar HEAD e escopo; registrar antes/depois; revisão do diff e testes pertinentes; informar o que não foi validado. Nenhuma tarefa de limpeza autoriza alterar dados privados, promover produção, refazer imagens aprovadas ou apagar trabalho local. Se a alteração em `docs/testes/**` acionar Pages, confirmar o escopo da publicação antes. Não altere o workflow para contornar esse controle.

1. **Contexto (em execução):** este arquivo é a referência vigente, AGENTS contém regras estáveis e README explica o ambiente. Remover instruções obsoletas da leitura obrigatória; apontar o histórico por commit. O README interno de demonstração precisa ser corrigido separadamente porque sua edição aciona publicação. Critério: uma pessoa nova identifica branch, entrada, fonte de dados, limitações, próximo passo e condições de aprovação sem ler toda a cronologia.
2. **Branches:** em 31/12, 11 branches remotas; as nove além de `main` e `testes/frontend` têm commits próprios em comparação com a homologação. Auditar diffs, PRs e dependências, distinguir mudanças exclusivas úteis de experimentos abandonados. Em especial `tarefa/wella-frontend` pode estar relacionada a alterações locais do Acer: conferir primeiro. Registrar SHA e caminho de recuperação (tag de arquivo, se necessário) antes de propor exclusão nominal; excluir somente após autorização específica. Nunca reescrever histórico ou apagar as duas referências principais.
3. **Imagens:** na árvore auditada havia 81 arquivos byte a byte idênticos em 9 grupos (72 cópias excedentes, cerca de 1,07 MiB na distribuição). São fotos compartilhadas entre tonalidades Koleston Perfect e Illumina, não 81 produtos iguais. Construir mapa SKU → recurso compartilhado, preservar todos os SKUs/EANs/tonalidades, a imagem adicional de 1177 e os mestres privados; não remover arquivo enquanto algum código depender do caminho. Só deduplicar após revisão das identidades e teste de equivalência de renderização nos 195 produtos. Se uma tonalidade precisar de fotografia própria, tratá-la como nova referência validada, não duplicata.
4. **Testes e pastas:** inventariar os workflows `checks.yml`, `frontend-preview.yml`, `verificar-catalogo-real.yml` e `verificar-previa-publica.yml`; mapear cada teste a seu risco. O coletor e o benchmark Python são utilizados, assim como a moldura de celular. Não eliminar cobertura só porque existe mais de um teste. Retirar somente testes/protótipos substituídos após comparação e verificar Python (comandos README), busca, filtros, imagens, carrinho, pedidos sintéticos e responsividade. Nunca enviar pedido ao fornecedor em teste.
5. **Encerramento:** comparar contagens de arquivos e SKUs, ausência de referências quebradas, resultados e limites dos testes. Atualizar este registro com o SHA e próxima ação; revisar a documentação por diretório e sincronizar Obsidian quando houver acesso autorizado, sem sobrescrever mudanças locais. O catálogo final continua em expansão. Produção exige aprovação expressa.


### Auditoria das branches — 31/12/2026

**Aprovadas para exclusão nominal por Lucas; pendente execução:**

| Branch | SHA antes da exclusão (referência para recuperação) | Motivo |
| --- | --- | --- |
| `codex/teste-escrita-20261120` | `2427a0f369f71ba6de05b7a1e5765f1486017c64` | Somente teste de escrita. |
| `tarefa/agents-contexto` | `5dc45d85bb6398b13d31f5b17309986776a5b881` | Já é ancestral da main; nenhum commit exclusivo da main. |
| `feature/sidebar-skeleton-glass` | `c40e7f8362a937f4a5340cf3b24d2a0d8583d658` | Único commit exclusivo da homologação altera o AGENTS.md antigo. |

Antes de excluir, verificar SHAs atuais e PRs abertos novamente; para commits exclusivos, criar e verificar referência de recuperação persistente (tag), não presumir retenção de SHA órfão. A autorização abrange apenas essas três. [Tentativa pelo runner Acer](https://github.com/lukadans/acer-local-runner/actions/runs/53029287172) executada em 31/12 às 16h57 de Macaé: leitura e fetch temporário ocorreram, mas o dry-run de escrita falhou porque o Git não conseguiu autenticar de forma não interativa (terminal prompts disabled). O push real não foi executado. Verificação direta: 11 branches, nenhuma tag de recuperação criada; `main` e `testes/frontend` preservadas. O workflow específico foi removido após a execução. Não repetir com credenciais não autorizadas.

**Revisar sem excluir:** `feat/frontend-catalogo`, `feature/login-wella-flow`, `previa-login` (protótipos, alterações exclusivas). **Manter:** `feature/product-catalog-cards` (PR #2 aberto), `tarefa/previa-vidro-liquido` (PR #1 aberto), `tarefa/wella-frontend` (diff próprio e vínculo com cópia local do Acer). Preservar `main` e `testes/frontend`.

**Próximo passo:** executar somente as três exclusões aprovadas quando houver acesso apropriado, verificando tags de recuperação e lista final; depois revisar os demais protótipos.
