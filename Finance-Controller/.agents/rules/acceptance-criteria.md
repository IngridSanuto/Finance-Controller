# Acceptance Criteria — Finance Controller

## AC01 — Autenticação
- Dado que o usuário informou e-mail e senha válidos, quando clicar em entrar, então deve acessar o dashboard.
- Dado que os dados estejam inválidos, quando tentar entrar, então deve ver uma mensagem clara de erro.
- Dado que o usuário esteja logado, quando clicar em sair, então deve voltar para a tela de login.

## AC02 — Dashboard
- Deve exibir saldo atual, receitas, despesas, dívidas ativas e próximos vencimentos.
- Os totais devem ser recalculados após cadastrar, editar, excluir ou pagar qualquer item.
- Não deve exibir dados de outro usuário.

## AC03 — Receitas
- Deve ser obrigatório informar nome, valor e data.
- O valor deve ser maior que zero.
- Após salvar, a receita deve aparecer na lista e atualizar o saldo.

## AC04 — Despesas
- Deve ser obrigatório informar nome, valor, vencimento, categoria e status.
- Status permitido: `pendente` ou `paga`.
- Ao marcar como paga, a despesa deve atualizar o dashboard.

## AC05 — Despesas Fixas
- Deve permitir cadastrar contas mensais recorrentes.
- Deve permitir marcar a conta como paga no mês atual.
- Uma despesa fixa paga não deve sumir do histórico.

## AC06 — Dívidas
- Deve calcular automaticamente: valor restante = valor total - valor pago.
- Deve permitir pagar parcela sem editar manualmente a dívida inteira.
- Quando valor restante chegar a zero, status deve mudar para `quitada`.

## AC07 — Categorias
- Deve existir lista inicial de categorias padrão.
- Deve permitir categoria personalizada.
- Não deve excluir categoria vinculada a registros existentes sem aviso.

## AC08 — Metas
- Deve calcular percentual de progresso automaticamente.
- Percentual não pode passar de 100% na visualização.
- Meta sem nome, valor alvo ou prazo não deve ser salva.

## AC09 — Relatórios
- Deve permitir filtro por período.
- Deve mostrar dados por categoria.
- Quando não houver dados, deve mostrar estado vazio claro.

## AC10 — Importação
- Deve aceitar apenas `.csv` e `.xlsx`.
- Deve mostrar prévia antes de salvar.
- Deve bloquear importação com colunas obrigatórias ausentes.
- Deve exibir quantidade de linhas válidas e inválidas.

## AC11 — UX/UI
- Apenas botões, links, cards clicáveis e inputs interativos devem usar cursor de clique.
- Toda ação deve ter feedback visual.
- Formulários devem funcionar em mobile sem cortar campos.
- Erros do console devem ser corrigidos antes de concluir a tarefa.
