# 🚀 RetémJá — prevendo quem vai cancelar (NeuroStartup)

**Atividade Prática 4 · Inteligência Artificial e Machine Learning · Prof. Hercules Ramos · FMU**
**Desafio 2 — Prever cancelamento de clientes** (inspiração: Vivo, Claro, streaming)

## 👥 Integrantes

| Nome | R.A. |
- Bruna Karlla Fernandes Marques RA: 2025115639
- Dioleno Matias Dos Santos RA: 2893378
- Janaina Maria Abreu da Silva RA: 2780529

## 🎯 O problema

Uma operadora perde **1 em cada 4 clientes** (26,5% na base). Manter um cliente custa bem menos do que conquistar outro. O time de retenção quer saber, toda semana, **quem tem mais risco de cancelar**, para ligar antes e oferecer ajuda.

A rede neural recebe os dados do cliente (tempo de casa, mensalidade, tipo de contrato, serviços, forma de pagamento…) e devolve o **risco de cancelamento** (sim/não, com uma probabilidade).

## 📊 Dados

Base pública **Telco Customer Churn** (IBM): 7.043 clientes, 21 colunas.
- Kaggle: https://www.kaggle.com/datasets/blastchar/telco-customer-churn
- O notebook baixa o mesmo CSV direto do GitHub da IBM, sem precisar de login.

Cuidados tomados: `TotalCharges` tinha 11 valores vazios, todos de clientes com 0 meses de casa → preenchidos com 0. A coluna `customerID` foi descartada. Colunas de texto viraram números (sim/não → 1/0; demais → one-hot).

| Gráfico 1 | Gráfico 2 |
|---|---|
| ![](img/grafico1_contrato.png) | ![](img/grafico2_tempo_cliente.png) |
| No contrato **mês a mês, 43% cancelam**; no de 2 anos, só 3%. | Nos **6 primeiros meses, 53% cancelam**; depois de 4 anos, 10%. |

## ▶️ Como rodar

**Google Colab (recomendado):** abra `NeuroStartup_Churn.ipynb` no Colab (Arquivo → Fazer upload de notebook, ou abra pelo GitHub) e rode as células **na ordem** (Ambiente de execução → Executar tudo). Leva cerca de 1 minuto.

**VS Code / computador:**
```bash
pip install -r requirements.txt
```
Depois abra o notebook e rode tudo na ordem. É preciso internet na primeira célula de dados (download do CSV).

## 🗂️ Arquivos

| Arquivo | O que é |
|---|---|
| `NeuroStartup_Churn.ipynb` | Notebook completo, já rodado, com os 5 passos |
| `experimentos.csv` | Registro de todas as tentativas (baseline, árvore e 4 redes) |
| `modelo_churn.keras` | Rede treinada (o "produto") |
| `preprocessamento.joblib` | Escala, lista de colunas e cliente padrão usados pela função de previsão |
| `MODEL_CARD.md` | A "bula" do modelo |
| `img/` | Gráficos e print da tela |

## 🧪 Resultados

**Divisão:** 60% treino · 20% validação · 20% teste 🔒 (estratificada, seed 42). O teste foi aberto **uma única vez**, no final.

**Como medimos:** só 27% cancelam, então dizer "ninguém cancela" já acerta 73%. Por isso a escolha foi pela **AUC** (chance de o modelo dar risco maior a quem cancela do que a quem fica) e olhamos o **recall** (de cada 100 que cancelam, quantos o modelo pega).

Validação (`experimentos.csv`):

| Modelo | AUC | Recall | Acurácia |
|---|---|---|---|
| Preguiçoso (ninguém cancela) | 0,500 | 0% | 73,5% |
| Regressão logística (baseline) | 0,836 | 54,0% | 80,4% |
| Árvore de decisão (bônus) | 0,824 | 42,8% | 78,5% |
| **Keras [16] + dropout** ✅ | **0,833** | 53,5% | 80,3% |
| Keras [32] + dropout | 0,832 | 50,0% | 80,1% |
| Keras [64, 32] + dropout | 0,832 | 51,9% | 80,3% |
| Keras [128, 64] + dropout | 0,830 | 49,5% | 80,3% |

Todas as redes usaram **early stopping** (paciência 10, guardando a melhor versão):

![](img/curvas_aprendizado.png)

**Teste 🔓 (uma vez):** rede AUC **0,840**, recall 54%, acurácia 80% · regressão logística AUC 0,843.

