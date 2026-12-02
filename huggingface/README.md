---
license: cc-by-4.0
language:
- pt
pretty_name: Gabaritos oficiais do REVALIDA, ENAMED e ENARE
tags:
- medical
- medicine
- revalida
- enamed
- enare
- brazil
- exam
size_categories:
- 1K<n<10K
configs:
- config_name: default
  data_files: gabaritos.csv
---

# Gabaritos oficiais do REVALIDA, ENAMED e ENARE

Base aberta com o **gabarito oficial de cada questão** das provas anteriores do **REVALIDA** (Inep), do **ENAMED** (Inep) e do **ENARE** (Ebserh), com a **grande área, o tema e o assunto** de cada questão e o link para a questão completa.

Mantida pelo [QuestõesMED PRO](https://questoesmedpro.com.br). Este é um espelho: a versão atualizada todo dia, sozinha, fica no [GitHub](https://github.com/victordahorareis-prog/gabaritos-revalida-enamed-enare).

## Arquivos

| Arquivo | Formato |
|---|---|
| `gabaritos.csv` | CSV (UTF-8, separado por vírgula) |
| `gabaritos.json` | JSON (lista com um objeto por questão) |

## Colunas

| Coluna | O que é | Exemplo |
|---|---|---|
| `prova` | nome da prova | `REVALIDA 2025.1` |
| `banca` | REVALIDA, ENAMED ou ENARE | `REVALIDA` |
| `ano` | ano da prova | `2025` |
| `edicao` | edição | `2025.1` |
| `numero` | número da questão no caderno | `12` |
| `gabarito` | alternativa correta do gabarito oficial (vazio se anulada) | `C` |
| `anulada` | `sim` se a questão foi anulada | `nao` |
| `grande_area` | Clínica Médica, Cirurgia, Pediatria, Ginecologia e Obstetrícia ou Medicina Preventiva | `Pediatria` |
| `tema` | tema da questão | `Neonatologia` |
| `assunto` | assunto dentro do tema | `Icterícia neonatal` |
| `url` | página da questão com enunciado, alternativas e gabarito | `https://questoesmedpro.com.br/questoes/...` |

Quando a mesma questão caiu em duas provas (por exemplo, ENAMED e REVALIDA com o mesmo caderno), ela aparece uma vez em cada prova e as duas linhas levam à mesma página.

## Para que serve

- Conferir o gabarito oficial de qualquer prova anterior.
- Ver quais temas e grandes áreas mais caem em cada prova.
- Montar testes de modelos de IA em medicina em português (o enunciado completo está no link de cada questão).

## Fontes

- Gabaritos: gabaritos oficiais publicados pelo Inep (REVALIDA e ENAMED) e pela Ebserh (ENARE).
- Grande área, tema e assunto: classificação do QuestõesMED PRO.

## Licença e como citar

[CC BY 4.0](LICENSE): pode usar, copiar e adaptar, inclusive para fins comerciais, desde que cite a fonte com o link:

> QuestõesMED PRO. *Gabaritos oficiais do REVALIDA, ENAMED e ENARE*. https://questoesmedpro.com.br

```bibtex
@misc{questoesmedpro_gabaritos,
  title  = {Gabaritos oficiais do REVALIDA, ENAMED e ENARE},
  author = {{QuestõesMED PRO}},
  url    = {https://questoesmedpro.com.br},
  note   = {https://github.com/victordahorareis-prog/gabaritos-revalida-enamed-enare}
}
```

## Mais

- [Gabarito REVALIDA](https://questoesmedpro.com.br/gabarito-revalida), [ENAMED](https://questoesmedpro.com.br/gabarito-enamed) e [ENARE](https://questoesmedpro.com.br/gabarito-enare), prova por prova
- [Temas mais cobrados no REVALIDA](https://questoesmedpro.com.br/temas)
- [Questões anuladas do REVALIDA](https://questoesmedpro.com.br/questoes-anuladas-revalida)
- [Simulado REVALIDA grátis (100 questões)](https://questoesmedpro.com.br/simulado-revalida)

---

**English summary:** official answer keys for past Brazilian medical licensing exams (REVALIDA and ENAMED by Inep, ENARE by Ebserh), one row per question, with subject area, topic, subtopic and a link to the full question (statement and options) at questoesmedpro.com.br. Updated daily. License: CC BY 4.0.
