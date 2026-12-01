# Projeto Crise e Saúde (IComp/UFAM)

Como a falta (seca no AM) e o excesso de água (enchente no RS) afetam as internações por doenças ligadas à água, município a município. Os dados do Centro-Oeste (calor) ficam no repositório como registro da fase 1, mas não entram na análise.

## Estrutura

| Pasta / arquivo | O que tem |
|---|---|
| `relatorio.md` | Big Idea, ABT, storyboard do vídeo e contribuições individuais |
| `requirements.txt` | Dependências Python |
| `notebooks/00_coleta_ibge.ipynb` | Coleta IBGE (antigo `coleta.ipynb`) |
| `notebooks/00_coleta_datasus.ipynb` | Coleta SIH/SIM/SINAN (antigo `coleta_DATASUS.ipynb`) |
| `notebooks/00_coleta_atlas.ipynb` | Ampliação 1: eventos de seca e enchente no AM e no RS (Atlas Digital de Desastres) |
| `notebooks/00_coleta_datasus_ampliacao.ipynb` | Ampliação 2: SIH, SIM e SINAN dos anos de referência e tabela mensal por município |
| `notebooks/01_eda.ipynb` | EDA, ampliação da base e geração da base de modelagem |
| `notebooks/02_modelagem.ipynb` | Modelos supervisionados, agrupamento e gráficos do vídeo |
| `notebooks/legado_fase1/` | Notebooks da entrega da fase 1, preservados |
| `data/raw/` | Dados brutos, nunca editados (parquet via Git LFS, JSON de APIs, conferência manual) |
| `data/processed/` | Bases tratadas e consolidadas (`.csv` e `.parquet`) |
| `figures/` | Gráficos da EDA e do vídeo |
| `docs/dataset_card.md` | Dataset card |
| `docs/proveniencia.csv`, `docs/registro_proveniencia.csv` | Logs de proveniência |
| `docs/proveniencia.md` | Proveniência em versão legível |
| `docs/legado/` | Entrega e README da fase 1 |

## Ordem de execução

| Ordem | Notebook | Principal saída ou função |
|---|---|---|
| 1 | `00_coleta_ibge.ipynb` | Dados do IBGE em `data/raw/` |
| 2 | `00_coleta_datasus.ipynb` | Coleta do DATASUS da fase 1 em `data/raw/` |
| 3 | `00_coleta_atlas.ipynb` | `data/processed/atlas_eventos_am_rs_2022_2024` (`.csv` e `.parquet`) |
| 4 | `00_coleta_datasus_ampliacao.ipynb` | Dados da Ampliação 2 e `data/processed/datasus_mensal_am_rs_2022_2024` (`.csv` e `.parquet`); confere os municípios com a saída do passo 3 |
| 5 | `01_eda.ipynb` | `data/processed/base_modelagem.csv` e gráficos da EDA em `figures/` |
| 6 | `02_modelagem.ipynb` | Avaliação dos modelos, agrupamento e gráficos do vídeo em `figures/` |

**Para reproduzir a análise, rode o `01_eda` e depois o `02_modelagem`**; não é preciso refazer as coletas. O `01_eda` precisa dos arquivos grandes do Git LFS (veja Observações).

Os passos 3 a 5 também usam as tabelas de municípios e a base consolidada geradas na fase 1 (notebooks em `notebooks/legado_fase1/`), já versionadas em `data/processed/`.

## Resultados

A regressão logística, que foi para o vídeo, aponta os meses-município de maior risco melhor que o acaso e tem como sinais mais fortes a taxa do mês anterior e o tamanho do município, seguidos da enchente (associação, não indica causa), mas prever quanto as internações sobem é bem mais difícil; os números e as limitações estão na seção 4 do [`relatorio.md`](relatorio.md).

## Observações

* **Instalação:** use Python 3.13 (versão registrada nos notebooks `00_coleta_atlas` e `00_coleta_datasus`) e rode `pip install -r requirements.txt` na raiz.
* **Dados e Git LFS:** os arquivos somam cerca de 730 MB, quase tudo em `data/raw/`, e a base completa está neste repositório. Os `.parquet` e a planilha do Atlas dependem do Git LFS: antes de rodar o `01_eda` localmente, execute `git lfs install` e `git lfs pull`. Sem os arquivos baixados, a análise não roda; no Colab, o próprio notebook baixa os que usa. O "Download ZIP" do GitHub pode trazer apenas ponteiros no lugar desses arquivos.
* **Token:** os notebooks `00_coleta_ibge`, `00_coleta_datasus` e `00_coleta_datasus_ampliacao` pedem um token do GitHub; só os rode se for refazer a coleta.
* Os notebooks da coleta foram feitos para o Colab e usam caminhos a partir da **raiz** do repositório (`data/raw`, `data/processed` e `docs/`). Localmente, execute-os com a raiz como diretório de trabalho.
* O `01_eda` e o `02_modelagem` funcionam no Colab ou localmente (a partir da raiz ou de `notebooks/`). As dependências estão em `requirements.txt`.
* Novos arquivos de coleta vão direto em `data/raw/` (ex.: `RAIZ_BRUTOS = RAIZ / "data" / "raw"`).
