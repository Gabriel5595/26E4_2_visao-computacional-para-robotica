# Relatório técnico: pipeline integrativo de percepção visual para um veículo autônomo urbano

## 1. Introdução

Este relatório documenta o Assessment da disciplina de Visão Computacional para Robótica e mostra como as técnicas dos três trabalhos práticos anteriores e dos exercícios do AT se juntam em um único pipeline de percepção visual. No TP1 foram feitas a captura, a conversão de cor, a limiarização e a extração de contornos. No TP2 entraram a estimativa de profundidade, os descritores locais, o reconhecimento facial e as redes convolucionais. No TP3 foram trabalhados o detector HOG com SVM, a subtração de fundo, o CamShift, o Filtro de Kalman e o fine-tuning de redes. O AT acrescentou a calibração de câmera, a realidade aumentada, a classificação com o módulo DNN do OpenCV, a detecção com YOLO e SSD, o rastreamento com ID persistente e a segmentação semântica. A ideia central é que a câmera é o sensor primário de um veículo autônomo, e que cada etapa transforma a imagem em uma informação mais simples e mais útil para a decisão.

## 2. Ambiente, instalação e execução

Os exercícios foram escritos em um notebook Jupyter, o 26E4_2_AT.ipynb, e os resultados deste relatório são os da execução final no VS Code, com Python 3.12.6 e OpenCV 5.0.0. A versão 5.0 do OpenCV é necessária porque as versões 4.x não conseguem importar o modelo SSD MobileNetV2 nem o DeepLab fornecidos pelo professor, e o pacote escolhido foi o opencv-contrib-python-headless 5.0.0.93, que mantém o HOGDescriptor e o CascadeClassifier usados no exercício 2B. O ambiente é preparado pela primeira célula do notebook, que executa os três comandos abaixo, baixa o modelo SSD e o arquivo coco.names, apaga qualquer yolov8n.onnx anterior e exporta o YOLOv8n com a entrada de 640 por 640 pixels (imgsz=640, opset=12).

```
%pip install -q onnx onnxruntime tf2onnx onnxslim psutil ultralytics tensorflow keras scikit-learn matplotlib
%pip uninstall -y -q opencv-python opencv-contrib-python opencv-python-headless opencv-contrib-python-headless
%pip install -q opencv-contrib-python-headless==5.0.0.93
```

A ordem dos comandos importa, já que o pacote ultralytics instala o opencv-python como dependência, e esse pacote sobrescreveria a versão fixada se fosse instalado depois. Depois da primeira execução é preciso reiniciar o kernel, e a célula deve ser rodada de novo para que o cv2 carregado seja o da versão 5.0.0. Em seguida, cada exercício é executado pelas suas células, na ordem em que aparecem, com o notebook na mesma pasta dos arquivos de entrada (a pasta Imagens_AT_1A, o Video_AT_1B.mp4, o Imagem_AT_3A.jpg, o video_street.mp4 e o model.onnx da DeepLab). As imagens do 1A são as Tabuleiro_01.png a Tabuleiro_15.png. O 1A salva a calibração em Calibracao_Camera.npz, o 2A exporta a rede para CNN_MNIST.onnx, e o 3B grava o vídeo anotado em Video_AT_3B_resultado.mp4. As evidências de execução, que são os prints de terminal, as figuras, as curvas de treino e as tabelas comparativas, estão nas saídas das células do notebook e no vídeo do exercício 3B.

O código foi escrito nativamente no Google Colab, e por isso alguns blocos precisaram ser reescritos para o VS Code, como os comandos de shell iniciados por exclamação (instalação com pip, download com wget e remoção com rm), que foram trocados por %pip, urllib e os. Também podem existir diferenças entre as explicações e os números obtidos no Colab e no VS Code, devido ao poder de processamento de cada ambiente. O YOLOv8n levou 322,47 ms por quadro no Colab e 43,45 ms no VS Code, cerca de 7,4 vezes mais, e o pipeline do exercício 2B levou 698,20 ms por quadro no Colab e 125,01 ms no VS Code, cerca de 5,6 vezes mais. Como a rede do 2A é treinada de novo a cada execução, a acurácia top-1 também mudou, de 98,34% no Colab para 98,70% no VS Code. Por isso, todos os valores deste relatório vêm da execução no VS Code, e os tempos devem ser lidos como medidas daquela máquina, e não como valores absolutos.

## 3. Diagrama do pipeline completo

