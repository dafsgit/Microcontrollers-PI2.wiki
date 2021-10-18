# **Resumen**
En esta segunda práctica integradora continuamos con la línea de aprendizaje de prácticas anteriores, principalmente de la práctica 4 en la que implementamos un sistema que permitía reproducir diferentes melodías. En esta ocasión, partiendo del código de aquella práctica, se realizó un programa que reproducía una melodía a 3 distintas velocidades.

Para la selección de la velocidad se utilizaron 3 _push buttons_, a los cuáles se les asignaría los únicos 3 pines de entrada. Al conectar el circuito, se reproduciría la melodía a una velocidad ‘normal’. Al presionar determinado _push button_ la velocidad cambiaría a la asignada a aquel botón. La melodía se reproduce por un medio, el cuál sería el _buzzer_, el único componente para el que se asignó un pin de salida.

Fue utilizada la misma función para reproducir notas de acuerdo con el carácter correspondiente en el arreglo con la melodía. Por medio de interrupciones el programa identificaba qué pin se interrumpía, de esta forma al activarse cierto pin de entrada, se modificaba el valor de la variable de velocidad.

Se utilizaron los softwares _MPLAB X IDE_ para programar el sistema escrito en C y _Proteus_ para simularlo. Finalmente se implementó de forma física y pudimos realizar ciertas mediciones con el osciloscopio


# **Conceptos básicos**
### _Lenguaje de programación C_
Lenguaje de medio nivel que dispone de las estructuras típicas de los lenguajes de alto nivel pero, a su vez, dispone de construcciones del lenguaje que permiten un control a bajo nivel. Con el se desarrollan tanto aplicaciones como sistemas operativos a la vez que forma la base de otros lenguajes más actuales como Java, C++ o C#. 

### _Transductores electroacústicos_
Es un dispositivo que transforma la energía eléctrica en acústica, o al revés. Estos son conocidos por todos en 2 tipos, micrófonos y altavoces. Un tipo de altavoz es un _buzzer_ (zumbador), el cuál al suministrar determinado voltaje produce un sonido a partir de un zumbido continuo o intermitente de un mismo tono.


# **Materiales**
 1) Protoboard: tablero con orificios conectados eléctricamente entre sí en el interior, sirve para el armado de circuitos debido a que se pueden conectar componentes eléctricos y cables.

 2) PIC18F4550: circuito integrado programable capaz de realizar y controlar tareas programadas. 8 Bits, 48 MHz, 32 KB, 2 KB, 40 pines.

 3) Resistencias de 10k ohms: componente eléctrico utilizado para reducir la cantidad de corriente que pasa a través de un conductor.

 4) Push button: componente eléctrico que realiza cierta función al presionarse, puesto que permite o evita el paso de corriente.

 5) Bocina: dispositivo capaz de transformar la energía eléctrica en energía acústica.

# **Descripción**
El propósito de esta práctica es reproducir una canción en 3 velocidades distintas usando timers e interrupciones.
Se utilizaron 3 push buttons para seleccionar la velocidad a la que se quiere escuchar la canción. Por este motivo, los pines RB0, RB1 y RB2 del PIC18F4550 se asignaron como entradas y sólo el pin RD4 como salida, pues por ahí se conectará la bocina o buzzer. Para delimitar los periodos de cada nota se utilizó Timer 0 del microcontrolador. Especialmente esos pines de entrada tienen interrupciones asociadas: RB0, RB1 y RB2 conforman los "External Interrupts". 

