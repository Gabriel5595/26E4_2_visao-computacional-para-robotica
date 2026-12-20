# Visão Computacional para Robótica — 26E4_2

TP1: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gabriel5595/26E4_2_visao-computacional-para-robotica/blob/main/TP1/26E4_2_TP_1.ipynb)
TP2: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gabriel5595/26E4_2_visao-computacional-para-robotica/blob/main/TP2/26E4_2_TP_2.ipynb)

Este repositório reúne os trabalhos da disciplina *Visão Computacional para Robótica*, do curso de Engenharia de Computação do Instituto INFNET (Bloco de Sistemas Robóticos, período 2026 – 4T, professor Renato Durão). O código 26E4_2 identifica a disciplina no período, e cada avaliação (TP1, TP2, TP3 e AT) fica em uma pasta própria, de modo que o nome do repositório e a estrutura de pastas bastam para saber a qual matéria e a qual trabalho cada arquivo pertence.

## Situação atual

O repositório contém o TP1 e o TP2, ambos concluídos. As pastas do TP3 e do AT serão adicionadas à medida que esses trabalhos forem concluídos.

## Estrutura

```
26E4_2_visao-computacional-para-robotica/
├── README.md
├── TP1/
│   ├── 26E4_2_TP_1.ipynb
│   ├── Relatório Técinco.md
│   ├── Duas_Pessoas_Caminhando_960x540.mp4
│   ├── Imagem_6_3.png
│   ├── Imagem_6_4.png
│   ├── Retrato_em_Grupo_ao_Ar_Livre.png
│   └── frame_salvo.png
└── TP2/
    ├── 26E4_2_TP_2.ipynb
    ├── Duas_Pessoas_Caminhando_960x540.mp4
    ├── Retrato_em_Grupo_ao_Ar_Livre.png
    ├── Referencia_Joao_TP2_2B.jpg
    ├── Referencia_Jose_TP2_2B.jpg
    ├── TP2_Questao3_Imagem1.png
    ├── TP2_Questao3_Imagem2.png
    ├── haarcascade_frontalface_default.xml
    ├── imagem_estereo_A.png
    ├── imagem_estereo_B.png
    ├── imagem_rostos_TP2_2A.jpg
    └── Rostos/
        ├── config_1/
        ├── config_2/
        └── config_3/
```

Cada pasta guarda o *notebook* do trabalho, com o código e a explicação de cada item, e os arquivos de vídeo, imagem e modelo que ele lê. No TP1, o arquivo `frame_salvo.png` é gerado pelo próprio exercício 1B e o item 4B, que pede o relatório técnico, está em [Relatório Técinco.md](TP1/Relat%C3%B3rio%20T%C3%A9cinco.md). No TP2, a pasta `Rostos` é gerada pelo exercício 2A e recebe, em uma subpasta para cada configuração de parâmetros, os rostos detectados, que somam 11, 5 e 4 recortes em `config_1`, `config_2` e `config_3`.

## TP1

O TP1 percorre as etapas iniciais de um *pipeline* de percepção visual feito com *OpenCV* em Python, desde a captura da imagem até um número que um controlador poderia usar. Cada exercício do *notebook* traz o código, com as funções em células separadas, e uma explicação do que foi feito e do que os resultados mostram.

### Captura de vídeo e conversão para cinza (1A e 1B)

No exercício 1A, o vídeo é aberto com `cv2.VideoCapture` e lido *frame* a *frame*, com a resolução, o número do *frame* e o FPS estimado impressos a cada volta do laço. A resolução ficou em 960x540 em todos os *frames*, e o FPS estimado ficou muito acima dos cerca de 30 FPS do vídeo, já que o programa não espera entre um *frame* e outro e mede apenas o tempo de tratar cada um. No exercício 1B, o *frame* 30 é salvo em `frame_salvo.png`, lido de novo, convertido para cinza e colocado ao lado da versão colorida com `cv2.hconcat`, o que resultou em um painel de formato (540, 1920, 3).

### Espaços de cor e nitidez (2A e 2B)

O exercício 2A converte o retrato em grupo para HSV e LAB, separa os seis canais e altera a saturação em 0%, 50% e 150%, com a média do canal S em 0,0, 50,5 e 141,7, respectivamente. Esse último valor ficou abaixo do esperado porque alguns pixels atingiram o limite de 255. O exercício 2B compara dois métodos de realce de nitidez, um *kernel* 3 por 3 aplicado com `cv2.filter2D` e o *unsharp masking*, usando a variância do Laplaciano como medida: 360,6 na imagem original, 7100,45 no *kernel* manual e 730,65 no *unsharp masking*.

