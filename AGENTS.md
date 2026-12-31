# AGENTS.md — Wella Flow

Revisão: 2026-12-31 — contexto vigente centralizado na homologação.

Estas instruções orientam agentes de desenvolvimento (ChatGPT, Codex e outros colaboradores autorizados) neste repositório. Antes de retomar o Wella Flow, leia o [contexto vigente e plano de limpeza](docs/CONTINUIDADE-FRONTEND.md) em `testes/frontend`. Consulte README.md e CONTRIBUTING.md para ambiente e colaboração e instruções específicas do diretório em que trabalhar. Os registros antigos vinculados no contexto são históricos, não tarefas a repetir. O responsável pelo projeto decide prioridades, escopo e aprova mudanças relevantes.

## 1. Identidade e limites do projeto

- Wella Flow é um catálogo digital e sistema interno de pedidos para profissionais do salão; não é uma loja para consumidores finais.
- O profissional monta o pedido e o envia para aprovação. O superior analisa, aprova, consolida pedidos aprovados e escolhe o meio de encaminhamento ao fornecedor. A recepção não participa do fluxo normal.
- Wella Scraper é a camada de coleta e tratamento de dados do catálogo Wella/VTEX. Preserve produtos e SKUs, identificadores como strings quando necessário e os preços comerciais separados dos preços do site.
- Regras de aprovação/rejeição, períodos, preços exibidos, autenticação, exportação, integrações e acesso do fornecedor ainda estão em definição. Não transforme propostas em requisitos aprovados.
- Não misture este trabalho com outros projetos. Não presuma que protótipos ou tecnologias experimentais são a arquitetura definitiva.

## 2. Fontes de verdade e colaboração

- GitHub (lukadans/Wella_Flow): código compartilhado, histórico, branches, issues e pull requests.
- `docs/CONTINUIDADE-FRONTEND.md`: referência única de decisões vigentes, estado verificável, pendências e próximo passo. README.md: estrutura e comandos de ambiente. CONTRIBUTING.md: processo de colaboração. AGENTS.md: regras estáveis para agentes. Não duplicar a cronologia em todos esses documentos.
- Obsidian: conhecimento, planejamento e decisões, quando disponível. Não presuma que suas notas estejam sincronizadas com GitHub, ChatGPT ou Codex. Registre decisões técnicas relevantes em documentação versionada ou na issue/PR, sem duplicar conteúdo desnecessariamente.
- ChatGPT, Codex e demais agentes podem analisar, implementar ou revisar conforme suas ferramentas e a tarefa. Nenhum deve pressupor acesso às conversas, arquivos ou alterações locais de outro.
- Se houver divergência entre documentação, código e histórico, indique a evidência e resolva a divergência com o responsável quando necessário. Não invente decisões nem declare acessos não verificados.

### Imagens dos cards

