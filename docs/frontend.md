# Frontend

> Interface React (Vite + Tailwind) que consome a API do backend para decodificar e simular Bitcoin Scripts.

---

Local: `frontend/src/`

## Fluxo de dados

`App.tsx` é o único dono do estado: hex digitado, instruções decodificadas, passos da simulação, flags de loading/erro/sucesso. Ele chama `fetchDecodedScript` (`data/api.ts`) e distribui o resultado como props para os componentes de exibição — não há Redux/Context, só prop drilling.

```
InputPanel → onDecode() → App.handleDecode() → POST /api/parse
                                  │
                                  ▼
                    DecoderTable + ScriptSimulator
```

## `data/api.ts`

Camada HTTP fina sobre `fetch`, com base configurável via `VITE_BACKEND_URL`:

- `fetchDecodedScript(hex)` — `POST /api/parse`; devolve o payload decodificado ou `{ error }` (tanto em erro de rede quanto em resposta HTTP não-OK).
- `validateScriptHex(hex)` — `POST /api/validate`, mesmo padrão de erro. Não é usada em nenhum componente incluído aqui — `App.tsx` chama só `fetchDecodedScript`.

## Componentes

- **`InputPanel`** — textarea para o hex bruto, contador de caracteres, botão "Decode Script" (com estado de loading) e mensagens de erro/sucesso via `ErrorAlert`.
- **`DecoderTable`** — tabela com todas as instruções decodificadas (offset, opcode, hex, descrição). `badgeVariantFor()` colore o badge do opcode por categoria (push / cripto — hash e checksig / fluxo — IF-ELSE-ENDIF-VERIFY-RETURN / desconhecido / padrão) via regex no nome do opcode.
- **`ScriptSimulator`** — orquestra a reprodução passo a passo: mantém `currentStep` e `isRunning` (autoplay a cada 1s via `setInterval`), reseta ao trocar de script, e renderiza `InstructionList` + `StackView` + `StackDiff` + `SimulationControls` para o passo atual.
- **`SimulationControls`** — botões de passo anterior/próximo, play/pausa (autoplay) e reiniciar, mais uma `ProgressBar` do progresso na simulação.
- **`StackView`** — mostra a pilha de execução completa do passo atual (topo primeiro), com animações via `framer-motion` e destaque para o item do topo e para itens que acabaram de entrar (`changedIds`).
- **`StackDiff`** — mostra lado a lado a pilha "antes" e "depois" da instrução atual (mini-pilhas), além da nota de erro do passo, se houver.

## Peças referenciadas mas não incluídas nestes arquivos

`InstructionList`, `ErrorAlert`, `ProgressBar`, os primitivos de UI (`Card`, `Badge`, `Button`) e os tipos em `types/script.ts` (`Instruction`, `SimulationStep`, `StackItem`, `DecodedScript`) são importados pelos componentes acima, mas seus arquivos não foram enviados — por isso não entram nesta documentação.
