# dio-miniguia-estudos-notebooklm
 Benjamin Graham’s Value Investing Strategies in the Brazilian Market
 
# 📈 Caderno Temático: Benjamin Graham’s Value Investing Strategies in the Brazilian Market

Bem-vindo ao repositório do projeto **Benjamin Graham’s Value Investing Strategies in the Brazilian Market**. Este projeto foi desenvolvido como parte de um desafio prático da DIO, explorando o uso da Inteligência Artificial (Google NotebookLM) como ferramenta de aprendizagem ativa, curadoria de conhecimento e análise de dados focada no mercado financeiro.

---

## 🎯 Contexto e Objetivos

O *Value Investing* (Investimento em Valor), imortalizado por Benjamin Graham no clássico "O Investidor Inteligente", baseia-se na busca por ativos negociados abaixo do seu valor intrínseco. O desafio aqui foi contextualizar essa metodologia secular, criada para o mercado americano, para a realidade da B3 (Bolsa de Valores Brasileira), que possui dinâmicas próprias, como altas taxas de juros e volatilidade política.

**Objetivos de Estudo:**
1. Compreender os fundamentos do Value Investing e como adaptá-los ao cenário econômico brasileiro.
2. Identificar os principais indicadores financeiros (P/L, P/VP, ROE, Dividend Yield) utilizados para encontrar a "Margem de Segurança".
3. Explorar o NotebookLM como um assistente de pesquisa para cruzar informações de múltiplas fontes bibliográficas e relatórios de mercado, extraindo insights estruturados.
4. Documentar a engenharia de prompts necessária para evitar alucinações da IA em temas financeiros técnicos.

---

## 📚 Curadoria de Fontes

Para alimentar o NotebookLM com contexto de alta qualidade e evitar respostas genéricas, os seguintes materiais foram selecionados e carregados na ferramenta:

1. **"7 lições de Benjamin Graham: o investidor inteligente"** [URL]
2. **"A Stock-Picker's Guide to Benjamin Graham's Screening Rules - Portfolio123 Blog"** [URL]
3. **"Ações de Valor versus Ações de Crescimento - fgv eaesp"** [PDF]
4. **"ESTRATÉGIA DE INVESTIMENTO EM BOLSAS DE VALORES PELOS CRITÉRIOS DE BENJAMIN GRAHAM. - Repositorio UFMG"** [PDF]
5. **"Esse número é tão GRANDE que IMAGINAR ele criaria um BURACO NEGRO"** [Youtube]
6. **"Fórmula Benjamin Graham: Cálculo e Método - Investing.com"** [URL]
7. **"Investimento em Valor no Brasil: uma Aplicação Inovadora dos Critérios de Benjamin Graham para Geração de Retornos Anormais | Revista de Educação e Pesquisa em Contabilidade (REPeC)"** [URL] - *Link/DOI: https://doi.org/10.17524/repec.v18i4.3346*
8. **"Investir como Benjamin Graham: 4 dicas essenciais - Banco Carregosa"** [URL] - *Link: www.bancocarregosa.com*
9. **"Journal of Economic & Financial Studies Testing Benjamin Graham's net current asset value model - Semantic Scholar"** [PDF] - *Link/DOI: http://dx.doi.org/10.18533/jefs.v3i01.151*
10. **"NÃO use a FÓRMULA DE GRAHAM para calcular o PREÇO JUSTO de uma AÇÃO"** [Youtube]
11. **"O Investidor Inteligente: entenda a obra de Benjamin Graham - Suno"** [URL] - *Link: https://www.suno.com.br/artigos/o-investidor-inteligente-entenda-a-obra-de-benjamin-graham/*
12. **"O Método mais Simples para Comprar Ações Baratas - Benjamin Graham"** [Youtube]
13. **"O Método de Benjamin Graham para Ações de Valor - ivalor"** [URL] - *Link: https://www.ivalor.com.br/aprenda/categorias/valuation*
14. **"O que é margem de segurança, como calcular e aplicar nos investimentos - Investidor10"** [URL]
15. **"Preço Justo das ações: Graham x Bazin - Investidor10"** [URL]
16. **"Recap Semanal (18/01): Intelligent Investor - Capítulo 20: Margem de Segurança"** [URL] - *Link associado: https://conteudos.xpi.com.br/analistas/xp-private/*
17. **"Senhor Mercado: quem é e como se aproveitar dele? - Investidor Sardinha"** [URL]
18. **"Teste da abordagem de Benjamin Graham para Investidores Defensivos no mercado de ações brasileiro | CAFI - Revistas PUC-SP"** [URL] - *Link/DOI: https://doi.org/10.23925/cafi.71.65982*
19. **"The Intelligent Investor - Edelweiss Mutual Fund"** [PDF]
20. **"The Intelligent Investor - Wikipedia"** [URL] - *Link: https://en.wikipedia.org/w/index.php?title=The_Intelligent_Investor&oldid=1308098949*
---

