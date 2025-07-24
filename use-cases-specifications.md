[Home](Home.md) > Casos de Uso

# Especificação dos Casos de Uso

## RF001 - Manter Fornecedores

### UC-001 - Listar Fornecedores
- **Atores:** Dono, Secretária
- **Pré-condição:** Usuário autenticado e com permissão de acesso ao menu Fornecedores.
- **Fluxo Principal:**
  1. Usuário acessa o menu Fornecedores.
  2. Sistema exibe a lista de fornecedores cadastrados, ordenados alfabeticamente.
  3. Sistema exibe colunas: Nome/Razão Social, Tipo (PF/PJ), Cidade, Ações.
  4. Usuário pode ordenar por Tipo ou Cidade.
  5. Usuário pode navegar entre páginas se houver mais de 10 fornecedores.
- **Fluxos Alternativos:**
  - Filtro/Pesquisa: Usuário utiliza o campo de pesquisa para filtrar fornecedores por Nome (PF) ou Razão Social (PJ).
- **Pós-condição:** Lista de fornecedores apresentada conforme filtros e ordenações aplicadas.
- **Cenários de Aceitação:**
  - Listagem apresenta todos os fornecedores cadastrados.
  - Colunas exibidas conforme especificação.
  - Pesquisa e ordenação funcionam corretamente.
  - Paginação disponível quando necessário.

