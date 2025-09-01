# Redução de Dimensionalidade em Imagens

Este projeto demonstra como aplicar técnicas simples de **redução de dimensionalidade** em imagens utilizando Python e a biblioteca **PIL (Pillow)**.

## Conceito

A redução de dimensionalidade consiste em simplificar a representação dos dados, mantendo apenas as informações mais relevantes.  
No caso das imagens:

- **Imagem colorida (RGB):** cada pixel é representado por 3 valores (vermelho, verde e azul).
- **Escala de cinza:** reduzimos para apenas 1 valor de intensidade luminosa por pixel.
- **Binarização (preto e branco):** reduzimos ainda mais para 2 valores possíveis (0 e 255), destacando formas e padrões.

## Código Utilizado

1. **Baixar a imagem** a partir de uma URL.  
2. **Converter para tons de cinza.**  
3. **Binarizar a imagem** em preto e branco utilizando um limiar ajustável.  
4. **Exibir os resultados** no Google Colab.  

## Resultados

- Imagem original (colorida)  
- Imagem em tons de cinza  
- Imagem binarizada (preto e branco)

Este exemplo mostra de forma prática como é possível reduzir dados visuais, o que é útil em áreas como **processamento de imagens, visão computacional e aprendizado de máquina**, onde simplificar os dados ajuda a reduzir custos computacionais.
