## Métodos principais
### Definições

Adicionando as bibliotecas a serem utilizadas pelo projeto.
```c++
#include "LiquidCrystal_I2C.h"
#include "Button.h"
#include "FiniteStateMachine.h"
#include "Adafruit_NeoPixel.h"
#include "math.h"
```

  Define os pinos que controlam cada painel e a quantidade de LED´s que cada um possui. No caso deste projeto são utilizados dois painéis independentes.
```c++
#define PIN_WS2812B_1 32
#define PIN_WS2812B_2 33
```

Define a quantidade de LED´s por painel.
```c++
#define NUM_PIXELS 64
```

 Define o pino que controla o buzzer 
```c++
#define buzzer 16
```
  
Instancia os painéis LED.
```c++
Adafruit_NeoPixel ws2812b_1(NUM_PIXELS, PIN_WS2812B_1, NEO_GRB + NEO_KHZ800);
Adafruit_NeoPixel ws2812b_2(NUM_PIXELS, PIN_WS2812B_2, NEO_GRB + NEO_KHZ800);
```

Instancia a tela LCD da botoeira a ser acionada pelo pedestre. 
```c++
LiquidCrystal_I2C lcd(0x27,16,2);
```

Instancia o botão e define o pino que o controla.
```c++
Button botao(17);
```
  
