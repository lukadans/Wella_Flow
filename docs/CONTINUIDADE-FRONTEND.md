# Wella Flow · Homologação do frontend

## Estado dos ambientes e retomada · 24/12/2026

**Escopo desta atualização:** documentação de continuidade da homologação, sem alteração de código, imagens, workflows, configuração do Pages ou `main`. Referências verificadas pelo conector GitHub; estado do Acer e arquivos locais **não verificados**.

| Referência | Evidência / situação |
| --- | --- |
| Repositório oficial | [`lukadans/Wella_Flow`](https://github.com/lukadans/Wella_Flow) |
| Branch de homologação | `testes/frontend`, HEAD `0b85f78086fd0b7fe3f2f8dbe1827752d96fe870` antes desta atualização documental; commit de 24/12 com ajuste na arte comercial do card |
| Branch `main` | HEAD `539db79cd3b79d500732e7da521b682b9b69ada0` na consulta; **não alterada** |
| Artefato de homologação | `docs/testes/index.html`, com assets em `docs/testes/` |
| Workflow | [`frontend-preview.yml`](../.github/workflows/frontend-preview.yml): dispara em `push` para `testes/frontend` quando muda `docs/testes/**` ou o próprio workflow; envia `docs/testes` como artefato e executa `actions/deploy-pages@v4` no ambiente `github-pages` |
| Última execução de publicação conferida | [GitHub Actions #63](https://github.com/lukadans/Wella_Flow/actions/runs/51637349225), 24/12/2026, **build e deploy com conclusão `success`**; o log registra `pages_build_version=0b85f78...` e URL `https://lukadans.github.io/Wella_Flow/` |
| Prévia publicada (mesmo endereço do projeto) | [Catálogo real](https://lukadans.github.io/Wella_Flow/?catalogo=real) — endereço informado pelo deploy de `testes/frontend`; o sucesso do deploy **não comprova** inspeção visual, teste físico nem publicação independente de `main` |
| Independência dos ambientes | **Pendente**: o workflow de homologação publica no endereço compartilhado do GitHub Pages. Não foi identificada/validada uma URL distinta para uma versão implantada a partir da `main`. A configuração ativa do Pages não pôde ser consultada nesta sessão. |

**Diagnóstico e limite de validação.** O código de `main` e `testes/frontend` é diferente; uma branch Git não equivale a um site implantado. A publicação de testes foi confirmada por jobs e logs do GitHub Actions, **não por uma inspeção da interface em navegador ou celular**. Assim, há uma publicação acessível indicada pelo deploy, mas não dois endereços independentes e verificados para comparação visual. Alterações futuras em `docs/testes/**` poderão publicar novamente no mesmo endereço; não tratar esse endereço como uma produção independente e protegida.

**Próximo passo operacional.** (1) Conferir a configuração de Pages e a topologia dos workflows/deployments; (2) definir e validar um destino de homologação que não substitua a publicação destinada à `main`, preservando o catálogo existente e sem criar versões paralelas de código; (3) confirmar em navegador a URL, o commit efetivamente servido e desktop/mobile; (4) retomar a revisão das imagens e do banner/toolbar do catálogo, uma mudança por vez, submetendo a prévia à aprovação. **Nenhuma promoção para `main`, alteração de produção ou reconfiguração de publicação foi autorizada por esta atualização.**

**Registro da etapa.** Fontes lidas: `AGENTS.md`, `README.md`, `CONTRIBUTING.md`, este documento e `.github/workflows/frontend-preview.yml`. Verificações feitas: refs remotas, conteúdo do workflow e [logs do job de deploy](https://github.com/lukadans/Wella_Flow/actions/runs/51637349225); **não executados**: testes de interface, testes em aparelho físico, `git status` no Acer ou sincronização do Obsidian. A alteração documental deste registro não aciona o workflow de homologação, pois o caminho `docs/CONTINUIDADE-FRONTEND.md` não está nos filtros `paths` desse workflow.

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
