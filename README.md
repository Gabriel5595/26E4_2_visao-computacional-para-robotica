# Visão Computacional para Robótica — 26E4_2

TP1: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gabriel5595/26E4_2_visao-computacional-para-robotica/blob/main/TP1/26E4_2_TP_1.ipynb)
TP2: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gabriel5595/26E4_2_visao-computacional-para-robotica/blob/main/TP2/26E4_2_TP_2.ipynb)
TP3: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gabriel5595/26E4_2_visao-computacional-para-robotica/blob/main/TP3/26E4_2_TP_3.ipynb)
AT: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gabriel5595/26E4_2_visao-computacional-para-robotica/blob/main/AT/26E4_2_AT.ipynb)

Este repositório reúne os trabalhos da disciplina *Visão Computacional para Robótica*, do curso de Engenharia de Computação do Instituto INFNET (Bloco de Sistemas Robóticos, período 2026 – 4T, professor Renato Durão). O código 26E4_2 identifica a disciplina no período, e cada avaliação (TP1, TP2, TP3 e AT) fica em uma pasta própria, de modo que o nome do repositório e a estrutura de pastas bastam para saber a qual matéria e a qual trabalho cada arquivo pertence.

## Situação atual

O repositório contém o TP1, o TP2, o TP3 e o AT, todos concluídos. O AT é o *assessment* da disciplina e reúne a calibração de câmera, a classificação com o módulo DNN do *OpenCV*, a detecção e o rastreamento com YOLO e SSD, a segmentação semântica e o relatório técnico integrativo.

## Estrutura

```
26E4_2_visao-computacional-para-robotica/
├── .gitignore
├── README.md
├── TP1/
│   ├── 26E4_2_TP_1.ipynb
│   ├── Relatório Técinco.md
│   ├── Duas_Pessoas_Caminhando_960x540.mp4
│   ├── Imagem_6_3.png
│   ├── Imagem_6_4.png
│   ├── Retrato_em_Grupo_ao_Ar_Livre.png
│   └── frame_salvo.png
├── TP2/
│   ├── 26E4_2_TP_2.ipynb
│   ├── Duas_Pessoas_Caminhando_960x540.mp4
│   ├── Retrato_em_Grupo_ao_Ar_Livre.png
│   ├── Referencia_Joao_TP2_2B.jpg
│   ├── Referencia_Jose_TP2_2B.jpg
│   ├── TP2_Questao3_Imagem1.png
│   ├── TP2_Questao3_Imagem2.png
│   ├── haarcascade_frontalface_default.xml
│   ├── imagem_estereo_A.png
│   ├── imagem_estereo_B.png
│   ├── imagem_rostos_TP2_2A.jpg
│   └── Rostos/
│       ├── config_1/
│       ├── config_2/
│       └── config_3/
├── TP3/
│   ├── 26E4_2_TP_3.ipynb
│   ├── Duas_Pessoas_Caminhando_960x540.mp4
│   ├── video_formas_v1.mp4
│   ├── Imagem_Teste.png
│   ├── imagem_rostos_TP2_2A.jpg
│   ├── Positivas.zip
│   ├── Negativas.zip
│   ├── digito_0.jpg ... digito_9.jpg
│   ├── PosCamShift.csv
│   ├── video_rostos.mp4
│   └── mobilenet_sexo.keras
└── AT/
    ├── 26E4_2_AT.ipynb
    ├── Relatório Técnico AT.md
    ├── Imagens_AT_1A/
    │   └── Tabuleiro_01.png ... Tabuleiro_15.png
    ├── Video_AT_1B.mp4
    ├── Imagem_AT_1B.png
    ├── Imagem_AT_3A.jpg
    ├── video_street.mp4
    ├── model.onnx
    ├── coco.names
    ├── ssd_mobilenet_v2_coco_2018_03_29_2026jul.onnx
    ├── yolov8n.pt
    ├── yolov8n.onnx
    ├── Calibracao_Camera.npz
    ├── CNN_MNIST.onnx
    └── Video_AT_3B_resultado.mp4
```