> 💼 **Frase de negócio:** ligando só para os **20% de clientes que a rede aponta como mais arriscados**, a retenção alcança **50% de todos os que iam cancelar**. Nessa lista, 66% realmente cancelariam, contra 27% numa lista sorteada: **cada ligação vale 2,5 vezes mais**.

**O que aprendemos:** a maior rede não foi a melhor, e a regressão logística **empatou** com a rede. Em tabela pequena e com poucas colunas, isso é comum; o baseline serve justamente para mostrar se a rede compensa. Registramos isso no model card.

## 📱 Produto

A função `prever_cancelamento(...)` carrega o modelo salvo, prepara o cliente do mesmo jeito do treino e devolve o risco com um semáforo (🔴 ligar esta semana / 🟡 acompanhar / 🟢 baixo). A tela usa `ipywidgets.interact` com controles deslizantes.

Exemplos:
- 2 meses de casa, R$ 95, mês a mês, fibra, boleto eletrônico → **69% 🔴 ALTO**
- 48 meses, R$ 60, contrato de 2 anos, DSL, cartão automático, com suporte → **2% 🟢 BAIXO**

![Tela do produto](img/tela_produto.png)

## 📄 Model card

Ver [`MODEL_CARD.md`](MODEL_CARD.md) — uso pretendido, **não usar para**, dados, como medir e limitações.

## 🤖 Declaração de uso de IA

_Preencher com o que o grupo realmente fez. Exemplo:_ Usamos o Claude (Anthropic) para gerar uma primeira versão do notebook, do README e do model card. O grupo revisou, rodou e conferiu todos os resultados, ajustou os textos e sabe explicar cada parte do código.

## ✅ Checklist

- [ ] Nome e R.A. de todos acima
- [x] Notebook rodado, com resultados aparecendo
- [x] `experimentos.csv` com pelo menos 3 linhas (tem 7)
- [x] Frase de negócio com o resultado do teste
- [ ] Print da tela em `img/tela_produto.png`
- [x] `MODEL_CARD.md` com o "não usar para"
- [ ] Declaração de uso de IA revisada pelo grupo
- [x] Nenhuma senha ou chave no código
# 🚀 RetémJá — prevendo quem vai cancelar (NeuroStartup)

**Atividade Prática 4 · Inteligência Artificial e Machine Learning · Prof. Hercules Ramos · FMU**
**Desafio 2 — Prever cancelamento de clientes** (inspiração: Vivo, Claro, streaming)

## 👥 Integrantes

| Nome | R.A. |
- Bruna Karlla Fernandes Marques RA: 2025115639
- Dioleno Matias Dos Santos RA: 2893378
- Janaina Maria Abreu da Silva RA: 2780529

## 🎯 O problema

Uma operadora perde **1 em cada 4 clientes** (26,5% na base). Manter um cliente custa bem menos do que conquistar outro. O time de retenção quer saber, toda semana, **quem tem mais risco de cancelar**, para ligar antes e oferecer ajuda.

A rede neural recebe os dados do cliente (tempo de casa, mensalidade, tipo de contrato, serviços, forma de pagamento…) e devolve o **risco de cancelamento** (sim/não, com uma probabilidade).

## 📊 Dados

Base pública **Telco Customer Churn** (IBM): 7.043 clientes, 21 colunas.
- Kaggle: https://www.kaggle.com/datasets/blastchar/telco-customer-churn
- O notebook baixa o mesmo CSV direto do GitHub da IBM, sem precisar de login.

Cuidados tomados: `TotalCharges` tinha 11 valores vazios, todos de clientes com 0 meses de casa → preenchidos com 0. A coluna `customerID` foi descartada. Colunas de texto viraram números (sim/não → 1/0; demais → one-hot).

| Gráfico 1 | Gráfico 2 |
|---|---|
| ![](img/grafico1_contrato.png) | ![](img/grafico2_tempo_cliente.png) |
| No contrato **mês a mês, 43% cancelam**; no de 2 anos, só 3%. | Nos **6 primeiros meses, 53% cancelam**; depois de 4 anos, 10%. |

## ▶️ Como rodar

**Google Colab (recomendado):** abra `NeuroStartup_Churn.ipynb` no Colab (Arquivo → Fazer upload de notebook, ou abra pelo GitHub) e rode as células **na ordem** (Ambiente de execução → Executar tudo). Leva cerca de 1 minuto.

