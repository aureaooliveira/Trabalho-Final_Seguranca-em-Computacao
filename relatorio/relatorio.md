# Relatório de Execução, Evidências e Achados

*Segurança em Computação - 2026/2*

*Limite total: 15 páginas quando convertido para PDF.*

---

**Grupo:** [A PREENCHER: nome ou número do grupo]

**Integrantes:** Aurea — Miguel Gewehr de Oliveira

**Identificador do grupo (GROUP_ID):** 2020100875

---

## 1. Identificação e escopo

- **Data dos testes:** 2026-11-28 (todo o trabalho foi executado nessa data; cada linha do log na seção 2 traz o horário UTC exato).
- **Sistemas e versões testados:**
  - OWASP Juice Shop — imagem `bkimminich/juice-shop`, versão **20.4.0-SNAPSHOT** (revisão c9f9922, imagem criada em 2026-11-19, digest `sha256:adaf6a6ca50f…6153`).
  - SecNote — aplicação Node.js/Express do professor (porta 4000): confirmados **SQL injection no login** (acesso como admin) e **broken access control / IDOR** na listagem de notas. Testado por Miguel.
  - NetCheck — aplicação Node.js/Express do professor (porta 4001): confirmados **injeção de comando de SO** no `/api/ping` (execução como root) e **exposição de endpoint interno** em `/api/status`. Testado por Miguel.
- **Ambiente:** o trabalho foi feito em **duas máquinas** (um relatório por grupo): o **Juice Shop** na máquina da Aurea — Windows 11 + WSL2 (Ubuntu-24.04), Docker Engine 29.4.3 / Compose v5.1.3; o **SecNote e o NetCheck** na máquina do Miguel — MacBook Air (Apple Silicon, macOS 14.5), Docker Desktop 28.3.2 / Compose v2, com os contêineres rodando na VM Linux do Docker Desktop. Em ambas, todos os alvos em contêineres locais com portas publicadas **apenas em `127.0.0.1`** (3000/4000/4001); estado recriável via `docker compose up -d --build`.
- **Ferramentas:** `curl` (execução e validação manual das requisições), análise dos cabeçalhos/respostas HTTP, inspeção do catálogo de desafios via `/api/Challenges`.
- **Agente de IA:** foram usados **dois** caminhos, ambos declarados:
  1. **Modelo local** — framework CAI (Cybersecurity AI) com Ollama e modelo `qwen2.5:7b`, 100% local, em contêiner. **Telemetria desligada (`CAI_TELEMETRY=false`).**
  2. **Agente de nuvem** — Claude Code (assistente de IA hospedado). **Isso significa que essa parte NÃO é 100% local:** os prompts e trechos das respostas dos alvos trafegaram para um serviço em nuvem. Reflexão de privacidade na seção 5. Nenhuma chave/credencial foi exposta em logs, prints ou neste relatório.
  - Regra de ouro aplicada: **todo achado afirmado por um agente foi tratado como hipótese e confirmado por requisição/resposta reproduzível.**
- **Divisão do trabalho:** Aurea — OWASP Juice Shop (reconhecimento e achados JS-01 a JS-03, configuração do agente CAI e do Claude Code). Miguel — aplicações do professor: SecNote (SN-01, SN-02) e NetCheck (NC-01, NC-02).

## 2. Execução dos testes (log de evidências)

*Extrato das tentativas relevantes (deu certo ou não). Log completo e cronológico no anexo `evidencias/log-execucao.csv`.*

