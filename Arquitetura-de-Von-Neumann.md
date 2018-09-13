##  Arquitetura Modelo Von Neumann: O computador IAS

Os blocos básicos componentes do IAS são:
* Uma unidade de processamento central, para execução de operações aritméticas e lógicas
* Uma unidade de controle de programa,para determinar o sequenciamento das instruções a serem executadas e gerar os sinais de controle para outras unidades.Estes sinais determinam as ações a serem executadas
* Uma unidade de memória principal com capacidade de 4096 Palavras
* Uma unidade de entrada e saida

Na unidade central de processamento do IAS existe um novo elemento de armazenamento de dados,que é o acumulador(AC). Este elemento atua como uma memória rápida que guarda de forma imediata o resultado das operações realizadas na unidade lógico-aritmética. O acumulador é empregado intensamente em instruções que realizam estas operações.

Suponha-se a realização de um programa que executa a soma de dois números. Os dois números a serem somados estão armazenados nas posições 100 e 101 de memória. O resultado deve ser guardado na posição 102.

## Organização da memória

A memória do IAS tinha 2¹² = 4096 palavras, sendo essas palavras compostas por 40 bits. Esses 40 bits eram a quantidade de informações que podiam ser transferidas, em cada momento, da UCP para a memória(em um passo). As palavras armazenadas na memória podiam corresponder as instruções(de 20 em 20 bits) ou a dados(40 bits)

## Construção do Computador

![Von Neumann](https://upload.wikimedia.org/wikipedia/commons/thumb/d/df/Arquitetura_de_von_Neumann.svg/420px-Arquitetura_de_von_Neumann.svg.png)