# Blueprint do ERP - We Do Concursos

## Visão geral
O ERP será voltado para a operação de concursos públicos da We Do Concursos, garantindo gestão de clientes, fornecedores, bancas técnicas e finanças.

## Entidades principais

- **Clientes**: órgãos públicos, instituições e empresas contratantes.
- **Fornecedores**: gráficas, consultorias, locações e outros parceiros.
- **Banca técnica**: profissionais responsáveis por elaboração e revisão de conteúdo.
- **Serviços**: catálogo de serviços prestados (ex.: elaboração de edital, logística de prova).
- **Ordens de serviço**: execução de serviços para clientes com cronogramas e custos.
- **Centros de custo**: unidades internas ou projetos para rateio financeiro.
- **Contas a pagar e receber**: lançamentos financeiros e conciliação.

## Requisitos funcionais iniciais

1. **Cadastro de clientes**
   - Dados cadastrais, contatos, documentos e status.
2. **Cadastro de fornecedores**
   - Dados cadastrais, contatos, documentos e serviços fornecidos.
3. **Cadastro de banca técnica**
   - Especialidade, disponibilidade e vínculo contratual.
4. **Cadastro de serviços**
   - Descrição, preço base e centro de custo associado.
5. **Ordens de serviço**
   - Cliente, serviços solicitados, prazos, responsáveis e custos.
6. **Contas a pagar**
   - Vinculação a fornecedores, ordens de serviço e centros de custo.
7. **Contas a receber**
   - Vinculação a clientes, ordens de serviço e centros de custo.
8. **Relatórios gerenciais**
   - Fluxo de caixa por período e por centro de custo.

## Fluxos essenciais

- **Contratação**: cliente → ordem de serviço → contas a receber.
- **Execução**: ordem de serviço → banca técnica/fornecedores → contas a pagar.
- **Controle**: centro de custo → despesas/receitas → relatórios.

## Segurança e conformidade

- Controle de acesso por perfil (administrativo, financeiro, operacional).
- Histórico de alterações para rastreabilidade.