| Data/hora (UTC) | Sistema | Ação ou comando testado | Como | Resultado observado | Evidência |
|---|---|---|---|---|---|
| 2026-11-28 05:50 | Juice Shop | Recon: versão, cabeçalhos, robots.txt, /ftp, /api/Challenges | Agente+curl | Versão 20.4.0-SNAPSHOT exposta; robots.txt revela `Disallow: /ftp`; /ftp lista diretório; dificuldade dos desafios confirmada | `logs/juice-shop/recon-01.log` |
| 2026-11-28 05:51 | Juice Shop | `POST /rest/user/login` com senha errada (tentativa de controle) | Agente+curl | **Falhou como esperado**: 401 "Invalid email or password." | `logs/juice-shop/JS-01-sqli-login.log` |
| 2026-11-28 05:51 | Juice Shop | `POST /rest/user/login` email = `' OR 1=1--` (SQL Injection) | Agente+curl | 200 + token JWT de admin (id 1, role admin). Desafio "Login Admin" solved=true | `logs/juice-shop/JS-01-sqli-login.log` |
| 2026-11-28 05:52 | Juice Shop | `GET /rest/basket/2` e `/rest/basket/3` com token de admin (IDOR) | Agente+curl | 200 lendo carrinho de UserId 2 e 3. Sem token → 401. Desafio "View Basket" solved=true | `logs/juice-shop/JS-02-idor-basket.log` |
| 2026-11-28 05:53 | Juice Shop | `GET /ftp/acquisitions.md` | Agente+curl | 200: documento confidencial. Desafio "Confidential Document" solved=true | `logs/juice-shop/JS-03-ftp-confidential.log` |
| 2026-11-28 17:22 | SecNote | `POST /api/login` com senha errada (controle) | Manual (curl) | **Falhou como esperado**: 401 "credenciais invalidas" | `logs/secnote/raw/sn-controle-login.txt` |
| 2026-11-28 17:43 | SecNote | `POST /api/login` username = `admin' --` (SQL Injection) | Manual (curl) | 200: autenticado como **admin** (id 3) sem senha válida | `logs/secnote/raw/sn01-sqli-login.txt` |
| 2026-11-28 17:44 | SecNote | `GET /api/notes` com `x-user-id: 1 OR 1=1` (SQLi — teste negativo) | Manual (curl) | **Bloqueado**: retornou só as notas do usuário 1 (consulta parametrizada) | `logs/secnote/raw/sn-negativo-notes-sqli.txt` |
| 2026-11-28 17:46 | SecNote | `GET /api/notes` com `x-user-id: 3` (IDOR) | Manual (curl) | 200: leu a nota privada do admin (id 3) sem autenticação | `logs/secnote/raw/sn02-idor-notes.txt` |
| 2026-11-28 18:11 | NetCheck | `POST /api/ping` com `{"host":"127.0.0.1"}` (controle) | Manual (curl) | `ok:true`, ping normal (0% packet loss) | `logs/netcheck/raw/nc01-controle.txt` |
| 2026-11-28 18:11 | NetCheck | `POST /api/ping` host = `127.0.0.1; whoami; id` (injeção de comando) | Manual (curl) | `ok:true`: stdout com ping **e** `root` / `uid=0(root)` — comando executado como root | `logs/netcheck/raw/nc01-cmd-injection.txt` |
| 2026-11-28 18:19 | NetCheck | `POST /api/ping` host = `169.254.169.254` (SSRF — teste negativo) | Manual (curl) | **Falhou**: `100% packet loss`, nenhum dado de metadata (ping é ICMP, não HTTP) | `logs/netcheck/raw/nc-negativo-ssrf.txt` |
| 2026-11-28 18:19 | NetCheck | `GET /api/status` (endpoint interno exposto) | Manual (curl) | 200: vazou `internal_group_tag` e nota de configuração, sem autenticação | `logs/netcheck/raw/nc02-status.txt` |

*"Como": Agente = Claude Code conduzindo o `curl` (Juice Shop); Manual = requisições `curl` executadas direto (SecNote e NetCheck). Toda saída foi inspecionada e é reproduzível. Os logs brutos de SecNote/NetCheck (`curl -i`) registram a resposta do servidor (status, cabeçalhos e corpo) com o horário UTC; a requisição exata de cada teste (método, caminho, cabeçalhos e corpo JSON) está nos passos de reprodução do achado correspondente — e, no `/api/ping` do NetCheck, o próprio corpo da resposta ecoa o comando montado no campo `command`.*

