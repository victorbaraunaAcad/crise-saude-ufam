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
O vídeo final tem 13 cenas. Os gráficos foram redesenhados para um público não técnico no `03_graficos_video.ipynb`, a partir das mesmas bases e resultados dos notebooks 01 e 02. As fotos e os vídeos de seca e enchente são ilustrativos.

| # | Tempo | Ato | O que é dito (resumo) | Gráfico / imagem | Origem |
|---|---|---|---|---|---|
| 1 | 0:00–0:06 | Gancho | Seca em Manaus e enchente no RS, com poucos meses de diferença | Foto dividida Manaus × Porto Alegre | — |
| 2 | 0:06–0:35 | Gancho | Rio Negro no menor nível em 122 anos; a pergunta: quando a água some ou sobra demais, quem adoece primeiro? | Vídeos e fotos da seca e da enchente | — |
| 3 | 0:35–0:50 | Contexto | Quase 3 milhões de internações em 559 cidades (2022–2024), cruzadas com a Defesa Civil | O que juntamos | `figures/video_c03_dados.png` (03_graficos_video) |
| 4 | 0:50–1:20 | Contexto | Cada cidade tem o seu normal; passou da linha, o mês saiu do normal | Toda cidade tem um normal | `figures/video_c04_normal.png` (03_graficos_video) |
| 5 | 1:20–1:44 | Contexto | As internações por doenças da água sobem na seca do AM e disparam na enchente do RS (quase 5x o normal em abr/2024) | Quando a crise chega, o hospital muda | `figures/video_c05_hospital_muda.png` (03_graficos_video) |
| 6 | 1:44–2:24 | Contexto | Leptospirose no RS: de ~200 casos por mês para 3.520 em maio/2024 | Leptospirose no RS | `figures/video_c06_leptospirose.png` (03_graficos_video) |
| 7 | 2:24–2:55 | Tensão | A aposta era a seca, MAS: sem desastre 5, seca 7, enchente 11 em cada 100 meses saem do normal | Meses fora do normal | `figures/video_c07_meses_fora_do_normal.png` (03_graficos_video) |
| 8 | 2:55–3:07 | Tensão | Limitação: quem adoece e não chega ao hospital não aparece nos dados | Fotos da seca | — |
| 9 | 3:07–3:40 | Tensão | Na enchente, cidades pobres e ricas saem do normal quase igual (11 e 10): quem decide é a água; compara cidades, não famílias | Na enchente, por renda | `figures/video_c09_renda.png` (03_graficos_video) |
| 10 | 3:40–4:04 | Resolução | Leptospirose primeiro, respiratórias depois; crianças e idosos mais que dobram | Quem sai do normal primeiro | `figures/video_c10_quem_primeiro.png` (03_graficos_video) |
| 11 | 4:04–4:50 | Resolução | O modelo olha três coisas; acerta 38 em cada 100 contra 12 no sorteio; deixa passar 2 em cada 3 casos | O modelo; sorteio × modelo | `figures/video_c11_tres_coisas.png`, `figures/video_c11_modelo.png` (03_graficos_video) |
| 12 | 4:50–5:16 | Desfecho | Após o decreto de enchente: leptospirose nas primeiras semanas, respiratórias depois, atenção a crianças e idosos; na seca, ir até onde o barco não chega. Associação, não prova de causa | O relógio depois do decreto | `figures/video_c12_relogio.png` (03_graficos_video) |
| 13 | 5:16–5:29 | Desfecho | A manchete acaba em semanas. A doença, não. | Quadro final com créditos | — |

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