Cada pasta guarda o *notebook* do trabalho, com o código e a explicação de cada item, e os arquivos de vídeo, imagem e modelo que ele lê. No TP1, o arquivo `frame_salvo.png` é gerado pelo próprio exercício 1B e o item 4B, que pede o relatório técnico, está em [Relatório Técinco.md](TP1/Relat%C3%B3rio%20T%C3%A9cinco.md). No TP2, a pasta `Rostos` é gerada pelo exercício 2A e recebe, em uma subpasta para cada configuração de parâmetros, os rostos detectados, que somam 11, 5 e 4 recortes em `config_1`, `config_2` e `config_3`.

No TP3, `PosCamShift.csv`, `video_rostos.mp4` e `mobilenet_sexo.keras` também são gerados pelo próprio *notebook*: o primeiro pelo exercício 2A, para ser lido pelo 2B, o segundo pelo 4A, a partir de `imagem_rostos_TP2_2A.jpg`, e o terceiro pelo 4B. As pastas `Positivas` e `Negativas` são extraídas dos arquivos ZIP pelo exercício 1B, e os arquivos `digito_0.jpg` a `digito_9.jpg` são fotografias de dígitos escritos à mão em papel, tiradas para o exercício 3B. A base *UTKFace* e os modelos *Caffe* de gênero e idade são baixados pelo próprio *notebook* e, por isso, ficam fora do repositório, conforme o `.gitignore`, assim como o ambiente virtual `.venv`.

No AT, `Imagens_AT_1A`, `Video_AT_1B.mp4`, `Imagem_AT_1B.png`, `Imagem_AT_3A.jpg`, `video_street.mp4` e `model.onnx` são os arquivos de entrada fornecidos pelo professor. `Calibracao_Camera.npz` é gerado pelo exercício 1A e lido pelos exercícios 1B e 2B, `CNN_MNIST.onnx` é gerado pelo exercício 2A, e `Video_AT_3B_resultado.mp4` é o vídeo anotado gerado pelo exercício 3B. Já `coco.names` e o arquivo ONNX do SSD MobileNetV2 são baixados, e `yolov8n.pt` e `yolov8n.onnx` são obtidos e exportados pela primeira célula do *notebook*. Ao contrário dos modelos do TP3, esses arquivos foram mantidos no repositório para que o AT possa ser executado sem novos *downloads*, e o relatório técnico do item 4B é o [Relatório Técnico AT.md](AT/Relat%C3%B3rio%20T%C3%A9cnico%20AT.md).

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

O exercício 2B combina o *Haar Cascade* com a biblioteca *DeepFace* e a rede *Facenet*, que compara cada rosto com as identidades cadastradas pela distância cosseno, com limiar de 0,40. Foram cadastradas três identidades, João e José, com as fotos de referência do professor, e Marcos, recortado da imagem do item 2A. No primeiro *frame*, José e João foram reconhecidos com distâncias de 0,0152 e 0,0122, e a pessoa não cadastrada ficou como "Desconhecido", com todas as distâncias acima de 0,66. O tempo de inferência foi de 106448 ms com 3 rostos e de 202020 ms com 6 rostos, com média de cerca de 154234 ms por *frame*, valor longe do tempo real.

### Pontos de interesse e homografia (3A e 3B)

O exercício 3A extrai pontos de interesse e descritores de duas imagens do mesmo prédio, a original e uma versão girada e com mudança de perspectiva, com *SIFT*, *ORB* e *AKAZE*. O *SIFT* encontrou 8617 e 6746 pontos, em cerca de 125 ms e 115 ms, com descritores de 128 valores. O *ORB*, limitado a 500 pontos, levou cerca de 15 ms e 12 ms, com descritores de 32 bytes. O *AKAZE* encontrou 5139 e 3989 pontos, em cerca de 90 ms e 70 ms, com descritores de 61 bytes. Os tempos dependem da máquina.

No exercício 3B, o *matching* entre as duas imagens com *SIFT* gerou 4764 correspondências com `BFMatcher` e *cross-check*, e 4316 correspondências aprovadas pelo teste de razão de *Lowe*, com limiar 0,75, usando o *FLANN*. Com essas correspondências, `cv2.findHomography` e *RANSAC* (limite de erro de 5,0 pixels) calcularam a homografia, com 4243 *inliers* e 73 *outliers*, ou seja, cerca de 98% das correspondências concordam com a mesma transformação.

