[Home](Home.md) > Histórias de Usuário

# Histórias de Usuários

## RF001 - Manter Fornecedores

- **US-001:** Como dono ou secretária, quero acessar a lista de fornecedores para visualizar todos os fornecedores cadastrados, facilitando o controle de estoque e financeiro. [Veja o caso de uso](use-cases-specifications.md#uc-001---listar-fornecedores)
- **US-002:** Como dono ou secretária, quero pesquisar fornecedores por nome (PF) ou razão social (PJ) para encontrar rapidamente o fornecedor desejado. [Veja o caso de uso](use-cases-specifications.md#uc-001---listar-fornecedores)
- **US-003:** Como dono ou secretária, quero visualizar informações como tipo (PF/PJ) e cidade do fornecedor para facilitar a identificação e contato. [Veja o caso de uso](use-cases-specifications.md#uc-001---listar-fornecedores)
- **US-004:** Como dono ou secretária, quero editar ou excluir fornecedores diretamente da listagem para manter o cadastro sempre atualizado. [Veja o caso de uso](use-cases-specifications.md#uc-001---listar-fornecedores)
- **US-005:** Como dono ou secretária, quero navegar por páginas de fornecedores quando houver muitos registros para facilitar a consulta. [Veja o caso de uso](use-cases-specifications.md#uc-001---listar-fornecedores)

[Regras de Negócio](business-rules.md#rf001---manter-fornecedores) | [Matriz de Rastreabilidade](requirements-traceability.md#rf001---manter-fornecedores)

## RF002 - Manter Clientes

- **US-006:** Como dono ou secretária, quero acessar a lista de clientes para visualizar todos os clientes cadastrados, facilitando o controle de estoque e financeiro. [Veja o caso de uso](use-cases-specifications.md#uc-002---listar-clientes)
- **US-007:** Como dono ou secretária, quero pesquisar clientes por nome (PF) ou razão social (PJ) para encontrar rapidamente o cliente desejado. [Veja o caso de uso](use-cases-specifications.md#uc-002---listar-clientes)
- **US-008:** Como dono ou secretária, quero visualizar informações como tipo (PF/PJ) e cidade do cliente para facilitar a identificação e contato. [Veja o caso de uso](use-cases-specifications.md#uc-002---listar-clientes)
- **US-009:** Como dono ou secretária, quero editar ou excluir clientes diretamente da listagem para manter o cadastro sempre atualizado. [Veja o caso de uso](use-cases-specifications.md#uc-002---listar-clientes)
- **US-010:** Como dono ou secretária, quero navegar por páginas de clientes quando houver muitos registros para facilitar a consulta. [Veja o caso de uso](use-cases-specifications.md#uc-002---listar-clientes)

[Regras de Negócio](business-rules.md#rf002---manter-clientes) | [Matriz de Rastreabilidade](requirements-traceability.md#rf002---manter-clientes) 

## RF003 - Manter Entradas

- **US-011:** Como dono ou secretária, quero cadastrar entradas de leite no sistema para garantir o controle da matéria-prima destinada à produção. [Veja o caso de uso](use-cases-specifications.md#uc-003---cadastrar-entrada)
- **US-012:** Como dono ou secretária, quero listar todas as entradas de leite para acompanhar o histórico de recebimentos. [Veja o caso de uso](use-cases-specifications.md#uc-004---listar-entradas)
- **US-013:** Como dono ou secretária, quero pesquisar e filtrar entradas por fornecedor para facilitar a localização de registros. [Veja o caso de uso](use-cases-specifications.md#uc-004---listar-entradas)
- **US-014:** Como dono ou secretária, quero editar ou excluir entradas de leite para corrigir eventuais erros de cadastro. [Veja o caso de uso](use-cases-specifications.md#uc-005---editar-entrada)

[Regras de Negócio](business-rules.md#rf003---manter-entradas) | [Matriz de Rastreabilidade](requirements-traceability.md#rf003---manter-entradas)

## RF004 - Manter Saídas

- **US-015:** Como dono ou secretária, quero registrar as saídas de produtos (queijos, cremes) para manter o controle de vendas e estoque. [Veja o caso de uso](use-cases-specifications.md#uc-006---registrar-saida)
- **US-016:** Como dono ou secretária, quero listar todas as saídas de produtos para acompanhar o histórico de vendas. [Veja o caso de uso](use-cases-specifications.md#uc-007---listar-saidas)
- **US-017:** Como dono ou secretária, quero pesquisar e filtrar saídas por cliente para facilitar a localização de registros. [Veja o caso de uso](use-cases-specifications.md#uc-007---listar-saidas)
- **US-018:** Como dono ou secretária, quero editar ou excluir registros de saída para corrigir eventuais erros. [Veja o caso de uso](use-cases-specifications.md#uc-008---editar-saida)

[Regras de Negócio](business-rules.md#rf004---manter-saidas) | [Matriz de Rastreabilidade](requirements-traceability.md#rf004---manter-saidas)

## RF005 - Controle de Produção

- **US-019:** Como dono ou secretária, quero visualizar a quantidade de leite disponível e os últimos resultados de produção para planejar a produção diária. [Veja o caso de uso](use-cases-specifications.md#uc-009---visualizar-controle-producao)
- **US-020:** Como dono ou secretária, quero acessar rapidamente as funções de separar matéria-prima e lançar resultados de produção para agilizar o processo produtivo. [Veja o caso de uso](use-cases-specifications.md#uc-009---visualizar-controle-producao)

[Regras de Negócio](business-rules.md#rf005---controle-de-producao) | [Matriz de Rastreabilidade](requirements-traceability.md#rf005---controle-de-producao)

## RF006 - Separar Matéria-prima

- **US-021:** Como dono ou secretária, quero separar a quantidade de leite para produção de cada tipo de queijo, garantindo que não ultrapasse o disponível na plataforma. [Veja o caso de uso](use-cases-specifications.md#uc-010---separar-materia-prima)

[Regras de Negócio](business-rules.md#rf006---separar-materia-prima) | [Matriz de Rastreabilidade](requirements-traceability.md#rf006---separar-materia-prima)

## RF007 - Lançar Resultados de Produção

- **US-022:** Como dono ou secretária, quero lançar os resultados de produção de queijos e creme, vinculando-os às separações de matéria-prima realizadas, para manter o histórico e controle de produção. [Veja o caso de uso](use-cases-specifications.md#uc-011---lancar-resultados-producao)

[Regras de Negócio](business-rules.md#rf007---lancar-resultados-de-producao) | [Matriz de Rastreabilidade](requirements-traceability.md#rf007---lancar-resultados-de-producao) 