[US-001](user-stories.md#us-001) [US-002](user-stories.md#us-002) [US-003](user-stories.md#us-003) [US-004](user-stories.md#us-004) [US-005](user-stories.md#us-005) | [Regras de Negócio](business-rules.md#rf001---manter-fornecedores) | [Matriz de Rastreabilidade](requirements-traceability.md#rf001---manter-fornecedores)

## RF002 - Manter Clientes

### UC-002 - Listar Clientes
- **Atores:** Dono, Secretária
- **Pré-condição:** Usuário autenticado e com permissão de acesso ao menu Clientes.
- **Fluxo Principal:**
  1. Usuário acessa o menu Clientes.
  2. Sistema exibe a lista de clientes cadastrados, ordenados alfabeticamente.
  3. Sistema exibe colunas: Nome/Razão Social, Tipo (PF/PJ), Cidade, Ações.
  4. Usuário pode ordenar por Tipo ou Cidade.
  5. Usuário pode navegar entre páginas se houver mais de 10 clientes.
- **Fluxos Alternativos:**
  - Filtro/Pesquisa: Usuário utiliza o campo de pesquisa para filtrar clientes por Nome (PF) ou Razão Social (PJ).
- **Pós-condição:** Lista de clientes apresentada conforme filtros e ordenações aplicadas.
- **Cenários de Aceitação:**
  - Listagem apresenta todos os clientes cadastrados.
  - Colunas exibidas conforme especificação.
  - Pesquisa e ordenação funcionam corretamente.
  - Paginação disponível quando necessário.

[US-006](user-stories.md#us-006) [US-007](user-stories.md#us-007) [US-008](user-stories.md#us-008) [US-009](user-stories.md#us-009) [US-010](user-stories.md#us-010) | [Regras de Negócio](business-rules.md#rf002---manter-clientes) | [Matriz de Rastreabilidade](requirements-traceability.md#rf002---manter-clientes) 

## RF003 - Manter Entradas

### UC-003 - Cadastrar Entrada
- **Atores:** Dono, Secretária
- **Pré-condição:** Usuário autenticado e com permissão de cadastro.
- **Fluxo Principal:**
  1. Usuário acessa o menu Entradas e clica em Cadastrar.
  2. Sistema apresenta formulário de cadastro de entrada.
  3. Usuário preenche os campos obrigatórios e salva.
- **Pós-condição:** Entrada cadastrada e disponível para listagem.

[US-011](user-stories.md#us-011) | [Regras de Negócio](business-rules.md#rf003---manter-entradas) | [Matriz de Rastreabilidade](requirements-traceability.md#rf003---manter-entradas)

### UC-004 - Listar Entradas
- **Atores:** Dono, Secretária
- **Pré-condição:** Usuário autenticado.
- **Fluxo Principal:**
  1. Usuário acessa o menu Entradas.
  2. Sistema exibe lista de entradas cadastradas, com filtros e ordenação.
- **Pós-condição:** Entradas exibidas conforme filtros.

[US-012](user-stories.md#us-012) [US-013](user-stories.md#us-013) | [Regras de Negócio](business-rules.md#rf003---manter-entradas) | [Matriz de Rastreabilidade](requirements-traceability.md#rf003---manter-entradas)

### UC-005 - Editar Entrada
- **Atores:** Dono, Secretária
- **Pré-condição:** Entrada existente.
- **Fluxo Principal:**
  1. Usuário seleciona uma entrada e clica em Editar.
  2. Sistema apresenta formulário para edição.
  3. Usuário altera os dados e salva.
- **Pós-condição:** Entrada atualizada.

[US-014](user-stories.md#us-014) | [Regras de Negócio](business-rules.md#rf003---manter-entradas) | [Matriz de Rastreabilidade](requirements-traceability.md#rf003---manter-entradas)

## RF004 - Manter Saídas

### UC-006 - Registrar Saída
- **Atores:** Dono, Secretária
- **Pré-condição:** Usuário autenticado e com permissão de registro.
- **Fluxo Principal:**
  1. Usuário acessa o menu Saídas e clica em Registrar.
  2. Sistema apresenta formulário de registro de saída.
  3. Usuário preenche os campos obrigatórios e salva.
- **Pós-condição:** Saída registrada e disponível para listagem.

[US-015](user-stories.md#us-015) | [Regras de Negócio](business-rules.md#rf004---manter-saidas) | [Matriz de Rastreabilidade](requirements-traceability.md#rf004---manter-saidas)

### UC-007 - Listar Saídas
- **Atores:** Dono, Secretária
- **Pré-condição:** Usuário autenticado.
- **Fluxo Principal:**
  1. Usuário acessa o menu Saídas.
  2. Sistema exibe lista de saídas cadastradas, com filtros e ordenação.
- **Pós-condição:** Saídas exibidas conforme filtros.

[US-016](user-stories.md#us-016) [US-017](user-stories.md#us-017) | [Regras de Negócio](business-rules.md#rf004---manter-saidas) | [Matriz de Rastreabilidade](requirements-traceability.md#rf004---manter-saidas)

### UC-008 - Editar Saída
- **Atores:** Dono, Secretária
- **Pré-condição:** Saída existente.
- **Fluxo Principal:**
  1. Usuário seleciona uma saída e clica em Editar.
  2. Sistema apresenta formulário para edição.
  3. Usuário altera os dados e salva.
- **Pós-condição:** Saída atualizada.

[US-018](user-stories.md#us-018) | [Regras de Negócio](business-rules.md#rf004---manter-saidas) | [Matriz de Rastreabilidade](requirements-traceability.md#rf004---manter-saidas)

## RF005 - Controle de Produção

### UC-009 - Visualizar Controle Produção
- **Atores:** Dono, Secretária
- **Pré-condição:** Usuário autenticado.
- **Fluxo Principal:**
  1. Usuário acessa o menu Controle de Produção.
  2. Sistema exibe cards com quantidade de leite, últimos resultados e botões de ação.
- **Pós-condição:** Informações exibidas para planejamento.

[US-019](user-stories.md#us-019) [US-020](user-stories.md#us-020) | [Regras de Negócio](business-rules.md#rf005---controle-de-producao) | [Matriz de Rastreabilidade](requirements-traceability.md#rf005---controle-de-producao)

## RF006 - Separar Matéria-prima

### UC-010 - Separar Matéria-prima
- **Atores:** Dono, Secretária
- **Pré-condição:** Usuário autenticado.
- **Fluxo Principal:**
  1. Usuário acessa a função Separar Matéria-prima.
  2. Sistema apresenta formulário para separação de leite.
  3. Usuário informa as quantidades e salva.
- **Pós-condição:** Separação registrada.

[US-021](user-stories.md#us-021) | [Regras de Negócio](business-rules.md#rf006---separar-materia-prima) | [Matriz de Rastreabilidade](requirements-traceability.md#rf006---separar-materia-prima)

## RF007 - Lançar Resultados de Produção

### UC-011 - Lançar Resultados Produção
- **Atores:** Dono, Secretária
- **Pré-condição:** Separação de matéria-prima realizada.
- **Fluxo Principal:**
  1. Usuário acessa a função Lançar Resultados de Produção.
  2. Sistema apresenta formulário para lançamento dos resultados.
  3. Usuário informa os dados e salva.
- **Pós-condição:** Resultados registrados e vinculados à separação.

[US-022](user-stories.md#us-022) | [Regras de Negócio](business-rules.md#rf007---lancar-resultados-de-producao) | [Matriz de Rastreabilidade](requirements-traceability.md#rf007---lancar-resultados-de-producao) 