### _¿Cómo lo hace?_
Lo primero es configurar las interrupciones para que se activen con pulsos de BAJO a ALTO, limpiar las Interrupt Flags y encender cada Interrupt Enable.
```
INTCON2bits.INTEDG0 = 1;
INTCON2bits.INTEDG1 = 1;
INTCON2bits.INTEDG2 = 1;

INTCONbits.INT0F = 0;
INTCONbits.INT0IE = 1;
INTCON3bits.INT1IF= 0;
INTCON3bits.INT1IE = 1;
INTCON3bits.INT2IF = 0;
INTCON3bits.INT2IE = 1;
```
Se debe encender el Global Interrupt Enable, no es necesario hacer lo mismo con el Peripheral Interrupt Enable, pues el Timer 0 no es considerado como periférico. De la misma forma, se tiene que limpiar la Interrupt Flag del timer y encender su Enable individual.
```
INTCONbits.GIE = 1;
//INTCONbits.PEIE = 1;
INTCONbits.TMR0IF = 0;
INTCONbits.TMR0IE = 1;		
```
Se configura el Timer 0 para que siga al reloj interno, para que cuente las transiciones de BAJO a ALTO, con modo de 16 bits y que ignore el preescaler.
```
T0CONbits.T0CS = 0;
T0CONbits.T0SE = 0;
T0CONbits.T08BIT = 0;
T0CONbits.PSA = 1;
```
Se inicializa la velocidad en un nivel 2 y la salida en BAJO. Dentro del ciclo infinito, lo único que se realiza es llamar a la función de la canción.
```
v = 2;
PORTDbits.RD4 = 0;
while(1){
    song();
}
```
En la función de la canción, se declara el arreglo que contiene los caracteres de las secuencia de notas. Las letras minúsculas denotan la nota normal y las mayúsculas los sostenidos. La letra `s` denota un silencio. Después hay una estructura `for`, con la cual se llama a una función que reproduce cada nota.
```
void song(){ // DEMON SLAYER OP
    unsigned char notas[] = {'a','C','b',
                             'g','a','g',
                             'D','D','D',
                             'F','E','a',
                             'g','a','s','C','D','s','G','A','G','A','s','C','s','B','g','a','g',
                             'D','D','D','s','F','E','C','s','C','b','b','s','C','D',
                             'C','D','s','C','a','s','C','E','D','s','C','D','C','a','C','g',
                             'C','D','s','C','a','s','C','E','D','s','D','D','D','s','E','G','s','E','D','C',
                             'C','b','b','s','C','D',
                             'C','b','C','C','b','C','s','e','s','C','b','a','g','g',
                             'e','g','a','s','a','C','D','s','C','D','E',
                             'g','g','s','E','s','D','E','G','s','E','D','E','E',
                             'C','C','s','D','E','G','s','E','D','E','E',
                             'g','g','C','C','s','g','g','C','D','s','C','G','s','F','E','s','D','C','C',
                             'C','D','E','s','D','s','E','G','E',
                             'g','g','s','E','D','E','G','s','E','D','E','E',
                             'C','C','s','D','E','G','s','E','D','E','C',
                             'C','C','s','D','E','s','E','C','B','G','s','E','D','C','C',
                             'C','D','E','D','s','g','g','s','a',
                             'g','a','g','s','g','a','a','a','s','g','a','s','g','a','a','a',
                             'g','a','s','g','a','a','a','s','g','a','s','g','a','a','a',
                             'g','a','s','g','a','a','a','s','g','a','s','g','a','a','a'};
    for(int i=0; i<255; i++){
        parseNote(notas[i]);
    }
}
```
La función que reproduce las notas no hace más que identificar qué nota está indicada y asignar valores a dos variables: `f` es el entero que supone la frecuencia de la nota y `init` es el valor inicial con el que el timer debe empezar a contar hasta desbordarse en 65535, ya que el prescaler está desactivado. Después hay una estructura `if` que determina si la nota es un silencio; si no lo es, identifica el valor anterior de la salida, para ponerse al contrario. Acto seguido, se escribe el valor inicial del timer, se enciende el timer y se espera a que se desborde. Debe tomarse en cuenta que la frecuencia normal de la nota abarca un ciclo completo, por lo que en el ciclo for sólo se considera la mitad para cada nivel (ALTO o BAJO). Si es un silencio, se utilizan los valores iniciales de la nota DO, pero en ningún momento se pone en ALTO la salida, dejando que pase un ciclo completo en BAJO.
```
void parseNote(unsigned char n){
    int f = 0;
    uint16_t init = 0;
    switch(n){
        case 'c': //261.63 Hz
            f = 65;
            //f = 131;
            init = 63624; // T = 3822 us -> T/2 = 1911 us
            break;
        case 'd': //293.67 Hz
            f = 73;
            //f = 147;
            init = 63832; // T = 3405 us -> T/2 = 1703 us
            break;
        // ...
        case 's': //0 Hz
            f = 0;
            init = 0;
            break;
        default: // case 'c' -> 261.63 Hz
            f = 65;
            //f = 131;
            init = 63624; // T = 3822 us -> T/2 = 1911 us          
            break;
    }
    T0CONbits.TMR0ON = 0;
    INTCONbits.TMR0IF = 0;
    if(f == 0){
        PORTDbits.RD4 = 0;
        for(int i=0; i<=65*v; i++){
            TMR0_WriteTimer(63624);
            ready = 0;
            T0CONbits.TMR0ON = 1;
            //while(INTCONbits.TMR0IF == 0);
            while(ready == 0);
            T0CONbits.TMR0ON = 0;
            ready = 0;
            //INTCONbits.TMR0IF = 0;
        } 
    }else{
        for(int i=0; i<=f*v; i++){
            if(PORTDbits.RD4 == 0){
                PORTDbits.RD4 = 1;
            }else if(PORTDbits.RD4 == 1){
                PORTDbits.RD4 = 0;
            }
            TMR0_WriteTimer(init);
            ready = 0;
            T0CONbits.TMR0ON = 1;
            //while(INTCONbits.TMR0IF == 0);
            while(ready == 0);
            T0CONbits.TMR0ON = 0;
            ready = 0;
            //INTCONbits.TMR0IF = 0;
        } 
    }
}
```
Para manejar todas las interrupciones, se programó una función que se llama cada vez que se interrumpe el programa, entonces identifica qué interrupción es y de acuerdo a ello realiza la operación correspondiente. Si RB0 se activa, la velocidad se cambia al nivel 1 (rápido). Si RB1 se activa, la velocidad se cambia al nivel 4 (normal). Si RB2 se activa, la velocidad se cambia al nivel 8 (lento).
```
void interrupt INTERRUPT_InterruptManager (void){
    if(INTCONbits.INT0IE == 1 && INTCONbits.INT0IF == 1){
        v = 1;
        INTCONbits.INT0IF = 0;
    }else if(INTCON3bits.INT1IE == 1 && INTCON3bits.INT1IF == 1){
        v = 4;
        INTCON3bits.INT1IF = 0;
    }else if(INTCON3bits.INT2IE == 1 && INTCON3bits.INT2IF == 1){
        v = 8;
        INTCON3bits.INT2IF = 0;
    }else if(INTCONbits.TMR0IE == 1 && INTCONbits.TMR0IF == 1){
        INTCONbits.TMR0IF = 0;
        ready = 1;
    }
}
```

