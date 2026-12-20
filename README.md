# unlink

Instruções para um agente de IA **desvincular um projeto copiado** (remix do Lovable, ZIP, download da Cloudflare, fork, clone) de tudo que ainda o liga ao projeto original: qualquer banco de dados (Supabase, Postgres, RDS/Aurora, MySQL, MongoDB, Redis, Firebase, DynamoDB, Neon, PlanetScale, Turso...), Storage/buckets, chaves de API, segredos, webhooks, contas de nuvem, e-mails, repositório e hospedagem.

As **funções do projeto são preservadas** (rotas, regras, chamadas ao banco, testes). Só muda para onde ele aponta. O projeto original nunca é tocado.

O conteúdo todo está em [`SKILL.md`](SKILL.md).

## Como usar (qualquer agente, qualquer computador)

Dê ao agente **dois links**: este repositório (as instruções) e o repositório da **cópia** (onde aplicar). Exemplo de prompt:

> Leia as instruções em https://github.com/ylucianoc1/unlink (arquivo SKILL.md) e aplique-as no repositório https://github.com/DONO/MINHA-COPIA. Desvincule esse projeto do projeto original.

Funciona em Claude Code, Cursor, Codex, Grok, Antigravity ou qualquer agente que consiga ler um repositório, clonar outro e editar arquivos. O agente precisa de acesso de leitura a este repositório (se ele for privado) e de leitura e escrita ao repositório da cópia.

## Uso no Claude Code (comando `/unlink`)

Clone este repositório direto na pasta de skills; depois é só colar o link da cópia e acionar `/unlink`:

```bash
git clone https://github.com/ylucianoc1/unlink ~/.claude/skills/unlink
```

Para atualizar em outro computador: `git -C ~/.claude/skills/unlink pull`.

## O que a skill faz, em resumo

1. Clona só o repositório da cópia e confere que ele **não é o original** (se parecer o dono do site em produção, para e pergunta).
2. Anota o resultado do build e dos testes (linha de base).
3. Varre tudo atrás de vínculos: bancos, connection strings, hosts de nuvem, ARNs, buckets, chaves, tokens, OAuth, webhooks, domínios, projetos de hospedagem, nome do repositório e da conta do original, e-mails/telefones/Pix do dono, dados reais em seeds.
4. Troca cada vínculo técnico por variável de ambiente / valor de preenchimento (`.env.example`), remove `.env` e dados reais, mantém schema, lógica e funcionalidades, e gera um arquivo único de instalação do banco novo.
5. Confirma que não sobrou nenhum identificador do original e que build, typecheck e testes continuam como antes.
6. Faz **um** commit no repositório da cópia e entrega um relatório (o que mudou, o que ficou para você decidir, segredos para trocar, passos manuais).

## Regras de segurança

- Só altera o repositório que você apontou. Nunca acessa, conecta ou altera o original ou qualquer recurso encontrado.
- Nunca usa chaves, senhas ou tokens achados no código; nunca roda migrações, SQL ou Terraform.
- Segredos commitados são removidos do código, mas continuam no histórico do Git: você precisa **rotacioná-los**.