## 🛠️ Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Trabalhar com IA em finanças exige precisão. Abaixo, documento a evolução do meu raciocínio para extrair os melhores resultados do NotebookLM.

### Teste 1: Busca Inicial (O Prompt Vago)
* **Prompt:** *"Como a estratégia de longo prazo supera a mentira de ganhar dinheiro rapidamente?"*
* **Resultado:** A IA contextualizou o tema fazendo um comparativo direto sobre o questionamento.
* **Cicatriz/Lição:** Foi bem acertiva na resposta, transcrevendo o texto de forma clara e bem compreensível.

### Teste 2: Refinamento com Restrição de Escopo
* **Prompt:** *"Quais são os principais pilares da metodologia de investimento do Benjamin Graham? Lise em tópicos."*
* **Resultado:** Lisotou adequadamente os sete pilares, com uma breve descrição de cada um.

---

## 📖 Miniguia de Estudo (Entrega Final)

### 1. Resumo Estruturado: Value Investing
* **A Filosofia Central:** Comprar ações como se estivesse comprando pedaços de um negócio físico. O foco está nos fundamentos (lucros, patrimônio, dividendos) e não na oscilação diária do gráfico.
* **O Fator "Mr. Market":** O mercado de ações é altamente reativo a notícias políticas e macroeconômicas. O investidor de valor usa essas quedas irracionais (o mau humor do Mr. Market) para comprar boas empresas com desconto.
* **Margem de Segurança:** É a diferença entre o valor real da empresa e o preço de tela. No Brasil, devido à incerteza econômica e juros altos, a exigência de margem de segurança deve ser mais rigorosa do que em mercados maduros.
* **Filtros Clássicos Adaptados:**
  * **P/L (Preço/Lucro):** Graham sugeria no máximo 15. No Brasil, investidores costumam buscar P/L abaixo de 10 em setores tradicionais (bancos, energia).
  * **P/VP (Preço/Valor Patrimonial):** Graham sugeria até 1.5. Ações negociadas abaixo de 1 (P/VP < 1) indicam que o mercado está pagando menos do que o patrimônio líquido da empresa.
  * **Dividendos consistentes:** Um histórico de resiliência e distribuição de lucros.

### 2. Glossário de Conceitos
| Termo | Definição Rápida |
| :--- | :--- |
| **Value Investing** | Estratégia de investimento focada em comprar ações negociadas abaixo do seu valor intrínseco. |
| **Valor Intrínseco** | O valor "justo" ou real de uma empresa, calculado com base nos seus fundamentos e fluxo de caixa. |
| **P/L (Preço/Lucro)** | Indica quantos anos o investidor levaria para reaver o capital investido se o lucro da empresa se mantivesse constante. |
| **P/VP (Preço/Valor Patrimonial)** | Compara o preço da ação no mercado com o patrimônio contábil da empresa. |
| **Mr. Market** | Alegoria criada por Graham para descrever o mercado financeiro como um sócio maníaco-depressivo que oferece preços irracionais todos os dias. |
| **Custo de Oportunidade** | O rendimento garantido que o investidor abre mão na Renda Fixa (ex: Tesouro Selic) para tomar o risco na Renda Variável. |
---
*Projeto desenvolvido para o Desafio de Projeto da DIO.*