```
[Câmera ou vídeo]
        |
        v
[1. Calibração e correção de distorção]
 findChessboardCorners, calibrateCamera, undistort, solvePnP, projectPoints (exercício 1)
        |
        v
[2. Pré-processamento]
 BGR para HSV, inRange, morfologia, ROI (TP1 e TP2, usados no exercício 2B)
        |
        v
[3. Detecção clássica]
 ORB, HOG com SVM, Haar Cascade, MOG2 e KNN, CamShift (TP2 e TP3, usados no exercício 2B)
        |
        v
[4. Detecção profunda]
 Classificação com OpenCV DNN (2A), YOLOv8n e SSD MobileNetV2 com NMS 0,4 (3A)
        |
        v
[5. Rastreamento]
 IoU entre quadros, ID persistente, trilha de 30 quadros, contagem de entradas e saídas (3B), Filtro de Kalman (TP3)
        |
        v
[6. Segmentação semântica]
 DeepLab com 19 classes do Cityscapes, máscara semitransparente, porcentagem por classe (4A)
        |
        v
[Mapa da cena: objetos com ID, posição e área livre]
```

O pipeline é sequencial, e a saída de cada etapa serve de entrada para a seguinte. A calibração entrega a matriz K e os coeficientes de distorção, que corrigem cada quadro antes de qualquer medição. O pré-processamento isola a região de interesse por cor, e a detecção clássica extrai pontos, formas e movimento dessa região sem treino pesado. A detecção profunda encontra e classifica vários objetos de uma vez, o rastreamento dá a cada objeto uma identidade que dura vários quadros, e a segmentação descreve a cena inteira pixel a pixel, o que complementa as caixas dos detectores.

## 4. Decisões e evidências de cada exercício

No exercício 1A foram usadas 15 imagens de um tabuleiro de 7 por 6 cantos internos, com quadrados de 40 mm, e todas tiveram os cantos encontrados. A calibração resultou em fx de 800,77, fy de 811,17, cx de 481,62 e cy de 361,27, com erro RMS de 0,2039 pixel e erro médio de reprojeção de 0,1971 pixel, variando de 0,1202 pixel na imagem 9 a 0,2854 pixel na imagem 6. Como o erro ficou abaixo de um pixel em todas as imagens, a matriz K foi adotada nos exercícios seguintes. No 1B, o cubo de aresta de 40 mm foi projetado com solvePnP e projectPoints sobre o vídeo do tabuleiro, e o tabuleiro foi detectado em 180 dos 180 quadros. O vetor de rotação em x foi de menos 1,045 radiano no quadro 1 a 1,048 no quadro 180, e a translação em z foi de 646,35 mm a 473,22 mm, o que mostra a câmera se aproximando e girando em relação ao tabuleiro.

No exercício 2A, foi usada uma CNN própria para os dígitos do MNIST, com 693.962 parâmetros, exportada para ONNX em um arquivo de 2713,7 KB e carregada com cv2.dnn.readNetFromONNX. O módulo DNN do OpenCV levou 0,0889 ms por imagem e o Keras 0,0695 ms, ambos com acurácia top-1 de 98,70%. O uso de memória foi de 705,91 MB no OpenCV e de 4,88 MB no Keras. O top-3 acertou 9 dos 10 dígitos testados, e o único erro foi o dígito 3, classificado como 5 com 52,8% de confiança, mas com o 3 em segundo lugar. No 2B, o pipeline sequencial de cinco etapas levou 125,01 ms por quadro, ou cerca de 8 quadros por segundo, e o HOG com SVM respondeu por 70,37 ms, ou 56% do total. O HOG não encontrou pessoas no vídeo do tabuleiro, como esperado, e a classe atribuída à ROI pela rede de dígitos não tem significado, pois um tabuleiro não é um dígito, e isso mostra que o resultado confirma o encadeamento, e não a classificação.

No exercício 3A, o YOLOv8n e o SSD MobileNetV2 foram comparados com o NMS de limiar 0,4. Na imagem de rua, o YOLOv8n teve 97 previsões sem o NMS e 11 objetos com ele, com 4 carros, 5 pessoas e 2 semáforos, e o SSD encontrou 9 objetos, com 5 pessoas e 4 carros, sem os semáforos. Nos 50 quadros do vídeo de 1920 por 1080 pixels, o YOLOv8n teve latência de 43,45 ms, ou 23,0 FPS, com 3.193.926 parâmetros e arquivo de 12,26 MB, e o SSD teve 37,34 ms, ou 26,8 FPS, com 16.834.009 parâmetros e arquivo de 66,36 MB. O SSD foi cerca de 1,2 vez mais rápido, mas o arquivo é cerca de 5,4 vezes maior, e por isso, e pela detecção dos semáforos, o YOLOv8n foi considerado o mais adequado para um sistema com pouca memória. Se o critério fosse acompanhar o vídeo de 25 quadros por segundo, apenas o SSD o alcançou nesta máquina.