### Rede neural convolucional (4A e 4B)

O exercício 4A treina uma rede convolucional para classificar os dígitos de 0 a 4 da base *MNIST*, com 80% das imagens de treino para o treinamento e 20% para a validação. A rede tem dois blocos de convolução e *MaxPooling*, com 32 e 64 filtros de 3 por 3, uma camada densa de 128 neurônios e uma saída *softmax* de 5 classes, num total de 224389 parâmetros. Depois de 10 épocas, com o otimizador *adam* e lotes de 128 imagens, a rede obteve loss de 0,0058 e acurácia de 0,9982 no conjunto de teste, com acurácia próxima à da validação, o que indica boa generalização para essa tarefa simples. O exercício 4B usa a camada densa de 128 neurônios como extrator de características de 20 imagens de teste, reduz os vetores a duas dimensões com *PCA* e compara a separação das classes com a do *ORB*. Nos pares comparados, o *ORB* teve em média 9,83 correspondências entre imagens da mesma classe e 7,17 entre classes diferentes, uma diferença pequena que mostra que ele distingue mal os dígitos, enquanto a rede organiza melhor as classes. Como são apenas 20 imagens, a comparação serve como ilustração, e não como medida precisa.

## TP3

O TP3 passa da descrição das imagens para a detecção, o rastreamento e a classificação de objetos, com *OpenCV*, *scikit-learn* e *TensorFlow/Keras*, do detector clássico de pedestres ao *fine-tuning* de uma rede pré-treinada. A estrutura é a mesma dos trabalhos anteriores, com um *notebook* que traz o código e a explicação de cada item. Como o treino das redes não usa semente fixa e os tempos dependem da máquina, os valores citados a seguir variam de uma execução para outra.

### Detecção de pedestres e detector próprio (1A e 1B)

O exercício 1A usa o detector de pessoas do *OpenCV*, que combina o descritor *HOG* com um classificador *SVM* já treinado (`cv2.HOGDescriptor` com `cv2.HOGDescriptor_getDefaultPeopleDetector`), nos 60 primeiros *frames* do vídeo do professor e compara dois cenários. No cenário rápido, com passo de 8 pixels e fator de escala 1,05, cada *frame* levou em média 71,6 ms, ou 13,96 FPS, e no cenário preciso, com passo de 4 pixels e fator de escala 1,03, levou 343,6 ms, ou 2,91 FPS. O número de detecções foi quase o mesmo, 121 contra 122, de modo que, para esse vídeo, o cenário rápido foi a melhor escolha. O exercício 1B treina um detector próprio de triângulos: a partir de 100 imagens positivas e 100 negativas de 64 por 128 pixels são extraídos vetores *HOG* de 3780 valores, divididos em 160 amostras de treino e 40 de teste, e o `SVC` com *kernel* RBF obteve acurácia de 0,9750, precisão de 0,9524 e recall de 1,0000. Aplicado como janela deslizante, com passo de 16 pixels e limiar de 0,7, em uma imagem com triângulos e círculos, o classificador analisou 851 janelas e aprovou 5, todas em torno dos três triângulos, em cerca de 498,6 ms.

### Subtração de fundo, CamShift e filtro de Kalman (2A e 2B)

O exercício 2A compara os subtratores de fundo *MOG2* e *KNN* em um vídeo de 900 *frames* com dois objetos em movimento, um quadrado e um círculo. O tempo médio foi de 2,32 ms por *frame* no *MOG2* e de 2,03 ms no *KNN*, e os dois encontraram os 2 objetos na maior parte dos *frames*, 822 de 900 no *MOG2* e 795 de 900 no *KNN*, com as contagens diferentes concentradas no início, em que o modelo de fundo ainda está sendo aprendido, e em alguns trechos do vídeo. Em seguida, o *CamShift* acompanha o quadrado a partir do histograma do canal de brilho de uma região inicial de 30 por 30 pixels dentro dele, já que uma região maior, que incluía parte do fundo, fez a elipse crescer até cobrir a imagem inteira, e os 900 centros obtidos são salvos em `PosCamShift.csv`. O exercício 2B usa esses centros como medidas de um filtro de *Kalman* de velocidade constante, com `cv2.KalmanFilter(4, 2)`. A distância média entre a posição predita e a medida foi de 3,17 pixels e a maior foi de 22,25 pixels, e a curva predita é mais suave nos trechos quase retos, mas passa do ponto nas mudanças bruscas de direção.