# **Resultados**
El programa se editó en _MPLAB X IDE_ y se programó en lenguaje C. Sin embargo, se utilizó el software de simulación _Proteus 8 Professional_ para visualizarlo y comprobar su correcto funcionamiento antes de armarlo en físico. Esto gracias a que en _Proteus_ se puede simular el buzzer o bocina, ya que posee las librerías de este componente.

Para armar el circuito completo se utilizó el PIC18F4550, resistencias de 10K ohms, 3 push buttons y la representación de una fuente de voltaje de 5V para simular la señal en ALTO. También se puede añadir un osciloscopio para monitorear el comportamiento y frecuencias de las señales en contacto con el buzzer.

El esquemático del circuito se ve así:
![](https://github.com/dafsgit/Microcontrollers-PI2/blob/main/images/circuito.png)

Una vez que se verificó que las frecuencias fueran las correctas para cada nota, el circuito se armó en físico, programando el PIC18F4550 con ayuda del Pickit 3 (o el programador universal que se encuentra en el laboratorio) y MPLAB X IPE.

El funcionamiento del circuito se puede ver al dar clic [AQUÍ](https://youtu.be/QfHcrRFnCmQ). En el vídeo se pueden ver las distintas velocidades de reproducción, así como la señal cuadrada de distintas frecuencias en el osciloscopio, representando cada nota.


# **Conclusiones**

La práctica integradora está sumamente basada en la práctica #4, por lo que la mayoría de las problemáticas fueron resueltas previamente. En esta ocasión creamos dos funciones con distintos valores en el periodo, pudiendo modificar la velocidad a la cual la canción se reproduce.

Por otro lado, los únicos problemas físicos que tuvimos fueron debidos a una resistencia que no estaba funcionando correctamente, simplemente tuvimos que cambiarla.

Consideramos que ambas prácticas anteriores fueron de gran ayuda para la realización de esta, no sólo por el código, sino por la experiencia en resolución de problemas con circuitos reales.
