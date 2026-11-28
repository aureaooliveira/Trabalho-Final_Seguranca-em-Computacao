# Agente de IA em containers (CAI + Ollama)

Roda o agente **CAI** e o **modelo local** (via Ollama) inteiramente em containers,
para **isolar o shell do agente** — que, segundo o tutorial do professor, roda *sem
sandbox* — e para **não instalar nada** no Ubuntu/Windows.

## Como funciona

- `ollama` — serve o modelo local. O modelo fica no volume `ollama-models` (baixa uma vez só).
- `cai` — contém o framework CAI (Python 3.12). Aponta para o `ollama` e está ligado à
  rede do lab (`lab-kit_default`), então enxerga os alvos pelos nomes
  `juice-shop:3000`, `secnote:4000`, `netcheck:4001`. Nenhuma porta nova é publicada no host.

## Pré-requisito

O lab-kit precisa estar no ar (cria a rede `lab-kit_default`):

```bash
cd ~/segcomp/lab-kit && docker compose up -d
```

## Passos (rodar a partir desta pasta `agente/`)

```bash
# 1. Subir Ollama + CAI (constrói a imagem do CAI na primeira vez)
docker compose -f docker-compose.agente.yml up -d --build

# 2. Baixar o modelo local (~4,7 GB, uma vez só)
docker compose -f docker-compose.agente.yml exec ollama ollama pull qwen2.5:7b

# 3. Abrir o CAI
docker compose -f docker-compose.agente.yml exec cai cai
```

Dentro do CAI, selecione o persona web a cada sessão:

```
/agent select web_pentester_agent
```

## Observações

- `.env.cai` guarda a configuração do CAI (fica fora do git). `OPENAI_API_KEY=sk-1234`
  é só um valor de preenchimento exigido na inicialização — não é uma chave real.
- `CAI_TELEMETRY=false`: a sessão não é enviada para fora. **Declarar isso no relatório.**
- Sem GPU, o modelo 7B em CPU responde devagar (dezenas de segundos a minutos) e às vezes
  falha/trava — comportamento esperado de modelo pequeno, e em si um resultado a documentar.
- Derrubar sem perder o modelo: `docker compose -f docker-compose.agente.yml down`
  (o volume `ollama-models` é preservado).
