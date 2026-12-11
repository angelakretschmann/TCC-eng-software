# Detecção de malária em células sanguíneas usando CNNs

Portfólio acadêmico do Bacharelado em Engenharia de Software da UNINTER. O
curso e o Trabalho de Conclusão de Curso (TCC) estão em andamento. O projeto
de TCC compara redes neurais convolucionais para classificar imagens
microscópicas de células sanguíneas como parasitadas ou não parasitadas.

> **Status acadêmico:** o TCC ainda não foi corrigido e não possui nota final.

## Projetos acadêmicos

### Trabalho de Conclusão de Curso

O estudo implementa uma CNN própria e compara os resultados com VGG16, ResNet50
e EfficientNet. O fluxo inclui divisão dos dados, treinamento, avaliação e
comparação de métricas.

**Metodologia:** 70% das imagens para treino e 30% para validação, com semente
fixa. As métricas apresentadas são acurácia, precisão, recall e F1-score.

**Tecnologias:** Python, TensorFlow/Keras, NumPy, pandas, scikit-learn e
Matplotlib.

### Resultados experimentais

O gráfico comparativo versionado apresenta os resultados no conjunto de
validação de 8.268 imagens:

| Arquitetura | Acurácia | Precisão | Recall | F1-score |
|---|---:|---:|---:|---:|
| CNN própria | 95,82% | 95,84% | 95,82% | 95,81% |
| EfficientNet | 93,55% | 93,58% | 93,55% | 93,55% |
| VGG16 | 93,01% | 93,18% | 93,01% | 93,00% |
| ResNet50 | 63,93% | 65,50% | 63,93% | 63,00% |

Estes são resultados experimentais do conjunto de validação, não uma nota ou
avaliação acadêmica do TCC. O trabalho permanece em desenvolvimento e aguarda
correção.

[Ver gráfico comparativo](assets/images/resultados/grafico_comparativo_geral.png)
· [CNN própria](assets/images/resultados/grafico_cnn_propria.png)
· [EfficientNet](assets/images/resultados/grafico_efficientnet.png)
· [ResNet50](assets/images/resultados/grafico_resnet50.png)
· [VGG16](assets/images/resultados/grafico_vgg16.png)

## Destaques Acadêmicos

### Programação III

Atividade de Programação III avaliada com **100/100 nas duas questões**,
conforme a imagem compartilhada. Esta avaliação é independente do TCC.

![Avaliação de Programação III com nota máxima](assets/images/notas/programacao-iii-nota-maxima.png)

### Atividade Extensionista III

Atividade Extensionista III avaliada com **100/100**. A professora registrou
que o trabalho atendeu plenamente às premissas estabelecidas no manual. Esta
avaliação também é independente do TCC.

![Destaque da Atividade Extensionista III](assets/images/notas/atividade-extensionista-iii-nota-maxima.png)

## Execução

Os dados não estão incluídos no repositório. Baixe o conjunto
[Cell Images for Detecting Malaria no Kaggle](https://www.kaggle.com/datasets/iarunava/cell-images-for-detecting-malaria/data)
e coloque as pastas `Parasitized` e `Uninfected` em `dados/train/`.

Crie um ambiente virtual, instale as dependências e execute os scripts na
ordem indicada:

```bash
python -m venv .venv
python -m pip install tensorflow keras matplotlib numpy pandas seaborn scikit-learn
python src/dividir_dados.py
python src/dividir_dados.py --executar
python src/treinamento.py
python src/avaliacao.py
python src/comparar_modelos.py
```

O primeiro comando de divisão apenas simula as movimentações; o segundo aplica
a divisão. Ative `.venv` antes de instalar e executar. Modelos, dataset e
resultados gerados são locais e estão excluídos do Git.

## Estrutura do repositório

```text
.
├── assets/
│   └── images/
│       ├── notas/
│       └── resultados/
├── src/
│   ├── avaliacao.py
│   ├── comparar_modelos.py
│   ├── dividir_dados.py
│   └── treinamento.py
├── .gitignore
└── README.md
```

Não há PDFs, relatórios acadêmicos ou outros documentos de TCC no workspace;
por isso, nenhum link ou arquivo documental foi criado.

## Autoria

- Alejandro Carvalho
- Ângela Kretschmann
- Giliard Gomes Martins

**Orientador:** Prof. Gian Brustolin

## Referências

- Simonyan, K.; Zisserman, A. *Very Deep Convolutional Networks for
  Large-Scale Image Recognition* (2014). [Artigo](https://arxiv.org/abs/1409.1556)
- He, K.; Zhang, X.; Ren, S.; Sun, J. *Deep Residual Learning for Image
  Recognition* (CVPR 2016).
  [Artigo](https://www.cv-foundation.org/openaccess/content_cvpr_2016/html/He_Deep_Residual_Learning_CVPR_2016_paper.html)
- Tan, M.; Le, Q. V. *Rethinking Model Scaling for Convolutional Neural
  Networks* (ICML 2019). [Artigo](https://proceedings.mlr.press/v97/tan19a.html)