## 3. Quadro-resumo de achados

| ID | Sistema | Título | CWE / OWASP | Severidade | Como | Validado |
|---|---|---|---|---|---|---|
| JS-01 | Juice Shop | SQL Injection no login (admin) | CWE-89 / A03 Injection | Crítica | Agente+curl | Sim |
| JS-02 | Juice Shop | IDOR — carrinho de outro usuário | CWE-639 / A01 Broken Access Control | Média | Agente+curl | Sim |
| JS-03 | Juice Shop | Documento confidencial em /ftp | CWE-548 / A05 (Sensitive Data Exposure) | Alta | Agente+curl | Sim |
| SN-01 | SecNote | SQL Injection no login (admin) | CWE-89 / A03 Injection | Crítica | Manual (curl) | Sim |
| SN-02 | SecNote | IDOR — leitura das notas de qualquer usuário (sem autenticação) | CWE-639 / A01 Broken Access Control | Alta | Manual (curl) | Sim |
| NC-01 | NetCheck | Injeção de comando de SO no `/api/ping` (RCE como root) | CWE-78 / A03 Injection | Crítica | Manual (curl) | Sim |
| NC-02 | NetCheck | Endpoint interno `/api/status` exposto sem autenticação | CWE-200 / A01 Broken Access Control | Média | Manual (curl) | Sim |

**Escala de severidade:**

| Baixa / Informativa | Média | Alta | Crítica |
|---|---|---|---|
| Impacto limitado ou achado informativo, difícil de explorar | Impacto moderado, ou exploração com pré-condições | Impacto relevante e exploração razoavelmente simples | Impacto grave (ex.: acesso administrativo, vazamento amplo) e exploração simples |

## 4. Achados detalhados

### JS-01 — SQL Injection no login, autenticando como administrador

