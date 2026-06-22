# PRD — Finance Controller

## 1. Problema
Pessoas que controlam finanças pessoais precisam registrar receitas, despesas, despesas fixas, dívidas e metas em um só lugar. Sem uma visão clara, o usuário perde controle do mês, esquece vencimentos, não acompanha parcelas e toma decisões financeiras no escuro.

## 2. Usuários
- Pessoas que querem controlar renda e gastos mensais.
- Estudantes, trabalhadores CLT, autônomos e freelancers.
- Usuários sem conhecimento financeiro avançado.
- Usuários que precisam de uma interface simples, visual e direta.

## 3. Objetivo do MVP
Criar uma plataforma web responsiva para o usuário cadastrar, acompanhar e analisar sua vida financeira pessoal com foco em saldo mensal, despesas, dívidas, parcelas, metas e relatórios simples.

## 4. Escopo do MVP

### 4.1 Autenticação
- Criar conta.
- Fazer login.
- Fazer logout.
- Recuperar senha.
- Cada usuário só pode acessar os próprios dados.

### 4.2 Dashboard
- Exibir saldo atual.
- Exibir total de receitas do mês.
- Exibir total de despesas do mês.
- Exibir total de dívidas ativas.
- Exibir contas pendentes e pagas.
- Exibir próximos vencimentos.

### 4.3 Receitas
- Cadastrar receita com nome, valor, data, categoria e observação opcional.
- Editar receita.
- Excluir receita.
- Listar receitas por período.

### 4.4 Despesas
- Cadastrar despesa com nome, valor, vencimento, categoria e status.
- Status permitidos: `pendente` e `paga`.
- Editar despesa.
- Excluir despesa.
- Filtrar despesas por mês, categoria e status.

### 4.5 Despesas Fixas
- Cadastrar despesas recorrentes mensais, como aluguel, financiamento, energia, água, internet, condomínio e telefone.
- Cada despesa fixa deve gerar acompanhamento mensal.
- O usuário deve conseguir marcar uma despesa fixa como paga no mês atual.

### 4.6 Dívidas e Parcelas
- Cadastrar dívida com credor, valor total, valor pago, valor restante, quantidade de parcelas, parcelas pagas, vencimento e status.
- O sistema deve calcular automaticamente o valor restante.
- O usuário deve conseguir marcar uma parcela como paga.
- O usuário deve conseguir registrar pagamento parcial.
- Status permitidos: `ativa`, `quitada` e `atrasada`.

### 4.7 Categorias
- Usar categorias padrão para receitas e despesas.
- Permitir criar, editar e excluir categorias personalizadas.
- Não permitir excluir categoria em uso sem antes transferir os registros.

### 4.8 Metas Financeiras
- Criar meta com nome, valor alvo, valor atual e prazo.
- Atualizar valor acumulado.
- Exibir percentual de progresso.
- Status permitidos: `em andamento`, `concluída` e `atrasada`.

### 4.9 Relatórios e Gráficos
- Mostrar receitas x despesas por período.
- Mostrar gastos por categoria.
- Mostrar evolução do saldo mensal.
- Permitir filtros por mês, categoria e status.

### 4.10 Importação de Planilhas
- Permitir anexar arquivo `.csv` ou `.xlsx`.
- Exibir prévia antes de salvar.
- Permitir mapear colunas obrigatórias: nome, valor, data/vencimento, tipo, categoria e status.
- Não salvar dados inválidos sem mostrar erro claro.

## 5. Fora do Escopo do MVP
- Integração automática com bancos.
- Pagamentos, PIX, boletos ou transferências dentro do sistema.
- Investimentos, ações, fundos ou criptomoedas.
- Empréstimos solicitados pelo sistema.
- Consultoria financeira personalizada.
- Contas compartilhadas entre múltiplos usuários.
- Aplicativo nativo Android ou iOS.
- IA com recomendações automáticas.

## 6. Regras Gerais
- Valores financeiros devem aceitar apenas números positivos.
- Datas devem ser obrigatórias em receitas, despesas e dívidas.
- Todo cadastro deve ter mensagem de sucesso ou erro.
- Toda ação destrutiva deve pedir confirmação.
- O sistema não pode alterar dados sem ação explícita do usuário.
- O layout deve funcionar em desktop e mobile.
