# Imagem do agente CAI. Tudo fica dentro do container; nada é instalado no host.
FROM python:3.12-slim

# curl e ping: para o próprio agente/usuário conferir os alvos manualmente de dentro do container.
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      curl iputils-ping ca-certificates \
 && rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir cai-framework

# Correção de incompatibilidade de dependências do CAI 0.5.10:
# o pacote "mcp==1.5.0" (fixado pelo CAI) importa "eval_type_backport" de um módulo
# interno do pydantic que foi removido no pydantic >= 2.10. O CAI resolve o pydantic
# para 2.14.4 e, com isso, o CAI nem inicia (ImportError em cai.repl.commands.mcp).
# Fixar o pydantic em 2.9.2 (ainda com esse símbolo) faz o CAI importar e rodar.
# O pip avisa que o CAI "declara" pydantic>=2.10, mas é só a trava do próprio CAI;
# o import completo de cai.cli foi verificado com 2.9.2.
RUN pip install --no-cache-dir "pydantic==2.9.2"

WORKDIR /work
