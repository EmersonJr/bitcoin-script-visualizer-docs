# Arquitetura

> Visão geral de como o frontend e as camadas do backend do Bitcoin Script Visual Debugger se encaixam.

---

## Visão geral

```
Frontend (React/Vite)
   │  POST /api/parse  { hex }
   ▼
Backend
   │
   ▼
Validação   (backend/validator/validator.py)
   │
   ▼
Parser      (backend/parser/core.py + helper.py)
   │
   ├──▶ Classificador (backend/classifier/core.py)
   └──▶ Simulador      (backend/simulator/core.py + operations/*)
```

Cada etapa tem sua própria página de documentação: [Validação](validation.md), [Parser](parser.md), [Classificação](classification.md), [Simulação](simulation.md) e [Frontend](frontend.md).

## Backend: endpoints

- `GET /health` — checagem simples, retorna `{"ok": true}`.
- `POST /api/validate` — recebe `{"hex": "..."}`, roda só a validação e devolve `{"valid", "rawHex", "byteLength"}`.
- `POST /api/parse` — roda o pipeline completo: valida, decodifica as instruções para o frontend (`to_frontend_instructions`), classifica o tipo de script e simula a execução passo a passo. Devolve `{"valid", "rawHex", "script", "steps", "classification", "error"?}`.
- `OPTIONS *` — resposta `204` para preflight de CORS.

Todas as respostas saem com `Access-Control-Allow-Origin: *`, já que o frontend roda em outra origem durante o desenvolvimento (Vite dev server).

## Frontend: como consome a API

`App.tsx` concentra o estado (hex digitado, instruções, passos de simulação, erro/sucesso) e chama `fetchDecodedScript` (`frontend/src/data/api.ts`), que faz o `POST /api/parse` contra `VITE_BACKEND_URL`. O resultado é distribuído como props para `InputPanel` (entrada), `DecoderTable` (lista de instruções) e `ScriptSimulator` (playback passo a passo, com seus próprios subcomponentes de pilha e controles). Não há validação client-side "de verdade" — o hex é sempre enviado ao backend, que é a única fonte de verdade sobre o que é um script válido.

## Detalhes de implementação notáveis

- Se `python-bitcoinlib` não estiver instalado, `main.py` cria módulos stub (`bitcoin.core.key`, `bitcoin.core.script`) só para manter o simulador importável. Nesse modo, `CPubKey.verify` sempre retorna falso — ou seja, sem a dependência real, `OP_CHECKSIG`/`OP_CHECKMULTISIG` fazem apenas checagem estrutural (formato da assinatura e tamanho da chave), sem validar contra uma transação de verdade.
- `main.py` chama `parse()` duas vezes por requisição: uma para o classificador, outra para montar o `program` bruto do simulador (as instruções `DATA` são renomeadas para `NOP` antes de simular).
- Cada passo do simulador é sincronizado com uma instrução "compacta" do frontend (`to_frontend_instructions`): um push de dados consome duas entradas do programa bruto (`PUSHBYTES` + `DATA`) numa única chamada de `next_step()`.
