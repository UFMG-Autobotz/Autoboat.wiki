O projeto eletrônico do barco foi feito levando-se em conta a divisão entre seus dois subsistemas principais, o [chassi](Estrutura mecânica) e o [manipulador](Caracol). Toda a eletrônica responsável pela alimentação e controle dos componentes relacionados ao chassi ([propulsão](Propulsão), [ultrassons](Ultrassons), [interface](Placa de interface), etc.) encontram-se no primeiro andar do barco, junto ao [Arduíno do Chassi](Arduíno Chassi). Por sua vez, os circuitos responsáveis pela alimentação e controle dos componentes do manipulador (drivers de stepper, ponte H, etc) situam-se no segundo andar. O terceiro andar não possui circuitos ou componentes eletrônicos para não limitar a liberdade de movimento do manipulador. Porém, o manipulador em si possui também alguns componentes, tais como motores de passo, motor da [garra](Garra) e sensor infravermelho.

Um diagrama esquemático completo da eletrônica do barco pode ser visto abaixo, e mais detalhes sobre cada subsistema eletrônico são fornecidos mais adiante. Clique na imagem para ampliá-la.

![Diagrama esquemático do barco](esquematico_autoboat.svg)

[[_TOC_]]

# Atuadores

O movimento do barco é realizado através de diversos motores, que comandam os propulsores, para que ele possa se mover pela água, e o manipulador, para que possa alcançar e apanhar objetos de interesse. 

Cada motor tem sua própria alimentação. Porém, para que eles se movam da maneira desejada, são necessários [circuitos de acionamento](Módulos/Acionamento de motores). Tais circuitos têm por função controlar a maneira como a alimentação é fornecida ao motor de forma a movimentá-lo da maneira indicada pelo sinal de controle.

Ao todo, o barco possui sete atuadores:
* Dois motores do tipo brushless ara realizar a propulsão do barco. São acionados por ESCs.
* Dois servomotores para girar os propulsores. Possuem seu próprio circuito interno de acionamento.
* Dois motores de passo para o manipulador, um para o movimento de extensão e recolhimento, e outro para a rotação da base giratória. São acionados por drivers de motor de passo.
* Um motor de corrente contínua para abrir e fechar a garra. É acionado por uma ponte H.

Mais informações sobre os circuitos de acionamento podem ser encontradas na documentação dos Módulos.

## Motores da propulsão

Os [motores da propulsão](Propulsão#Motores) são dois motores brushless acoplados a hélices de cooler e, como só podem girar em uma direção, dois servomotores acoplados à base dos propulsores para girá-los até a direção desejada.

Cada motor brushless é alimentado por três fios, que são ligados à saída de seu respectivo ESC. Este, por sua vez, é alimentado por uma tensão de 12 V (proveniente do [barramento de 12 V](#barramentos)), e controlado por um [conector](#conectores) do tipo modu de três pinos conectado à [placa de roteamento](#placas de roteamento) da propulsão. Os três fios do conector do ESC correspondem a:
* 5 V (fio vermelho)
* Terra (fio preto ou marrom)
* Comando (fio branco ou amarelo), percorrido por um sinal PWM cuja largura de pulso indica a velocidade de rotação desejada.

Os servomotores, por sua vez, não precisam de circuito externo de acionamento, uma vez que já possuem um incorporado internamente. Cada servomotor é alimentado e comandado por um conector modu de três fios conectado à placa de roteamento da propulsão. Tais fios correspondem a:
* 5 V (fio vermelho)
* Terra (fio preto ou marrom)
* Comando (fio branco ou amarelo), percorrido por um sinal PWM cuja largura de pulso indica a posição angular desejada.

Todos os motores da propulsão, bem como os ESCs que o comandam e a placa de roteamento, situam-se no primeiro andar do barco.

## Motores do caracol

O manipulador caracol tem seus movimentos de rotação e de extensão/recolhimento realizados por meio de dois motores de passo unipolares. O motor de passo responsável por estender e recolher o caracol está localizado no [trecho linear](Caracol#Trecho linear), enquanto o responsável pela rotação está localizado na [base giratória](Caracol#Base giratória).

Cada motor de passo unipolar é alimentado e comandado através de um conector de cinco fios ligado à saída de seu driver de motor de passo, seu circuito de acionamento. Cada driver, por sua vez, possui uma entrada de alimentação de 12 V (proveniente do [barramento de 12 V](#barramentos)) e uma entrada de cinco pinos para o sinal de controle, proveniente de um conector ligado ao [shield do Arduíno Mestre](#arduíno-mestre). O primeiro fio deste conector corresponde ao terra, e os demais correspondem ao comando destinado a cada uma das quatro bobinas do motor: 5 V para ligar a respectiva bobina, 0 V para desligá-la.

Atualmente, os dois drivers de motor de passo do barco são de versões diferentes: O do caracol é a versão 1.0, projetada pelo Henrique Aroeira, e o da base giratória é a versão 1.1, projetada pelo Pedro Blanc. Essa versão mais nova é mais robusta, possuindo circuitos de proteção e LEDs indicadores das bobinas sendo acionadas.

Ambos os drivers de motor de passo encontram-se no segundo andar do barco.

## Motor da garra

O movimento de abertura e fechamento da garra do manipulador é realizado por um motor de corrente contínua. Esse motor é alimentado por uma ponte H, modelo L298N, capaz de controlar até dois motores. A ponte H, por sua vez, possui duas alimentações: uma para o motor e outra para sua lógica interna. Para alimentações acima de 6,2 V, apenas a alimentação do motor é necessária, pois a ponte H é dotada de um regulador de tensão interno para fornecer os 5 V da lógica interna. Alimentações inferiores a 6,2 V, no entanto, não são suficientes para fazer o regulador funcionar, de forma que os 5 V devem ser fornecidos separadamente.

Dessa forma, a alimentação da ponte H realtiva aos motores é fornecida pelos 5 V do [barramento de 5 V](#barramentos), enquanto a alimentação da lógica é fornecida por um juper proveniente do [shield do Arduíno Mestre](#arduíno-mestre). Além disso, a ponte H possui seis entradas de controle, três para cada motor. Só um motor é utilizado. Logo, as três entradas correspondentes estão ligadas através de um conector ao shield.

Os sinais desse conector são:
* Enable: habilita ou desabilita a alimentação do motor. Utilizada para controle de velocidade via PWM.
* A1 e A2: sua combinação determina a direção de rotação do motor.

A ponte H encontra-se no segundo andar do barco.

# Sensores

## Sensor infravermelho

## Sensores ultrassônicos

## IMU

# Arduínos

## Arduíno Mestre

## Arduíno do Chassi

# Placa de interface

# Alimentação

O robô é alimentado por uma [bateria](Bateria LiPo) de polímero de lítio (LiPo) de três células, correspondente a aproximadamente 12 V. Na falta da bateria, também pode ser utilizada uma fonte de 12 V. No entanto, nem todos os componentes são alimentados com esse valor de tensão: alguns são alimentados com 5 V, e a [IMU](IMU) é alimentada com 3,3 V.

## Bateria

É importante notar que a bateria LiPo não é conectada diretamente aos circuitos do barco, sendo necessário entre eles um [circuito de proteção](Bateria LiPo#Circuito de proteção).

## Regulação de tensão

## Barramentos

# Placas de roteamento