### Redes neurais na MNIST (3A e 3B)

O exercício 3A treina, na base *MNIST*, um *MLP* de 109386 parâmetros e uma *CNN* de 225034 e compara os dois modelos. Em 10 épocas, o *MLP* levou cerca de 1,20 s por época e obteve acurácia de 0,9741 no teste, enquanto a *CNN* levou cerca de 5,16 s e obteve 0,9887, com 113 erros contra 259 nas 10000 imagens de teste. O sinal de *overfitting* foi mais evidente na *CNN*, cuja *loss* de validação teve o menor valor na época 5, com 0,044, e subiu até cerca de 0,054 enquanto a de treino continuou caindo. O exercício 3B aplica a *CNN* a fotografias de 10 dígitos escritos em papel, binarizadas pelo método de *Otsu* e reduzidas a 28 por 28 pixels. A acurácia nas fotos foi de 0,30 tanto na rede treinada sem aumento de dados, que obteve 0,9892 no teste da *MNIST*, quanto na treinada com `ImageDataGenerator`, com rotação de até 15 graus e zoom de 10%, que obteve 0,9926. A diferença entre a *MNIST* e as fotos é explicada pelo *domain gap*: o papel das fotos é quadriculado, o *Otsu* mantém as linhas da grade e, depois da redução, o dígito fica com cerca de 7 pixels de altura, contra cerca de 20 na *MNIST*. Como são apenas 10 fotos, cada acerto vale 10 pontos percentuais, e o resultado serve como ilustração.

### Gênero e idade com redes pré-treinadas e *fine-tuning* (4A e 4B)

O exercício 4A combina o *Haar Cascade*, que localiza os rostos, com duas redes *Caffe* pré-treinadas, que estimam o gênero e a faixa etária, em um vídeo de 30 *frames* gerado a partir da foto de cinco rostos usada no TP2. O FPS médio foi de 9,33, abaixo dos 30 FPS do vídeo, o gênero foi classificado corretamente em 5 dos 5 rostos, e quatro rostos receberam a faixa de 25 a 32 anos, enquanto o rosto 3, de um homem adulto, recebeu a de 8 a 12 anos. O exercício 4B faz o *fine-tuning* da *MobileNetV2*, com a base congelada e uma cabeça nova de 128 neurônios, *Dropout* de 30% e duas saídas, para classificar o gênero em 1000 imagens da base *UTKFace*, 500 de cada gênero, reduzidas a 96 por 96 pixels e divididas em 700 para treino, 150 para validação e 150 para teste. O *EarlyStopping* encerrou o treino na época 8, com os pesos da época 5 restaurados, e no teste o modelo ajustado obteve acurácia de 0,8667, contra 0,8467 do modelo *Caffe*, uma diferença de apenas três imagens. O modelo ajustado ocupa 11,1 MB, contra 43,5 MB do *Caffe*, mas a latência medida foi de 384,2 ms por rosto, contra 7,7 ms, valor que depende de a latência do *Keras* ter sido medida imagem a imagem na CPU.

## AT

O AT é a avaliação integrativa da disciplina e encadeia, em um único *notebook*, a calibração da câmera, a classificação com o módulo DNN do *OpenCV*, a detecção em tempo real, o rastreamento e a segmentação semântica, medindo o desempenho de cada etapa. Os resultados abaixo são os da execução no VS Code, com Python 3.12.6 e *OpenCV* 5.0.0, e os tempos dependem da máquina, de modo que as execuções no *Colab* resultam em tempos maiores e, no exercício 2A, em uma acurácia um pouco diferente, já que a rede é treinada de novo a cada execução.

### Calibração de câmera e realidade aumentada (1A e 1B)