No exercício 3B, o YOLOv8n foi integrado a um rastreador por IoU, com limiar de 0,3, confiança mínima de 0,5 e tolerância de 5 quadros de ausência, aplicado aos 349 quadros do vídeo, que duram 13,96 s. Foram criados 72 IDs, sendo 10 carros e 62 pessoas, com 72 entradas e 60 saídas, e 12 objetos ainda rastreados no último quadro. Foram estimadas 3 trocas de ID, nos quadros 136, 243 e 348, o que dá 12,9 trocas por minuto de vídeo. Essa taxa é uma estimativa, pois não há anotação manual do vídeo, e por isso não se sabe quantas trocas deixaram de ser contadas. Uma entrada é a criação de um ID, e não a travessia de uma linha, e por isso o número 72 representa identidades criadas, e não pessoas distintas.

No exercício 4A, a DeepLab, treinada no Cityscapes com 19 classes, foi aplicada a cinco imagens, uma foto colorida de rua e quatro quadros do vídeo em tons de cinza. Na foto colorida, a rua ocupou 40,68% da área, a vegetação 20,24% e os carros 13,97%, enquanto a faixa de verde do HSV marcou apenas 3,17%. Na sobreposição, a classe vegetação cobriu também trechos de céu encoberto, de modo que parte dos 20,24% é erro da rede. Nos quatro quadros em tons de cinza, o HSV marcou 0,00% em todos, pois sem cor não há matiz, enquanto a DeepLab continuou segmentando a cena, com a classe edifício ocupando de 53,97% a 72,05%. No quadro 100, o céu cinza foi rotulado como edifício, o que também mostra uma limitação da rede.

## 5. Tabela comparativa das técnicas

A tabela reúne as técnicas estudadas com as métricas que foram de fato medidas nas execuções finais de cada trabalho. Onde a velocidade ou outra métrica não foi medida no exercício, isso está indicado, para que nenhum valor seja inferido.

