# ATIVIDADE INDIVIDUAL 1

1. (2 pontos). Implemente a seguinte descrição narrativa:
    * Usuário informa o tamanho da população;
    * Usuário informa o tamanho da amostra;
    * Usuário informa o plano de amostragem (aleatória simples, sistemática ou estratificada);
      * Se estratificada, usuário informa a variável estratificadora
    * Retorna os elementos da população a serem incluídos na amostra.

1. (3 pontos). Implemente a seguinte descrição narrativa:
    * Usuário informa os valores da amostra `X1 , X2 , ... , Xn` , um vetor de comprimento `n`;
    * Usuário informa o número de vezes para reamostragem, digamos `B`;
    * Conduzir a reamostragem; isto é, de `1` até `B`:
      * Construir um novo vetor de mesmo comprimento n do vetor original
      * Incluir no novo vetor os elementos do vetor original, por sorteio simples com reposição (ou seja, em qualquer ordem e permitindo a repetição de valores)
      * Calcular a média, a mediana e o desvio-padrão do novo vetor.
    * Retornar a média das `B` médias, das `B` medianas e dos `B` desvios-padrões.

***

**Observação 1:** você pode utilizar a linguagem de programação de sua preferência, entretanto o uso do R é encorajado.

**Observação 2:** você deverá enviar no portal didático um único arquivo compactado contendo o código-fonte e seu respectivo executável (se aplicável) de cada item proposto na atividade.