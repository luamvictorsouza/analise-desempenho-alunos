# Análise de Desempenho de Alunos | Student Performance Analysis

🇧🇷 [Português](#português) · 🇬🇧 [English](#english)

---

## Português

### Sobre o projeto
Análise da evolução física de alunos de treinamento personalizado: composição corporal, testes físicos e frequência aos treinos. O objetivo é responder perguntas que um personal trainer faz no dia a dia com dados, não com impressões.

> Os dados são **simulados** e não representam pessoas reais.

### Perguntas de negócio
1. Quais alunos evoluem mais rápido, e o que eles têm em comum?
2. A frequência aos treinos influencia os resultados?
3. Os resultados variam conforme o objetivo (emagrecimento, hipertrofia etc.)?
4. Quais alunos estão em risco de abandonar (queda de frequência)?

### Dados
| Arquivo | Conteúdo |
|---|---|
| `dados/alunos.csv` | Cadastro: idade, sexo, objetivo, plano e data de início |
| `dados/avaliacoes.csv` | Reavaliações a cada ~60 dias: peso, % de gordura, massa magra, cintura e flexões |
| `dados/frequencia.csv` | Treinos previstos x realizados por mês |

### Ferramentas
Python · pandas · matplotlib · Jupyter

### Estrutura
```
├── dados/        # arquivos CSV
├── notebooks/    # análises passo a passo
├── imagens/      # gráficos gerados
└── README.md
```

### Status
✅ Semana 1 concluída: exploração inicial e limpeza dos dados.
✅ Week 1 done: initial data exploration and cleaning.

---

## English

### About
An analysis of how personal training students progress physically: body composition, fitness tests and training attendance. The goal is to answer the questions a personal trainer asks every day using data instead of gut feeling.

> The data is **simulated** and does not represent real people.

### Business questions
1. Which students improve fastest, and what do they have in common?
2. Does training attendance affect results?
3. Do results differ by goal (weight loss, muscle gain, etc.)?
4. Which students are at risk of dropping out (falling attendance)?

### Data
| File | Contents |
|---|---|
| `dados/alunos.csv` | Profile: age, sex, goal, plan and start date |
| `dados/avaliacoes.csv` | Reassessments every ~60 days: weight, body fat %, lean mass, waist and push-ups |
| `dados/frequencia.csv` | Planned vs. completed sessions per month |

### Tools
Python · pandas · matplotlib · Jupyter

### Status
🚧 In progress: week 1, initial data exploration.
