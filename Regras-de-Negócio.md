# Regras de Negócio

## 1. Usuários
1. O usuário deve informar um username para realizar o cadastro.
2. O username informado deve ser único no sistema.
3. Para acessar rotas protegidas, o usuário deve estar autenticado via token.

---

## 2. Plantões (Shifts)
1. Apenas usuários autenticados podem registrar plantões.
2. Cada plantão deve conter:
   - Data
   - Local
   - Valor recebido
   - Horário de início e término
3. Todo plantão registrado deve estar vinculado ao usuário que o cadastrou.
4. Um usuário só pode visualizar seus próprios plantões.

---

## 3. Metas Mensais (Goals)
1. Cada usuário pode definir uma meta mensal de ganhos.
2. Uma nova meta substitui a anterior no mesmo mês.
3. O progresso da meta é calculado sobre a soma dos plantões do mês que foram registrados.

---

## 4. Progresso Financeiro
1. A soma de ganhos deve considerar o período consultado, podendo ser: mensal, trimestral, semestral e/ou anual.
