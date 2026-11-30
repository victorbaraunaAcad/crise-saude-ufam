# Storytelling com dados: Crise e Saúde

## 1. Identificação
- Membros: Leonardo Brandão do Amarante (22551724), Victor Henrique Maia Baraúna (22554381), Pedro Vinicius Weil Montenegro (22551161), Gabriel Conceição dos Santos (22551152)
- Tema da base: seca e enchente no Amazonas e no Rio Grande do Sul (2022–2024) e internações por doenças ligadas à água (SIH, SIM e SINAN/DATASUS), com perfil socioeconômico dos municípios (IBGE)
- Houve ampliação da base? Sim. **Ampliação 1:** municípios atingidos por seca ou enchente, com data e tipo (Atlas Digital de Desastres / S2iD, 2.117 registros). **Ampliação 2:** SIH do AM em 2022 e do RS em 2022–2023, os dois meses do AM ausentes na coleta (mar/2023 e fev/2024), SIM e SINAN 2022–2023, como anos de referência
- Link do vídeo (não listado):

## 2. Pergunta, persona e Big Idea
- **Pergunta norteadora:** É possível prever se um município terá um mês com internações por doenças ligadas à água acima do seu normal, a partir do tipo de crise (seca ou enchente), do tempo desde o início do evento e do perfil socioeconômico do município?
- **Persona:** um jovem de 20 e poucos anos, não técnico, que acompanhou a seca do Rio Negro e a enchente do RS pelo jornal e pelas redes, mas nunca pensou no que acontece com a saúde depois que a notícia sai do ar
- **Big Idea final:** Quando a água sobra, o hospital sai do normal duas vezes mais, seja o município rico ou pobre: quem decide quem adoece primeiro é o tipo de crise, não a renda, e a leptospirose chega antes, pesando mais em crianças e idosos.
  - *Versão provisória (antes dos dados):* "Seca e enchente adoecem de jeitos diferentes, e os municípios mais pobres sentem primeiro e por mais tempo." Os dados confirmaram a primeira parte e contrariaram a segunda.
- **ABT final:**
  - **E:** o Brasil viveu os dois extremos da água em sequência, o Rio Negro no menor nível da história e o RS debaixo d'água, e nos dois estados os hospitais receberam as doenças da água.
  - **MAS:** a gente esperava que a pobreza decidisse quem adoece, e os dados mostram outra coisa: com enchente, município rico ou pobre sai do normal com a mesma frequência, e duas vezes mais que sem desastre.
  - **PORTANTO:** um modelo simples, que olha o mês anterior, o tamanho do município e o tipo de crise, aponta os municípios de risco 3 vezes melhor que o acaso, e isso mostra onde a saúde precisa chegar primeiro.

## 3. Storyboard
| # | Tempo | Ato | O que é dito (resumo) | Gráfico | Origem |
|---|---|---|---|---|---|
| 1 | 0:00–0:30 | Gancho | "Em 2023 o Rio Negro secou como nunca. Em 2024 o Rio Grande do Sul ficou debaixo d'água. Quando a água some ou sobra demais, quem adoece primeiro?" | Animação ilustrativa (seca e enchente) | — |
| 2 | 0:30–1:15 | Contexto | As internações por doenças ligadas à água sobem quando os municípios entram em seca ou enchente; no RS, o pico de 2024 foi cinco vezes o normal | Doenças da água no tempo, com % de municípios em evento | `figures/fig1_drsai_e_eventos_no_tempo.png` (01_eda, seção 5) |
| 3 | 1:15–2:00 | Contexto | A leptospirose no RS foi de cerca de 200 casos por mês para 3.520 em maio de 2024 | Notificações de leptospirose | `figures/fig2_leptospirose_rs.png` (01_eda, seção 5) |
| 4 | 2:00–2:20 | Tensão | Com enchente, o hospital sai do normal em 11 de cada 100 meses, contra 5 sem desastre: 2,1 vezes mais | Meses acima do normal por situação | `figures/video_v1_enchente_tira_do_normal.png` (02_modelagem, seção 8) |
| 5 | 2:20–2:45 | Tensão | "A gente achava que a pobreza decidiria. MAS, entre municípios pobres e ricos, a diferença quase some: quem decide é a água." | Meses acima do normal por renda | `figures/fig5_renda_e_excesso.png` (01_eda, seção 6) |
| 6 | 2:45–3:30 | Resolução | Quem adoece primeiro: a leptospirose sai do normal logo nos primeiros meses da enchente, as respiratórias depois; crianças e idosos mais que dobram | Quem sai do normal primeiro | `figures/fig4_quem_sai_primeiro.png` (01_eda, seção 6) |
| 7 | 3:30–4:15 | Resolução | O modelo: dos municípios que ele aponta como de maior risco, 38 em cada 100 realmente saíram do normal em 2024; ao acaso seriam 12 | O alerta do modelo | `figures/video_v2_alerta_do_modelo.png` (02_modelagem, seção 8) |
| 8 | 4:15–5:00 | Desfecho | Quando sai o decreto de enchente, preparar os hospitais para a leptospirose nas primeiras semanas e para as respiratórias nos meses seguintes, com atenção a crianças e idosos. Limites: o modelo compara municípios, não pessoas, e mostra associação, não causa | — | — |

