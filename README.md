# Visão Computacional para Robótica — 26E4_2

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gabriel5595/26E4_2_visao-computacional-para-robotica/blob/main/TP1/26E4_2_TP_1.ipynb)

Este repositório reúne os trabalhos da disciplina *Visão Computacional para Robótica*, do curso de Engenharia de Computação do Instituto INFNET (Bloco de Sistemas Robóticos, período 2026 – 4T, professor Renato Durão). O código 26E4_2 identifica a disciplina no período, e cada avaliação (TP1, TP2, TP3 e AT) fica em uma pasta própria, de modo que o nome do repositório e a estrutura de pastas bastam para saber a qual matéria e a qual trabalho cada arquivo pertence.

## Situação atual

Até o momento, o repositório contém o TP1, concluído no commit "Finalização do TP1". As pastas do TP2, do TP3 e do AT serão adicionadas à medida que esses trabalhos forem concluídos.

## Estrutura

```
26E4_2_visao-computacional-para-robotica/
├── README.md
├── Relatório Técinco.md
└── TP1/
    ├── 26E4_2_TP_1.ipynb
    ├── Duas_Pessoas_Caminhando_960x540.mp4
    ├── Imagem_6_3.png
    ├── Imagem_6_4.png
    ├── Retrato_em_Grupo_ao_Ar_Livre.png
    └── frame_salvo.png
```

A pasta `TP1` guarda o *notebook* com os sete exercícios de programação (1A, 1B, 2A, 2B, 3A, 3B e 4A), o vídeo e as imagens usados nos testes e o arquivo `frame_salvo.png`, que é gerado pelo próprio exercício 1B. O item 4B, que pede o relatório técnico, está na raiz do repositório em [Relatório Técinco.md](Relat%C3%B3rio%20T%C3%A9cinco.md).

## TP1

O TP1 percorre as etapas iniciais de um *pipeline* de percepção visual feito com *OpenCV* em Python, desde a captura da imagem até um número que um controlador poderia usar. Cada exercício do *notebook* traz o código, com as funções em células separadas, e uma explicação do que foi feito e do que os resultados mostram.

### Captura de vídeo e conversão para cinza (1A e 1B)

No exercício 1A, o vídeo é aberto com `cv2.VideoCapture` e lido *frame* a *frame*, com a resolução, o número do *frame* e o FPS estimado impressos a cada volta do laço. A resolução ficou em 960x540 em todos os *frames*, e o FPS estimado ficou muito acima dos cerca de 30 FPS do vídeo, já que o programa não espera entre um *frame* e outro e mede apenas o tempo de tratar cada um. No exercício 1B, o *frame* 30 é salvo em `frame_salvo.png`, lido de novo, convertido para cinza e colocado ao lado da versão colorida com `cv2.hconcat`, o que resultou em um painel de formato (540, 1920, 3).

### Espaços de cor e nitidez (2A e 2B)

O exercício 2A converte o retrato em grupo para HSV e LAB, separa os seis canais e altera a saturação em 0%, 50% e 150%, com a média do canal S em 0,0, 50,5 e 141,7, respectivamente. Esse último valor ficou abaixo do esperado porque alguns pixels atingiram o limite de 255. O exercício 2B compara dois métodos de realce de nitidez, um *kernel* 3 por 3 aplicado com `cv2.filter2D` e o *unsharp masking*, usando a variância do Laplaciano como medida: 360,6 na imagem original, 7100,45 no *kernel* manual e 730,65 no *unsharp masking*.

### Limiarização e contornos (3A e 3B)

No exercício 3A, o limiar global (128), o limiar adaptativo e o método de *Otsu* são aplicados em uma imagem de iluminação desigual, e o *Otsu* encontrou o limiar 146. Nesse caso, o limiar adaptativo foi o que melhor mostrou as formas nos dois lados da imagem. No exercício 3B, as mesmas três técnicas são comparadas em uma imagem de parafusos e porcas por meio da porcentagem de pixels brancos e da quantidade de contornos. O *Otsu*, com limiar 169, foi o escolhido e, depois de uma limpeza morfológica e do detector de bordas *Canny*, resultou em 19 contornos com área maior que 200 px², sendo 6051 px² a maior área encontrada. Os contornos são desenhados em cores diferentes conforme a faixa de área.

### Detector de objeto colorido e relatório (4A e 4B)

O exercício 4A segmenta no espaço HSV, com H entre 100 e 130, S entre 80 e 255 e V entre 40 e 255, o azul da calça de uma das pessoas do vídeo, encontra o maior *blob*, calcula o centroide pelos momentos e informa o desvio normalizado em relação ao centro da imagem, que varia de -1 na borda esquerda a +1 na borda direita. Nos 200 *frames* testados, o desvio foi de 0,19 a 0,02, sempre à direita. O item 4B é o [relatório técnico](Relat%C3%B3rio%20T%C3%A9cinco.md), que reúne essas etapas em um *pipeline* para um veículo autônomo ou um drone, discute as limitações de cada uma em condições reais e relaciona essas limitações às competências dos TP2 e TP3.

## Como executar

### No *Google Colab*

O caminho mais simples é abrir o *notebook* pelo botão "Open In Colab" no topo desta página. O *Colab* já traz *OpenCV*, *NumPy* e *Matplotlib* instalados. Como o *notebook* lê os arquivos pelo nome, sem caminho, é preciso enviar para a sessão, pelo painel de arquivos à esquerda, o vídeo `Duas_Pessoas_Caminhando_960x540.mp4` e as imagens `Retrato_em_Grupo_ao_Ar_Livre.png`, `Imagem_6_3.png` e `Imagem_6_4.png`, que ficam na pasta `TP1`. Esses arquivos são apagados quando a sessão termina e precisam ser enviados de novo em uma sessão nova. Como o *Colab* não abre as janelas do *OpenCV*, os *frames* e as imagens são exibidos com o *Matplotlib*.

### No computador

Com Python instalado, as bibliotecas e o *Jupyter* podem ser instalados e o *notebook* aberto a partir da raiz do repositório:

```
pip install opencv-python numpy matplotlib notebook
jupyter notebook TP1/26E4_2_TP_1.ipynb
```

O *notebook* procura os arquivos de vídeo e imagem na própria pasta, que no repositório já é a `TP1`. As células devem ser executadas na ordem, uma vez que as funções de cada exercício são definidas antes da célula de teste que as chama.

## Material de terceiros

O vídeo e as imagens da pasta `TP1` são materiais da disciplina fornecidos pelo professor e ficam no repositório apenas para permitir a execução do *notebook*. Os direitos pertencem aos seus autores.

## Uso de inteligência artificial

Conforme as regras da disciplina, este repositório contou com a ajuda da ferramenta de inteligência artificial *Claude*, da *Anthropic*, para a resolução de eventuais erros no código e como auxílio na elaboração do relatório.

## Autor

Gabriel Carvalho — [@Gabriel5595](https://github.com/Gabriel5595)