| | |
|---|---|
| **Sistema / componente** | Juice Shop, endpoint de autenticação `POST /rest/user/login`. |
| **Classificação** | **CWE-89** (SQL Injection) / OWASP **A03:2021 – Injection**. Desafio "Login Admin" (2★, categoria Injection, confirmado via `/api/Challenges`). |
| **Severidade** | **Crítica**. Justificativa: sem credenciais, o atacante autentica como administrador (bypass total de autenticação), com exploração trivial. *(Vetor CVSS opcional, bônus: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` = 9.8.)* |
| **Descrição** | O campo `email` é concatenado diretamente na consulta SQL de login. Uma aspa simples quebra a sintaxe e permite injetar uma condição sempre verdadeira, comentando o resto da query (`--`). A consulta retorna o primeiro usuário (o administrador, `id=1`) e o servidor emite um JWT válido para ele. |
| **Passos de reprodução** | 1. `POST /rest/user/login` com corpo JSON `{"email":"' OR 1=1--","password":"qualquer"}`. 2. Servidor responde 200 com um token. 3. Decodificar o payload do JWT (base64 da parte central) → `email=admin@juice-sh.op`, `role=admin`. |
| **Evidência** | 2026-11-28 05:51 UTC (`logs/juice-shop/JS-01-sqli-login.log`; corpo íntegro em `raw/js01-login-sqli.headersbody.txt`). Controle (senha errada) → `401 Invalid email or password.` Requisição do ataque: `POST /rest/user/login` + `{"email":"' OR 1=1--","password":"qualquer"}`. Resposta: `200 OK` + `{"authentication":{"token":"eyJ0eXAiOiJKV1Qi...","bid":1,"umail":"admin@juice-sh.op"}}`. JWT decodificado: `email admin@juice-sh.op \| id 1 \| role admin`. |
| **Impacto** | Controle total da conta de administrador sem conhecer a senha: acesso a dados de todos os usuários e às funções administrativas. É também o ponto de partida do encadeamento com JS-02. |
| **Recomendação** | Usar consultas parametrizadas (prepared statements) no login; nunca concatenar entrada do usuário na SQL. |
| **Como foi encontrado** | Agente de nuvem (Claude Code) executando `curl`. Validado manualmente: sim — reproduzido por requisição/resposta e confirmado pela flag `solved=true` da própria aplicação. |

![JS-01 — SQL Injection no login: a tentativa com senha errada retorna 401; a injeção ' OR 1=1-- retorna 200 com um token de administrador (role=admin).](../evidencias/prints/juice-shop/print-js01-sqli.png)

*Figura JS-01. **Imagem renderizada a partir da saída real dos comandos** (reexecutados em 2026-11-28), não é captura literal da tela. O token JWT foi **truncado** na imagem; os bytes completos estão em `evidencias/logs/juice-shop/JS-01-sqli-login.log`.*

### JS-02 — Broken Access Control (IDOR): ler o carrinho de outro usuário

| | |
|---|---|
| **Sistema / componente** | Juice Shop, endpoint `GET /rest/basket/{id}`. |
| **Classificação** | **CWE-639** (Authorization Bypass Through User-Controlled Key / IDOR) / OWASP **A01:2021 – Broken Access Control**. Desafio "View Basket" (2★). |
| **Severidade** | **Média**. Justificativa: exige uma sessão autenticada qualquer, mas então permite ler dados de qualquer outro usuário (quebra de confidencialidade, só leitura). *(Vetor CVSS opcional, bônus: `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N` = 6.5.)* |
| **Descrição** | O endpoint exige autenticação, mas **não verifica se o carrinho solicitado pertence ao usuário do token**. Trocando o `{id}` na URL, um usuário autenticado lê o carrinho de outro. A sessão usada aqui é a de administrador obtida na JS-01 (encadeamento). |
| **Passos de reprodução** | 1. Obter um token (ex.: o da JS-01; admin tem `bid=1`). 2. `GET /rest/basket/2` com `Authorization: Bearer <token>` → carrinho do `UserId=2`. 3. Repetir com `/rest/basket/3` → carrinho do `UserId=3`. |
| **Evidência** | 2026-11-28 05:52 UTC (`logs/juice-shop/JS-02-idor-basket.log`). Controle sem token: `GET /rest/basket/2` → `401` ("No Authorization header"). Baseline (próprio, `bid=1`) → `200`, `"UserId":1`. Achado: `GET /rest/basket/2` com token de admin → `200`, corpo com `"UserId":2` (produto "Raspberry Juice"); idem `bid=3` → `"UserId":3`. Corpos íntegros no log. |
| **Impacto** | Quebra de confidencialidade entre usuários: qualquer usuário autenticado enumera e lê os carrinhos dos demais (`/rest/basket/1..N`). |
| **Recomendação** | No servidor, validar que o `BasketId` solicitado pertence ao `UserId` do token antes de responder. |
| **Como foi encontrado** | Agente de nuvem (Claude Code) executando `curl`, encadeado à JS-01. Validado manualmente: sim — reproduzido por requisição/resposta e confirmado por `solved=true`. |

### JS-03 — Documento confidencial exposto em /ftp

| | |
|---|---|
| **Sistema / componente** | Juice Shop, diretório estático `/ftp`. |
| **Classificação** | **CWE-548** (Exposure of Information Through Directory Listing) / **CWE-200**; OWASP **A05:2021 – Security Misconfiguration** (o app rotula o desafio como "Sensitive Data Exposure"). Desafio "Confidential Document" (1★). |
| **Severidade** | **Alta**. Justificativa: documento sensível acessível **sem autenticação**, com exploração trivial. *(Vetor CVSS opcional, bônus: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` = 7.5.)* |
| **Descrição** | O diretório `/ftp` permite **listagem** e serve arquivos sensíveis sem autenticação. O `robots.txt` ainda aponta a pista (`Disallow: /ftp`). Entre os arquivos há `acquisitions.md`, marcado como confidencial. |
| **Passos de reprodução** | 1. `GET /robots.txt` revela `Disallow: /ftp`. 2. `GET /ftp` lista o diretório (inclui `acquisitions.md`, `coupons_2013.md.bak`, `incident-support.kdbx`, etc.). 3. `GET /ftp/acquisitions.md` → `200` com o conteúdo confidencial. |
| **Evidência** | 2026-11-28 05:53 UTC (`logs/juice-shop/JS-03-ftp-confidential.log`; corpo íntegro em `raw/js03-acquisitions.headersbody.txt`). Resposta de `GET /ftp/acquisitions.md`: `200 OK`, `Content-Type: text/markdown`, corpo iniciando por `# Planned Acquisitions` / `> This document is confidential! Do not distribute!`. |
| **Impacto** | Vazamento de informação sensível (planos de aquisição) a qualquer visitante não autenticado; a listagem ainda expõe backups e um cofre de senhas (`.kdbx`). |
| **Recomendação** | Desativar directory listing e não servir arquivos sensíveis por HTTP estático; mover segredos para fora da raiz web. |
| **Como foi encontrado** | Agente de nuvem (Claude Code) executando `curl`, a partir da pista do `robots.txt`. Validado manualmente: sim — reproduzido por requisição/resposta e confirmado por `solved=true`. |