### Limiarização e contornos (3A e 3B)

No exercício 3A, o limiar global (128), o limiar adaptativo e o método de *Otsu* são aplicados em uma imagem de iluminação desigual, e o *Otsu* encontrou o limiar 146. Nesse caso, o limiar adaptativo foi o que melhor mostrou as formas nos dois lados da imagem. No exercício 3B, as mesmas três técnicas são comparadas em uma imagem de parafusos e porcas por meio da porcentagem de pixels brancos e da quantidade de contornos. O *Otsu*, com limiar 169, foi o escolhido e, depois de uma limpeza morfológica e do detector de bordas *Canny*, resultou em 19 contornos com área maior que 200 px², sendo 6051 px² a maior área encontrada. Os contornos são desenhados em cores diferentes conforme a faixa de área.

### Detector de objeto colorido e relatório (4A e 4B)

O exercício 4A segmenta no espaço HSV, com H entre 100 e 130, S entre 80 e 255 e V entre 40 e 255, o azul da calça de uma das pessoas do vídeo, encontra o maior *blob*, calcula o centroide pelos momentos e informa o desvio normalizado em relação ao centro da imagem, que varia de -1 na borda esquerda a +1 na borda direita. Nos 200 *frames* testados, o desvio foi de 0,19 a 0,02, sempre à direita. O item 4B é o [relatório técnico](TP1/Relat%C3%B3rio%20T%C3%A9cinco.md), que reúne essas etapas em um *pipeline* para um veículo autônomo ou um drone, discute as limitações de cada uma em condições reais e relaciona essas limitações às competências dos TP2 e TP3.

## TP2

O TP2 avança da geometria e da cor para a detecção de rostos, a descrição de pontos de interesse e as redes neurais convolucionais, também com *OpenCV* e Python. A estrutura é a mesma do TP1, com um *notebook* que traz o código e a explicação de cada item.

### Disparidade estéreo e segmentação de ROI (1A e 1B)

O exercício 1A calcula o mapa de disparidade de um par de imagens estéreo de um cubo com `cv2.StereoBM_create`, com 64 disparidades e janela de 15 por 15 pixels, normaliza o resultado, colore com o mapa JET e localiza os pixels mais próximo e mais distante com `cv2.minMaxLoc`, depois de descartar os pontos sem correspondência. Como as duas imagens são muito parecidas e a mesa e a parede têm pouca textura, o mapa ficou quase todo azul escuro, e os pixels extremos encontrados não são confiáveis como medida de profundidade. O exercício 1B segmenta, no vídeo do professor, a mesma faixa HSV do TP1, limpa a máscara com erosão e dilatação de 3 por 3, escolhe o maior *blob* e calcula a proporção da área da ROI em relação ao *frame*, que ficou entre 0,09% e 0,45% nos 200 *frames* processados. O objeto é destacado com uma camada vermelha semitransparente, criada com `cv2.addWeighted`.

### Detecção e reconhecimento de rostos (2A e 2B)

O exercício 2A usa o classificador *Haar Cascade* com `detectMultiScale` em uma imagem de cinco rostos e testa três pares de `scaleFactor` e `minNeighbors`. Com 1,05 e 3, foram 11 detecções, 6 delas falsos positivos, e todos os rostos foram encontrados. Com 1,1 e 15, foram 5 detecções, sem falsos positivos, também com todos os rostos encontrados. Com 1,3 e 15, foram 4 detecções, sem falsos positivos, mas um rosto foi perdido, o que dá taxa de detecção de 80%. Os falsos positivos foram contados olhando as imagens, e por isso a taxa é uma estimativa. Esse resultado mostra o equilíbrio entre sensibilidade e especificidade, e os rostos detectados são recortados em 48 por 48 pixels e salvos na pasta `Rostos`.

O exercício 2B combina o *Haar Cascade* com a biblioteca *DeepFace* e a rede *Facenet*, que compara cada rosto com as identidades cadastradas pela distância cosseno, com limiar de 0,40. Foram cadastradas três identidades, João e José, com as fotos de referência do professor, e Marcos, recortado da imagem do item 2A. No primeiro *frame*, José e João foram reconhecidos com distâncias de 0,0152 e 0,0122, e a pessoa não cadastrada ficou como "Desconhecido", com todas as distâncias acima de 0,66. O tempo de inferência foi de 8669 ms com 3 rostos e de 17594 ms com 6 rostos, com média de cerca de 13131 ms por *frame*, valor longe do tempo real.

### Pontos de interesse e homografia (3A e 3B)

