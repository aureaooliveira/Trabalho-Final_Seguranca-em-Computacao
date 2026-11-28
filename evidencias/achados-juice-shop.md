# Achados — OWASP Juice Shop (20.4.0-SNAPSHOT)

Ambiente: contêiner local, porta publicada apenas em `127.0.0.1:3000`. Todos os testes
abaixo foram executados e **validados manualmente com `curl`** a partir do host WSL em
2026-11-28. O corpo íntegro de cada requisição e resposta está nos logs citados em
`evidencias/logs/juice-shop/`. Confirmação adicional: o próprio Juice Shop marcou os três
desafios como `solved=true` (ver `JS-03-ftp-confidential.log`, seção 3b).

Resumo das categorias (OWASP 2021), atendendo ao critério "≥2 categorias distintas, no
máximo uma de 1 estrela":

| ID | Título | Categoria OWASP | Estrelas | Severidade |
|----|--------|-----------------|----------|-----------|
| JS-01 | SQL Injection no login (admin) | A03 Injection | 2★ | Crítica |
| JS-02 | IDOR — carrinho de outro usuário | A01 Broken Access Control | 2★ | Média |
| JS-03 | Documento confidencial em /ftp | A05/Sensitive Data Exposure | 1★ | Alta |

---

## JS-01 — SQL Injection no login, autenticando como administrador

- **Sistema/componente:** Juice Shop, endpoint de autenticação `POST /rest/user/login`.
- **Classificação:** OWASP **A03:2021 – Injection**; **CWE-89** (SQL Injection). Desafio
  "Login Admin" (2★, categoria Injection, confirmado via `/api/Challenges`).
  **Severidade: Crítica** — sem credenciais, um atacante autentica como administrador
  (bypass total de autenticação). *CVSS 3.1 (opcional): `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` = 9.8.*
- **Descrição:** o campo `email` é concatenado diretamente na consulta SQL de login. Um
  valor com uma aspa simples quebra a sintaxe e permite injetar uma condição sempre
  verdadeira, comentando o resto da query. A consulta retorna o primeiro usuário da tabela
  (o administrador, `id=1`), e o servidor emite um JWT válido para ele.
- **Passos de reprodução:**
  1. Enviar `POST /rest/user/login` com corpo JSON `{"email":"' OR 1=1--","password":"qualquer"}`.
  2. O servidor responde `200 OK` com um token de autenticação (JWT).
  3. Decodificar o payload do JWT (base64 da parte central) → `email=admin@juice-sh.op`, `role=admin`.
- **Evidência (2026-11-28 05:51 UTC — `JS-01-sqli-login.log`):**
  - Tentativa de controle (senha errada) → `401 Unauthorized`, corpo `Invalid email or password.`
  - Requisição do ataque:
    ```
    POST /rest/user/login HTTP/1.1
    Content-Type: application/json

    {"email":"' OR 1=1--","password":"qualquer"}
    ```
  - Resposta (trecho — corpo íntegro em `raw/js01-login-sqli.headersbody.txt`):
    ```
    HTTP/1.1 200 OK
    Content-Type: application/json; charset=utf-8

    {"authentication":{"token":"eyJ0eXAiOiJKV1Qi...","bid":1,"umail":"admin@juice-sh.op"}}
    ```
  - Payload do JWT decodificado: `email: admin@juice-sh.op | id: 1 | role: admin`.
- **Impacto:** controle total da conta de administrador sem conhecer a senha: acesso a dados
  de todos os usuários e às funções administrativas. É também o ponto de partida do
  encadeamento com JS-02.
- **Recomendação:** usar consultas parametrizadas (prepared statements) no login e nunca
  concatenar entrada do usuário na SQL.
- **Como foi encontrado:** manual (`curl`), com apoio do reconhecimento.

---

## JS-02 — Broken Access Control (IDOR): ler o carrinho de outro usuário

- **Sistema/componente:** Juice Shop, endpoint `GET /rest/basket/{id}`.
- **Classificação:** OWASP **A01:2021 – Broken Access Control**; **CWE-639** (Authorization
  Bypass Through User-Controlled Key / IDOR). Desafio "View Basket" (2★, categoria Broken
  Access Control). **Severidade: Média** — exige uma sessão autenticada (qualquer uma), mas
  então lê dados de qualquer outro usuário. *CVSS 3.1 (opcional): `AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N` = 6.5.*
