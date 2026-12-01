# Protótipo de baixa fidelidade

![Protótipo](prototipo.svg)

Wireframes das quatro telas principais do app. Todas consomem a API do projeto (`server/`), que por sua vez lê e grava no MySQL.

| Tela | O que faz | Chamadas à API |
|---|---|---|
| 1. Login | Informa o servidor, e-mail e senha | `POST /api/auth/login`, `GET /api/auth/me` |
| 2. Painel | Indicadores do dia, alertas e distribuição do estoque | `GET /api/dashboard` |
| 3. Verificar Estoque | Conferência física: digita o que foi contado e o sistema mostra a divergência | `GET /api/inventory`, `GET /api/categories`, `POST /api/inventory` |
| 4. Venda (Caixa) | Monta o carrinho, escolhe a forma de pagamento e finaliza | `GET /api/products`, `GET /api/settings`, `POST /api/sales` |

Fluxo: Login → Painel → Verificar Estoque / Venda. As demais telas (Requisições, Cadastro de Produtos, Entradas e Saídas, Histórico, Relatórios, Funcionários e Configuração) seguem o mesmo padrão de lista + formulário.