O exercício 1A calibra a câmera com 15 imagens de um tabuleiro de 7 por 6 cantos internos e quadrados de 40 mm, usando `cv2.findChessboardCorners` e `cv2.calibrateCamera`, e os cantos foram encontrados nas 15 imagens. A matriz intrínseca ficou com fx de 800,77, fy de 811,17, cx de 481,62 e cy de 361,27, os coeficientes de distorção foram k1 de -0,2583, k2 de 0,5704, p1 de 0,0020, p2 de -0,0012 e k3 de -2,1950, e o erro de reprojeção médio foi de 0,1971 pixel, entre 0,1202 e 0,2854 pixel nas imagens, com erro RMS de 0,2039 pixel. Os parâmetros são salvos em `Calibracao_Camera.npz`. No exercício 1B, o tabuleiro do vídeo é detectado com `cv2.solvePnP` e um cubo virtual de 40 mm de aresta é projetado sobre o canto de origem com `cv2.projectPoints`, com uma cor por face. O tabuleiro foi detectado nos 180 quadros, a rotação em torno do eixo x foi de -1,045 a 1,048 radiano, e a distância z caiu de 646,35 mm para 473,22 mm.

### Classificação com OpenCV DNN e *pipeline* integrado (2A e 2B)

O exercício 2A treina uma rede convolucional para os dígitos do *MNIST*, com 693.962 parâmetros, 48000 imagens de treino, 12000 de validação e 10000 de teste, exporta a rede para ONNX (2713,7 KB) e a carrega com `cv2.dnn.readNetFromONNX`. Nas 10000 imagens de teste, o *Keras* levou 0,0695 ms por imagem e usou 4,88 MB, e o *OpenCV DNN* levou 0,0889 ms por imagem e usou 705,91 MB, ambos com acurácia top-1 de 98,70%. Em 10 imagens de dígitos distintos, nove foram acertadas no top-1, e o dígito 3 foi classificado como 5, com 52,8%, ficando em segundo lugar, com 26,31%. O exercício 2B encadeia, sobre o vídeo do tabuleiro, a correção de distorção, a ROI por faixa HSV, os pontos *ORB*, o detector *HOG* com *SVM* de pessoas e a classificação pela rede do 2A. O tempo médio por quadro, em 180 quadros, foi de 10,21 ms no `undistort`, 38,58 ms na ROI, 5,35 ms no *ORB*, 70,37 ms no *HOG* e 0,51 ms na rede, num total de 125,01 ms, ou cerca de 8 FPS. O *HOG* não encontrou pessoas, como esperado, e as classes atribuídas pela rede de dígitos ao tabuleiro não têm significado, pois confirmam apenas que o encadeamento funciona.

### Detecção com YOLO e SSD (3A)

O exercício 3A compara, pelo módulo DNN, o *YOLOv8n*, exportado com entrada de 640 por 640 pixels, e o *SSD MobileNetV2*, com *Non-Maximum Suppression* de limiar 0,4. Na imagem de rua, o *YOLOv8n* teve 97 previsões acima da confiança mínima antes do NMS e 11 objetos depois, com 4 carros, 5 pessoas e 2 semáforos, e o *SSD* encontrou 9 objetos, com 5 pessoas e 4 carros, sem os semáforos. Em 50 quadros de `video_street.mp4`, de 1920 por 1080 pixels, o resultado foi o da tabela abaixo.

| Modelo | Latência (ms) | FPS | Parâmetros | Arquivo (MB) |
|---|---|---|---|---|
| YOLOv8n | 43,45 | 23,0 | 3.193.926 | 12,26 |
| SSD MobileNetV2 | 37,34 | 26,8 | 16.834.009 | 66,36 |

O *SSD* foi cerca de 1,2 vez mais rápido, mas tem cerca de 5 vezes mais parâmetros e arquivo, e por isso o *YOLOv8n* foi considerado o mais adequado para um sistema com pouca memória, escolha que se inverteria se o critério fosse acompanhar os 25 FPS do vídeo, que só o *SSD* alcançou.

### Rastreamento com ID persistente (3B)

