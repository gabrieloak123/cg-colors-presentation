# Cores

## Greyscale
* Surge a fotografia da descoberta de um material fotosensível aplicado à uma câmara escura
    * Deixava passar mais phótons onde a câmera detectava ser mais iluminado
* A partir disso, como não precisamos de muito pra enganar o olho humano, brincar com contornos, sombras e perspectivas faz o cérebro tentar associar oq estamos vendo com algo que já vimos e conseguimos atribuir significado
* Dito isso, só precisamos de 2 cores pra formar uma imagem
    * (mostrar imagem com baixa resolução) - Não é muito claro né?
    * (mostrar mesma imagem com alta resolução) - Só tem branco e preto, mas densidades meio que criam os tons né?
    * (mostrar imagem "cinza" sendo um xadrez de alta resolução) - Isso daqui também é só branco e preto, mas o nosso sistema visual interpreta de outras formas e vê cinza
* Mas nem sempre queremos uma imagem de resolução 4 bilhões por 3 bilhões
    * Chegamos à conclusão que para ter boas imagem de resolução não-absurdamente alta precisamos de um gradiente entre branco e preto
    * Seja 0 preto e 1 branco, quantos tons existem entre eles?
    * A mesma quantidade de números entre 0 e 1
    * Reformulando, qual a maior quantidade de tons entre preto e branco que fazem diferença pro olho humano?
    * É uma mera questão de discretizar o contínuo até onde valha a pena, 256 tons tá de bom tamanho
    * E olha só...Cabe num byte
* E assim temos **Greyscale**

## RGB
* 3 canais de Vermelho, Verde e Azul com valores entre 0 e 255(3 bytes)
    * (0,0,0) sendo preto, (255,255,255) sendo branco e etc
    * Por vezes representado por valores hexadecimais ao invés de decimais
* Por que vemos as coisas com cores?
    * (imagem de objeto com luz branca) - Vemos vermelho pois a luz incide no objeto, ele absorve todas as cores menos o vermelho, e o reflete de maneira difusa
    * (imagem de objeto com luz de azul) - Mas isso só vale pra luz branca, se ele absorve todas as cores que incide nele, fica preto
    * [imagem](https://labelcolor.com.br/wp-content/uploads/2025/01/Espectro-Visivel-1195x2048.png)  - "Vermelho" são apenas ondas eletromagnéticas de 700nm de distância entre seus picos 
* Espectro de luz visível e "sensores" visuais do corpo humano
    * Se os sensores estiverem danificados exergamos coisas diferentes, tal qual John Dalton
    * Nossos sensores funcionam de maneira diferente dos sensores de uma câmera
        * Para nós, 2 fontes de luz não necessariamente significa uma imagem com 2x mais iluminada
        * Para uma câmera, que percebe a luz de forma linear, sim
        * (mostrar degradê) - por que parece estranho apesar ser um degradê uniforme?
        * Correção Gamma se trata da operação não-linear que ajusta o brilho e contraste das coisas para o olho humano
        * [comparativo](https://docs.krita.org/en/_images/trc_gray_gradients.svg)
* Inclusive, dá pra converter um pixel(picture element) de **RGB** pra **Greyscale**(deixar pra eles irem atrás do porquê) da equação
* E oq está "quebrado" no universo para que, na prática, [essa](https://upload.wikimedia.org/wikipedia/commons/thumb/9/91/Venn_diagram_rgb.svg/250px-Venn_diagram_rgb.svg.png) figura não represente uma real mistura de cores[?](https://www.youtube.com/shorts/lfyQxGKuXuw) Vamos chegar lá 

## CMYK
* (mostrar imagem do diagrama cmyk) - Na prática as coisas são mais assim
* Não atoa você já teve ter visto as impressoras laser que usam esse padrão de cores, mas por que?
* Primeiramente, por que tem uma cor a mais?
    * Porque a maior parte do que se imprime numa impressora é preto
    * Não vale a pena misturar 3 tons pra obter uma cor tão comum
* Inclusive, não nada é de fato ["misturado"](https://www.futuraexpress.com.br/blog/wp-content/uploads/2020/06/que-%C3%A9-DPI.jpg)
* Dots Per Inch(DPI) - É uma métrica física equivalente à resolução no mundo real
* Então porque não usamos CMYK nos monitores?
    * RGB e CMYK são dois modelos de cores distintos, feitos pra serem usado em contextos diferentes(sujeitos às leis de grassmann)
* Entendendo um pouco da física
    * Ondas de luz são formadas por fótons, e luzes diferentes tem comprimentos de onda diferentes
    * Logo, de maneira simplificada da pra dizer que existem "fótons vermelhos" e "fótons" azúis
    * E quando luzes com esses dois tipos de fótons se cruzam, elas não criam um fóton de uma terceira cor, mas sim ativam os sensores rgb do nosso sistema visual e nos fazem ver conforme a combinação da intensidade dos 3 canais do rgb 
    * Ou seja, não há "mistura" mas sim mudança de percepção
* E isso é exclusivo da "mistura" de luzes
* Ou seja, pegar coisas que emitem luz vermelha verde e azul e combiná-las, vai resultar em algo que segue o diagrama rgb
* Isso acontece pois o modelo rgb é feito para ser utilizado no meio luminoso, e este está sujeito a ser aditivo
* E isso implica que as cores emitidas por luz se somam tendendo ao branco

* Já o CMYK é feito pensando pra se usar no meio físico
* Misturando fisicamente as cores, um processo irreversível, diferente das luzes
* Um laser vermelho e um laser azul "se misturam" e dão rosa, mas continuam sendo vermelho e azul, agora fazer isso com tintas não é um processo reversível
* E diferente da mistura de luzes, misturar tintas altera o comprimento da onda que é refletida de maneira difusa sob aquela cor
* E coisas físicas tem propriedades subtrativas
* Ou seja as cores vão se subtraindo até chegar no preto

* tl;dr: rgb serve pra luzes, mídias digitais, e por isso vamos usá-lo na disciplina, pois monitores emitem combinações de luzes, portanto, seguem o modelo rgb. o cmyk serve para o meio físico, onde há(ou existe a percepção que há) mistura de cores, por isso é usado em impresoras.

## HSL HSV
* Mas acho que você já viu designers usando uns modelos de cores meio alternativos ao rgb e cmyk
* Apesar de rgb ser fortemente usado pra tudo que é exibido via luz, ele tem algumas falhas de usabilidade
* Uma delas sendo:
    * Dada um cor em rbg, caso eu queira que ela fique mais escura ou mais clara, não é simplesmente fazer +-n nos 3 canais
* Dito isso, HSL e HSV compartilham um conceito fundamental que os diferencia do rbg
* Não se tratando de uma combinação de 3 cores, mas a modificação de 2 parâmetros de uma cor previamente escolhida
* Dando um circulo cromático, O H é a posição na circunferência e o S é a "pureza da cor"(ou sua distância do centro do círculo)
* Os acima não são muito bons em aumentar e diminuir intensidade preservando a cor

https://en.wikipedia.org/wiki/Color_model
