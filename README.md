# Classificação guiada por segmentação no BUSI

Projeto final do Onboarding LIPAI (FACOM/UFU) — Paulo de Melo Borges.

**Pergunta:** recortar a imagem de ultrassom na lesão prevista por uma U-Net melhora a classificação (normal / benigna / maligna) em relação à imagem inteira?

**Resposta:** não. Com o mesmo classificador (ConvNeXt-Atto) e o mesmo teste, o recorte guiado obteve F1-macro **0,831 ± 0,008** contra **0,890 ± 0,044** da imagem inteira (ΔF1 = −0,060, IC 95% [−0,128; −0,002]). A perda vem das imagens normais em que a segmentação (U-Net + EfficientNet-B0) inventou uma lesão.

| Entrada (teste, 3 sementes) | F1-macro | Rev. normal | Rev. benigna | Rev. maligna |
|---|---|---|---|---|
| Imagem inteira (Etapa 1) | 0,890 ± 0,044 | 0,933 | 0,848 | 0,978 |
| Recorte, máscara prevista (Etapa 3) | 0,831 ± 0,008 | 0,683 | 0,874 | 0,935 |
| Recorte, máscara real (controle) | 0,918 ± 0,008 | 1,000 | 0,864 | 0,957 |

## Estrutura

```
notebooks/    Etapa 1 (classificação), 1b (sensibilidade da normalização), 2 (segmentação), 3 (classificação guiada)
dados/        splits.csv (divisão 70/15/15 fixa), imagens excluídas, inventário, teste limpo e duplicatas
planilhas/    P1_classificacao, P2_segmentacao, P3_guiada, P4_por_imagem (.xlsx e .csv)
resultados/   tabelas do artigo, configurações (.json) e figuras de cada etapa
```

## Como reproduzir

1. Baixe o [BUSI](https://scholar.cu.edu.eg/?q=afahmy/pages/dataset) e salve como `Dataset_BUSI.zip` em `Meu Drive/projeto_final_lipai/`.
2. Coloque o `dados/splits.csv` na mesma pasta.
3. Abra os notebooks no Google Colab (GPU T4) e rode na ordem: Etapa 1 → Etapa 2 → Etapa 3.

As imagens do BUSI, os modelos treinados (`.pth`) e os recortes não estão no repositório por tamanho; os notebooks os geram novamente.
