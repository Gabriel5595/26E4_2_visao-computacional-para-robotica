# Relatório técnico: pipeline de percepção visual para um veículo autônomo ou drone

## 1. Introdução

Este relatório mostra como as técnicas feitas nos exercícios do TP1 (captura, conversão de cor, limiarização e contornos) se juntam em um pipeline de percepção visual para um veículo autônomo ou um drone. A ideia é que a câmera gera imagens e cada etapa deixa a informação mais simples, até sobrar um número que o controlador consegue usar: o desvio lateral do objeto em relação ao centro da imagem, calculado no exercício 4A.

## 2. Diagrama do pipeline

```
[Câmera ou vídeo]
        |
        v
[1. Captura]
 VideoCapture, read, resolução, FPS (exercício 1)
        |
        v
[2. Conversão de cor e realce]
 BGR para cinza, HSV e LAB, saturação, sharpening (exercício 2)
        |
        v
[3. Segmentação]
 inRange em HSV, limiar global, adaptativo ou Otsu, morfologia (exercícios 3A e 4A)
        |
        v
[4. Bordas e contornos]
 Canny, findContours, filtro por área, maior blob (exercícios 3B e 4A)
        |
        v
[5. Descrição do objeto]
 boundingRect, centroide pelos momentos, desvio normalizado (exercício 4A)
        |
        v
[6. Decisão e controle]
 mensagem de desvio e seta de correção, sinal de erro para o controlador
```

## 3. Como as etapas se ligam

Na captura, cada frame é lido do vídeo ou da câmera, e o FPS estimado mostra se o programa acompanha as imagens. Na conversão de cor, o frame, que chega em BGR, é levado para o espaço mais útil para cada caso: cinza para binarizar, HSV para separar a cor do brilho e LAB para separar a luminosidade da cor. O realce e a variância do Laplaciano ajudam a ver se a imagem está nítida o bastante para as próximas etapas.

Na segmentação, o objeto é separado do fundo por uma faixa de cor com cv2.inRange ou por limiarização, e a máscara é limpa com operações morfológicas. Nos contornos, o Canny e o cv2.findContours transformam a máscara em contornos, e o filtro de área joga fora o que é pequeno e escolhe o maior blob. Na descrição, o centroide e o bounding box resumem o objeto em um ponto e um retângulo, e o desvio normalizado, de menos 1 a mais 1, vira um erro sem unidade. Na decisão, esse erro é o sinal que um veículo ou drone usaria para corrigir a trajetória, como mostra a seta do 4A.

## 4. Limitações de cada etapa em condições reais

Na captura, o problema é a velocidade. Nos testes do 1A, o FPS ficou muito alto, de 168 a 2578 nos frames sem figura, porque o programa só lia o frame e media o tempo. Só nos frames mostrados com o Matplotlib o FPS caiu para cerca de 8. Isso mostra que o tempo de cada etapa pesa, e que em um sistema real, com segmentação, contornos e cálculo do desvio em todo frame, o FPS seria menor. Além disso, um veículo ou drone rápido pode gerar imagens borradas pelo movimento.

Na conversão de cor e na segmentação, a iluminação variável é o maior problema. A faixa HSV do 4A foi ajustada para o vídeo testado e pode falhar com outra luz, com sombra ou com um objeto de cor parecida no fundo. O exercício 3A mostrou que o limiar global e o Otsu usam um único valor para a imagem toda e perdem a região escura quando a luz é desigual, e que o limiar adaptativo foi melhor, apesar de deixar ruído.

Nos contornos e na descrição, o problema é a oclusão. Se algo cobrir parte do objeto, o blob pode se dividir ou diminuir, e o centroide muda de lugar mesmo sem o objeto se mexer. No 4A isso apareceu de outro jeito: a máscara da calça se dividiu em dois blobs parecidos, e o programa, que escolhe só o maior, ficou alternando entre eles, o que fez o desvio dar saltos de até 0,04 de um frame para o outro. O programa também não separa vários objetos da mesma cor, e o desvio só informa a posição na horizontal, sem a distância até o objeto.

Na decisão, o desvio é calculado em cada frame sozinho, sem memória do movimento. Assim, uma falha em um frame vira na hora um erro errado enviado ao controlador.

## 5. Competências do TP2 em diante que endereçam essas limitações

O TP2 traz a estimativa de profundidade com mapa de disparidade (StereoBM e StereoSGBM), que dá a distância ao objeto, e a segmentação de ROI com HSV, erosão e dilatação, que melhora a limpeza da máscara. Traz também o detector Haar Cascade e o reconhecimento facial, que encontram o objeto pelo aspecto e não só pela cor, e os descritores SIFT, ORB e AKAZE, com matching e homografia, testados com imagens com rotação, escala e iluminação diferentes. As redes convolucionais do TP2 aprendem as características a partir de exemplos, em vez de depender de uma faixa de cor fixa.

O TP3 trata do rastreamento e da velocidade. O background subtraction com MOG2 e KNN separa o que está se movendo sem depender da cor, o CamShift acompanha um objeto escolhido e o Filtro de Kalman suaviza e prevê a trajetória, o que pode ajudar quando a medição falha em alguns frames. O HOG com SVM e o comparativo entre cenários rápido e preciso tratam do custo de processamento. O MNIST com data augmentation trabalha a diferença entre imagens de treino e imagens reais, e o fine-tuning e os modelos do OpenCV DNN permitem usar redes já prontas e leves em hardware limitado.

## 6. Uso de inteligência artificial

Conforme as regras da disciplina, este relatório foi feito com a ajuda da ferramenta de inteligência artificial Claude, da Anthropic, para resolução de eventuais erros no código e auxílio da elaboração do relatório.