| Origem | Técnica | Velocidade | Acurácia ou qualidade | Complexidade |
|---|---|---|---|---|
| TP1 1A | Captura de vídeo e FPS | 168 a 2578 FPS só lendo os quadros, cerca de 8 FPS exibindo com Matplotlib | Não se aplica | Uma leitura por quadro |
| TP1 2A e 2B | Conversão HSV e LAB, sharpening | Não medida | Variância do Laplaciano de 360,6 (original), 7100,45 (sharpening manual) e 730,65 (unsharp masking) | Kernel 3 por 3 e filtro Gaussiano |
| TP1 3A | Limiar global, Otsu e adaptativo | Não medida | Limiar global de 128 e Otsu com T de 146, com o Otsu perdendo mais área que o global, e o adaptativo foi o melhor, porém com ruído | Um limiar para a imagem (global, Otsu) ou um por janela (adaptativo) |
| TP1 3B e 4A | Canny, contornos e desvio por HSV | Não medida isoladamente | Desvio com saltos de até 0,04 entre quadros, pois a máscara das calças se dividiu em 2 blobs | Detecção de bordas e contornos |
| TP2 1A | Disparidade estéreo (StereoBM) | Não medida | Mapa de 724 por 1073 com valores brutos de menos 16 a 1008 (63 vezes 16) | 64 disparidades |
| TP2 1B | ROI por HSV em vídeo | Não medida | ROI entre 0,09% e 0,45% da área, blob encontrado em 200 de 200 quadros | Faixa HSV e morfologia |
| TP2 2A | Haar Cascade | Não medida | A configuração de alta sensibilidade teve 6 falsos positivos | Janela deslizante em várias escalas |
| TP2 2B | Reconhecimento facial (Facenet) | 106448 ms com 3 rostos e 202020 ms com 6 rostos | Limiar de distância de 0,40 | Rede profunda aplicada a cada rosto |
| TP2 3A | SIFT | 125 ms e 115 ms nas duas imagens | 8617 e 6746 keypoints | Descritor de 128 valores float32 |
| TP2 3A | ORB | 15 ms e 12 ms | 500 e 500 keypoints | Descritor de 32 bytes |
| TP2 3A | AKAZE | 90 ms e 70 ms | 5139 e 3989 keypoints | Descritor de 61 bytes |
| TP2 3B | Matching e homografia com RANSAC | Não medida | 4316 correspondências aprovadas, 4243 inliers e 73 outliers (cerca de 98%) | RANSAC sobre as correspondências |
| TP2 4A | CNN em dígitos de 0 a 4 | Não medida | Acurácia de teste de 0,9982 e loss de 0,0058 | 224.389 parâmetros |
| TP2 4B | Features da CNN com PCA, comparadas com ORB | Não medida | Os 2 primeiros componentes do PCA explicam 33,69% e 24,39% da variância (58,07% no total), e o ORB teve em média 9,83 correspondências entre imagens da mesma classe e 7,17 entre classes diferentes | Redução de dimensionalidade e casamento de pontos |
| TP3 1A | HOG com SVM pré-treinado, cenário rápido | 71,6 ms por quadro (13,96 FPS) | 121 detecções em 60 quadros | Passo 8 e escala 1,05 |
| TP3 1A | HOG com SVM pré-treinado, cenário preciso | 343,6 ms por quadro (2,91 FPS) | 122 detecções em 60 quadros | Passo 4 e escala 1,03 |
| TP3 1B | HOG com SVM próprio (triângulos) | 498,6 ms para a janela deslizante | Acurácia 0,9750, precisão 0,9524 e recall 1,0000, com 5 das 851 janelas aprovadas | SVM com núcleo RBF |
| TP3 2A | MOG2 e KNN | 2,32 ms (MOG2) e 2,03 ms (KNN) por quadro | 2 objetos corretos em 822 de 900 quadros (MOG2) e em 795 de 900 (KNN) | Modelo de fundo por pixel |
| TP3 2A e 2B | CamShift e Filtro de Kalman | Não medida | CamShift seguindo o quadrado em todos os quadros amostrados, e distância média de 3,17 pixels e máxima de 22,25 pixels em 900 posições do Kalman | Atualização recursiva de matrizes pequenas |
| TP3 3A | MLP e CNN no MNIST | 1,20 s (MLP) e 5,16 s (CNN) por época | Acurácia de teste de 0,9741 (MLP) e 0,9887 (CNN) | 109.386 e 225.034 parâmetros |
| TP3 3B | CNN em fotos próprias e data augmentation | Não medida | MNIST 0,9892 sem e 0,9926 com data augmentation, e 0,30 nas fotos nos dois casos (diferença de domínio) | Mesma CNN, com dados aumentados |
| TP3 4A | Haar com redes Caffe de gênero e idade | 9,33 FPS | Gênero correto em 5 de 5 rostos, com a idade questionável em um deles | Redes Caffe pré-treinadas |
| TP3 4B | Rede Caffe contra fine-tuning da MobileNetV2 na UTKFace | 7,7 ms (Caffe) e 384,2 ms (Keras) por imagem, e treino de 17,4 s | Acurácia de 0,8467 (127 de 150) no Caffe e de 0,8667 (130 de 150) na MobileNetV2 | 43,5 MB (Caffe) e 11,1 MB (MobileNetV2) |
| AT 1A e 1B | Calibração e pose com solvePnP | Não medida | Erro RMS de 0,2039 pixel, tabuleiro detectado em 180 de 180 quadros | 15 imagens, 4 parâmetros intrínsecos e 5 de distorção |
| AT 2A | Classificação com OpenCV DNN contra Keras | 0,0889 ms (OpenCV) e 0,0695 ms (Keras) por imagem | Acurácia top-1 de 98,70% nos dois | 693.962 parâmetros, 705,91 MB e 4,88 MB de memória |
| AT 2B | Pipeline integrado | 125,01 ms por quadro (cerca de 8 FPS) | Não se aplica | HOG 70,37 ms, HSV 38,58 ms, undistort 10,21 ms, ORB 5,35 ms, DNN 0,51 ms |
| AT 3A | YOLOv8n | 43,45 ms (23,0 FPS) | 11 objetos na imagem de teste, com 2 semáforos | 3.193.926 parâmetros e 12,26 MB |
| AT 3A | SSD MobileNetV2 | 37,34 ms (26,8 FPS) | 9 objetos na imagem de teste, sem semáforos | 16.834.009 parâmetros e 66,36 MB |
| AT 3B | Rastreamento por IoU | Não medida isoladamente | 72 IDs e 3 trocas estimadas (12,9 por minuto) | Associação por IoU com limiar 0,3 |
| AT 4A | DeepLab contra HSV | Não medida | Vegetação de 20,24% (DeepLab) e 3,17% (HSV) na foto, e 0,00% do HSV nos quadros em cinza | 19 classes, entrada de 513 por 513 |

