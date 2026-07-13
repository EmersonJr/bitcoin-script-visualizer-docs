# Simulador

> Executa o script instrução por instrução sobre uma máquina de pilha — a mesma lógica usada para validar um Bitcoin Script de verdade.

---

Local: `backend/simulator/core.py` e `backend/simulator/operations/*`

## A classe `Simulator`

Mantém o estado da execução:

- `stack` / `altstack` — pilha principal e pilha auxiliar (`OP_TOALTSTACK`/`OP_FROMALTSTACK`).
- `pc` — ponteiro para a instrução atual em `program` (lista de `Instruction` vinda do parser).
- `points` — dicionário que mapeia `pc atual -> próximo pc`. Normalmente é `pc + 1`, mas `OP_IF`/`OP_NOTIF` recalculam esses saltos dinamicamente para pular blocos `ELSE`/`ENDIF`, permitindo fluxo não linear sem um bytecode pré-compilado.
- `funcs` — tabela que liga o nome do opcode (`"ADD"`, `"HASH160"`, `"CHECKSIG"` etc.) à função que o implementa.
- `mark_pos` — posição do último `OP_CODESEPARATOR`, usada para calcular o sub-script relevante em verificações de assinatura.

`next_step()` executa uma instrução, avança `pc` e, ao chegar ao fim do programa, valida a condição final do Bitcoin Script: a pilha deve conter exatamente um elemento e ele deve ser "verdadeiro" (`decode_scriptnum` diferente de zero).

## Operações, por módulo

- **`stack.py`** — manipulação de pilha: `DUP`, `DROP`, `SWAP`, `ROT`, `PICK`, `ROLL`, `TUCK`, `2DUP`/`3DUP`/`2OVER`/`2ROT`/`2SWAP`, `EQUAL(VERIFY)`, além de `PUSH`/`PUSHBYTES` (que lê literais e dados do próprio programa).
- **`arithmetic.py`** — operações numéricas (`ADD`, `SUB`, comparações, `MIN`/`MAX`, `WITHIN`, `NEGATE` etc.), sempre convertendo de/para o formato numérico do script via `simulator/helper.py`.
- **`hash.py`** — `RIPEMD160`, `SHA1`, `SHA256`, `HASH160` (RIPEMD160∘SHA256) e `HASH256` (SHA256∘SHA256), usando `hashlib`.
- **`verfication.py`** — `CHECKSIG(VERIFY)`, `CHECKMULTISIG(VERIFY)`, `CHECKSIGADD`, `CHECKLOCKTIMEVERIFY`, `CHECKSEQUENCEVERIFY` e `CODESEPARATOR`. A verificação criptográfica de fato só ocorre se uma transação real (`tx`, `txin_index`, `raw_script`) for passada ao `Simulator`; sem esse contexto (como no modo web atual), essas operações checam apenas o formato da assinatura/chave e retornam sucesso estrutural.
- **`flow_control.py`** — `IF`/`NOTIF`/`ELSE`/`ENDIF` (calculando os saltos em `points`), `VERIFY`, `RETURN` (sempre falha, como `OP_RETURN` real), `NOP` e `RESERVED` (sempre falha).

## Números no script (`simulator/helper.py`)

`encode_scriptnum`/`decode_scriptnum` implementam a codificação little-endian de tamanho mínimo do Bitcoin Script, com o bit mais significativo do último byte reservado para o sinal — é assim que a pilha representa inteiros como sequências de bytes.
