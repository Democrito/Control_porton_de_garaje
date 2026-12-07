# Control de portón de garaje

**Introducción:**
       
Se trata de controlar un portón de garaje, en mi caso lleva un motor monofásico de corriente alterna con condensador, de 250V.
    
A través de un mando a distancia se activará un relé, entonces este relé se comportará como un pulsador a distancia. Esta entrada es el pin D2 de un Arduino UNO/Nano y en el programa se llama "pulsador". Durante la creación de este programa he usado un pulsador, pero la conexión final será un relé del mando a distancia del receptor.

Tiene dos salidas "ledA" (pin A0) y "ledB" (pin A1), son las salidas que activarán dos relés, pero durante la programación
de las secuencias he utilizado dos leds. Los relés son los que controlarán el motor monofásico de corriente alterna, que lo hará girar
en un sentido o en el otro (dependiendo si se activa ledA o ledB) durante un tiempo determinado. Aquí el tiempo es de 10 segundos
pero en la vida real ha de ser muchos más segundos. Es decir, lo que realmente tarde en cerrar y abrir el portón más unos segundos más porque hay que tener presente que puede haber días más ventosos de la cuenta donde el portón puede tardar más de la cuenta en cerrar como en abrir. En las temporizaciones siempre cúrate en salud añadiendo más tiempo de la cuenta y no te preocupes por los motores porque están preparados para este tipo de situaciones (que ya esté cerrado o abierto y el motor siga en marcha un tiempo más).

Algo a tener presente es que los microcontroladores al ponerse en marcha de forma muy breve puede poner algunos pines a '1' hasta arrancar el programa. Para evitar esto he usado como salida los pines con capacidad de lectura analógico (y son pines que pueden ser configurados también como digitales como entrada o salida), que por lo general, no suelen tener ese comportamiento, al menos con los Arduinos Uno/Nano.

**Funcionamiento del programa:**

La premisa es que sólo se puede encender uno de los dos leds, nunca ambos.

Tenemos un pulsador como entrada y dos leds como salidas. Al arrancar el Arduino permanecerá los dos leds apagados.
Si doy un pulso en el pulsador, se encederá "ledA" durante 10 segundos; transcurrido ese tiempo se apagará este led,
y "ledB" permanecerá apagado (como ya estaba).
Si durante esos 10 segundos le doy al pulsador entonces se apagará "ledA", y "ledB" continuará estando apagado (como ya estaba).
Si vuelvo a pulsar ahora se encenderá "ledB" y permanecerá encendido durante 10 segundos, "ledA" continuará apagado (como ya estaba).
Si durante esos 10 segundos le doy al pulsador entonces se apagará "ledB", y "ledA" continuará estando apagado.

En la vida real esto es el portón del garaje que se abre o se cierra.
Pulsamos y se abre dándo un tiempo de 10 segundos para que esto ocurra.
Volvemos a pulsar y el portón se cierra, dando 10 segundos para que esto ocurra.
Si durante la apertura o el cierre de la puerta el coche todavía no ha salido o entrado (durante esos 10 segundos) y pulsamos el pulsador
lo que ocurre es que anulamos la acción, y el portón se para.

He visto portones que sólo abren o cierra y eso a mi modo de ver es que el programador de esos aparatos no se ha esmerado mucho.
Por motivos de seguridad siempre ha de haber la opción de parar el portón, tanto al abrir como al cerrar.

Vídeo demo con los leds y pulsador: https://youtu.be/opwrNil0ub8 

**Esquema:**

![](https://github.com/Democrito/Control_porton_de_garaje/blob/main/Scheme.png)

Tanto si usas relés mecánicos como relés electrónicos (de estado sólido) es imperativo añadir un filtro Snubber en paralelo a los contactos que abrirán y cerrarán el circuito. No hacerlo acortará la vida de los contactos de los relés de forma dramática. Esto es especialmente importante cuando estamos manejando cargas inductivas. Hoy en día, muchos de los relés de estado sólido ya llevan integrado un filtro Snubber en su interior. Mira el datasheet para comprobar este dato.

