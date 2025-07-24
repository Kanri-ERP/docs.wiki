[Home](Home) > Casos de Uso

# Especificação dos Casos de Uso

## RF001 - Manter Fornecedores {#rf001}

### UC-001 - Listar Fornecedores {#uc-001}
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

**Regras de Negócio Relacionadas:** [RN-001](business-rules#rn-001) [RN-002](business-rules#rn-002) [RN-003](business-rules#rn-003) [RN-004](business-rules#rn-004) [RN-005](business-rules#rn-005) [RN-006](business-rules#rn-006)

**Histórias de Usuário Relacionadas:** [US-001](user-stories#us-001) [US-002](user-stories#us-002) [US-003](user-stories#us-003) [US-004](user-stories#us-004) [US-005](user-stories#us-005)

[Histórias de Usuário](user-stories#rf001) | [Regras de Negócio](business-rules#rf001) | [Matriz de Rastreabilidade](requirements-traceability#rf001)

## RF002 - Manter Clientes {#rf002}

### UC-002 - Listar Clientes {#uc-002}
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

**Regras de Negócio Relacionadas:** [RN-007](business-rules#rn-007) [RN-008](business-rules#rn-008) [RN-009](business-rules#rn-009) [RN-010](business-rules#rn-010) [RN-011](business-rules#rn-011) [RN-012](business-rules#rn-012)

**Histórias de Usuário Relacionadas:** [US-006](user-stories#us-006) [US-007](user-stories#us-007) [US-008](user-stories#us-008) [US-009](user-stories#us-009) [US-010](user-stories#us-010)

[Histórias de Usuário](user-stories#rf002) | [Regras de Negócio](business-rules#rf002) | [Matriz de Rastreabilidade](requirements-traceability#rf002)

## RF003 - Manter Entradas {#rf003}

### UC-003 - Cadastrar Entrada {#uc-003}
- **Atores:** Dono, Secretária
- **Pré-condição:** Usuário autenticado e com permissão de cadastro.
- **Fluxo Principal:**
  1. Usuário acessa o menu Entradas e clica em Cadastrar.
  2. Sistema apresenta formulário de cadastro de entrada.
  3. Usuário preenche os campos obrigatórios e salva.
- **Pós-condição:** Entrada cadastrada e disponível para listagem.

**Regras de Negócio Relacionadas:** [RN-013](business-rules#rn-013)

**Histórias de Usuário Relacionadas:** [US-011](user-stories#us-011)

[Histórias de Usuário](user-stories#rf003) | [Regras de Negócio](business-rules#rf003) | [Matriz de Rastreabilidade](requirements-traceability#rf003)

### UC-004 - Listar Entradas {#uc-004}
- **Atores:** Dono, Secretária
- **Pré-condição:** Usuário autenticado.
- **Fluxo Principal:**
  1. Usuário acessa o menu Entradas.
  2. Sistema exibe lista de entradas cadastradas, com filtros e ordenação.
- **Pós-condição:** Entradas exibidas conforme filtros.

**Regras de Negócio Relacionadas:** [RN-013](business-rules#rn-013)

**Histórias de Usuário Relacionadas:** [US-012](user-stories#us-012) [US-013](user-stories#us-013)

[Histórias de Usuário](user-stories#rf003) | [Regras de Negócio](business-rules#rf003) | [Matriz de Rastreabilidade](requirements-traceability#rf003)

### UC-005 - Editar Entrada {#uc-005}
- **Atores:** Dono, Secretária
- **Pré-condição:** Entrada existente.
- **Fluxo Principal:**
  1. Usuário seleciona uma entrada e clica em Editar.
  2. Sistema apresenta formulário para edição.
  3. Usuário altera os dados e salva.
- **Pós-condição:** Entrada atualizada.

**Regras de Negócio Relacionadas:** [RN-014](business-rules#rn-014)

**Histórias de Usuário Relacionadas:** [US-014](user-stories#us-014)

[Histórias de Usuário](user-stories#rf003) | [Regras de Negócio](business-rules#rf003) | [Matriz de Rastreabilidade](requirements-traceability#rf003)

## RF004 - Manter Saídas {#rf004}

### UC-006 - Registrar Saída {#uc-006}
- **Atores:** Dono, Secretária
- **Pré-condição:** Usuário autenticado e com permissão de registro.
- **Fluxo Principal:**
  1. Usuário acessa o menu Saídas e clica em Registrar.
  2. Sistema apresenta formulário de registro de saída.
  3. Usuário preenche os campos obrigatórios e salva.
- **Pós-condição:** Saída registrada e disponível para listagem.

**Regras de Negócio Relacionadas:** [RN-015](business-rules#rn-015)

**Histórias de Usuário Relacionadas:** [US-015](user-stories#us-015)

[Histórias de Usuário](user-stories#rf004) | [Regras de Negócio](business-rules#rf004) | [Matriz de Rastreabilidade](requirements-traceability#rf004)

### UC-007 - Listar Saídas {#uc-007}
- **Atores:** Dono, Secretária
- **Pré-condição:** Usuário autenticado.
- **Fluxo Principal:**
  1. Usuário acessa o menu Saídas.
  2. Sistema exibe lista de saídas cadastradas, com filtros e ordenação.
- **Pós-condição:** Saídas exibidas conforme filtros.

**Regras de Negócio Relacionadas:** [RN-015](business-rules#rn-015)

**Histórias de Usuário Relacionadas:** [US-016](user-stories#us-016) [US-017](user-stories#us-017)

[Histórias de Usuário](user-stories#rf004) | [Regras de Negócio](business-rules#rf004) | [Matriz de Rastreabilidade](requirements-traceability#rf004)

### UC-008 - Editar Saída {#uc-008}
- **Atores:** Dono, Secretária
- **Pré-condição:** Saída existente.
- **Fluxo Principal:**
  1. Usuário seleciona uma saída e clica em Editar.
  2. Sistema apresenta formulário para edição.
  3. Usuário altera os dados e salva.
- **Pós-condição:** Saída atualizada.

**Regras de Negócio Relacionadas:** [RN-015](business-rules#rn-015)

**Histórias de Usuário Relacionadas:** [US-018](user-stories#us-018)

[Histórias de Usuário](user-stories#rf004) | [Regras de Negócio](business-rules#rf004) | [Matriz de Rastreabilidade](requirements-traceability#rf004)

## RF005 - Controle de Produção {#rf005}

### UC-009 - Visualizar Controle Produção {#uc-009}
- **Atores:** Dono, Secretária
- **Pré-condição:** Usuário autenticado.
- **Fluxo Principal:**
  1. Usuário acessa o menu Controle de Produção.
  2. Sistema exibe cards com quantidade de leite, últimos resultados e botões de ação.
- **Pós-condição:** Informações exibidas para planejamento.

**Regras de Negócio Relacionadas:** [RN-016](business-rules#rn-016)

**Histórias de Usuário Relacionadas:** [US-019](user-stories#us-019) [US-020](user-stories#us-020)

[Histórias de Usuário](user-stories#rf005) | [Regras de Negócio](business-rules#rf005) | [Matriz de Rastreabilidade](requirements-traceability#rf005)

## RF006 - Separar Matéria-prima {#rf006}

### UC-010 - Separar Matéria-prima {#uc-010}
- **Atores:** Dono, Secretária
- **Pré-condição:** Usuário autenticado.
- **Fluxo Principal:**
  1. Usuário acessa a função Separar Matéria-prima.
  2. Sistema apresenta formulário para separação de leite.
  3. Usuário informa as quantidades e salva.
- **Pós-condição:** Separação registrada.

**Regras de Negócio Relacionadas:** [RN-017](business-rules#rn-017)

**Histórias de Usuário Relacionadas:** [US-021](user-stories#us-021)

[Histórias de Usuário](user-stories#rf006) | [Regras de Negócio](business-rules#rf006) | [Matriz de Rastreabilidade](requirements-traceability#rf006)

## RF007 - Lançar Resultados de Produção {#rf007}

### UC-011 - Lancar Resultados Producao {#uc-011}
- **Atores:** Dono, Secretária
- **Pré-condição:** Separação de matéria-prima realizada.
- **Fluxo Principal:**
  1. Usuário acessa a função Lançar Resultados de Produção.
  2. Sistema apresenta formulário para lançamento dos resultados.
  3. Usuário informa os dados e salva.
- **Pós-condição:** Resultados registrados e vinculados à separação.

**Regras de Negócio Relacionadas:** [RN-018](business-rules#rn-018) [RN-019](business-rules#rn-019)

**Histórias de Usuário Relacionadas:** [US-022](user-stories#us-022)

[Histórias de Usuário](user-stories#rf007) | [Regras de Negócio](business-rules#rf007) | [Matriz de Rastreabilidade](requirements-traceability#rf007) 