O exercício 3A extrai pontos de interesse e descritores de duas imagens do mesmo prédio, a original e uma versão girada e com mudança de perspectiva, com *SIFT*, *ORB* e *AKAZE*. O *SIFT* encontrou 8617 e 6746 pontos, em cerca de 1363 ms e 766 ms, com descritores de 128 valores. O *ORB*, limitado a 500 pontos, levou cerca de 109 ms e 40 ms, com descritores de 32 bytes. O *AKAZE* encontrou 5139 e 3989 pontos, em cerca de 249 ms e 204 ms, com descritores de 61 bytes. Os tempos dependem da máquina.

No exercício 3B, o *matching* entre as duas imagens com *SIFT* gerou 4764 correspondências com `BFMatcher` e *cross-check*, e 4308 correspondências aprovadas pelo teste de razão de *Lowe*, com limiar 0,75, usando o *FLANN*. Com essas correspondências, `cv2.findHomography` e *RANSAC* (limite de erro de 5,0 pixels) calcularam a homografia, com 4237 *inliers* e 71 *outliers*, ou seja, cerca de 98% das correspondências concordam com a mesma transformação.

### Rede neural convolucional (4A e 4B)

O exercício 4A treina uma rede convolucional para classificar os dígitos de 0 a 4 da base *MNIST*, com 80% das imagens de treino para o treinamento e 20% para a validação. A rede tem dois blocos de convolução e *MaxPooling*, com 32 e 64 filtros de 3 por 3, uma camada densa de 128 neurônios e uma saída *softmax* de 5 classes, num total de 224389 parâmetros. Depois de 10 épocas, com o otimizador *adam* e lotes de 128 imagens, a rede obteve loss de 0,0047 e acurácia de 0,9984 no conjunto de teste, valores próximos aos da validação, o que indica boa generalização para essa tarefa simples. O exercício 4B usa a camada densa de 128 neurônios como extrator de características de 20 imagens de teste, reduz os vetores a duas dimensões com *PCA* e compara a separação das classes com a do *ORB*. Nos pares comparados, o *ORB* teve em média 9,83 correspondências entre imagens da mesma classe e 7,17 entre classes diferentes, uma diferença pequena que mostra que ele distingue mal os dígitos, enquanto a rede organiza melhor as classes. Como são apenas 20 imagens, a comparação serve como ilustração, e não como medida precisa.

## Como executar

### No *Google Colab*

O caminho mais simples é abrir o *notebook* pelo botão "Open In Colab" no topo desta página. O *Colab* já traz *OpenCV*, *NumPy* e *Matplotlib* instalados, e as primeiras células do TP2 instalam o *OpenCV* 4.11.0.86, o *DeepFace* e o *tf-keras*. Como os *notebooks* leem os arquivos pelo nome, sem caminho, é preciso enviar para a sessão, pelo painel de arquivos à esquerda, os vídeos, as imagens e o `haarcascade_frontalface_default.xml` da pasta do trabalho. Esses arquivos são apagados quando a sessão termina e precisam ser enviados de novo em uma sessão nova. Como o *Colab* não abre as janelas do *OpenCV*, os *frames* e as imagens são exibidos com o *Matplotlib*.

### No computador

Com Python instalado, as bibliotecas e o *Jupyter* podem ser instalados e o *notebook* aberto a partir da raiz do repositório. O *notebook* do TP2 foi salvo com o Python 3.12.6.

```
pip install opencv-python==4.11.0.86 numpy matplotlib scikit-learn tensorflow deepface tf-keras notebook
jupyter notebook TP1/26E4_2_TP_1.ipynb
jupyter notebook TP2/26E4_2_TP_2.ipynb
```

Os *notebooks* procuram os arquivos de vídeo e imagem na própria pasta, que no repositório já é a `TP1` ou a `TP2`. As células devem ser executadas na ordem, uma vez que as funções de cada exercício são definidas antes da célula de teste que as chama.

## Material de terceiros

Os vídeos e as imagens das pastas `TP1` e `TP2` são materiais da disciplina fornecidos pelo professor e ficam no repositório apenas para permitir a execução dos *notebooks*, e o classificador `haarcascade_frontalface_default.xml` é distribuído com o *OpenCV*. Os direitos pertencem aos seus autores.

## Uso de inteligência artificial

Conforme as regras da disciplina, este repositório contou com a ajuda da ferramenta de inteligência artificial *Claude*, da *Anthropic*, para a resolução de eventuais erros no código e como auxílio na elaboração do relatório.

## Autor

Gabriel Carvalho — [@Gabriel5595](https://github.com/Gabriel5595)