# Continuidade — homologação do frontend Wella Flow

Atualização: 14/12/2026. Ambiente: homologação, branch `testes/frontend`. Referência do aplicativo: `c978ad32`; publicação da prévia: `807ae63d97dcbb58bc7f1ef1f41b445d1fc8eea4`. Endereço fixo: https://lukadans.github.io/Wella_Flow/visualizacao-celular.html . Não promover para main sem aprovação.

## Fluxo de revisão confirmado

- Profissional envia pedido para análise da superior; situação interna: Pendente de análise; rótulo ao profissional: Pedido em análise.
- Enquanto aguarda decisão, pode solicitar revisão (descrição opcional). O pedido original não é alterado. Durante a solicitação pendente: Solicitação de mudança em análise; impedir solicitação duplicada.
- Superior autoriza ou recusa a mudança. Ao autorizar, situação Em revisão; profissional recebe Revisão aprovada e pode abrir o carrinho da revisão. Pedido sai de Conferir pedidos durante a edição.
- O carrinho carrega os itens e observações do pedido. Ao reenviar, o mesmo número retorna à fila, com histórico e versão anterior preservados.
- Aprovar o pedido encerra a possibilidade de revisão pelo profissional. Não existe etapa adicional de registrar encaminhamento no protótipo; aprovação não executa envio real ao fornecedor.
- Copiar para o carrinho reaproveita itens para um novo pedido, sem alterar o original. Preservar o fluxo de ajustes solicitados pela superior como assunto a validar separadamente.

## Estado de validação

- Dois botões em Meus pedidos confirmados visualmente pelo responsável; formulário de solicitação aberto com sucesso em pedido elegível.
- Botão Enviar solicitação atualizado com degradê em ouro branco e brilho suave, visual considerado aceitável.
- Verificações e publicação da referência acima concluídas com sucesso. Não houve validação independente no navegador nesta sessão.
- Código confirma retirada da fila em Em revisão e retorno após reenvio com mesmo número. O responsável identificou possível erro de fluxo, ainda não especificado. Próximo passo: identificar a divergência concreta e testar a jornada completa sem modificar outras regras ou o layout.
- Estado local do Acer e sincronização com Obsidian não verificados.


## Diretriz aprovada de responsividade — 14/12/2026

- Uma única aplicação responsiva, uma base de código e um endereço estável de homologação para desktop e celular. Não criar implementações independentes por dispositivo; prévias, se necessárias, devem consumir a mesma aplicação.
- Priorizar a experiência desktop de Conferir pedidos, preservando a experiência mobile já aprovada e as regras de revisão acima. Validar ambos os tamanhos de tela antes de avançar.
- O endereço mobile registrado acima é a referência histórica de teste, não uma autorização para duplicar a aplicação. Confirmar a arquitetura e a publicação antes de indicar o endereço definitivo compartilhado.
- Conferir divergências entre tarefa/wella-frontend e testes/frontend antes de sincronizar. No Acer, verificar branch, HEAD e alterações locais; preservar trabalho não versionado e sincronizar somente quando seguro. Atualizar as notas existentes do Obsidian com estas decisões após verificar acesso real.
- Implementação responsiva, publicação e sincronização local ainda não verificadas.
