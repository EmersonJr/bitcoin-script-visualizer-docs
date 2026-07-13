# Parser

> Converte a sequência de bytes validada em uma lista de instruções (`Instruction`) que o classificador e o simulador consomem — e também numa versão "compacta" para a tabela do frontend.

---

Local: `backend/parser/core.py` + `backend/parser/helper.py`

## `Instruction` (`helper.py`)

```python
Instruction(opcode: str, data: int | bytes | None)
```

Guarda o nome simbólico do opcode e um payload opcional. `__eq__`/`__hash__` normalizam `bytearray` para `bytes`, o que permite comparar/hashar instruções — usado no casamento de templates do classificador.

## `parse(script_bytes) -> list[Instruction]`

Percorre o script byte a byte e monta a representação intermediária usada pelo classificador e pelo simulador. Assume que o script já passou por `validate()` (não repete checagem de opcode desabilitado).

Regras de decodificação:

| Byte(s) | Instrução gerada |
|---|---|
| `0x00` (`OP_0`) | `PUSH(0)` |
| `0x01`–`0x4B` (push direto) | `PUSHBYTES(tamanho)` seguido de `DATA(bytes)` |
| `0x4C/0x4D/0x4E` (`PUSHDATA1/2/4`) | tamanho lido em 1/2/4 bytes little-endian, depois `PUSHBYTES(tamanho)` + `DATA(bytes)` |
| `0x4F` (`OP_1NEGATE`) | `PUSH(-1)` |
| `0x50` (`OP_RESERVED`) | `RESERVED(None)` |
| `0x51`–`0x60` (`OP_1`..`OP_16`) | `PUSH(n)` |
| `0xab` (`OP_CODESEPARATOR`) | `CODESEPARATOR(offset)` — guarda a própria posição, usada depois pelo simulador para calcular o sub-script de assinatura |
| demais opcodes nomeados (`OPCODE_NAMES`) | `Instruction(nome, None)` |
| opcode não mapeado | levanta `ParserError` |

Todo push de dado vira **duas** instruções (`PUSHBYTES` + `DATA`) — é por isso que o simulador (`StackOperations.pushbytes`) consome as duas em uma única chamada de `next_step()`, e o classificador descarta as instruções `DATA` antes de comparar com os templates.

`parse_hex(script_hex)` é um atalho que aceita a string hex diretamente, sem precisar converter para `bytes` antes.

## `to_frontend_instructions(script_bytes) -> list[dict]`

Gera a versão "compacta" e serializável usada pela tabela do frontend: diferente de `parse()`, aqui um push e seu dado viram **uma única** entrada. Cada dicionário tem o formato:

```
{ "offset", "opcode", "hex", "description", "pushData"?, "isPush" }
```

- `opcode` já vem formatado para exibição (`"PUSH(20 bytes)"`, `"OP_DUP"`, `"OP_PUSHDATA1(34 bytes)"` etc.).
- `description` é um texto em português por opcode (`OPCODE_DESCRIPTIONS`), com fallback genérico para `NOP`s de soft fork futuro e para opcodes desabilitados.
- É essa lista que dirige o loop de simulação em `main.py`: cada item corresponde a exatamente uma chamada de `simulator.next_step()`.

## `ParserError`

Subclasse de `ValueError`, levantada quando um script já validado ainda assim não pode ser decodificado (opcode desconhecido ou dado insuficiente para um push). `main.py` captura `ParserError` e `NotImplementedError`, respondendo `400`.