## 4. Resultado e limitações
- **Modelo que foi para o vídeo e por quê:** a regressão logística (classificação de "mês acima do normal"). Ela empatou com o gradient boosting no teste de 2024 (ROC-AUC 0,73 nos dois; o teste Bayesiano não mostrou vantagem clara) e é mais simples de explicar, com coeficientes que mostram a direção de cada variável.
- **Resultado em linguagem leiga:** o modelo aprendeu com 2022–2023 e foi testado em 2024, um ano que ele nunca viu. Dos municípios que ele aponta como de maior risco, 38 em cada 100 realmente saíram do normal; escolhendo ao acaso, seriam 12 em cada 100. Ele achou 1 em cada 3 meses que saíram do normal. O que mais pesa é o que já acontecia no mês anterior, o tamanho do município e estar em enchente; a renda do município quase não pesa. Prever **quanto** os casos sobem é bem mais difícil: o regressor erra em média 6,2 internações por 100 mil, só um pouco melhor que o baseline (6,8).
- **Limitações:** compara municípios, não pessoas (falácia ecológica); importância de variável não é causa; quem adoece e não chega ao hospital não aparece, o que pode esconder casos na seca; a epidemia de dengue de 2024 coincidiu com as enchentes do RS; o "normal" é estimado com poucos meses sem desastre no AM; o teste cobre um único ano.

## 5. Contribuições individuais
| Membro | O que fez |
|---|---|
| Leonardo Brandão do Amarante | **Coleta:** tratamento e integração das fontes na base consolidada, dataset card, README e script de execução dos notebooks. **Esta fase:** Ampliação 1 (coleta e tratamento do Atlas Digital de Desastres, incluindo a decisão de contar "Chuvas Intensas" como enchente). |
| Victor Henrique Maia Baraúna | **Coleta:** criação do repositório e coleta do IBGE via API (municípios do AM, do RS e do Centro-Oeste, população, PIB e desocupação). **Esta fase:** pergunta, persona e Big Idea; `01_eda.ipynb` e `02_modelagem.ipynb`; relatório e storyboard; revisão e integração dos pull requests; narração e edição do vídeo. |
| Pedro Vinicius Weil Montenegro | **Coleta:** web scraping dos boletins de crise (enchentes no RS, estiagem no AM e onda de calor). **Esta fase:** reorganização do repositório na estrutura do enunciado e versão legível da proveniência. |
| Gabriel Conceição dos Santos | **Coleta:** coleta do DATASUS (SIH e SIM) via PySUS, com Git LFS. **Esta fase:** Ampliação 2 (SIH, SIM e SINAN 2022–2023, os dois meses ausentes do AM e a tabela mensal por município). |

Narração do vídeo: Victor Henrique Maia Baraúna
