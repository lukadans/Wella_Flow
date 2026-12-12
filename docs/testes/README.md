# Prévia do catálogo

Use `docs/testes/index.html` na branch de tarefa baseada em `testes/frontend`. A prévia usa seis SKUs de demonstração. O carrinho, os favoritos e os pedidos ficam no armazenamento local do navegador, separados por origem. A conferência é uma simulação no mesmo navegador.

Na raiz do repositório, execute `python -m http.server 4173 --bind 127.0.0.1 --directory docs/testes` e abra [o catálogo](http://127.0.0.1:4173/). Para testar o modal visual de acesso, abra [a prévia com login](http://127.0.0.1:4173/?login=1) e escolha **Visualizar catálogo — demonstração**. A prévia não autentica usuários. Não use credenciais reais.

## Roteiro de revisão

1. Em 390 × 844, alterne entre Todos, Máscara e Shampoo. Confira as contagens de 6, 2 e 3 produtos e se o filtro ativo mantém o tamanho. Verifique o foco com Tab.
2. Busque D01 e toque no título para abrir e fechar a descrição. Limpe a busca e selecione Todos.
3. Adicione D01 e D02. Confira a quantidade em cada card e o total na barra inferior. Em 320 px, verifique se a barra deixa os botões de adicionar acessíveis ao rolar até o fim.
4. No carrinho, aumente D01 para duas unidades. Para um pedido iniciado vazio, o total de referência deve ser R$ 297,00. Inclua uma observação por item e uma geral.
5. Em 1440 px, confira a descrição na lateral com mouse ou teclado e a contagem na alça direita. Solicite análise na simulação e confira quantidades, total e observações em **Conferir pedidos**.

O cálculo de referência usa os preços fictícios da demonstração. A revisão visual e a aprovação para integrar em produção são etapas separadas.
