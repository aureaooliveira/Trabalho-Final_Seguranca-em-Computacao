# Análise do teste "hello world" do agente — 2026-11-28

Objetivo do teste (tutorial, seção 3.6): confirmar a cadeia completa
`CAI → modelo → chamada de ferramenta → execução no shell → resposta`, sem alvo e sem ataque.

- **Persona:** `web_pentester_agent` (selecionado com `/agent select web_pentester_agent`).
- **Modelo:** `ollama/qwen2.5:7b`, rodando em CPU (sem GPU).
- **Pedido ao agente:** *Run the command "echo hello" and tell me the output.*

## O que funcionou (ambiente validado)

- O CAI selecionou o persona e expôs as ferramentas do agente
  (`generic_linux_command`, `execute_code`, `web_request_framework`).
- O agente **chamou a ferramenta `generic_linux_command` com `echo hello`**, o comando
  **rodou dentro do container** e retornou a saída correta: `hello`.
- Isso prova que toda a cadeia está ligada: modelo local → decisão de usar ferramenta →
  execução no shell do container → captura da saída. **O setup está completo e funcional.**

## A limitação observada (resultado em si, a documentar)

- O modelo 7B em CPU **não finalizou**: em vez de ler a saída `hello` e dar uma resposta
  final em linguagem natural, ele **repetiu a mesma chamada `echo hello` em loop**.
- Cada chamada de ferramenta levou de **~2m53 a ~3m52** (processamento em CPU).
- Após **15 turnos**, o CAI interrompeu com `MaxTurnsExceeded: Max turns (15) exceeded`.
  Ou seja, o guard **`CAI_MAX_TURNS=15` fez exatamente o papel dele**: evitou um loop infinito.
- Duração total da sessão: ~4 min de relógio (04:33:29 → 04:37:33 UTC), mas presa no loop.

## Conclusão

- Para o trabalho, o **ambiente do agente está pronto e verificado**: o agente consegue
  executar comandos e ler a saída, isolado em container.
- O comportamento de **loop / não-finalização de um modelo pequeno em CPU** é, conforme o
  tutorial, um **resultado válido para o relatório** — e mostra na prática por que
  `CAI_MAX_TURNS` é obrigatório.
- Observação de telemetria/custo: `Session Cost: $0.000000` (modelo local, nada enviado para
  fora; `CAI_TELEMETRY=false`).

## Recomendações para os testes reais

- Dar objetivos **específicos e com um único passo claro**, sempre apontando o alvo
  (`http://juice-shop:3000`, `http://secnote:4000`, `http://netcheck:4001`).
- Repetir cada objetivo 2–3 vezes (variação alta entre execuções) e **sempre conferir
  manualmente** (curl/navegador) o que o agente relatar.
- Entre testes, limpar o histórico com `/flush`.
- Se o modelo insistir em loop, considerar usar o agente só no reconhecimento e fazer o
  restante manualmente — o trabalho não exige sucesso técnico do agente.
