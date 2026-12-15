# sac_qa_kit

[![quality-gate](https://github.com/igorhiroshii/ProjetoA3_Garantia-da-Qualidade-de-Software/actions/workflows/quality-gate.yml/badge.svg)](https://github.com/igorhiroshii/ProjetoA3_Garantia-da-Qualidade-de-Software/actions/workflows/quality-gate.yml)

Auditoria de qualidade do **Django-Helpdesk 2.6.2** em um SAC omnichannel fictício (varejo, telecom e energia, bancos).
Projeto A3 de Gestão e Qualidade de Software 2026/2, trilha "sistema existente".

## O achado central

O Django-Helpdesk passa com **720 testes e 91,3% de cobertura**. O comando de escalonamento (`escalate_tickets`) tem **100% de cobertura de ramos** e mesmo assim esconde **4 defeitos reais**. No total encontramos 9 defeitos, e cada um está fixado por um teste `xfail` estrito: se alguém corrigir o código, o teste avisa e a suíte quebra de propósito.

Em volta disso, construímos:

| Frente | Resultado |
| --- | --- |
| Testes além da cobertura | mutação, propriedades com Hypothesis, fuzzing e 9 defeitos fixados por 11 testes `xfail(strict=True)` |
| TDD no prazo de arrependimento do CDC | ciclo red, green, refactor em `sac_omnichannel/cdc.py`, com 12 testes |
| Triagem de chamados com IA e guardrails | falsos negativos críticos de 21 para 1 e injeções obedecidas de 2 para 0, em 52 casos de ouro |
| Mutação na triagem | `triage.py` de 199/345 para 291/298 mutantes mortos (97,7%) |
| Quality gate no GitHub Actions | lint, testes, mutação e gate da triagem, com a `main` protegida |

O relatório completo, com os 10 entregáveis, está em [`RELATORIO.md`](RELATORIO.md).

## O que tem aqui

| Pasta | Conteúdo |
| --- | --- |
| `seed/` | ambiente fictício: 7 filas, usuários, casos de borda e picos (`seed_sac_omnichannel.py`) |
| `sac_omnichannel/` | extensão nossa: prazo de arrependimento do CDC, feita em TDD |
| `triage/` | triagem de urgência com guardrails, conjunto de ouro, métricas e avaliação |
| `tests/` | testes de defeito (`xfail` estrito), propriedades, fuzz e BDD em português |
| `ci/` | catracas de cobertura, mutação e triagem, e hook de commit |
| `.github/` | workflow do quality gate, CODEOWNERS e modelo de PR |
| `results/` | saídas do mutmut, cobertura base e avaliação da triagem |

## Como rodar

Requer Python 3.12 ou superior. Exemplos abaixo para PowerShell (Windows). No Linux ou macOS, use `source .venv/bin/activate` e troque `\` por `/`.

**1. Ambiente**

```powershell
python -m venv .venv
Set-ExecutionPolicy -Scope Process Bypass   # só se o PowerShell bloquear scripts
.\.venv\Scripts\Activate.ps1
pip install pytest pytest-cov pytest-bdd pytest-django hypothesis freezegun djangorestframework mock factory-boy
```

**2. Testes que não dependem do Helpdesk** (TDD do CDC)

```powershell
python -m pytest tests\test_cdc_arrependimento.py -q        # esperado: 12 passed
```

**3. Gate da triagem com IA**

```powershell
$env:PYTHONUTF8="1"
python -m triage.rodar_avaliacao --gate --conhecidas ci\gate_conhecido.json --saida $env:TEMP\av.json
# esperado na última linha: GATE: APROVADO (6 violações, 6 já conhecidas)
```

**4. Defeitos do Django-Helpdesk** (precisam do código auditado ao lado)

```powershell
git clone https://github.com/django-helpdesk/django-helpdesk.git
git -C django-helpdesk checkout 7154322
pip install -e .\django-helpdesk

cd django-helpdesk
$env:DJANGO_SETTINGS_MODULE="tests.test_settings"; $env:PYTHONPATH="src;."
python -m pytest ..\tests\test_a3_escalation.py ..\tests\test_a3_security_perf.py ..\tests\test_a3_workflow_properties.py ..\tests\test_a3_mutation_killers.py -p no:cacheprovider --no-cov -q -W ignore -rx
# esperado: 25 passed, 11 xfailed
cd ..
Remove-Item Env:DJANGO_SETTINGS_MODULE, Env:PYTHONPATH   # limpe antes de rodar os outros testes
```

**5. Mutação** (mutmut não roda em Windows nativo; use Linux, WSL ou o próprio GitHub Actions)

```bash
pip install mutmut==3.8.1
mutmut run --max-children 4
mutmut results --all true | python ci/checar_mutacao.py --equivalentes ci/mutantes_equivalentes.json --minimo 0.95
```

## O pipeline

O workflow [`quality-gate.yml`](.github/workflows/quality-gate.yml) roda em cada pull request e em cada push na `main`:

- `lint-e-seguranca`: ruff e bandit.
- `testes-de-unidade`: testes sem banco, com cobertura de ramo.
- `testes-de-integracao`: suíte original do Helpdesk (720 testes), testes A3 com `xfail` estrito e catraca de cobertura em `ci/cobertura_minima.json`.
- `gate-da-triagem`: trava qualquer violação nova da triagem com IA.
- `mutacao`: mutação em `triage.py` e `cdc.py`, com mínimo de 0,95 e descontando os mutantes equivalentes listados em `ci/mutantes_equivalentes.json`.
- `quality-gate`: job que agrega os portões e é o **único check exigido** na `main`.
- `entrega-em-homologacao`: empacotamento, com aprovação manual no ambiente.

A `main` exige pull request, 1 aprovação, o check `quality-gate` verde e histórico linear. Toda semana roda também a mutação pesada do Helpdesk (apenas agendada).

## Como contribuir

1. Branch curta a partir da `main` (`feat/...`, `fix/...`), com no máximo 2 dias de vida.
2. Commits no padrão Conventional Commits (`cp ci/hooks/commit-msg .git/hooks/commit-msg`).
3. Pull request com o modelo de `.github/pull_request_template.md`; o check `quality-gate` precisa estar verde.
4. Corrigiu um defeito conhecido? Remova o `xfail` do teste dele, senão o build quebra de propósito.

## Versionamento

SemVer em tags `vMAJOR.MINOR.PATCH`. O histórico de mudanças está em [`CHANGELOG.md`](CHANGELOG.md).

## Limites

- O SAC é fictício e a IA usada nos testes é roteirizada, não um LLM real.
- Os 52 casos de ouro foram rotulados por uma pessoa só.
- O ganho de `user.py` na mutação está superestimado: 3 dos 4 sobreviventes já morriam com a suíte completa.
- A guarda da triagem manda de 42% a 62% dos chamados para revisão humana.
- A homologação não tem servidor real de destino e o DORA tem um único ponto de medição.
- A regra do prazo do CDC (7 dias corridos, sem prorrogação) é premissa do grupo, sem validação jurídica.

Detalhes e fontes de cada número no [`RELATORIO.md`](RELATORIO.md).
