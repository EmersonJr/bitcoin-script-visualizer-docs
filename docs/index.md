# Bitcoin Script Visual Debugger

> Uma ferramenta para validar, classificar, decodificar e simular a execução de Bitcoin Scripts.

---

# Introdução

O Bitcoin utiliza uma linguagem de scripts chamada **Bitcoin Script** para definir as condições necessárias para que uma saída (UTXO) possa ser gasta.

Apesar de sua importância, compreender o funcionamento dessa linguagem não é uma tarefa simples. Os scripts são representados em hexadecimal e executados em uma máquina baseada em pilha, tornando sua leitura pouco intuitiva para estudantes e desenvolvedores iniciantes.

O **Bitcoin Script Visual Debugger** foi desenvolvido com o objetivo de facilitar esse processo, permitindo acompanhar todas as etapas do processamento de um script de maneira visual.

---

# O problema

Atualmente existem ferramentas que permitem visualizar scripts Bitcoin ou executá-los internamente. Entretanto, poucas mostram de forma clara:

- como o script é interpretado;
- qual o tipo do script;
- quais opcodes estão sendo executados;
- como a pilha muda durante a execução;
- onde ocorre um erro de execução.


Isso dificulta tanto o aprendizado quanto a depuração de scripts.


---

# Nossa solução

A aplicação recebe um Bitcoin Script em hexadecimal e o processa em quatro etapas:

1. Validação
2. Parser
3. Classificação
4. Simulação

Cada etapa possui uma responsabilidade específica, facilitando tanto o desenvolvimento quanto a manutenção do projeto.

# Documentação

A documentação está organizada nas seguintes seções:

- [Arquitetura](architecture.md) — visão geral da arquitetura do sistema.
- [Validação](validation.md) — como o script é validado.
- [Parser](parser.md) — conversão do script hexadecimal em instruções.
- [Classificação](classification.md) — identificação do tipo de script.
- [Simulação](simulation.md) — execução passo a passo da máquina de pilha.
- [Interface Web](frontend.md) — funcionamento da interface gráfica.

## Links para apresentação e github

- [Apresentação](https://youtu.be/kYDPRp-u64c)
- [GitHub](https://github.com/Prof-Edil/projeto-final-grupo2)