As medidas de tempo dependem da máquina, e as dos TPs e do AT foram obtidas em computadores e em ambientes diferentes, de modo que servem para comparar técnicas dentro do mesmo exercício, e não para comparar exercícios entre si. Pelo que foi explicado na seção 2, os tempos do Colab e do VS Code podem diferir bastante, e os desta tabela são os das execuções finais.

## 6. Viabilidade em hardware embarcado de 5 W

Todas as medições deste trabalho foram feitas em CPU, sem GPU, em um computador pessoal com processador AMD Ryzen 7 5800H, e o consumo de energia não foi medido em nenhum exercício. Por isso, não é possível afirmar com dados que uma técnica cabe ou não em 5 W, e a análise a seguir apenas ordena as técnicas pelo custo que de fato foi medido, usando o tempo por quadro, o número de parâmetros e o tamanho do arquivo como indicadores. Os tempos também dependem da máquina, como mostrou a diferença entre o Colab e o VS Code, e por isso valem como comparação entre técnicas, e não como previsão para outro hardware.

As técnicas de menor custo medido são as candidatas mais naturais a um sistema com pouca energia. A correção de distorção levou 10,21 ms por quadro, a subtração de fundo levou 2,32 ms (MOG2) e 2,03 ms (KNN), o ORB levou 5,35 ms e a classificação da rede de dígitos pelo módulo DNN levou 0,0889 ms por imagem, com um arquivo de 2713,7 KB. A segmentação por faixa HSV levou 38,58 ms no pipeline do 2B. O rastreador por IoU e o Filtro de Kalman não tiveram o tempo medido separadamente, e por isso não é possível compará-los em milissegundos com as demais.

As redes de detecção têm custo medido maior. O YOLOv8n levou 43,45 ms por quadro, com 3.193.926 parâmetros e arquivo de 12,26 MB, e o SSD MobileNetV2 levou 37,34 ms, com 16.834.009 parâmetros e arquivo de 66,36 MB. Pelos dados, o YOLOv8n é o de menor tamanho e o SSD o de menor tempo, e a escolha depende do critério, como discutido no exercício 3A. Já o HOG com SVM levou 70,37 ms no pipeline do 2B e 343,6 ms no cenário preciso do TP3, e o reconhecimento facial do TP2 levou de 106448 ms a 202020 ms, o que os coloca entre as técnicas de maior custo medido neste trabalho. A latência da DeepLab não foi medida, e por isso ela fica sem classificação nesta análise. Em resumo, os dados permitem apenas dizer quais técnicas foram mais leves e mais pesadas na máquina usada, e a confirmação da viabilidade em 5 W exigiria medir o consumo no dispositivo de destino, o que não foi feito.

## 7. Proposta de arquitetura de percepção para um veículo autônomo urbano

A arquitetura proposta usa cinco técnicas da disciplina, na mesma ordem do pipeline implementado no AT. A calibração da câmera (1A) fornece a matriz K e os coeficientes de distorção, e cada quadro passa pelo undistort antes das etapas seguintes. O detector YOLOv8n (3A) localiza carros, pessoas e semáforos, e foi o escolhido por ter o menor arquivo e por ter encontrado os semáforos que o SSD não encontrou. O rastreamento por IoU (3B) atribui um ID persistente e uma trilha a cada objeto detectado, e o Filtro de Kalman (TP3) pode ser acrescentado a essa etapa para suavizar a trajetória, como foi feito no exercício 2B do TP3. A segmentação semântica da DeepLab (4A) descreve a cena inteira, com classes como rua e calçada, o que complementa as caixas do detector, que só indicam onde estão os objetos.

