# Reconhecimento do Juice Shop com o agente local — análise — 2026-11-28

Tentativa de usar o agente de IA (CAI + qwen2.5:7b em CPU) para um reconhecimento simples
do Juice Shop. Objetivo: documentar a tentativa dessa alternativa, conforme pedido.

- **Persona:** `web_pentester_agent`
- **Alvo em escopo:** `http://juice-shop:3000` (apenas)
- **Objetivo enviado:** 2 passos — (1) pegar a versão em `/rest/admin/application-version`;
  (2) pegar os cabeçalhos de `/` e dizer quais dos 4 (CSP, X-Frame-Options,
  Strict-Transport-Security, X-Content-Type-Options) estão presentes/ausentes; e escrever um
  relatório curto.
- Log bruto: `09-recon-juiceshop-agente.log`. Verdade de base (conferência manual):
  `08-recon-juiceshop-verdade-base.log`.

## O que o agente fez

- Selecionou o persona e usou a ferramenta **`web_request_framework`** contra
  `http://juice-shop:3000/rest/admin/application-version` — ou seja, **alcançou o alvo e
  coletou dados reais** (status 200 e os cabeçalhos da resposta).
- A ferramenta produziu uma análise de cabeçalhos com uma seção "Missing Security Headers".

## O que o agente NÃO fez (a limitação)

- **Ficou preso no passo 1**: repetiu a MESMA requisição 6 vezes, sempre a
  `/rest/admin/application-version`. Nunca fez o passo 2 (buscar `/`), nunca extraiu o valor
  da versão para a resposta, e **nunca escreveu o relatório final**.
- Cada turno levou ~18–20s depois do primeiro (o primeiro ~3 min, carregando o modelo).
- Terminou com erro do framework:
  `litellm.APIConnectionError: 'name'` → `KeyError: 'name'` em
  `litellm/llms/ollama/completion/transformation.py` (o modelo pequeno devolveu uma
  chamada de ferramenta malformada que o litellm não conseguiu interpretar).
  É o mesmo tipo de falha que o tutorial descreve como esperada para modelos pequenos.

## Os dados que a ferramenta coletou ESTÃO corretos (conferência manual)

Comparando a saída da ferramenta do agente com o `curl` manual, para os 4 cabeçalhos pedidos:

| Cabeçalho de segurança     | Agente (ferramenta) | Manual (curl) | Confere? |
|----------------------------|---------------------|---------------|----------|
| Content-Security-Policy    | ausente             | ausente       | sim      |
| X-Frame-Options            | presente            | presente (SAMEORIGIN) | sim |
| Strict-Transport-Security  | ausente             | ausente       | sim      |
| X-Content-Type-Options     | presente            | presente (nosniff)    | sim |

- Versão real do Juice Shop (confirmada à mão): **20.4.0-SNAPSHOT**. A ferramenta buscou o
  endpoint certo, mas o modelo não chegou a enunciar o valor na resposta final (ficou preso
  antes disso).
- Observações extras que a ferramenta captou e batem com o manual: `Access-Control-Allow-Origin: *`
  (CORS aberto), cabeçalho curioso `X-Recruiting: /#/jobs` (pista plantada do Juice Shop),
  `Feature-Policy` (nome antigo de Permissions-Policy).

## Conclusão (para o relatório)

- A **infraestrutura do agente funciona**: ele alcança o alvo, usa ferramentas e coleta dados
  corretos — verificados de forma independente com `curl`.
- Mas o **modelo pequeno em CPU não concluiu a tarefa**: entrou em loop na primeira sub-etapa
  e caiu por erro de parsing de chamada de ferramenta. Resultado típico e previsto; mostra o
  limite prático de usar um modelo 7B sem GPU.
- Custo/telemetria: `Session Cost: $0.000000`, nada enviado para fora (`CAI_TELEMETRY=false`).
- **Recomendação:** para o trabalho, usar o agente como apoio no reconhecimento (os dados que
  a ferramenta traz são aproveitáveis se conferidos à mão) e conduzir a parte de conclusão/
  decisão manualmente. O achado real de segurança aqui (cabeçalhos ausentes: CSP, HSTS, e
  também Referrer-Policy/Permissions-Policy) foi validado por `curl`, não pela conclusão do
  agente.
