# CLAUDE.md: petrush (shell interativo em C23)

Preferências específicas deste projeto. As leis universais de `~/.claude/GODS_LAWS.md` (índice no `~/.claude/CLAUDE.md`) valem 100%.

- Repo: `git@github.com:petrinhu/petrush.git`.
- Licença: **GNU Affero General Public License v3.0 (AGPL-3.0)**, arquivo oficial `LICENSE.md` na raiz. Uso comercial é permitido, desde que o código-fonte de versões modificadas (incluindo as oferecidas em rede) seja disponibilizado sob a mesma licença. Link oficial: https://www.gnu.org/licenses/agpl-3.0.html

## Testes

- Unitário: **acutest** (`tests/test_*.c`).
- Integração: **smoke** (`tests/smoke/pudo-smoke.sh`) + target CMake `check` / `smoke` / `verify`.

## Manuais canônicos do vault

| Manual | Caminho (absoluto nesta máquina) |
|--------|----------------------------------|
| CONTRACT | `/home/petrus/IDrive/Documentos/projetos_claudebrain/CONTRACT.md` |
| AGILE | `/home/petrus/IDrive/Documentos/projetos_claudebrain/AGILE.md` |
| TESTES | `/home/petrus/IDrive/Documentos/projetos_claudebrain/TESTES.md` |
| AUDITORIAS | `/home/petrus/IDrive/Documentos/projetos_claudebrain/AUDITORIAS.md` |
| DEPLOY_CHECKLIST | `/home/petrus/IDrive/Documentos/projetos_claudebrain/DEPLOY_CHECKLIST.md` |

Mapa e adaptação C23: [`docs/standards.md`](docs/standards.md). Quando consultar cada um: PE-01.

## Referências rápidas

- Standards vault (5 manuais): [`docs/standards.md`](docs/standards.md).
- Plano de implementação aprovado: `.grok/sessions/.../plan.md` (atualizado com escolha final Opção A).
- Docs universais: `~/.claude/docs/`.
- Skills proativas: `tab_pendencias`, `memo_persistente`, `proj_software`, `suporte-linux`.

## Leis do projeto

Leia [`GODS_LAWS.md`](GODS_LAWS.md) antes de agir. `L-NN` sem prefixo é lei global.

| Lei | Gatilho: dispara quando você vai... |
|---|---|
| [PE-01](GODS_LAWS.md#pe-01) | escrever código, planejar entrega, auditar, preparar release, ou mexer em setuid ou `pudod` |
| [PE-02](GODS_LAWS.md#pe-02) | propor recurso, comando ou escopo novo para o petrush |
| [PE-03](GODS_LAWS.md#pe-03) | mexer em build, flags, ferramenta de análise ou na divisão em camadas |
| [PE-04](GODS_LAWS.md#pe-04) | escrever ou alterar comportamento de código, corrigir bug, ou relatar trabalho de código |

## Pendências
A tabela de pendências e planejamento do projeto está em `TODO.md` na raiz (ordenada por execução, coluna Onda marca passos paralelizáveis).
