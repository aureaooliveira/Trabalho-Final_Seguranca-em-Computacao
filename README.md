# Trabalho Final — Segurança em Computação (UFES, 2026/2)

Relatório de execução, evidências e achados em sistemas propositalmente vulneráveis
(Prof. Rodolfo Villaça). Entrega: **04/12**.

| Integrante | Sistema |
|---|---|
| Aurea | OWASP Juice Shop |
| Miguel Gewehr de Oliveira | SecNote e NetCheck |

**GROUP_ID:** [matrícula]

## Estrutura

```
.
├── relatorio/
│   ├── relatorio.md          # relatório (baseado no template do professor) → PDF, máx. 15 páginas
│   └── figuras/              # imagens usadas no relatório
├── evidencias/               # vira o .zip de anexos
│   ├── log-execucao.csv      # log de TODAS as tentativas (seção 2 do relatório)
│   ├── logs/{juice-shop,secnote,netcheck}/     # saídas brutas de ferramentas e do agente
│   ├── prints/{juice-shop,secnote,netcheck}/   # capturas de tela
│   └── prompts/{juice-shop,secnote,netcheck}/  # prompts na íntegra, inclusive os que falharam
└── video/
    └── README.md             # link e roteiro do vídeo (máx. 5 min)
```

## Convenções

- **Log de execução** (`evidencias/log-execucao.csv`): separador `;`, UTF-8 (abre direto no Excel).
  Uma linha por tentativa relevante, deu certo ou não. Colunas: `ID` (L001, L002…), `Data/hora`
  (`AAAA-MM-DD HH:MM`), `Sistema`, `Ação ou comando testado`, `Como` (Agente / Ferramenta / Manual),
  `Resultado observado`, `Evidência (anexo)` (caminho relativo, ex.: `logs/secnote/secnote_01.txt`).
- **Nomes de arquivos de evidência:** `<sistema>_<nn>_<descricao>.<ext>`, ex.:
  `logs/juice-shop/juice-shop_03_sqli-login.txt`, `prints/netcheck/netcheck_01_cmd-injection.png`.
- **IDs de achados:** `JS-01`, `JS-02`… (Juice Shop) e `APP-01`, `APP-02`… (SecNote/NetCheck).
- Todo achado precisa de evidência com data e hora, validada manualmente.

## Segurança

- Alvos rodam só em contêineres locais, portas em `127.0.0.1`.
- **Nunca** versionar `.env`, chaves de API, senhas ou tokens (ver `.gitignore`). Conferir prints e
  logs antes de adicioná-los: apagar/borrar chaves e credenciais pessoais.
- Telemetria do CAI desligada (`CAI_TELEMETRY=false`).