**VS Code / computador:**
```bash
pip install -r requirements.txt
```
Depois abra o notebook e rode tudo na ordem. É preciso internet na primeira célula de dados (download do CSV).

## 🗂️ Arquivos

| Arquivo | O que é |
|---|---|
| `NeuroStartup_Churn.ipynb` | Notebook completo, já rodado, com os 5 passos |
| `experimentos.csv` | Registro de todas as tentativas (baseline, árvore e 4 redes) |
| `modelo_churn.keras` | Rede treinada (o "produto") |
| `preprocessamento.joblib` | Escala, lista de colunas e cliente padrão usados pela função de previsão |
| `MODEL_CARD.md` | A "bula" do modelo |
| `img/` | Gráficos e print da tela |

## 🧪 Resultados

**Divisão:** 60% treino · 20% validação · 20% teste 🔒 (estratificada, seed 42). O teste foi aberto **uma única vez**, no final.

**Como medimos:** só 27% cancelam, então dizer "ninguém cancela" já acerta 73%. Por isso a escolha foi pela **AUC** (chance de o modelo dar risco maior a quem cancela do que a quem fica) e olhamos o **recall** (de cada 100 que cancelam, quantos o modelo pega).

Validação (`experimentos.csv`):

| Modelo | AUC | Recall | Acurácia |
|---|---|---|---|
| Preguiçoso (ninguém cancela) | 0,500 | 0% | 73,5% |
| Regressão logística (baseline) | 0,836 | 54,0% | 80,4% |
| Árvore de decisão (bônus) | 0,824 | 42,8% | 78,5% |
| **Keras [16] + dropout** ✅ | **0,833** | 53,5% | 80,3% |
| Keras [32] + dropout | 0,832 | 50,0% | 80,1% |
| Keras [64, 32] + dropout | 0,832 | 51,9% | 80,3% |
| Keras [128, 64] + dropout | 0,830 | 49,5% | 80,3% |

Todas as redes usaram **early stopping** (paciência 10, guardando a melhor versão):

![](img/curvas_aprendizado.png)

**Teste 🔓 (uma vez):** rede AUC **0,840**, recall 54%, acurácia 80% · regressão logística AUC 0,843.

> 💼 **Frase de negócio:** ligando só para os **20% de clientes que a rede aponta como mais arriscados**, a retenção alcança **50% de todos os que iam cancelar**. Nessa lista, 66% realmente cancelariam, contra 27% numa lista sorteada: **cada ligação vale 2,5 vezes mais**.

**O que aprendemos:** a maior rede não foi a melhor, e a regressão logística **empatou** com a rede. Em tabela pequena e com poucas colunas, isso é comum; o baseline serve justamente para mostrar se a rede compensa. Registramos isso no model card.

## 📱 Produto

A função `prever_cancelamento(...)` carrega o modelo salvo, prepara o cliente do mesmo jeito do treino e devolve o risco com um semáforo (🔴 ligar esta semana / 🟡 acompanhar / 🟢 baixo). A tela usa `ipywidgets.interact` com controles deslizantes.

Exemplos:
- 2 meses de casa, R$ 95, mês a mês, fibra, boleto eletrônico → **69% 🔴 ALTO**
- 48 meses, R$ 60, contrato de 2 anos, DSL, cartão automático, com suporte → **2% 🟢 BAIXO**

![Tela do produto](img/tela_produto.png)

## 📄 Model card

Ver [`MODEL_CARD.md`](MODEL_CARD.md) — uso pretendido, **não usar para**, dados, como medir e limitações.

## 🤖 Declaração de uso de IA

_Preencher com o que o grupo realmente fez. Exemplo:_ Usamos o Claude (Anthropic) para gerar uma primeira versão do notebook, do README e do model card. O grupo revisou, rodou e conferiu todos os resultados, ajustou os textos e sabe explicar cada parte do código.

## ✅ Checklist

- [ ] Nome e R.A. de todos acima
- [x] Notebook rodado, com resultados aparecendo
- [x] `experimentos.csv` com pelo menos 3 linhas (tem 7)
- [x] Frase de negócio com o resultado do teste
- [ ] Print da tela em `img/tela_produto.png`
- [x] `MODEL_CARD.md` com o "não usar para"
- [ ] Declaração de uso de IA revisada pelo grupo
- [x] Nenhuma senha ou chave no código
