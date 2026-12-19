# Wella Flow · Homologação do frontend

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

Consultar [AGENTS.md](../AGENTS.md) e conferir o último commit do HTML em `testes/frontend`. Comparar com `tarefa/wella-frontend` antes de integrar mudanças. Se o HTML mudou, repetir os testes afetados. Atualizar a retomada, a evidência e o que falta neste arquivo. O Git guarda a cronologia. Aprovação visual, integração em `main` e produção são decisões separadas.
