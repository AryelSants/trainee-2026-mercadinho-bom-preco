# Projeto de digitalização de alguns sistemas do Mercadinho Bom Preço

Atualmente, o cliente utiliza um caderno e uma planilha desatualizada e um caixa onde o funcionário utiliza uma calculadora e não registra nada digitalmente, que traz limitações como ele só descobrir que um produto acabou quando o cliente faz o pedido e no fim do mês não ser possível saber ao certo o quanto se vendeu, causando suspeitas de desvio de dinheiro.
Com isso, identifica-se a necessidade de uma solução que permita um controle de estoque semi-automático, um sistema de caixa digital, que manterá as vendas registradas e um login para cada funcionário, para que dependendo de sua função ele possua permissões diferentes dentro do sistema, promovendo eficiência no gerenciamento de estoque e caixa, além de dificultar o desvio de dinheiro por parte do funcionário.

# Escopo
- Módulo de Identidade
- Módulo de Caixa
- Módulo de Auditoria
- Módulo de Estoque
- Fora do Escopo:
- Sistema de Fidelidade
- Gerar Relatórios mensais
- Comunicação entre usuários
- Notificação na alteração de preço por um fornecedor

# Stack
- **Frontend:** React com Vite. Componentes reutilizáveis atendem às telas de cadastro, consulta e caixa, ao menu por papel e ao sininho de alertas.
- **Backend:** C# com .NET, FastEndpoints e Entity Framework Core. Os serviços concentram autenticação, permissões, validações e transações usadas pelo caixa e pelas demais áreas. Rotinas de anonimização e backup rodam como tarefas agendadas.
- **Banco de dados:** PostgreSQL. As transações ligam venda, pagamento e baixa de estoque. O histórico de vendas, lotes e fluxos é preservado.
- **Infraestrutura:** VPS contratada pelo cliente, com HTTPS/TLS e backup diário automatizado (últimas 7 cópias). A equipe verifica a recuperação dos dados antes da entrada em operação.
- **Integração de pagamentos:** TEF para PIX e cartão. O fornecedor, os acessos e o ambiente de homologação devem ser confirmados com o cliente.
