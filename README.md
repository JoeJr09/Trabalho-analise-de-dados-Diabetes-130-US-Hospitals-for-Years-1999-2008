# Análise Exploratória: Previsão de Readmissão Hospitalar (Diabetes 130-US Hospitals)

Este repositório contém o Trabalho Final Prático da disciplina de Novas Tecnologias, ministrada pelo Prof. William Malvezzi. 

O projeto consiste em uma análise de dados ponta a ponta utilizando **Python e Pandas** para investigar os fatores clínicos e demográficos que levam à readmissão precoce (em menos de 30 dias) de pacientes diabéticos.

---

## Objetivo do Projeto

Aplicar técnicas de limpeza, transformação e análise exploratória de dados (EDA) para identificar padrões de risco em pacientes hospitalizados. O objetivo final é construir o perfil do paciente de alto risco, auxiliando na formulação de hipóteses para futuras predições com Machine Learning.

---

## Tecnologias Utilizadas

* **Linguagem:** Python 3
* **Manipulação de Dados:** Pandas, NumPy
* **Visualização:** Matplotlib, Seaborn
* **Ambiente:** Google Colab / Jupyter Notebook

---

## Perguntas de Negócio Respondidas

Durante a análise exploratória, respondemos a 8 perguntas cruciais utilizando agrupamentos, tabelas pivô e cruzamento de variáveis:

1. Qual é a taxa de readmissão em menos de 30 dias e como varia por faixa etária?
2. Pacientes com maior número de diagnósticos têm internações mais longas?
3. Como o uso de insulina (aumento/redução) está associado ao tempo de permanência?
4. Quais especialidades médicas tratam a maioria dos pacientes diabéticos?
5. Como as faixas de tempo de internação afetam as taxas de readmissão?
6. Existe relação entre polifarmácia (número de medicamentos) e readmissão?
7. Qual é o perfil exato do paciente de alto risco?
8. Como tratar valores ausentes e dados inconsistentes na base original?

---

## Principais Insights e Conclusões

* **O Perfil de Alto Risco:** O paciente com maior chance de retornar ao hospital em menos de 30 dias é aquele com histórico prévio severo (múltiplas internações anteriores), que fica internado entre 4 e 6 dias e consome uma alta carga medicamentosa (polifarmácia).
* **O Risco da Calibração:** Mudanças na dosagem de insulina (aumentos ou reduções) retêm o paciente por mais tempo no leito em comparação aos pacientes estabilizados, evidenciando o impacto do descontrole glicêmico.
* **Efeito Acumulativo:** O tempo prolongado de internação está fortemente correlacionado com o aumento do número de medicamentos prescritos (chegando a ultrapassar 20 medicamentos em internações longas).

---

## Como Executar o Projeto

1. Clone este repositório para sua máquina local:
   ```bash
   git clone [https://github.com/JoeJr09/nome-do-seu-repositorio.git](https://github.com/JoeJr09/nome-do-seu-repositorio.git)
Certifique-se de ter as bibliotecas necessárias instaladas:

Bash
pip install pandas numpy matplotlib seaborn
Abra o arquivo Trabalho_2_Malvezzi.ipynb no Jupyter Notebook, VS Code ou faça o upload para o Google Colab.

Execute as células sequencialmente para reproduzir a limpeza, os gráficos e a matriz de correlação.

📂 Estrutura do Repositório
Trabalho_2_Malvezzi.ipynb: Notebook principal com todo o código fonte, análises e outputs visuais.

README.md: Documentação do projeto.

Desenvolvido como requisito acadêmico para avaliação em Novas Tecnologias.


**Dica rápida:** Lembre-se apenas de trocar o `nome-do-seu-repositorio` no bloco de código "