Cria os estados do autômato finito.
- [fechado()](https://github.com/ilbatista/semaforo-inteligente/wiki/C%C3%B3digo-comentado#fechado())
- [amarelo()](https://github.com/ilbatista/semaforo-inteligente/wiki/C%C3%B3digo-comentado#amarelo())
- [aberto()](https://github.com/ilbatista/semaforo-inteligente/wiki/C%C3%B3digo-comentado#aberto())
- [abertoPCD()](https://github.com/ilbatista/semaforo-inteligente/wiki/C%C3%B3digo-comentado#abertoPCD)
```c++
State Fechado = State(fechado);
State Amarelo = State(amarelo);
State Aberto = State(aberto);
State AbertoPCD = State(abertoPCD);
```
  
Instancia o autômato finito, já no primeiro estado
```c++
FSM semaforo = FSM(Fechado);
```
  
Configura os timers internos da aplicação. Este projeto emprega o método <kbd>millis()</kbd> e um timer atualizado a cada 1 segundo.
```c++
unsigned long millisInicial = 0;
unsigned long millisAtual = 0;
const long intervalo = 1000;
```
  
Configuração dos timers dos estados do autômato
```c++
int t_fechado = 10;
int t_amarelo = 5;
int t_aberto = 10;
int t_abertoPCD = 30;
```

Ativa o contador regressivo.
```c++
bool contando = true;
```
  
### setup()

Configura os pinos dos painéis LED e do buzzer como saída.
```c++
pinMode (PIN_WS2812B_1, OUTPUT);
pinMode (PIN_WS2812B_2, OUTPUT);
pinMode(buzzer, OUTPUT);
```

Inicia os painéis LED
```c++
ws2812b_1.begin();
ws2812b_2.begin();
```

Inicia a tela LCD da botoeira
```c++
lcd.init();
```
  
Inicia o botão
```c++
botao.begin();
```

  
### loop()

**Condicional**: é executado caso o botão seja pressionado enquanto o semáforo está no status adequado (aberto para pedestres).
```c++
if (botao.pressed() && semaforo.isInState(Aberto)){
...
}
```

Soma o timer extendido ao timer existente.
```c++
t_abertoPCD = t_aberto + t_abertoPCD;
```

Reproduz um sinal sonoro distinto com o buzzer, para acusar o pressionamento do botão.
```c++
tone(buzzer,1500,250);
```

Transiciona imediatamente o autômato para o estado 4, referente ao timer extendido para PcD.
```c++
semaforo.immediateTransitionTo(AbertoPCD);
```

_(Fim do condicional)._

 Atualiza o autômato. 
```c++
semaforo.update();
```
## Métodos auxiliares

### Controles do autômato
#### fechado()

Ativa o contador regressivo.
```c++
contando = true;
```

Chama os métodos para atualizar os painéis LED conforme o estado atual.
- [verde_c()](https://github.com/ilbatista/semaforo-inteligente/wiki/C%C3%B3digo-comentado#verde_c())
- [vermelho_p()](https://github.com/ilbatista/semaforo-inteligente/wiki/C%C3%B3digo-comentado#vermelho_p())
```c++
verde_c();
vermelho_p();
```

Registra o momento em que estado foi carregado
```c++
millisAtual = millis();
```

**Condicional 1**: é executado a cada 1 segundo se o contador estiver ativo.
```c++
if(millisAtual - millisInicial > intervalo && contando) {
    ...
}
```

Atualiza o timer inicial.
```c++
millisInicial = millis();
```

Prepara a tela LCD da botoeira para exibir o timer.
```c++
lcd.clear();
lcd.print("Fechado pedestre");
lcd.setCursor(0,1);
lcd.print("00:");
```

Exibe o timer na tela. A posição do timer é ajustada de forma a exibir o timer no formato <kbd>minutos:segundos</kbd>.
```c++
if(t_fechado > 9){
    lcd.print(t_fechado);
} else {
    lcd.print("0" + String(t_fechado));
}
```

Reproduz um sinal sonoro distinto através do buzzer.
```c++
tone(buzzer,500,100);
```

Decresce o timer para o estado atual.
```c++
t_fechado--;
```

**Condicional 2**: é executado quando o timer chega a 0 segundos.
```c++
if(t_fechado < 1){
    ...
}
```

Para o contador.
```c++
contando = false;
```

Reseta o timer para este estado.
```c++
t_fechado = 10;
```

Transiciona para o próximo estado do autômato.
```c++
semaforo.transitionTo(Amarelo);
```

_Fim do condicional 2._

_Fim do condicional 1._

#### amarelo(){

Ativa o contador regressivo.
```c++
contando = true;
```

Chama os métodos para atualizar os painéis LED conforme o estado atual.
- [amarelo_c()](https://github.com/ilbatista/semaforo-inteligente/wiki/C%C3%B3digo-comentado#amarelo_c())
```c++
amarelo_c();
```

Registra o momento em que estado foi carregado
```c++
millisAtual = millis();
```

**Condicional 1**: é executado a cada 1 segundo se o contador estiver ativo.
```c++
if(millisAtual - millisInicial > intervalo && contando) {
    ...
}
```

Atualiza o timer inicial.
```c++
millisInicial = millis();
```

Prepara a tela LCD da botoeira para exibir o timer.
```c++
lcd.clear();
lcd.print("Atencao");
lcd.setCursor(0,1);
lcd.print("00:");
```

Exibe o timer na tela. A posição do timer é ajustada de forma a exibir o timer no formato <kbd>minutos:segundos</kbd>.
```c++
if(t_amarelo > 9){
    lcd.print(t_amarelo);
} else {
    lcd.print("0" + String(t_amarelo));
}
```

Reproduz um sinal sonoro distinto através do buzzer.
```c++
tone(buzzer,750,100);
```

Decresce o timer para o estado atual.
```c++
t_amarelo--;
```

**Condicional 2**: é executado quando o timer chega a 0 segundos.
```c++
if(t_amarelo < 1){
    ...
}
```

Para o contador.
```c++
contando = false;
```

Reseta o timer para este estado.
```c++
t_amarelo = 5;
```

Transiciona para o próximo estado do autômato.
```c++
semaforo.transitionTo(Aberto);
```

_Fim do condicional 2._

_Fim do condicional 1._

#### aberto(){  

Ativa o contador regressivo.
```c++
contando = true;
```

Chama os métodos para atualizar os painéis LED conforme o estado atual.
- [vermelho_c()](https://github.com/ilbatista/semaforo-inteligente/wiki/C%C3%B3digo-comentado#vermelho_c())
- [verde_p()](https://github.com/ilbatista/semaforo-inteligente/wiki/C%C3%B3digo-comentado#verde_p())
```c++
vermelho_c();
verde_p();
```

Registra o momento em que estado foi carregado
```c++
millisAtual = millis();
```

**Condicional 1**: é executado a cada 1 segundo se o contador estiver ativo.
```c++
if(millisAtual - millisInicial > intervalo && contando) {
    ...
}
```

Atualiza o timer inicial.
```c++
millisInicial = millis();
```

Prepara a tela LCD da botoeira para exibir o timer.
```c++
lcd.clear();
lcd.print("Aberto pedestre");
lcd.setCursor(0,1);
lcd.print("00:");
```

Exibe o timer na tela. A posição do timer é ajustada de forma a exibir o timer no formato <kbd>minutos:segundos</kbd>.
```c++
if(t_aberto > 9){
    lcd.print(t_aberto);
} else {
    lcd.print("0" + String(t_aberto));
}
```

Reproduz um sinal sonoro distinto através do buzzer.
```c++
tone(buzzer,1000,100);
```

Decresce o timer para o estado atual.
```c++
t_aberto--;
```

**Condicional 2**: é executado quando o timer chega a 0 segundos.
```c++
if(t_aberto < 1){
    ...
}
```

Para o contador.
```c++
contando = false;
```

Reseta o timer para este estado.
```c++
t_aberto = 10;
```

Transiciona para o próximo estado do autômato.
```c++
semaforo.transitionTo(Fechado);
```

_Fim do condicional 2._

_Fim do condicional 1._

#### abertoPCD(){

Ativa o contador regressivo.
```c++
contando = true;
```

Chama os métodos para atualizar os painéis LED conforme o estado atual.
- [vermelho_c()](https://github.com/ilbatista/semaforo-inteligente/wiki/C%C3%B3digo-comentado#vermelho_c())
- [verde_p()](https://github.com/ilbatista/semaforo-inteligente/wiki/C%C3%B3digo-comentado#verde_p())
```c++
vermelho_c();
verde_p();
```

Registra o momento em que estado foi carregado
```c++
millisAtual = millis();
```

**Condicional 1**: é executado a cada 1 segundo se o contador estiver ativo.
```c++
if(millisAtual - millisInicial > intervalo && contando) {
    ...
}
```

Atualiza o timer inicial.
```c++
millisInicial = millis();
```

Prepara a tela LCD da botoeira para exibir o timer.
```c++
lcd.clear();
lcd.print("Aberto PcD");
lcd.setCursor(0,1);
lcd.print("00:");
```

Exibe o timer na tela. A posição do timer é ajustada de forma a exibir o timer no formato <kbd>minutos:segundos</kbd>.
```c++
if(t_abertoPCD > 9){
    lcd.print(t_abertoPCD);
} else {
    lcd.print("0" + String(t_abertoPCD));
}
```

Reproduz um sinal sonoro distinto através do buzzer.
```c++
tone(buzzer,1000,100);
```

Decresce o timer para o estado atual.
```c++
t_abertoPCD--;
```

**Condicional 2**: é executado quando o timer chega a 0 segundos.
```c++
if(t_abertoPCD < 1){
    ...
}
```

Para o contador.
```c++
contando = false;
```

Reseta o timer para este estado.
```c++
t_aberto = 10;
t_abertoPCD = 30;
```

Transiciona para o próximo estado do autômato.
```c++
semaforo.transitionTo(Fechado);
```

_Fim do condicional 2._

_Fim do condicional 1._

### Controles dos painéis LED

#### vermelho_c()

Limpa os dados carregados no painel.
```c++
ws2812b_1.clear();
```

Controla LED's específicos de forma a gerar o desenho desejado.
```c++
for (int pixel = 0; pixel < 65; pixel++) {
    if(pixel != 2 && pixel != 3 && pixel != 4 && pixel != 5 && pixel != 11 && pixel != 12 && pixel != 16 && pixel != 23 && pixel != 24 && pixel != 25 && pixel != 30 && pixel != 31 && pixel != 32 && pixel != 33 && pixel != 38 && pixel != 39 && pixel != 40 && pixel != 47 && pixel != 51 && pixel != 52 && pixel != 58 && pixel != 59 && pixel != 60 && pixel != 61)
        ws2812b_1.setPixelColor(pixel, ws2812b_1.Color(255, 0, 0));
}
```

Carrega as informações no painel de forma a criar o desenho desejado.
```c++
ws2812b_1.show();
```

  

#### amarelo_c()

Limpa os dados carregados no painel.
```c++
ws2812b_1.clear();
```

Controla LED's específicos de forma a gerar o desenho desejado.
```c++
for (int pixel = 0; pixel < 65; pixel++) {
    if(pixel != 3 && pixel != 4 && pixel != 11 && pixel != 12 && pixel != 19 && pixel != 20 && pixel != 27 && pixel != 28 && pixel != 35 && pixel != 36 && pixel != 51 && pixel != 52 && pixel != 59 && pixel != 60);
    else
        ws2812b_1.setPixelColor(pixel, ws2812b_1.Color(255, 255, 0));
}
```

Carrega as informações no painel de forma a criar o desenho desejado.
```c++
ws2812b_1.show();
```

#### verde_c()

Limpa os dados carregados no painel.
```c++
ws2812b_1.clear();
```

Controla LED's específicos de forma a gerar o desenho desejado.
```c++
for (int pixel = 0; pixel < 65; pixel++) {
    if(pixel != 3 && pixel != 4 && pixel != 10 && pixel != 11 && pixel != 12 && pixel != 13 && pixel != 17 && pixel != 18 && pixel != 21 && pixel != 22 && pixel != 24 && pixel != 25 && pixel != 30 && pixel != 31 && pixel != 32 && pixel != 35 && pixel != 36 && pixel != 39 && pixel != 42 && pixel != 43 && pixel != 44 && pixel != 45 && pixel != 49 && pixel != 50 && pixel != 53 && pixel != 54 && pixel != 56 && pixel != 57 && pixel != 62 && pixel != 63);
    else
        ws2812b_1.setPixelColor(pixel, ws2812b_1.Color(0, 255, 0));
}
```

Carrega as informações no painel de forma a criar o desenho desejado.
```c++
ws2812b_1.show();
```

#### vermelho_p()

Limpa os dados carregados no painel.
```c++
ws2812b_2.clear();
```

Controla LED's específicos de forma a gerar o desenho desejado.
```c++
for (int pixel = 0; pixel < 65; pixel++) {
    if(pixel != 2 && pixel != 3 && pixel != 4 && pixel != 5 && pixel != 11 && pixel != 12 && pixel != 16 && pixel != 23 && pixel != 24 && pixel != 25 && pixel != 30 && pixel != 31 && pixel != 32 && pixel != 33 && pixel != 38 && pixel != 39 && pixel != 40 && pixel != 47 && pixel != 51 && pixel != 52 && pixel != 58 && pixel != 59 && pixel != 60 && pixel != 61)
        ws2812b_2.setPixelColor(pixel, ws2812b_2.Color(255, 0, 0));
}
```

Carrega as informações no painel de forma a criar o desenho desejado.
```c++
ws2812b_2.show();
```

#### verde_p()

Limpa os dados carregados no painel.
```c++
ws2812b_2.clear();
```

Controla LED's específicos de forma a gerar o desenho desejado.
```c++
for (int pixel = 0; pixel < 65; pixel++) {
    if(pixel != 3 && pixel != 4 && pixel != 10 && pixel != 11 && pixel != 12 && pixel != 13 && pixel != 17 && pixel != 18 && pixel != 21 && pixel != 22 && pixel != 24 && pixel != 25 && pixel != 30 && pixel != 31 && pixel != 32 && pixel != 35 && pixel != 36 && pixel != 39 && pixel != 42 && pixel != 43 && pixel != 44 && pixel != 45 && pixel != 49 && pixel != 50 && pixel != 53 && pixel != 54 && pixel != 56 && pixel != 57 && pixel != 62 && pixel != 63);
    else
        ws2812b_2.setPixelColor(pixel, ws2812b_2.Color(0, 255, 0));
}
```

Carrega as informações no painel de forma a criar o desenho desejado.
```c++
ws2812b_2.show();
```

