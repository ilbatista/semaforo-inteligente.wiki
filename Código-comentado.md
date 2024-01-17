# Sumário

  

[[_TOC_]]

  

# Dependências
Importa a biblioteca responsável por controlar a tela LCD.
```c++
#include <LiquidCrystal.h>
```
Cria o objeto que representará e controlará a tela LCD. Os argumentos utilizados encontram-se na seguinte ordem.

_LiquidCrystal objeto(RS, E, D4, D5, D6, D7)_, onde:

-   **RS**: _Register select_, seletor de registro. Armazena os comandos a serem executados pela tela ao receber um sinal _LOW_ e armazena os dados a serem exibidos pela tela ao receber um sinal _HIGH_.
-   **E**: Envia os dados para os pinos de dados quando recebe um pulso de voltagem.
-   **D4 - D7**: Pinos que receberão os dados a serem exibidos na tela.
```c++
LiquidCrystal lcd(0, 1, 4, 5, 6, 7);
```
Cria um array bidimensional do tipo byte.

_byte array[x][y]_, onde:

-   **x**: Número de linhas.
-   **y**: Número de colunas.

Neste caso o array será utilizado para criar o carácter o qual será animado na tela LCD. Cada linha representa um índice (index) ou estado do caracter, formado por oito bits, e com cada coluna representando um destes bits.
```c++
byte p[2][8] = {
  {B01100,B01100,B00000,B01110,B01100,B01100,B01100,B01110},
  {B01100,B01100,B00000,B01110,B11100,B01100,B11010,B10011}
};
```
Cria a variável a qual será utilizada para armazenar o timer interno da aplicação. Este timer será utilizado para controlar a execução do ciclo do semáforo.
```c++
unsigned long timerInterno;
```
Cria uma variável a qual será utilizada para definir a posição do carácter na tela, durante a execução da animação.
```c++
int posicao = 3;
```
Cria uma variável a qual será utilizada para definir o índice do carácter a ser exibido na tela, durante a execução da animação.
```c++
byte indice = 0;
```
# Métodos principais
## setup( )
O timer interno registra o momento em que a aplicação começou a execução.
```c++
timerInterno = millis();
```
DDRD configura os registradores de portas para os pinos **0** a **7**, com **0** significando _INPUT_ (entrada) e **1** significando _OUTPUT_ (saída).

No caso, está sendo configurado o pino **2** como **entrada** e os demais como **saída**.
```c++
DDRD = 0b11111011;
```
DDRB configura os registradores de portas para os pinos **8** a **13**.

No caso, todos os pinos de **8** a **13** estão sendo configurados como **saída**.
```c++
DDRB = 0b111111;
```
Cria os caracteres com base no array criado inicialmente.
```c++
for(byte i=0;i<2;i++)
{
  lcd.createChar(i,p[i]);
}
```
Inicializa a interface da tela e especifica as suas respectivas dimensões.

_lcd.begin(x,y)_, onde:

-   **x**: caracteres por linha.
-   **y**: quantidade de linhas.
```c++
lcd.begin(16,2);
```
Exibe uma mensagem de apresentação na tela, com uma espera de 2 segundos e depois limpando-a ao final do processo.
```c++
lcd.print("    Grupo: 4    ");
delay(2000);
lcd.clear(); 
lcd.print("    Semaforo    ");
lcd.setCursor(0,1);
lcd.print("  Inteligente!  ");
delay(2000);
lcd.clear();
```
Reproduz um tom de 500 Hz por 100 milissegundos.
```c++
tone(3,500,100);
```
Configura os registradores de portas para os pinos **8** a **13**, onde se encontram os LED´s que representam o semáforo.

No caso, pinos **10** e **11** como _HIGH_ e demais como _LOW_, representando:

-   Acesos:
    -   Sinal verde para os carros.
    -   Sinal vermelho para os pedestres.