A segmentação por faixa HSV ficou de fora do núcleo da arquitetura, pois no 4A ela marcou 0,00% em todos os quadros em tons de cinza, enquanto a DeepLab continuou segmentando a cena. Na foto colorida ela também marcou apenas 3,17% de verde, contra 20,24% da classe vegetação da DeepLab, que incluía trechos de céu. A saída desse conjunto é uma lista de objetos com ID e trilha e um mapa de classes por pixel. Conforme o professor explicou em aula, um veículo autônomo usa vários sensores, como GPS, LiDAR, radar e sonar, e a câmera é apenas um deles. Esta proposta cobre somente a parte de câmera, que foi o que a disciplina trabalhou até agora, e a combinação com os outros sensores não faz parte do que foi implementado.

## 8. Considerações éticas do rastreamento de pedestres

O sistema do exercício 3B poderia ser usado para contar pedestres com um drone de vigilância urbana, e o enunciado pede a discussão das considerações éticas desse uso. A primeira questão é a privacidade, pois o drone filma pessoas em espaço público que não deram consentimento, e o rastreamento com ID persistente acompanha cada pessoa por vários quadros. O programa do 3B só imprime contagens, mas a mesma trilha que serve para contar poderia, em outro uso, acompanhar uma pessoa específica, e por isso a finalidade do sistema importa tanto quanto a técnica.

A segunda questão é a confiabilidade do número que o sistema produz. No vídeo de teste foram criados 72 IDs, e esse valor representa identidades criadas, e não pessoas distintas, já que uma mesma pessoa pode receber outro ID ao reaparecer. As trocas de ID foram apenas estimadas, em 12,9 por minuto, sem anotação manual do vídeo, e o desempenho foi medido em um vídeo de rua, que é diferente de imagens aéreas de um drone. Como a contagem tem esse grau de incerteza, ela não é suficiente para fundamentar decisões sobre pessoas, e o professor também citou, em aula, que os veículos autônomos trazem questões de segurança, o que reforça a necessidade de cuidado com o resultado.

## 9. Lacunas observadas para a DR4

O conteúdo da DR4 ainda não foi visto, e por isso as lacunas a seguir não são previsões do que será ensinado. Elas são pontos que ficaram sem resolução nos exercícios e que o enunciado ou o professor ligam a veículos autônomos.

A primeira lacuna é a distância e a posição reais. O enunciado cita a odometria visual, a estimativa de profundidade e a detecção de faixas como tarefas que dependem da câmera calibrada, mas nenhuma delas foi implementada. No TP2, o mapa de disparidade do StereoBM foi lido como um mapa de valores relativos, com o pixel mais próximo em 255 e o mais distante em 6, sem converter para metros, e a pose do solvePnP só foi estimada em relação a um tabuleiro conhecido. O professor também explicou em aula que o GPS pode falhar em cidades, por causa de prédios, pontes e túneis, e que o veículo usa outros sensores, de modo que a posição do veículo não pode ser obtida somente com os exercícios feitos.

A segunda lacuna é a execução em hardware embarcado. Todas as medidas foram feitas em CPU de um computador pessoal, o consumo de energia não foi medido, a latência da DeepLab não foi registrada e o uso de memória do módulo DNN foi de 705,91 MB na classificação do 2A. O professor citou em aula as questões de processamento dos veículos autônomos, e a viabilidade em 5 W exigida pelo enunciado ficou apenas comparativa.

A terceira lacuna é a avaliação da qualidade com dados de referência. As trocas de ID foram estimadas sem anotação manual, a contagem de objetos do 3A não mede acurácia, e a segmentação do 4A foi avaliada pela porcentagem de área e pela inspeção visual, em que se viram erros como o céu cinza rotulado como edifício no quadro 100. Como o professor citou as questões de segurança dos veículos autônomos, um erro desse tipo é relevante, e fica como lacuna medir esses erros de forma mais objetiva.

## 10. Uso de inteligência artificial

Conforme as regras da disciplina, este relatório foi feito com a ajuda da ferramenta de inteligência artificial Claude, da Anthropic, para resolução de eventuais erros no código e auxílio da elaboração do relatório. Além disso, a ferramenta foi usada para avaliar erros de importação de modelos, como o do SSD MobileNetV2, o do DeepLab e o do YOLOv8n exportado em tamanho diferente do esperado pelo código. Foi usada também para resolver erros referentes ao ambiente escolhido, como a escolha da versão do OpenCV e a ordem de instalação dos pacotes. Por fim, foi usada para reescrever os blocos de código que diferem no procedimento de execução entre o Colab, onde o código foi escrito nativamente, e o VS Code.
