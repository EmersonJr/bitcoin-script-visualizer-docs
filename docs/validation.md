# Validação

> Primeira etapa do pipeline: garante que o hex recebido é um Bitcoin Script bem-formado antes de ser interpretado.

---

Local: `backend/validator/validator.py`

## O que `validate()` verifica

1. **Formato hexadecimal** — normaliza (trim/lowercase), rejeita string vazia, exige número par de caracteres e que todo caractere seja um dígito hexadecimal válido.
2. **Opcodes desabilitados** — bloqueia opcodes historicamente desativados no Bitcoin por risco de segurança: `OP_CAT`, `OP_SUBSTR`, `OP_LEFT`, `OP_RIGHT`, `OP_INVERT`, `OP_AND`, `OP_OR`, `OP_XOR`, `OP_2MUL`, `OP_2DIV`, `OP_MUL`, `OP_DIV`, `OP_MOD`, `OP_LSHIFT`, `OP_RSHIFT`.
3. **Integridade dos pushes de dados** — para push direto (`0x01`–`0x4B`) e para `OP_PUSHDATA1/2/4`, confirma que o script tem bytes suficientes declarados antes de avançar o cursor.
4. **Balanceamento condicional** — percorre o script controlando `OP_IF`/`OP_NOTIF` (empilha), `OP_ELSE` (marca o bloco do topo da pilha, rejeitando um segundo `OP_ELSE` no mesmo bloco) e `OP_ENDIF` (desempilha). No final, a pilha de controle precisa estar vazia.

## Retorno e erros

Se tudo passar, `validate()` devolve o script convertido em `bytes`. Qualquer inconsistência levanta um `ValueError` com mensagem em português explicando o problema — `main.py` captura essa exceção e responde `400` com `{"error": <mensagem>}`.
