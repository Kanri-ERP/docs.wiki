[Home](Home.md) > Regras de Negócio

# Regras de Negócio

## RF001 - Manter Fornecedores

- **RN-001:** O sistema deve apresentar a tela de listagem de fornecedores ao acessar o menu Fornecedores.
- **RN-002:** A tabela de fornecedores deve conter as colunas Nome/Razão Social, Tipo, Cidade e Ações.
- **RN-003:** Os fornecedores devem ser ordenados alfabeticamente (Nome para PF, Razão Social para PJ).
- **RN-004:** Deve ser possível ordenar a lista por Tipo (PF/PJ) e Cidade.
- **RN-005:** A listagem deve exibir 10 fornecedores por página, com paginação disponível.
- **RN-006:** Deve haver campo de pesquisa para Nome (PF) ou Razão Social (PJ), atualizando a lista conforme o usuário digita. 

## RF002 - Manter Clientes

- **RN-001:** O sistema deve apresentar a tela de listagem de clientes ao acessar o menu Clientes.
- **RN-002:** A tabela de clientes deve conter as colunas Nome/Razão Social, Tipo, Cidade e Ações.
- **RN-003:** Os clientes devem ser ordenados alfabeticamente (Nome para PF, Razão Social para PJ).
- **RN-004:** Deve ser possível ordenar a lista por Tipo (PF/PJ) e Cidade.
- **RN-005:** A listagem deve exibir 10 clientes por página, com paginação disponível.
- **RN-006:** Deve haver campo de pesquisa para Nome (PF) ou Razão Social (PJ), atualizando a lista conforme o usuário digita.

[Histórias de Usuário](user-stories.md#rf002---manter-clientes) | [Casos de Uso](use-cases-specifications.md#rf002---manter-clientes) | [Matriz de Rastreabilidade](requirements-traceability.md#rf002---manter-clientes) 

## RF003 - Manter Entradas

- **RN-007:** Todas as entregas devem ser cadastradas no mesmo dia em que o leite for para a produção. O leite que chegar após o início da produção de um dia só será lançado no dia seguinte.
- **RN-008:** Alterações de data ou cadastro fora da data de recebimento só podem ser feitas por administradores, mediante solicitação de um dono.

[Histórias de Usuário](user-stories.md#rf003---manter-entradas) | [Casos de Uso](use-cases-specifications.md#rf003---manter-entradas) | [Matriz de Rastreabilidade](requirements-traceability.md#rf003---manter-entradas)

## RF004 - Manter Saídas

- **RN-009:** Alterações de data ou cadastro fora da data de recebimento só podem ser feitas por administradores, mediante solicitação de um dono.

[Histórias de Usuário](user-stories.md#rf004---manter-saidas) | [Casos de Uso](use-cases-specifications.md#rf004---manter-saidas) | [Matriz de Rastreabilidade](requirements-traceability.md#rf004---manter-saidas)

## RF005 - Controle de Produção

- **RN-010:** O sistema deve apresentar cards com informações de leite disponível, últimos resultados e botões de ação.

[Histórias de Usuário](user-stories.md#rf005---controle-de-producao) | [Casos de Uso](use-cases-specifications.md#rf005---controle-de-producao) | [Matriz de Rastreabilidade](requirements-traceability.md#rf005---controle-de-producao)

## RF006 - Separar Matéria-prima

- **RN-011:** Não deve ser possível separar mais leite do que o disponível na plataforma.

[Histórias de Usuário](user-stories.md#rf006---separar-materia-prima) | [Casos de Uso](use-cases-specifications.md#rf006---separar-materia-prima) | [Matriz de Rastreabilidade](requirements-traceability.md#rf006---separar-materia-prima)

## RF007 - Lançar Resultados de Produção

- **RN-012:** Só é possível lançar resultados para queijos/datas com separação de matéria-prima realizada.
- **RN-013:** Para lançar resultados de creme, é necessário que tenha havido separação de matéria-prima para mussarela ou tropical.

[Histórias de Usuário](user-stories.md#rf007---lancar-resultados-de-producao) | [Casos de Uso](use-cases-specifications.md#rf007---lancar-resultados-de-producao) | [Matriz de Rastreabilidade](requirements-traceability.md#rf007---lancar-resultados-de-producao) 