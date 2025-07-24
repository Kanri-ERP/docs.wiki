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

- **RN-007:** O sistema deve apresentar a tela de listagem de clientes ao acessar o menu Clientes.
- **RN-008:** A tabela de clientes deve conter as colunas Nome/Razão Social, Tipo, Cidade e Ações.
- **RN-009:** Os clientes devem ser ordenados alfabeticamente (Nome para PF, Razão Social para PJ).
- **RN-010:** Deve ser possível ordenar a lista por Tipo (PF/PJ) e Cidade.
- **RN-011:** A listagem deve exibir 10 clientes por página, com paginação disponível.
- **RN-012:** Deve haver campo de pesquisa para Nome (PF) ou Razão Social (PJ), atualizando a lista conforme o usuário digita.

## RF003 - Manter Entradas

- **RN-013:** Todas as entregas devem ser cadastradas no mesmo dia em que o leite for para a produção. O leite que chegar após o início da produção de um dia só será lançado no dia seguinte.
- **RN-014:** Alterações de data ou cadastro fora da data de recebimento só podem ser feitas por administradores, mediante solicitação de um dono.

## RF004 - Manter Saídas

- **RN-015:** Alterações de data ou cadastro fora da data de recebimento só podem ser feitas por administradores, mediante solicitação de um dono.

## RF005 - Controle de Produção

- **RN-016:** O sistema deve apresentar cards com informações de leite disponível, últimos resultados e botões de ação.

## RF006 - Separar Matéria-prima

- **RN-017:** Não deve ser possível separar mais leite do que o disponível na plataforma.

## RF007 - Lançar Resultados de Produção

- **RN-018:** Só é possível lançar resultados para queijos/datas com separação de matéria-prima realizada.
- **RN-019:** Para lançar resultados de creme, é necessário que tenha havido separação de matéria-prima para mussarela ou tropical. 