O exercício 3B integra o *YOLOv8n* a um rastreador por IoU entre quadros consecutivos, com limiar de IoU de 0,3, confiança mínima de 0,5, tolerância de 5 quadros de ausência e trilha dos últimos 30 quadros, e grava o vídeo anotado em `Video_AT_3B_resultado.mp4`. Nos 349 quadros do vídeo, que duram 13,96 s, foram criados 72 IDs, sendo 10 carros e 62 pessoas, com 72 entradas e 60 saídas acumuladas, e 12 objetos ainda rastreados no último quadro. Foram estimadas 3 trocas de ID, o que dá 12,9 por minuto de vídeo. Uma entrada é a criação de um ID e uma saída é o fim de uma trilha, e não a travessia de uma linha, e a taxa de trocas é uma estimativa feita sem anotação manual.

### Segmentação semântica e relatório (4A e 4B)

O exercício 4A aplica a rede *DeepLab*, treinada no *Cityscapes* com 19 classes, a cinco imagens externas, uma foto colorida e quatro quadros em tons de cinza do vídeo, e exibe o mapa de classes, a sobreposição semitransparente e a comparação com a segmentação por HSV, além da porcentagem de área de cada classe. Na foto colorida, a rua ocupou 40,68% da área, a vegetação 20,24% e os carros 13,97%, e a faixa de verde do HSV marcou 3,17%, valor menor porque a classe vegetação da rede incluiu trechos de céu. Nos quatro quadros em tons de cinza, o HSV marcou 0,00% em todos, enquanto a rede continuou segmentando a cena, com erros como o céu cinza rotulado como edifício no quadro 100. O item 4B é o [relatório técnico](AT/Relat%C3%B3rio%20T%C3%A9cnico%20AT.md), que reúne o *pipeline* completo, a tabela comparativa das técnicas dos TPs e do AT, a análise comparativa para um sistema de 5 W, a proposta de arquitetura para um veículo autônomo urbano, a discussão ética do rastreamento de pedestres e as lacunas observadas para a DR4.

## Como executar

### No *Google Colab*

O caminho mais simples é abrir o *notebook* pelo botão "Open In Colab" no topo desta página, e o do AT só funciona depois que a pasta `AT` estiver na *branch* `main`. O *Colab* já traz *OpenCV*, *NumPy* e *Matplotlib* instalados, e as primeiras células do TP2 instalam o *OpenCV* 4.11.0.86, o *DeepFace* e o *tf-keras*. No TP3, as duas primeiras células reinstalam o *OpenCV* na versão 4, uma vez que a versão 5 não tem `HOGDescriptor` nem `CascadeClassifier`, e, se o `cv2` já tiver sido importado na sessão, é preciso reiniciá-la depois dessas duas células. Como os *notebooks* leem os arquivos pelo nome, sem caminho, é preciso enviar para a sessão, pelo painel de arquivos à esquerda, os vídeos, as imagens e o `haarcascade_frontalface_default.xml` da pasta do trabalho. No TP3, o *Haar Cascade* vem do próprio *OpenCV*, e basta enviar os vídeos, as imagens, as fotos dos dígitos e os arquivos ZIP da pasta `TP3`, pois a base *UTKFace*, de cerca de 107 MB, e os dois modelos *Caffe*, de cerca de 45 MB cada, são baixados pelo próprio *notebook* quando a célula é executada. No AT, a primeira célula instala o *OpenCV* 5.0.0.93, baixa o SSD e o `coco.names` e exporta o *YOLOv8n*, e é preciso enviar a pasta `Imagens_AT_1A`, `Video_AT_1B.mp4`, `Imagem_AT_1B.png`, `Imagem_AT_3A.jpg`, `video_street.mp4` e `model.onnx`, com reinício da sessão depois dessa célula se o `cv2` já tiver sido importado. Esses arquivos são apagados quando a sessão termina e precisam ser enviados de novo em uma sessão nova. Como o *Colab* não abre as janelas do *OpenCV*, os *frames* e as imagens são exibidos com o *Matplotlib*.

### No computador

Com Python instalado, as bibliotecas e o *Jupyter* podem ser instalados e o *notebook* aberto a partir da raiz do repositório. Os quatro *notebooks* foram salvos com o Python 3.12.6, e o TP3 baixa a base *UTKFace* e os modelos *Caffe* na primeira execução, o que exige conexão com a internet. O AT também exige conexão na primeira execução, para baixar o SSD e o `coco.names` e para o *Ultralytics* obter o `yolov8n.pt`.

