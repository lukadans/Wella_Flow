# Wella Flow · Homologação do frontend

## Catálogo real privado · 19/12/2026

- [Visualização exclusiva](https://lukadans.github.io/Wella_Flow/?catalogo=real): abre sem os produtos de demonstração. Selecione **Importar catálogo real** e o JSON privado **Wella_Flow_Catalogo_Para_App.json** (esquema `wella-flow-catalog/1.1`). O catálogo validado aparece na mesma aplicação; nenhum arquivo comercial é hospedado no GitHub Pages.
- A importação usa o preço da tabela comercial (`price_cents`), separado do preço do site, e preserva SKU, nome, marca, tipo, linha, gramatura, tonalidade, EAN, descrição e imagem. Os códigos comerciais, URLs de origem e preços são mantidos apenas na sessão privada do navegador; não são enviados para o repositório. Os links de foto são referências oficiais e carregam sob demanda, não são as artes 02 finais.
- A sessão privada do catálogo, os favoritos, os rascunhos, as ordens e as consolidações de teste ficam isolados dos dados de demonstração. Recarregar a aba preserva a sessão; **Encerrar sessão privada** limpa esses dados mediante confirmação. A autenticação continua sendo uma demonstração, não um backend ou autorização real.
- Busca por SKU, EAN, marca, linha e tonalidade; filtros pelos tipos existentes; 24 cards por vez, com **Ver mais produtos**. A pesquisa e os filtros operam sobre o catálogo inteiro. O fluxo de pedidos existente foi preservado.
- Commit [`d05116e`](https://github.com/lukadans/Wella_Flow/commit/d05116e13d3c1c554df5681fcaff8f57cd9b677d). Validação do normalizador com a base privada: 195 SKUs únicos, 10 tipos, preços comerciais e descrições preservados, persistência e isolamento simulados, quatro entradas inválidas rejeitadas e sintaxe do módulo verificada. Teste no navegador desktop/mobile ainda pendente; executar com arquivo privado local, sem incorporar esse arquivo ao Git. CI de homologação é distinta da aprovação funcional.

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