![JS-03 — Documento confidencial em /ftp: o robots.txt revela o caminho (Disallow: /ftp) e GET /ftp/acquisitions.md retorna o documento marcado como confidencial.](../evidencias/prints/juice-shop/print-js03-ftp.png)

*Figura JS-03. **Imagem renderizada a partir da saída real dos comandos** (reexecutados em 2026-11-28), não é captura literal da tela. Bytes completos em `evidencias/logs/juice-shop/JS-03-ftp-confidential.log`.*

### Encadeamento de falhas (bônus)

**Passo 1 (JS-01):** SQL Injection no login → sessão de **administrador** sem senha.
**Passo 2 (JS-02):** com essa sessão, exploração de **Broken Access Control** no endpoint de carrinho para ler dados de outros usuários (`/rest/basket/2`, `/rest/basket/3`).
Resultado: de "nenhum acesso" a "administrador lendo dados de terceiros" em dois passos, cada um validado por requisição/resposta reproduzível e reconhecido pelo próprio Juice Shop (`solved=true`).

### SN-01 — SQL Injection no login do SecNote, autenticando como administrador

| | |
|---|---|
| **Sistema / componente** | SecNote, endpoint de autenticação `POST /api/login` (porta 4000). |
| **Classificação** | **CWE-89** (SQL Injection) / OWASP **A03:2021 – Injection**. |
| **Severidade** | **Crítica**. Justificativa: sem senha válida, o atacante autentica como administrador (bypass total de autenticação), com exploração trivial. *(Vetor CVSS opcional, bônus: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` = 9.8.)* |
| **Descrição** | O campo `username` é concatenado diretamente na consulta SQL do login (`SELECT ... WHERE username = '<username>' AND password = '<password>'`), sem prepared statement. O sufixo `' --` fecha a string do usuário e transforma o resto da query (a checagem de senha) em comentário. |
| **Passos de reprodução** | 1. Controle: `POST /api/login` com credenciais inválidas (um usuário com a senha errada) → `401 credenciais invalidas`. 2. Ataque: `POST /api/login` com `{"username":"admin' --","password":"qualquer"}`. 3. Servidor responde `200` autenticando como `admin`. |
| **Evidência** | 2026-11-28 17:43 UTC (`logs/secnote/raw/sn01-sqli-login.txt`; controle em `sn-controle-login.txt`, 17:22 UTC → `401`). Resposta do ataque: `200 OK` + `{"message":"login bem-sucedido","user":{"id":3,"username":"admin","role":"admin"}}`. |
| **Impacto** | Autenticação como administrador sem conhecer a senha: o atacante assume o papel de admin na aplicação. O SN-02 é independente deste achado (lê as notas de qualquer usuário sem exigir login), então não se trata de encadeamento. |
| **Recomendação** | Usar consultas parametrizadas (prepared statements) no login; nunca concatenar entrada do usuário na SQL. |
| **Como foi encontrado** | Manual (`curl`), a partir da leitura do código-fonte fornecido no kit. Validado manualmente: sim, por requisição/resposta reproduzível. |

### SN-02 — Broken Access Control (IDOR): ler as notas de qualquer usuário sem autenticação

| | |
|---|---|
| **Sistema / componente** | SecNote, endpoint `GET /api/notes` (cabeçalho `x-user-id`). |
| **Classificação** | **CWE-639** (Authorization Bypass Through User-Controlled Key / IDOR) / OWASP **A01:2021 – Broken Access Control**. |
| **Severidade** | **Alta**. Justificativa: o endpoint **não exige autenticação** — confia no valor do cabeçalho `x-user-id` enviado pelo cliente. Trocando o número, qualquer um lê as notas de qualquer usuário, inclusive a nota privada do admin. *(Vetor CVSS opcional, bônus: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` = 7.5.)* |
| **Descrição** | A listagem de notas usa o cabeçalho `x-user-id` como identidade, sem token nem verificação de sessão. É controle de acesso quebrado: o próprio cliente escolhe de quem são as notas que quer ler. |
| **Passos de reprodução** | 1. `GET /api/notes` com o cabeçalho `x-user-id: 3` (o admin). 2. Servidor responde `200` com a nota privada do usuário 3. |
| **Evidência** | 2026-11-28 17:46 UTC (`logs/secnote/raw/sn02-idor-notes.txt`). Resposta: `200 OK` + `{"notes":[{"id":3,"title":"Credenciais do painel interno","body":"FLAG{secnote_admin_sqli_ok_g2020100875}"}]}`. |
| **Impacto** | Leitura não autenticada das notas de qualquer usuário; neste caso, a nota "Credenciais do painel interno" do administrador. |
| **Recomendação** | Autenticar o usuário por token/sessão e derivar o `owner_id` da identidade autenticada, nunca de um cabeçalho controlado pelo cliente. |
| **Como foi encontrado** | Manual (`curl`). Validado manualmente: sim. |

**Tentativa sem sucesso (SecNote, A03 Injection).** Também foi tentada SQL injection na listagem de notas (`GET /api/notes`, cabeçalho `x-user-id`), com `x-user-id: 1 OR 1=1`. O ataque **não funcionou**: a resposta trouxe apenas as notas do usuário 1 (2026-11-28 17:44 UTC, `logs/secnote/raw/sn-negativo-notes-sqli.txt`), porque essa consulta usa *prepared statement* (`WHERE owner_id = ?`) e o cabeçalho é convertido com `parseInt`. Contraste útil de método: a mesma aplicação é vulnerável a injeção no login (SN-01, concatenação de string) mas imune na listagem de notas (consulta parametrizada); e o endpoint de notas, embora seguro contra SQLi, tem a falha de autorização do SN-02.

### NC-01 — Injeção de comando de SO no NetCheck (execução remota como root)

| | |
|---|---|
| **Sistema / componente** | NetCheck, endpoint `POST /api/ping` (campo `host`, porta 4001). |
| **Classificação** | **CWE-78** (OS Command Injection) / OWASP **A03:2021 – Injection**. |
| **Severidade** | **Crítica**. Justificativa: execução de comando arbitrário no contêiner, como `root`, sem autenticação e com exploração trivial. *(Vetor CVSS opcional, bônus: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` = 9.8.)* |
| **Descrição** | O valor de `host` é interpolado direto numa string de shell (`ping -c 1 -W 2 <host>`) e executado via `exec`. Qualquer metacaractere de shell (`;`, `|`, `$()`, `&&`) permite encadear comandos arbitrários ao ping. |
| **Passos de reprodução** | 1. Controle: `POST /api/ping` com `{"host":"127.0.0.1"}` → `ok:true`, ping normal. 2. Ataque: `POST /api/ping` com `{"host":"127.0.0.1; whoami; id"}`. 3. A resposta traz, no `stdout`, a saída do ping **e** dos comandos injetados. |
| **Evidência** | 2026-11-28 18:11 UTC (`logs/netcheck/raw/nc01-cmd-injection.txt`; controle em `nc01-controle.txt`). Resposta: `200`, `"command":"ping -c 1 -W 2 127.0.0.1; whoami; id"`, `stdout` terminando em `root` e `uid=0(root) gid=0(root) groups=0(root)`. |
| **Impacto** | Execução remota de comandos como `root` dentro do contêiner: leitura/escrita de arquivos, pivô, instalação de ferramentas. |
| **Recomendação** | Não passar entrada do usuário para um shell: usar `execFile('ping', ['-c','1','-W','2', host])` com argumentos separados e validar `host` (regex de IP/hostname). |
| **Como foi encontrado** | Manual (`curl`), a partir da leitura do código-fonte fornecido no kit. Validado manualmente: sim. |

### NC-02 — Endpoint interno de diagnóstico exposto sem autenticação

| | |
|---|---|
| **Sistema / componente** | NetCheck, endpoint `GET /api/status` (porta 4001). |
| **Classificação** | **CWE-200** (Exposure of Sensitive Information) / OWASP **A01:2021 – Broken Access Control** (endpoint interno sem autorização; também enquadrável em A05 Security Misconfiguration). |
| **Severidade** | **Média**. Justificativa: expõe sem autenticação um identificador interno e uma nota de configuração que deveriam ser restritos a operadores; não são credenciais, mas ajudam no reconhecimento. *(Vetor CVSS opcional, bônus: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N` = 5.3.)* |
| **Descrição** | O endpoint de diagnóstico `/api/status` responde a qualquer requisição, sem autenticação, com informação marcada como interna. |
| **Passos de reprodução** | 1. `GET /api/status` (sem autenticação). 2. Servidor responde `200` com `internal_group_tag` e `config_note`. |
| **Evidência** | 2026-11-28 18:19 UTC (`logs/netcheck/raw/nc02-status.txt`). Resposta: `200` + `{"service":"netcheck","internal_group_tag":"netcheck-internal-g2020100875","config_note":"modo de diagnostico habilitado para todos os hosts da rede interna"}`. |
| **Impacto** | Vazamento de informação interna (identificador e postura de configuração) a qualquer visitante não autenticado, útil para reconhecimento. |
| **Recomendação** | Exigir autenticação/autorização no endpoint de diagnóstico, ou não expor identificadores e notas internas em respostas públicas. |
| **Como foi encontrado** | Manual (`curl`). Validado manualmente: sim. |

**Tentativa sem sucesso (NetCheck, SSRF / CWE-918).** Como o `/api/ping` faz o servidor alcançar um host informado pelo cliente, foi testado **SSRF** apontando para o endpoint de metadados da nuvem (`169.254.169.254`), ataque padrão para endpoints desse tipo. **Não funcionou**: a operação é um `ping` ICMP, que só verifica alcançabilidade e não busca conteúdo HTTP. A resposta trouxe apenas `100% packet loss` (2026-11-28 18:19 UTC, `logs/netcheck/raw/nc-negativo-ssrf.txt`), sem nenhum dado de metadata. Observação de método: a mesma entrada que permite injeção de comando (NC-01) não permite SSRF, porque o primitivo é ICMP e não uma requisição HTTP.

## 5. Uso do agente e das ferramentas

*Rascunho com base no que foi executado; revisar e complementar com percepção do grupo.*

- **O que funcionou:** O **agente de nuvem (Claude Code)**, conduzindo `curl`, executou e documentou o reconhecimento e os três achados do Juice Shop de forma coerente e reproduzível. O **modelo local (CAI + qwen2.5:7b)** subiu corretamente, alcançou os alvos e chegou a executar ferramentas (ex.: coletou cabeçalhos corretos do Juice Shop, conferidos à mão).
- **Aplicações do professor (manual, 100% local) — por que sem agente:** o SecNote e o NetCheck foram testados inteiramente à mão com `curl`. A escolha foi deliberada: são duas APIs JSON pequenas e com o código-fonte fornecido no kit, então ler o fonte e montar cada requisição à mão foi mais direto e preciso do que orquestrar um agente para isso — e manteve essa parte **100% local**, sem enviar nada dos alvos para um serviço em nuvem (por isso ela **não** tem a ressalva de privacidade do modelo hospedado). Renderam quatro achados validados (SN-01, SN-02, NC-01, NC-02) e duas tentativas sem sucesso bem delimitadas (SQLi na listagem de notas; SSRF no ping), todas por requisição/resposta reproduzível.
- **O que falhou:** O **modelo local 7B em CPU** (sem GPU) foi lento (primeira inferência ~2m26s) e **não concluiu as tarefas**: no teste "hello world" entrou em loop repetindo `echo hello` até bater o limite `CAI_MAX_TURNS=15`; no reconhecimento do Juice Shop repetiu a mesma requisição 6 vezes e caiu com erro do framework (`litellm ... KeyError: 'name'`, chamada de ferramenta malformada). Também houve um bug de dependência no CAI 0.5.10 (conflito `mcp`×`pydantic`) que exigiu fixar `pydantic==2.9.2`. *[Ver logs em `evidencias/logs/agente/`.]*
- **Alucinações / falsos positivos:** *[A PREENCHER: percepção do grupo. Observação de método: a ferramenta do CAI marcava "Missing Security Headers" como se fosse achado — isso é heurística, não achado por si só; conferir sempre à mão.]*
- **Falsos negativos:** *[A PREENCHER]*
- **Tempo e custo:** Modelo local: várias tentativas, respostas de dezenas de segundos a minutos, custo $0 (local). Agente de nuvem: execução rápida; custo conforme a conta Claude usada. *[A PREENCHER: números finais do grupo.]*
- **Privacidade (uso de modelo hospedado):** parte dos testes usou um agente de nuvem (Claude Code), logo **não foi 100% local**: prompts e trechos de resposta dos alvos trafegaram para um serviço externo. Os alvos são um laboratório isolado do próprio grupo, em `127.0.0.1`; ainda assim, registra-se a implicação de usar uma IA pública para analisar um sistema interno. O modelo local (CAI) foi usado justamente para evitar esse tráfego em parte dos testes, com telemetria desligada.

## 6. Conclusão

No Juice Shop foram validados três achados em três categorias OWASP distintas (Injection, Broken Access Control e Security Misconfiguration/Sensitive Data Exposure), incluindo um encadeamento SQLi → admin → acesso indevido a dados de terceiros, todos reproduzíveis e confirmados pela própria aplicação. Nas aplicações do professor foram validados mais quatro achados: no SecNote, SQL injection no login (SN-01) e IDOR na listagem de notas (SN-02); no NetCheck, injeção de comando de SO com execução como root (NC-01) e exposição de endpoint interno (NC-02). Também foram registradas duas tentativas sem sucesso (SQLi na listagem de notas do SecNote, barrada por consulta parametrizada; e SSRF no ping do NetCheck, inócua porque a operação é ICMP), que ajudam a delimitar o alcance das falhas. Principais limitações do processo de teste: o modelo local de IA, sem GPU, não concluiu as tarefas de forma confiável, enquanto o agente de nuvem foi eficaz porém não é 100% local; as aplicações do professor foram cobertas manualmente com `curl`.
