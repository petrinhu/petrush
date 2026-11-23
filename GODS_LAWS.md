# GODS_LAWS.md: petrush

> Ordens do líder para este projeto. Cada lei tem um gatilho, conferido no momento da ação.

## Protocolo de uso

1. Antes de agir, confira o índice de gatilhos do `CLAUDE.md` deste projeto; se um gatilho casa, leia a lei inteira antes do primeiro comando.
2. Siga o protocolo de uso do `~/.claude/GODS_LAWS.md`. No que este arquivo silencia, vale a lei global; `L-NN` sem prefixo é lei global e `PE-NN` é lei daqui.

---

## PE-01

**Data:** regra permanente.

Aplique os manuais canônicos da raiz do vault por inteiro, porque o petrush os inclui: o [`docs/standards.md`](docs/standards.md) só os mapeia e adapta ao C23. Consulte cada um no seu momento:

- antes de escrever código: CONTRACT (camadas, clean code, §11), TESTES (T1/T2/T4/T15) e TDD em tudo (PE-04);
- antes de planejar entrega: AGILE (histórias, DoD);
- antes de auditoria ou release pesada: AUDITORIAS e os gates do CONTRACT §11;
- antes de setuid ou `pudod` em sistema: DEPLOY_CHECKLIST e `docs/security/`.

Siga esta hierarquia de autoridade: líder → CONTRACT → TESTES/AUDITORIAS → AGILE → DEPLOY_CHECKLIST → este GODS_LAWS.md e o CLAUDE.md → `docs/*`.

## PE-02

**Data:** 2026-05-27.

Construa o petrush como shell interativo REPL clássico (Opção A, escolha final): prompt persistente (`petrush> ` ou customizável via PETRUSH_PS1), loop de leitura, execução de comandos externos do PATH e builtins. O MVP tem history persistente, ~/.petrushrc, tratamento de SIGINT, variáveis de ambiente e builtins essenciais (cd, pwd, echo, export, history, help, exit...). Não o transforme em ferramenta de diagnóstico custom pesada nem em CLI de subcomandos pura: é um shell interativo leve em C23. Builtins diagnósticos ou de AI podem entrar depois, sem inflar o MVP de shell básico.

## PE-03

**Data:** regra permanente.

Use a stack confirmada: C23 + CMake + hardening (ASan/UBSan, PIE, FORTIFY, relro etc.) + cppcheck/clang-tidy. Mantenha as 4 camadas (Front/Mid/Back/Foundation) mesmo em ferramenta pequena.

## PE-04

**Data:** 2026-08-03, regra fixa.

Sempre que for escrever ou alterar comportamento de código, siga o ciclo **red → green → refactor**, em **qualquer** camada (front/mid/back/foundation): parser, dispatcher, process, pudo, main/REPL (via teste + smoke) e bugfix, e não só em mid/back.

Conta como escrever código: feature nova, bugfix, hardening de comportamento, mudança de contrato de API interna, e ajuste de parser/dispatcher/process/builtins/pudo/pudod/env/REPL.

Ordem obrigatória:

1. **Red:** escreva ou estenda o teste **primeiro** (acutest em `tests/`, smoke em `tests/smoke/` quando for integração ponta a ponta). Rode e **prove o vermelho** (falha esperada). Sem evidência de vermelho, **não** há licença para implementar produção.
2. **Green:** escreva o mínimo de código de produção para o teste passar, sem refatoração paralela e sem "já deixo genérico".
3. **Refactor:** limpe com a suíte **verde**. Se quebrar, volte ao green antes de seguir.

Exceções, sempre declaradas no commit ou na mensagem e nunca por padrão: doc-only, formatação de comentário sem mudar comportamento, e renomeação mecânica coberta por testes já existentes (rode a suíte mesmo assim). Exploração throwaway em `/var/tmp` **não** vira commit sem antes ter teste.

Ao relatar trabalho de código, diga explicitamente **qual teste ficou vermelho**, **qual comando mostrou isso**, depois **o green** e depois o refactor, se houver. "Implementei e os testes passaram" sem red prévio é processo errado.
