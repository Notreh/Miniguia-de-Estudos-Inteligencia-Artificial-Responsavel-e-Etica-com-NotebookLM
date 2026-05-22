# 📘 Miniguia de Estudos: Inteligência Artificial Responsável e Ética com NotebookLM

Bem-vindo ao repositório do projeto prático desenvolvido para o desafio de projeto da **Digital Innovation One (DIO)**. O objetivo deste repositório é demonstrar o uso do **Google NotebookLM** como uma ferramenta de aprendizagem ativa, documentando todo o processo de curadoria de fontes, engenharia de prompts e consolidação do conhecimento.

---

## 🎯 Contexto e Objetivos

Com o avanço acelerado da Inteligência Artificial Genética e de modelos de linguagem, a discussão sobre a ética, vieses e responsabilidade no desenvolvimento de software tornou-se crucial. 

**Objetivos de Estudo:**
* Compreender os pilares fundamentais da IA Responsável (Equidade, Confiabilidade, Privacidade, Transparência).
* Identificar como mitigar vieses em modelos de Machine Learning.
* Criar um guia prático de consulta rápida para o desenvolvimento de soluções tecnológicas éticas.

---

## 📚 Curadoria de Fontes

Para alimentar o NotebookLM e garantir respostas precisas e fundamentadas, foram selecionadas as seguintes fontes abertas:

1. **[UNESCO]** [Recomendação sobre a Ética da Inteligência Artificial](https://unesdoc.unesco.org/ark:/48223/pf0000381115) - Documento global com princípios norteadores.
2. **[Microsoft Research]** [Microsoft Responsible IA Standard v2](https://query.prod.cms.rt.microsoft.com/cms/api/am/binary/RE50K88) - Framework prático corporativo para implementação de IA ética.
3. **[NIST]** [Artificial Intelligence Risk Management Framework (AI RMF 1.0)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) - Diretrizes para gerenciamento de riscos em sistemas de IA.

---

## 🛠️ Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Esta seção documenta a evolução das interações com o NotebookLM, mostrando o raciocínio crítico para extrair o melhor da ferramenta.

### Prompt 1: Abordagem Direta (Genérico)
* **O que foi perguntado:** `O que é IA responsável?`
* **Resultado:** A IA gerou uma resposta conceitual correta, mas muito superficial e baseada apenas no senso comum, sem citar os documentos de forma aprofundada.
* **Cicatrização / Correção:** O NotebookLM brilha quando você o força a usar as fontes carregadas. O prompt precisava de restrições.

### Prompt 2: Engenharia de Prompt com Restrição de Contexto (Evoluído)
* **O que foi perguntado:** 
  
```text
  Com base estrita nos documentos da UNESCO e do NIST que foram carregados, crie uma tabela comparativa destacando os pontos de convergência e divergência sobre o conceito de 'Transparência' em sistemas de IA. Cite a página ou a seção da fonte para cada argumento.
