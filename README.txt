Marketing A/B Test — Análise Estatística Orientada à Decisão

Visão Geral
Este projeto apresenta uma análise completa de um experimento A/B em marketing digital, com o objetivo de avaliar se a exposição a anúncios gera impacto estatisticamente significativo na taxa de conversão de usuários.

Mais do que comparar métricas, o foco do projeto é demonstrar **rigor estatístico**, **pensamento analítico orientado a negócio** e **capacidade de transformar dados em recomendações acionáveis**.

---

Contexto de Negócio
A empresa realiza campanhas de marketing digital e deseja responder à seguinte pergunta estratégica:

> **Exibir anúncios aumenta a taxa de conversão de usuários de forma significativa e sustentável?

Para isso, os usuários foram divididos em:
- **Grupo Controle (PSA):** não expostos a anúncios  
- **Grupo Teste (Ad):** expostos a anúncios  

Além do impacto direto dos anúncios, o projeto também investiga:
- Influência do dia da semana
- Influência do horário de exposição
- Possíveis efeitos de saturação de anúncios

---

Objetivos
- Avaliar o impacto causal da exposição a anúncios na conversão
- Quantificar o *lift* incremental de conversão
- Analisar padrões temporais de comportamento
- Investigar efeitos de saturação relacionados ao volume de anúncios
- Traduzir resultados estatísticos em recomendações de negócio

---

Metodologia Analítica
O projeto segue uma abordagem estruturada e profissional:

1. **Análise Exploratória de Dados (EDA)**
   - Validação de qualidade dos dados
   - Entendimento das variáveis e distribuição

2. **Definição explícita de hipóteses**
   - Hipótese nula e alternativa claramente estabelecidas

3. **Testes Estatísticos**
   - Teste de Proporções (Z-test) para comparação de taxas de conversão
   - Intervalos de confiança para mensuração do impacto
   - Regressão logística para controle de variáveis adicionais
   - Análises complementares por dia, hora e volume de anúncios

4. **Visualização e Interpretação**
   - Gráficos orientados à tomada de decisão
   - Comunicação clara dos resultados

---

Principais Métricas
- Taxa de conversão
- Lift incremental
- Conversão por grupo experimental
- Conversão por faixa de exposição a anúncios
- Conversão por dia da semana e horário

---

Principais Insights
- Usuários expostos a anúncios apresentam taxa de conversão superior ao grupo controle
- A diferença observada é estatisticamente significativa
- Existe evidência de **saturação de anúncios** após determinado volume de exposição
- Variáveis temporais (dia e hora) influenciam o comportamento de conversão
- Análises multivariadas ajudam a evitar conclusões enviesadas

---

Recomendações de Negócio
- Otimizar o volume de anúncios para maximizar conversão sem gerar saturação
- Priorizar campanhas em dias e horários com maior eficiência
- Utilizar experimentos contínuos como base para decisões de investimento em mídia
- Integrar os resultados a dashboards executivos para acompanhamento recorrente

---

Tecnologias Utilizadas
- **Python** (pandas, numpy, scipy, statsmodels)
- **Estatística aplicada e testes de hipóteses**
- **Visualização de dados** (matplotlib, seaborn)
- **Git & versionamento**
- Estrutura preparada para integração com **SQL** e **BI**