```
pip install opencv-python==4.11.0.86 numpy matplotlib scikit-learn tensorflow deepface tf-keras notebook
jupyter notebook TP1/26E4_2_TP_1.ipynb
jupyter notebook TP2/26E4_2_TP_2.ipynb
jupyter notebook TP3/26E4_2_TP_3.ipynb
```

O AT usa o *OpenCV* 5.0, e não o 4, porque o módulo DNN da versão 4 não conseguiu importar o SSD MobileNetV2 nem a *DeepLab* fornecidos pelo professor. A versão `headless` comum da 5.0 não traz `HOGDescriptor` nem `CascadeClassifier`, que o exercício 2B usa, e por isso foi escolhido o pacote `opencv-contrib-python-headless`. A primeira célula do *notebook* executa os três comandos abaixo, nesta ordem, pois o pacote `ultralytics` instala o `opencv-python` como dependência e sobrescreveria a versão fixada se fosse instalado depois.

```
pip install onnx onnxruntime tf2onnx onnxslim psutil ultralytics tensorflow keras scikit-learn matplotlib
pip uninstall -y opencv-python opencv-contrib-python opencv-python-headless opencv-contrib-python-headless
pip install opencv-contrib-python-headless==5.0.0.93
jupyter notebook AT/26E4_2_AT.ipynb
```

Se o `cv2` já tiver sido carregado, o *kernel* deve ser reiniciado antes de continuar.

Os *notebooks* procuram os arquivos de vídeo e imagem na própria pasta, que no repositório já é a `TP1`, a `TP2` ou a `TP3`. As primeiras células do TP2, do TP3 e do AT reinstalam o *OpenCV* na versão de que cada um precisa, e como o AT usa a versão 5.0 e o TP2 e o TP3 usam a 4, ao trocar de trabalho o *kernel* deve ser reiniciado depois dessas células. As células devem ser executadas na ordem, uma vez que as funções de cada exercício são definidas antes da célula de teste que as chama.

## Material de terceiros

Os vídeos, as imagens e os arquivos ZIP das pastas `TP1`, `TP2`, `TP3` e `AT`, com exceção das fotos dos dígitos do TP3, são materiais da disciplina fornecidos pelo professor e ficam no repositório apenas para permitir a execução dos *notebooks*, e o classificador `haarcascade_frontalface_default.xml` é distribuído com o *OpenCV*. Os direitos pertencem aos seus autores.

Os modelos *Caffe* de gênero e idade usados no TP3 são de Gil Levi e Tal Hassner, do artigo "Age and Gender Classification Using Convolutional Neural Networks", apresentado no *CVPR Workshops* de 2015, e são baixados do repositório dos autores, que não declara uma licença de código aberto e pede que o artigo seja citado. A base *UTKFace* é baixada de uma cópia publicada no *Hugging Face* (`py97/UTKFace-Cropped`) e é destinada à pesquisa não comercial. Nenhum desses arquivos é distribuído neste repositório.

No AT, o `model.onnx` da *DeepLab* é fornecido pelo professor. O `yolov8n.pt` e o `yolov8n.onnx` são o modelo *YOLOv8n* da *Ultralytics*, distribuído sob a licença AGPL-3.0. O arquivo ONNX do *SSD MobileNetV2* é baixado do repositório `opencv/opencv_contribution` do *Hugging Face*, e o `coco.names` é baixado do repositório `pjreddie/darknet`. Os direitos desses arquivos pertencem aos seus autores, e eles ficam no repositório apenas para permitir a execução do *notebook*.

## Uso de inteligência artificial

Conforme as regras da disciplina, este repositório contou com a ajuda da ferramenta de inteligência artificial *Claude*, da *Anthropic*, para a resolução de eventuais erros no código e como auxílio na elaboração do relatório. No AT, a ferramenta também foi usada para avaliar erros de importação de modelos, para resolver erros referentes ao ambiente escolhido e para reescrever os blocos de código que diferem no procedimento de execução entre o *Colab*, onde o código foi escrito, e o VS Code.

## Autor

Gabriel Carvalho — [@Gabriel5595](https://github.com/Gabriel5595)