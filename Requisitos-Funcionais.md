# Requisitos Funcionais

| ID | Descrição |
|----|-----------|
| RF01 | O usuário deve poder se cadastrar no sistema. |
| RF02 | O usuário deve poder fazer login e obter um token. |
| RF03 | O sistema deve validar autenticação em rotas protegidas. |
| RF04 | O usuário deve poder registrar plantões contendo data, local, valor recebido e horário de início e término do plantão |
| RF05 | O usuário deve poder visualizar sua lista de plantões. |
| RF06 | O sistema deve permitir calculo da soma de ganhos em um período específico (mensal, trimestral, semestral e anual). |
| RF07 | O usuário deve poder definir uma meta mensal de ganhos. |
| RF08 | O usuário deve poder visualizar sua meta mensal atual. |
| RF09 | O sistema deve mostrar o progresso da meta mensal. |

---

## Requisitos Não Funcionais

| ID | Descrição |
|----|-----------|
| RNF01 | O token JWT deve ser requerido para rotas privadas. |
| RNF02 | O sistema será reiniciado caso o banco de dados seja resetado |
| RNF03 | As respostas devem ser no formato JSON. |