-   Demais LED´s apagados.
```c++
PORTB = 0b001100;
```
Exibe uma mensagem na tela, representando o status do semáforo de pedestres.
```c++
lcd.print("Passagem fechada");
lcd.setCursor(0,1);
lcd.print("################");
```
## loop( )
Registra o pressionamento do botão, com um intervalo de 50 milissegundos para a estabilização dos sensores.
```c++
int botao = digitalRead(2);
delay(50);
```
Executa o bloco de código ao registrar o pressionamento do botão num intervalo de mais de 5 segundos do início da execução da aplicação ou do fim do último ciclo realizado...
```c++
if(botao == HIGH &&(millis() - timerInterno) > 5000){
  ...
}
```
...no qual primeiramente é reproduzido um tom de 750 Hz por 100 milissegundos...
```c++
tone(3,750,100);
```
...e então é executado o método que aciona o ciclo do semáforo, [`acionaSemaforo()`](https://gitlab.com/navetech/SemaforoInteligente/-/blob/main/Codigo_comentado.md?ref_type=heads#acionasemaforo-).
```c++
acionaSemaforo();
```
# Métodos auxiliares
## acionaSemaforo( )
Configura os registradores de portas para os pinos **8** a **13**, no caso sendo os pinos **9** e **11** como _HIGH_ e demais como _LOW_, representando:

-   Acesos:
    -   Sinal amarelo para os carros.
    -   Sinal vermelho para os pedestres.
-   Demais LED´s apagados.
```c++
PORTB = 0b001010;
```
Limpa a tela e exibe uma mensagem na tela, representando o status do semáforo de pedestres.
```c++
lcd.home();
lcd.print("    Atencao!    ");
delay(5000);
lcd.clear();
```
Reproduz um tom de 1 kHz por 100 milissegundos.
```c++
tone(3,1000,100);
```
Configura os registradores de portas para os pinos **8** a **13**, no caso sendo os pinos **8** e **12** como _HIGH_ e demais como _LOW_, representando:

-   Acesos:
    -   Sinal vermelho para os carros.
    -   Sinal verde para os pedestres.
-   Demais LED´s apagados.
```c++
PORTB = 0b010001;
```
Exibe uma mensagem na tela, representando o status do semáforo de pedestres.

> Neste caso a mensagem utilizará apenas a primeira linha da tela, visto que foi implementada uma animação na segunda linha.

```c++
lcd.print(" Passagem livre ");
```
Ajusta a posição do cursor de forma a executar a animação de forma centralizada na tela.
```c++
posicao = 3;
```
Este laço de repetição executa por 20 vezes o bloco de código relacionado à animação...
```c++
for (int x=0; x<20; x++){
  ...
}
```
...no qual é executado o método [`animacao()`](https://gitlab.com/navetech/SemaforoInteligente/-/blob/main/Codigo_comentado.md?ref_type=heads#animacao-), seguido por um delay de 500 milissegundos.

> As vinte repetições de 500 milissegundos cada totalizam 10 segundos.

> Cada vez em que o método [`animacao()`](https://gitlab.com/navetech/SemaforoInteligente/-/blob/main/Codigo_comentado.md?ref_type=heads#animacao-) é executado, o carácter avança uma posição na tela. Daí o uso de um loop para que a animação percorra a extensão da tela. 

```c++
animacao();
delay(500);
```
Cria uma variável a ser utilizada como o timer para o fechamento do semáforo de pedestres.
```c++
int t = 5;
```
Ajusta a posição do cursor de forma a executar a animação de forma centralizada na tela.
```c++
posicao = 3;
```
Este laço de repetição executa por 5 vezes o bloco de código relacionado à animação...
```c++
for (int x=0; x<5; x++){
  ...
}
```
...no qual primeiramente é exibida uma mensagem na primeira linha da tela...
```c++
lcd.home();
lcd.print("Fechando em 0:0");
```
...exibe o timer na posição adequada na tela...
```c++
lcd.setCursor(15,0);
lcd.print(t);
```
...reproduz de um tom de 1 kHz por 100 milissegundos.
```c++
tone(3,1000,100);
```
...decrementa o timer...
```c++
t--;
```
...apaga o sinal verde para pedestres...

`PORTB = 0b000001`: pinos **8** como _HIGH_ e demais como _LOW_, representando:

-   Sinal vermelho para os carros aceso.
-   Sinal verde para os pedestres apagado.
```c++
PORTB = 0b000001;
```
...executa o método [`animacao()`](https://gitlab.com/navetech/SemaforoInteligente/-/blob/main/Codigo_comentado.md?ref_type=heads#animacao-), seguido por um delay de 500 milissegundos...
```c++
animacao();
delay(500);
```
...acende novamente o sinal verde para pedestres...

`PORTB = 0b010001`: pinos **8** e **12** como _HIGH_ e demais como _LOW_, representando:

-   Sinal vermelho para os carros aceso.
-   Sinal verde para os pedestres aceso.
```c++
PORTB = 0b010001;
```
...e novamente executa o método [`animacao()`](https://gitlab.com/navetech/SemaforoInteligente/-/blob/main/Codigo_comentado.md?ref_type=heads#animacao-), seguido por um delay de 500 milissegundos.
```c++
animacao();
delay(500);
```
Após finalizado o loop, limpa a tela.
```c++
lcd.clear();
```
Reproduz um tom de 500 Hz por 100 milissegundos.
```c++
tone(3,500,100);
```
Configura os registradores de portas para os pinos **8** a **13**, no caso sendo os pinos **10** e **11** como _HIGH_ e demais como _LOW_, representando:

-   Acesos:
    -   Sinal verde para os carros.
    -   Sinal vermelho para os pedestres.
-   Demais LED´s apagados.
```c++
PORTB = 0b001100;
```
Exibe uma mensagem na tela, representando o status do semáforo de pedestres.
```c++
lcd.print("Passagem fechada");
lcd.setCursor(0,1);
lcd.print("################");
```
O timer registra o momento em que o ciclo do semáforo é concluído, de forma a permitir que este possa ser executado novamente.
```c++
timerInterno = millis();
```
## animacao( )
Posiciona o cursor no início da segunda linha.
```c++
lcd.setCursor(0,1);
```
Preenche a linha com os caracteres de base para a animação.
```c++
lcd.print("   __________   ");
```
Posiciona o cursor na posição pré-determinada para o carácter da animação.
```c++
lcd.setCursor(posicao,1);
```
Escreve na tela o carácter no seu índice pré-determinado.

> Neste contexto, o índice significa o quadro da animação.

```c++
lcd.write(indice);
```
Incrementa o índice do carácter.
```c++
indice++;
```
Condicional: se o índice passar do número de quadros do carácter da animação, o índice é reiniciado.
```c++
if(indice > 1)
  indice = 0;
```
Incrementa a posição do carácter na tela.
```c++
posicao++;
```
Condicional: se a posição do carácter passar do valor pré-determinado, a posição é reiniciada.
```c++
if(posicao == 13)
  posicao = 3;
```