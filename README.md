# illegible-h
Um arquivo **```.h```** para a linguagem **C**, que possibilita o desenvolvimento de códigos horríveis e completamente ilegíveis.

<div style="text-align: center;">

  ![fileIcon|115](readmeAssets/fileIcon.png)

</div>

## Porquê Funciona? 
Um dos processos de compilação de um código fonte **C** é chamada de **pré processamento**, onde o compilador resolve todas as **diretivas de pré-processador**, como ```#include <nome_do_header.h>``` ou ```#define TAM_VETOR 10``` e etc.
Essas diretivas não fazem parte da linguagem C, e após esse processo, o módulo compilador recebe do pré processador um código 100% nativo em linguagem C.

### Exemplo
Observe o seguinte código:
```C
#define NUMERO 5

int main(void){

	int c = NUMERO;
	
	return 0;
}
```

A diretriz  ```#define``` diz ao pré-processador que, toda vez que ele encontrar a palavra ```NUMERO``` no código, ele deve substituir a palavra pelo número literal ```5```, o código após o pré-processamento ficará + ou - assim:

```C
# 0 "exemplo.c"
# 0 "<built-in>"                          //eu não sei o que é isso, sorry :(
# 0 "<command-line>"                      //eu não sei o que é isso, sorry :(
# 1 "/usr/include/stdc-predef.h" 1 3 4    //eu não sei o que é isso, sorry :(
# 0 "<command-line>" 2                    //eu não sei o que é isso, sorry :(
# 1 "exemplo.c"

int main(void){

 int c = 5;                               //substituiu NUMERO por 5 :D

 return 0;
}
```

Para saber mais, recomendo assistir o vídeo abaixo:

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/NO1ywmO4rp8?si=HYfU4YIapibnVvza" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


Mas basicamente, podemos definir que **uma palavra deve ser trocada por outra coisa**, e essa outra coisa pode ser um símbolo, número e etc, e a ```illegible.h``` se aproveita justamente desse recurso, **nomeando símbolos, nomes reservados** e mais **como sequências de letras aleatórias do teclado**.

## Exemplo de ```illegible.h```
O código abaixo imprime "hello, world!" na tela:

```C
#include <stdio.h>
#include "illegible.h"

asdgchsagfc pkcjbhjbasdsf hbkgjv klcjkhljkb knnbhgv dghjghjk

gcfgfyvhj hbkgjv ngghfjkyyf nkjbsdssa nnbnb mnnmzxsa njbbhbb bhjgvgfccsd ngghfjkyyf knnbhgv gcddfgfhddfggh

bjlhbasdcvsdc frteyttyu gcddfgfhddfggh

plskjkjhjkk
```

Após o código passar pela etapa do pré-processador, ele se transforma em:

```C
/*
.      //inclusão de toda a <stdio.h>
.      //inclusão de toda a <stdio.h>
.      //inclusão de toda a <stdio.h>
*/

int main ( void ) {

	printf ( " hello , world ! \n " ) ;

	return 0 ;

}
```

E sim, as palavras ficam espaçadas, resultando em ``` hello , world ! ``` na tela.

## Como compilar um código que utiliza a ```illegible.h```?

Passe o seu código ```.c``` para o compilador e avise de parar na etapa do pré-processador ```-E``` e para pegar a saída e salvar em um arquivo ```.pre.c``` :

```bash
   gcc codigo.c -E -o codigo.pre.c
```

Não se preocupe caso o ```GCC``` exiba ```warnings```.

Após isso, compile normalmente passando o ```yourCode.pre.c``` para o compilador:

```bash
gcc codigo.pre.c -o programa
```

## Clone este repositório

Execute o seguinte comando:
```bash
git clone https://github.com/Furry-Random/illegible-h.git
```

## Licença

O repositório está sobre a licença MIT, confira detalhes [clicando aqui](LICENSE), você pode fazer o que quiser, desde que você me dê os créditos e disponibilize o link do repositório:

```txt
https://github.com/Furry-Random/illegible-h
```

bye bye!

*FR!*