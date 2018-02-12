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

Os [motores da propulsão](Propulsão#motores) são dois motores brushless acoplados a hélices de cooler e, como só podem girar em uma direção, dois servomotores acoplados à base dos propulsores para girá-los até a direção desejada.

Cada motor brushless é alimentado por três fios, que são ligados à saída de seu respectivo ESC. Este, por sua vez, é alimentado por uma tensão de 12 V (proveniente do [barramento de 12 V](#barramentos)), e controlado por um [conector](#conectores) do tipo modu de três pinos conectado à [placa de roteamento da propulsão](#roteamento-da-propulsão). Os três fios do conector do ESC correspondem a:
* 5 V (fio vermelho)
* Terra (fio preto ou marrom)
* Comando (fio branco ou amarelo), percorrido por um sinal PWM cuja largura de pulso indica a velocidade de rotação desejada.

Os servomotores, por sua vez, não precisam de circuito externo de acionamento, uma vez que já possuem um incorporado internamente. Cada servomotor é alimentado e comandado por um conector modu de três fios conectado à placa de roteamento da propulsão. Tais fios correspondem a:
* 5 V (fio vermelho)
* Terra (fio preto ou marrom)
* Comando (fio branco ou amarelo), percorrido por um sinal PWM cuja largura de pulso indica a posição angular desejada.

Todos os motores da propulsão, bem como os ESCs que o comandam e a placa de roteamento, situam-se no primeiro andar do barco.

## Motores do caracol

O manipulador caracol tem seus movimentos de rotação e de extensão/recolhimento realizados por meio de dois motores de passo unipolares. O motor de passo responsável por estender e recolher o caracol está localizado no [trecho linear](Caracol#trecho-linear), enquanto o responsável pela rotação está localizado na [base giratória](Caracol#base-giratória).

Cada motor de passo unipolar é alimentado e comandado através de um conector de cinco fios ligado à saída de seu driver de motor de passo, seu circuito de acionamento. Cada driver, por sua vez, possui uma entrada de alimentação de 12 V (proveniente do [barramento de 12 V](#barramentos)) e uma entrada de cinco pinos para o sinal de controle, proveniente de um conector ligado ao [shield do Arduíno Mestre](#arduíno-mestre). O primeiro fio deste conector corresponde ao terra, e os demais correspondem ao comando destinado a cada uma das quatro bobinas do motor: 5 V para ligar a respectiva bobina, 0 V para desligá-la.

Atualmente, os dois drivers de motor de passo do barco são de versões diferentes: O do caracol é a versão 1.0, projetada pelo Henrique Aroeira, e o da base giratória é a versão 1.1, projetada pelo Pedro Blanc. Essa versão mais nova é mais robusta, possuindo circuitos de proteção e LEDs indicadores das bobinas sendo acionadas.

Ambos os drivers de motor de passo encontram-se no segundo andar do barco.

## Motor da garra

O movimento de abertura e fechamento da garra do manipulador é realizado por um motor de corrente contínua. Esse motor é alimentado por uma ponte H, modelo L298N, capaz de controlar até dois motores, como na figura abaixo:

![Ponte H da garra](l298n.jpg)

A ponte H possui duas alimentações: uma para o motor e outra para sua lógica interna. Para alimentações acima de 6,2 V (e até 35 V, maximo suportado), apenas a alimentação do motor é necessária, pois a ponte H é dotada de um regulador de tensão interno para fornecer os 5 V da lógica interna. Alimentações inferiores a 6,2 V, no entanto, não são suficientes para fazer o regulador funcionar, de forma que os 5 V devem ser fornecidos separadamente.

Dessa forma, a alimentação da ponte H realtiva aos motores (pinos _VMS_ e _GND_) é fornecida pelos 5 V do [barramento de 5 V](#barramentos), enquanto a alimentação da lógica é fornecida por um juper proveniente do [shield do Arduíno Mestre](#arduíno-mestre) conectada ao pino _5V_. Esse jumper é improvisado e pode ser substituido por um pequeno fio ligando o pino _VMS_ ao pino _5V_ da ponte H.

É importante notar que o jumper de seleção _5V-EN_ da ponte H deve estar desconectado. Este jumper, quando conectado, transforma o pino _5V_ em uma saída para alimentar outros componentes, usado somente quando a tensão no pino _VMS_ for entre 6,2 V e 35 V. Quando desconectado, o pino _5V_ comporta-se como a entrada para a alimentação da lógica interna, como é aqui o caso.

A saída da ponte H é conectada através de dois fios à [placa de roteamento da garra](#roteamento-da-garra), de onde saem outros dois fios para alimentar o motor (contidos no longo cabo da garra) direcionados a um conector KK localizado no centro da porção traseira da garra.

Além disso, a ponte H possui seis entradas de controle, três para cada motor. Só um motor é utilizado. Logo, as três entradas correspondentes estão ligadas através de um conector ao shield do Mestre.

Os sinais desse conector são:
* Enable: habilita ou desabilita a alimentação do motor. Utilizada para controle de velocidade via PWM.
* IN1 e IN2: sua combinação determina a direção de rotação do motor:
  * IN1 ligado e IN2 desligado: garra abrindo
  * IN1 desligado e IN2 ligado: garra fechando
  * Ambos ligados ou ambos desligados: nenhum movimento

A ponte H encontra-se no segundo andar do barco.

# Sensores

O barco possui um conjunto de três sensores: sensor infravermelho, para dectar a presença ou não de objetos no interior da garra; [sensores ultrassônicos](Ultrassons), para medir a distância de cada lado do barco às paredes da arena, e [IMU](IMU), para obter a orientação angular do barco no espaço.

## Sensor infravermelho

_**OBS:** As informações contidas nesta seção podem estar inexatas, devido ao conhecimento limitado do autor sobre o assunto. O autor pretende confirmar as informações até o dia 16/02/18 e atualizá-las._

Consiste em um LED infravermelho e um fototransistor apontados um em direção ao outro. O LED emite luz infravermelha quando uma corrente o atravessa, enquanto o fototransistor atua como uma chave: permite a passagem de corrente quando estimulado por luz infravermelha e bloqueia tal passagem quando não estimulado. A figura a seguir ilustra o funcionamento do sensor:

![Circuito do sensor infravermelho](circuito_IR.jpg)

O LED sempre estará emitindo a luz infravermelha, visto que está ligado diretamente à tensão de alimentação (através do resistor _R<sub>1</sub>_) e ao terra. Dessa forma, o fototransistor sempre estará sendo estimulado quando não houver nenhum obstáculo presente no interior da garra, e o estímulo será cortado caso um objeto seja inserido. Dessa forma, com o caminho livre para a luz, o fototransistor atuará como chave fechada, permitindo a passagem de corrente pelo resistor de _pull-up_ (_R<sub>2</sub>_) e ligando _V<sub>out</sub>_ diretamente ao terra. Por outro lado, com o caminho obstruído, o fototransistor atuará como chave aberta, impedindo a passagem de corrente, de forma que não haverá queda de tensão sobre o resistor de _pull-up_ e a tensão _V<sub>out</sub>_ será igual à tensão de alimentação.

A garra foi projetada para acomodar dois sensores (isto é, dois pares emissor/receptor infravermelho), um mais interno e outro mais externo. Atualmente, porém, apenas o sensor externo está instalado.

A alimentação e leitura do sensor é feita através de dois conectores KK de dois pinos cada localizados nas laterais da porção traseira da garra. Tais conectores são ligados à [placa de roteamento da garra](#roteamento-da-garra) através de quatro fios que, juntamente com os dois fios de alimentação do motor da garra, compõem o longo cabo da garra. À placa de roteamento, quatro fios chegam vindos do [shield do Arduíno Mestre](#arduíno-mestre): dois de alimentação e dois para leitura de ambos os sensores (interno e externo), embora apenas o externo seja de fato utilizado.

## Sensores ultrassônicos

O barco contém um conjunto de quatro [ultrassons](Ultrassons) do modelo HC-SR04, localizados nas laterais do barco, presos à parte inferior do segundo andar, um para cada direção (frente, trás, esquerda e direita). Cada um deles possui quatro pinos, de onde sai um longo conector de quatro fios nas cores preto-marrom-vermelho-laranja ligado à [placa de roteamento dos ultrassons](#roteamento-dos-ultrassons). Da placa, um conector de seis fios se dirige ao [shield do Arduíno do Chassi](#arduíno-do-chassi). Dois dos fios são de alimentação (5 V e terra), enquanto os outros quatro correspondem aos sinais de _trigger_ e _echo_ (ambos no mesmo fio) de cada um dos sensores.

## IMU

A unidade de medição inercial ([IMU](IMU)) do barco, modelo MPU9150, localiza-se na porção mais central do primeiro andar do barco, próximo à [base giratória](Caracol#base-giratória). É o único componente do barco alimentado por uma tensão de 3,3 V. Tal alimentação provém do [shield do Arduíno do Chassi](#arduíno-do-chassi) através de um conector de quatro fios nas cores azul-roxo-cinza-branco, por onde também passam os sinais da comunicação I²C.

A extremidade do conector relativa à IMU é ligada aos quatro primeiros pinos (de cima para baixo), correspondentes a GND, VCC (3,3 V), SDA e SCL. Próximo à extremidade do conector relativa ao shield ele se divide em dois: dois dos fios se direcionam aos próprios pinos de 3,3 V e GND do arduíno e os outros dois encaixam-se no conector KK do I²C.

# Arduínos

## Arduíno Mestre

## Arduíno do Chassi

# Placa de interface

# Alimentação

O robô é alimentado por uma [bateria](Bateria LiPo) de polímero de lítio (LiPo) de três células, correspondente a aproximadamente 12 V. Na falta da bateria, também pode ser utilizada uma fonte de 12 V. No entanto, nem todos os componentes são alimentados com esse valor de tensão: alguns são alimentados com 5 V, e a [IMU](IMU) é alimentada com 3,3 V.

## Bateria

É importante notar que a bateria LiPo não é conectada diretamente aos circuitos do barco, sendo necessário entre eles um [circuito de proteção](Bateria LiPo#circuito-de-proteção).

## Regulação de tensão

## Barramentos

# Placas de roteamento

## Roteamento da propulsão

## Roteamento dos ultrassons

## Roteamento da garra