Na branch `testes/frontend`, iniciar e encerrar cada etapa pelo [registro de imagens dos cards](docs/CONTINUIDADE-FRONTEND.md#imagens-dos-cards). Usar a ordem vigente de três imagens e manter o mestre transparente separado. A numeração antiga de cinco artes pertence ao histórico. Conferir a ficha privada e a versão do SKU antes de retomar. Não inferir aprovação nem catálogo final a partir do lote existente. Manter o painel e os backups de progresso privados. Em tarefas de imagens, preservar a interface do catálogo.

## 3. Antes de iniciar qualquer alteração

Identifique o ambiente (Acer/local, Codespaces, nuvem ou conector GitHub), repositório, tarefa, branch, commit e estado das alterações. Quando houver terminal Git, use:

```bash
git rev-parse --show-toplevel
git branch --show-current
git rev-parse HEAD
git status --short --branch
git fetch origin
git branch -vv
git log -1 --oneline
```

Em um conector remoto, consulte os refs e commits disponíveis; o estado local permanece desconhecido até verificação real. Não publique URLs remotas contendo tokens.

- Leia o código e o histórico relevantes; confira a issue/PR e se já existe implementação ou branch para a tarefa.
- Retome a branch de tarefa correta quando identificada e autorizada. Para uma tarefa realmente nova, use tarefa/nome-curto a partir da base apropriada, conforme CONTRIBUTING.md.
- Não crie outro protótipo, clone, branch ou versão apenas por não encontrar o trabalho local. Investigue primeiro; não troque de branch com alterações locais sem avaliar o risco.
- Não use reset --hard, clean, force-push, exclusão de branches, sobrescrita de arquivos locais ou descarte de mudanças alheias sem autorização explícita. Não faça stash automático.
- Se houver divergência, alterações concorrentes nos mesmos arquivos ou base incerta, preserve o trabalho e informe o bloqueio. Só sincronize por fast-forward quando aplicável e seguro; merges/rebases conflitantes exigem revisão.

## 4. Separação obrigatória de desenvolvimento, testes e produção

- `tarefa/*`: branches de implementação, partindo de uma base identificada e adequada à tarefa.
- `testes/*`: área de experimentação, integração, prévias e homologação. Para o catálogo, verificar primeiro a branch existente `testes/frontend` e sua correspondência com a versão local aprovada para testes; não criar uma nova branch ou prévia concorrente sem necessidade.
- `main`: referência estável destinada a produção. Não desenvolver funcionalidades, experimentar layouts ou executar testes destrutivos diretamente nela. A existência da branch não comprova que haja implantação em produção.
- Antes de trabalhar, identificar explicitamente tanto a branch/SHA quanto o ambiente de execução e sua finalidade (desenvolvimento, testes/homologação ou produção). Uma branch Git, um workspace, uma prévia e um ambiente implantado são coisas distintas.
- Manter uma área de teste isolada, identificada e acessível para revisão conjunta quando possível. Associar cada prévia ao repositório, branch e commit testado; reutilizar a área de teste correta e evitar prévias concorrentes sem justificativa. Não apontar a prévia de testes para serviços, dados, credenciais ou destinos de envio de produção.
- Validar alterações funcionais primeiro em desenvolvimento e depois na área de testes/homologação, com dados sintéticos ou isolados. Registrar a evidência e o SHA aprovado. Se houver mudanças após aprovação, revalidar o que foi afetado.
- Promover apenas as alterações homologadas e aprovadas pelo responsável por meio de PR para main, conferindo diff, CI e conflitos. Não promover indiscriminadamente todos os experimentos de uma branch de testes. Merge em main e deploy em produção são ações distintas; não realizar nenhum deles sem autorização.
- Mudanças exclusivamente documentais podem seguir revisão em branch de tarefa e PR para main sem homologação funcional da aplicação, desde que o diff comprove que não há alteração de comportamento.
- Se a área de testes, a branch correta ou seu isolamento não estiverem confirmados, registrar o bloqueio e não usar produção como alternativa. A topologia de implantação, a proteção de branches e os ambientes separados precisam ser configurados e validados antes de serem considerados operacionais.

## 5. Execução local e nuvem

- Use GitHub Actions, inclusive um runner local autorizado, somente quando disponível, com escopo e permissões compatíveis. Confirme repositório, identidade/labels e estado do runner antes de executar.
- Uma sessão Cloud ou um conector GitHub não implica acesso ao Acer, ao cofre Obsidian ou a arquivos não versionados. Não afirme ter executado comandos locais sem logs ou evidências.
- Não exponha um runner local a código não confiável de PRs públicos. Não publique credenciais, caminhos privados, dados do salão ou logs sensíveis neste repositório.
- Não altere configurações do sistema, permissões, credenciais, serviços, workflows ou infraestrutura fora da tarefa autorizada.

## 6. Desenvolvimento e qualidade

- Faça alterações pequenas, focadas e compatíveis com a arquitetura existente. Reutilize o que já funciona; não refatore tudo sem necessidade.
- No catálogo, preserve decisões visuais aprovadas; valide desktop e mobile quando a mudança afetar a interface. Não modifique uma plataforma sem verificar efeitos na outra.
- No scraper, preserve JSON bruto e planilha comercial original; trate todos os SKUs, valide duplicidades, EAN/itemId e correspondências. Não aprove automaticamente correspondências ambíguas.
- Proteja credenciais, tokens, arquivos .env, catálogos reais, dados pessoais e rascunhos privados; não os inclua em commits. Use dados sintéticos para testes públicos.
- Não execute coleta que sobrescreva dados brutos ou integração que altere dados externos sem autorização para esse efeito.
- Explique riscos, alternativas e decisões importantes. Em atividades de estudo, ajude o responsável a entender a lógica; em tarefas delegadas, implemente dentro do escopo.

## 7. Validação e entrega

- Confira git diff e git status; execute verificações pertinentes da branch conforme README.md e CONTRIBUTING.md. Não invente comandos ou suites inexistentes.
- Para Python, quando aplicável: pip check, main.py doctor, compileall e benchmark sintético documentado. O benchmark não valida coleta HTTP nem qualidade do tratamento.
- Para frontend, identifique os comandos reais do projeto e valide a funcionalidade afetada, inclusive visual/responsividade quando pertinente.
- Diferencie planejado, implementado, testado e validado. Informe comandos, resultados, evidências e limitações; testes não executados devem ser explicitados.
- Registre apenas os arquivos necessários. Faça commit/push no escopo autorizado e abra PR para main conforme CONTRIBUTING.md. Não faça merge, publicação ou deploy sem autorização.
- Não declare a tarefa concluída quando critérios relevantes ainda não foram verificados.

## 8. Continuidade entre agentes

Ao encerrar uma tarefa ou transferir trabalho, registre na issue/PR ou documentação pertinente, sem dados privados:

- Objetivo, ambiente, finalidade (desenvolvimento/testes/produção), branch e SHA de referência; link da prévia de testes e SHA homologado, quando aplicável.
- Arquivos alterados e decisões tomadas.
- Testes realizados e resultados; itens não validados.
- Bloqueios, pendências e próximo passo concreto.

Ao retomar, consulte esse registro e confira novamente a branch, o commit e o estado local. Não repita trabalho já comprovado. Solicite intervenção apenas quando faltar acesso, houver risco de perda de trabalho ou uma decisão necessária não puder ser inferida com segurança.

Princípio central: uma tarefa, uma referência de trabalho clara, alterações rastreáveis e evidências verificáveis.