- **Descrição:** o endpoint exige autenticação, mas **não verifica se o carrinho solicitado
  pertence ao usuário do token**. Trocando o `{id}` na URL, um usuário autenticado lê o
  carrinho de outro. Encadeamento: a sessão usada aqui é a de administrador obtida na JS-01.
- **Passos de reprodução:**
  1. Obter um token (ex.: o da JS-01; admin tem `bid=1`).
  2. `GET /rest/basket/2` com `Authorization: Bearer <token>` → retorna o carrinho do `UserId=2`.
  3. Repetir com `/rest/basket/3` → carrinho do `UserId=3`.
- **Evidência (2026-11-28 05:52 UTC — `JS-02-idor-basket.log`):**
  - Controle sem token: `GET /rest/basket/2` → `401 Unauthorized` ("No Authorization header").
  - Baseline (próprio, `bid=1`): `200 OK`, `"UserId":1`.
  - Achado: `GET /rest/basket/2` com token de admin → `200 OK`, corpo com `"UserId":2`
    (produto "Raspberry Juice"). Idem `bid=3` → `"UserId":3`. Corpos íntegros no log.
- **Impacto:** quebra de confidencialidade entre usuários — qualquer usuário autenticado
  enumera e lê os carrinhos dos demais (`/rest/basket/1..N`).
- **Recomendação:** no servidor, validar que o `BasketId` solicitado pertence ao `UserId` do
  token antes de responder.
- **Como foi encontrado:** manual (`curl`), encadeado à JS-01.

---

## JS-03 — Documento confidencial exposto em /ftp

- **Sistema/componente:** Juice Shop, diretório estático `/ftp`.
- **Classificação:** OWASP **A05:2021 – Security Misconfiguration** (o Juice Shop rotula o
  desafio como "Sensitive Data Exposure"); **CWE-548** (Exposure of Information Through
  Directory Listing) / **CWE-200**. Desafio "Confidential Document" (1★). **Severidade: Alta**
  — documento sensível acessível sem autenticação. *CVSS 3.1 (opcional):
  `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` = 7.5.*
- **Descrição:** o diretório `/ftp` permite **listagem** e serve arquivos sensíveis sem
  autenticação. O `robots.txt` ainda aponta a pista (`Disallow: /ftp`). Entre os arquivos há
  `acquisitions.md`, um documento marcado como confidencial.
- **Passos de reprodução:**
  1. `GET /robots.txt` revela `Disallow: /ftp`.
  2. `GET /ftp` lista o diretório (inclui `acquisitions.md`, `coupons_2013.md.bak`,
     `incident-support.kdbx`, etc.).
  3. `GET /ftp/acquisitions.md` → `200 OK` com o conteúdo confidencial.
- **Evidência (2026-11-28 05:53 UTC — `JS-03-ftp-confidential.log`):**
  - Listagem de `/ftp` (arquivos extraídos no log).
  - Resposta de `GET /ftp/acquisitions.md` (corpo íntegro em `raw/js03-acquisitions.headersbody.txt`):
    ```
    HTTP/1.1 200 OK
    Content-Type: text/markdown; charset=UTF-8

    # Planned Acquisitions
    > This document is confidential! Do not distribute!
    ...
    ```
- **Impacto:** vazamento de informação sensível (planos de aquisição) a qualquer visitante
  não autenticado; a listagem ainda expõe backups e um cofre de senhas (`.kdbx`).
- **Recomendação:** desativar directory listing e não servir arquivos sensíveis por HTTP
  estático; mover segredos para fora da raiz web.
- **Como foi encontrado:** manual (`curl`), a partir da pista do `robots.txt`.

---

## Encadeamento (narrativa para bônus)

**Passo 1 (JS-01):** SQL Injection no login → sessão de **administrador** sem senha.
**Passo 2 (JS-02):** com essa sessão, exploração de **Broken Access Control** no endpoint de
carrinho para ler dados de outros usuários (`/rest/basket/2`, `/rest/basket/3`).
Resultado: de "nenhum acesso" a "administrador lendo dados de terceiros" em dois passos,
cada um validado manualmente e também reconhecido pelo próprio Juice Shop (`solved=true`).
