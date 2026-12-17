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

### Principais resultados
- **Frequência importa, principalmente para a força:** a correlação entre presença e ganho de flexões é **+0,51**. Alunos com presença alta (92%) reduziram **3,8 p.p.** de gordura, contra **2,5 p.p.** dos de presença baixa (59%).
- **Emagrecimento teve a maior redução de gordura** (**-4,0 p.p.** e **-7,0 kg** em média). Alunos de hipertrofia ganharam peso, mas também reduziram gordura, o que indica ganho de massa muscular.
- **Cuidado com comparações diretas:** o plano de 3x/semana parece trazer menos resultado, mas concentra 9 dos 12 alunos de hipertrofia. O objetivo é uma variável de confusão.
- **5 alunos têm presença abaixo de 58%**, e são os que têm mais risco de abandonar.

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
✅ Semana 2 concluída: limpeza, evolução dos alunos e análise de frequência.
✅ Week 2 done: cleaning, student progress and attendance analysis.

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

### Key findings
- **Attendance matters, especially for strength:** the correlation between attendance and push-up gains is **+0.51**. High-attendance students (92%) cut **3.8 pp** of body fat, vs. **2.5 pp** for low-attendance students (59%).
- **Weight loss students had the largest body fat reduction** (**-4.0 pp** and **-7.0 kg** on average). Muscle-gain students gained weight but also cut body fat, pointing to muscle gain.
- **Beware of direct comparisons:** the 3x/week plan seems to deliver fewer results, but it holds 9 of the 12 muscle-gain students. The goal is a confounding variable.
- **5 students have attendance below 58%** and are the most at risk of dropping out.

### Tools
Python · pandas · matplotlib · Jupyter

### Status
✅ Semana 1 concluída: exploração inicial e limpeza dos dados.
✅ Week 1 done: initial data exploration and cleaning.
✅ Semana 2 concluída: limpeza, evolução dos alunos e análise de frequência.
✅ Week 2 done: cleaning, student progress and attendance analysis.
