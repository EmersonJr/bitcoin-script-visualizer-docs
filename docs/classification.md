# Classificador

> Identifica o "tipo" de um script (P2PKH, P2SH, P2WPKH, P2TR, multisig, OP_RETURN etc.) comparando-o com padrões conhecidos.

---

Local: `backend/classifier/core.py`

## Templates

`TEMPLATES` é um dicionário `tuple[Instruction, ...] -> nome_do_tipo` com os padrões clássicos de `scriptPubKey`:

| Tipo | Padrão |
|---|---|
| P2PK (comprimida / não comprimida) | `PUSHBYTES(33 \| 65)` `CHECKSIG` |
| P2PKH | `DUP HASH160 PUSHBYTES(20) EQUALVERIFY CHECKSIG` |
| P2SH | `HASH160 PUSHBYTES(20) EQUAL` |
| P2WPKH | `PUSH(0) PUSHBYTES(20)` |
| P2WSH | `PUSH(0) PUSHBYTES(32)` |
| P2TR | `PUSH(1) PUSHBYTES(32)` |
| OP_RETURN | `RETURN` |

Antes de comparar, `classifier()` remove as instruções `DATA` (o payload cru dos pushes), já que os templates descrevem apenas a "forma" do script.

## Multisig

Como multisig não tem tamanho fixo, é detectado por `is_multisig()` em vez de um template: verifica o formato `PUSH(m) <n pubkeys de 33 ou 65 bytes> PUSH(n) CHECKMULTISIG`, com `1 ≤ m ≤ n ≤ 16`.

## Lógica de `classifier(script)`

1. Remove instruções `DATA` e tenta casar com `TEMPLATES`.
2. Se não casar, remove a última instrução restante e tenta de novo — cobre o caso de `OP_RETURN` com dados anexados, onde sobra um `PUSHBYTES` de tamanho depois de descartar o `DATA`.
3. Se ainda não casar, testa `is_multisig()`.
4. Caso nada bata, retorna `"NONSTANDARD"`.

## Explicações

`EXPLANATIONS` guarda, para cada tipo, os metadados usados para enriquecer a resposta da API: nome completo, BIP, prefixo de endereço, versão de witness, algoritmo de assinatura, se é SegWit/Taproot, se é gastável e uma descrição em português.
