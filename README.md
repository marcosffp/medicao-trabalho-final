<img width="1600" style="height:auto; border-radius: 12px;" alt="banner" src="image/banner.png" />

# 📊 Assistentes de IA e Produtividade Percebida: Survey e Dashboard

> Survey com desenvolvedores no Brasil sobre o uso de assistentes de IA generativa e a produtividade percebida, com um dashboard que lê a exportação bruta do formulário e recalcula toda a análise estatística.

**Curso:** Engenharia de Software
**Disciplina:** Medição e Experimentação em Engenharia de Software (PUC Minas, 2º/2026)
**Trabalho:** Trabalho final, Parte 1 (protocolo) e Parte 2 (coleta, análise e defesa)
**Integrantes:** Bernardo Alvim, Brenda Evers, Gabriel Nogueira, Gabriela e Marcos

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Dados-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-Estatística-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Gráficos-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)

🔗 **Dashboard no ar:** https://survey-ia-medicao-es.streamlit.app/

---

## Sumário

- [Contexto e objetivo](#-contexto-e-objetivo)
- [Questões de pesquisa](#-questões-de-pesquisa)
- [Amostra e coleta](#-amostra-e-coleta)
- [Resultados](#-resultados)
- [Como executar](#️-como-executar)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Reprodutibilidade e integridade](#-reprodutibilidade-e-integridade)
- [Limitações](#️-limitações)
- [Privacidade](#-privacidade)
- [Referências bibliográficas](#-referências-bibliográficas)

---

## 🎯 Contexto e objetivo

O estudo segue o modelo GQM (*Goal, Question, Metric*) e tem como objetivo **caracterizar** o uso de assistentes de IA generativa em atividades de desenvolvimento de software, com respeito à **produtividade percebida**, do ponto de vista de desenvolvedores que trabalham no Brasil em emprego, estágio ou trabalho autônomo.

O que se mede é **percepção por autorrelato**, não produtividade objetiva. Métricas como linhas de código ou *pull requests* por pessoa-mês ficam distorcidas quando parte do código é gerada por IA. A produtividade percebida (PP) vem de cinco itens Likert de 5 pontos sobre rapidez, qualidade e esforço (PP1 a PP5, com o item de esforço invertido) e é resumida pela mediana dos itens (PP_med), em que 3 é o ponto neutro. As conclusões tratam de associação e nunca de causalidade, porque o desenho é transversal.

---

## 🔬 Questões de Pesquisa

**RQ1.** A produtividade percebida dos usuários de assistentes de IA difere do ponto neutro da escala? Usa o teste do sinal bicaudal, e os empates em PP_med = 3 ficam fora do teste.

**RQ2.** A frequência de uso de assistentes de IA está associada à produtividade percebida? Usa a correlação de Spearman entre a frequência de uso nos últimos 3 meses e PP_med.

**RQ3.** A produtividade percebida está associada ao tempo de experiência do desenvolvedor? Usa a correlação de Spearman entre os anos de atuação e PP_med.

As hipóteses e os testes foram fixados no protocolo antes da coleta. Os três testes confirmatórios recebem correção de Holm para comparações múltiplas, e cada um relata tamanho de efeito com intervalo de confiança.

---

## 👥 Amostra e coleta

A amostragem é não probabilística, por conveniência com bola de neve, com divulgação direta e em redes profissionais. Quem não usa assistentes de IA, quem não atua em desenvolvimento e quem não consentiu é encerrado no formulário. O formulário tem ainda uma pergunta de atenção (AT1) que filtra respostas feitas sem leitura.

| Etapa | n |
|---|---:|
| Respostas recebidas | 90 |
| Inelegíveis (T1 = não) | 11 |
| Descartadas (falha na pergunta de atenção AT1) | 10 |
| **Válidas** | **69** |

A coleta foi de 13 a 19/11/2026, no Google Formulários, e superou o mínimo de 50 respostas válidas definido no protocolo. A margem de erro é de ±11,8 p.p. no pior caso (p = 0,5, n = 69), e serve apenas como referência de precisão, já que a amostra não é probabilística.

---

## 📈 Resultados

| Questão | Teste | Resultado | Leitura |
|---|---|---|---|
| RQ1 | Sinal exato | 55 acima do neutro, 1 abaixo, 13 empates (n efetivo 56), p ≈ 1,6·10⁻¹⁵ | A percepção fica acima do neutro: 79,7% dos usuários têm PP_med ≥ 4 |
| RQ2 | Spearman | ρ = 0,367, p = 0,0019 (Holm 0,0038) | Associação positiva de efeito médio entre frequência de uso e PP |
| RQ3 | Spearman | ρ = 0,058, p = 0,637 | Inconclusivo, o que não significa ausência de efeito |

A consistência interna da escala de produtividade ficou em **α de Cronbach = 0,675** (IC 95% de 0,55 a 0,77), abaixo do 0,70 definido antes da coleta. O valor sobe para 0,697 sem o item PP5, e cai para 0,394 se o item invertido não for recodificado. Esse limite está declarado no dashboard e nas limitações.

Os resultados valem apenas para esta amostra. Não se deve ler "a IA aumenta a produtividade", e sim "a produtividade **percebida** é maior nesta amostra".

O dashboard também mostra o funil de elegibilidade, os itens Likert em barras divergentes, a confiabilidade da escala, filtros por segmento (leitura exploratória), a tabela de consistência entre protocolo e execução e o log de desvios.

---

## ⚙️ Como Executar

Requer Python 3.12 ou superior. Na raiz do projeto:

```sh
python3 -m venv .venv
.venv/bin/pip install -r dashboard/requirements.txt
.venv/bin/streamlit run dashboard/app.py
```

O dashboard abre no navegador e encontra sozinho o arquivo `Respostas - … (COLETA).xlsx` na raiz. Também aceita outro CSV ou XLSX enviado na barra lateral, ou a variável de ambiente `SURVEY_DATA`. Os detalhes estão em `dashboard/README.md`.

### Só a análise, sem interface

O módulo `dashboard/analise.py` não depende do Streamlit e pode ser usado direto:

```sh
cd dashboard
../.venv/bin/python -c "import analise as a, json; \
f='../Respostas - Uso de assistentes de IA no desenvolvimento de software (COLETA).xlsx'; \
d=a.preparar(a.ler_arquivo(f,f), json.load(open('codificacao_outra.json'))); \
[print(r.rq, r.p, r.p_holm, r.efeito) for r in a.testes_confirmatorios(d.validas)]"
```

### Conferência independente

Dois scripts recalculam os resultados usando só `openpyxl` e a biblioteca padrão, sem o código do dashboard:

```sh
python3 dashboard/conferencia_alfa.py   # alfa de Cronbach
python3 dashboard/conferencia_rqs.py    # RQ1, RQ2 e RQ3
```

---

## 🗂️ Estrutura do Repositório

| Caminho | Conteúdo |
|---|---|
| `protocolo/` | Protocolo da Parte 1 (v5, PDF entregue no Canvas e `.md`) |
| `Respostas - … (COLETA).xlsx` | Exportação bruta do formulário, não editada. Hash em `SHA256SUMS.txt` |
| `dashboard/app.py`, `analise.py` | Interface e estatística (regras de elegibilidade, descarte, testes, alfa) |
| `dashboard/desvios.md`, `consistencia.md`, `limitacoes.md` | Desvios, tabela protocolo × execução e limitações, exibidos na página de metodologia |
| `dashboard/codificacao_outra.json` | Codificação das respostas "Outra" de P4 e P5 |
| `docs/codebook.md` | Itens, variáveis, escalas e codificação |
| `docs/regras_de_limpeza.md` | Critérios de encerramento e descarte |
| `docs/evidencias/` | Prints datados (Canvas e divulgação, em `divulgacao/`) e revisão de privacidade |
| `docs/ENTREGA.md` | Pacote de entrega e verificação final |
| `docs/dashboard_offline.pdf` | Plano B offline: capturas das 8 abas do dashboard |
| `docs/defesa.md` | Roteiro da defesa, respostas-chave da arguição e cenários |
| `image/` | Banner do projeto e banner institucional do rodapé |

---

## 🔐 Reprodutibilidade e Integridade

O arquivo bruto nunca é alterado. A limpeza acontece em memória, por regras explícitas descritas em `docs/regras_de_limpeza.md`, e o dashboard recalcula tudo a cada carga.

Para conferir o hash da exportação, rode o comando abaixo. O resultado deve coincidir com o registrado em `SHA256SUMS.txt`.

```sh
shasum -a 256 "Respostas - Uso de assistentes de IA no desenvolvimento de software (COLETA).xlsx"
```

Permutações e *bootstrap* usam a semente 20261109, então os números se repetem a cada execução.

---

## ⚠️ Limitações

A amostra é de conveniência, então os resultados não se generalizam para todos os desenvolvedores do Brasil. Os dados são autorrelato, sujeitos a viés de desejabilidade e de autosseleção. O alfa de Cronbach ficou abaixo do limite planejado, e a evidência de alguns canais de divulgação está incompleta. Todos os desvios em relação ao protocolo (D1 a D8) e as ameaças à validade estão detalhados em `dashboard/desvios.md` e `dashboard/limitacoes.md`.

---

## 🔒 Privacidade

O formulário não coletou nome, e-mail nem IP. A revisão de privacidade, inclusive a avaliação sobre manter a base bruta em repositório público, está em `docs/evidencias/REVISAO_PRIVACIDADE.md`.

---

## 📚 Referências Bibliográficas

BASILI, V. R.; CALDIERA, G.; ROMBACH, H. D. **The Goal Question Metric Approach**. Encyclopedia of Software Engineering, Wiley, 1994.

COHEN, J. **Statistical Power Analysis for the Behavioral Sciences**. 2. ed. Hillsdale: Lawrence Erlbaum Associates, 1988.

KITCHENHAM, B. A.; PFLEEGER, S. L. **Personal Opinion Surveys**. In: SHULL, F.; SINGER, J.; SJØBERG, D. I. K. (org.). Guide to Advanced Empirical Software Engineering. London: Springer, 2008.

---

<div align="center">
  <img width="70%" alt="pucminas" src="image/banner-institucional.svg"/>
</div>
<p align="center">Fonte do banner: <a href="https://github.com/joaopauloaramuni">João Paulo Carneiro Aramuni</a></p>

---
