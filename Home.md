Recursividad Fibonacci
empieza con 0 y 1, y tiene la propiedad de que cada número subsiguiente de Fibonacci es la suma de los dos
números Fibonacci anteriores. Esta serie ocurre en la naturaleza y describe una forma de espiral. La proporción
de números de Fibonacci sucesivos converge en un valor constante de 1.618…, un número denominado proporción
dorada, o media dorada. Los humanos tienden a descubrir que la media dorada es estéticamente placentera.
A menudo, los arquitectos diseñan ventanas, cuartos y edifi cios con una proporción de longitud-anchura en la
que se utiliza la media dorada.
La serie de Fibonacci se puede defi nir de manera recursiva como:
fi bonacci(0) = 0
fi bonacci(1) = 1
fi bonacci(n) = fi bonacci(n – 1) + fi bonacci(n – 2).

En Java:

package calculofibonacci;
public class CalculoFibonacci
 {
// declaración recursiva del método fibonacci
 public long fibonacci( long numero )
{
 if ( ( numero == 0 ) || ( numero == 1 ) ) // casos base
return numero;
 else // paso recursivo
 return fibonacci( numero - 1 ) + fibonacci( numero - 2 );
 } // fin del método fibonacci

 public void mostrarFibonacci()
 {
 for ( int contador = 0; contador <= 10; contador++ )
 System.out.printf( "Fibonacci de %d es: %d\n", contador,
 fibonacci( contador ) );
 } // fin del método mostrarFibonacci
 
 
 // Fig. 15.6: PruebaFibonacci.java
 // Prueba del método recursivo fibonacci.

 public static void main( String args[] )
 {
 CalculoFibonacci calculoFibonacci = new CalculoFibonacci();
 calculoFibonacci.mostrarFibonacci();
 } // fin de main
 
}

https://drive.google.com/open?id=1PNu36S5L90cWmwN2zyNaqbTV_sklX_XF


Fibonacci en Phyton:

def fib(n):
    a, b = 0,1
    while a < n:
        print(a, end=' ')
        a, b = b, a + b
m = int(input("Ingresa límite máximo de la sucesión: "))     
fib(m)


https://drive.google.com/open?id=17eODB5GMFfayL2oOgCYStAdJVt2EniMp



Recursividad Factorial

Escribimos un programa recursivo, para realizar un popular cálculo matemático. Considere el factorial de un
entero positivo n, escrito como n! (y se pronuncia como “factorial de n”), que viene siendo el producto
n · (n – 1) · (n – 2) · … · 1
en donde 1! es igual a 1 y 0! se defi ne como 1. Por ejemplo, 5! es el producto 5 · 4 · 3 · 2 · 1, que es igual a 120.
El factorial del entero numero (en donde numero 􀁶 0) puede calcularse de manera iterativa (sin recursividad),
usando una instrucción for de la siguiente manera:
factorial = 1;


En Recursividad Factorial Java:

package calculofactorial;
public class CalculoFactorial
 {
public long factorial( long numero )
 {
if ( numero <= 1 ) 
 return 1; 
 else 
 return numero * factorial( numero - 1 );
 } 
 public void mostrarFactoriales()
 {
 for ( int contador = 0; contador <= 10; contador++ )
 System.out.printf( "%d! = %d\n", contador, factorial( contador ) );
 } 
public static void main( String args[] )
 {
 CalculoFactorial calculoFactorial = new CalculoFactorial();
 calculoFactorial.mostrarFactoriales();
 } 
 } 

https://drive.google.com/open?id=15UzITbSENmcGeyUgPdnDaG-aspjIfdLW

En Recursividad Factorial Phyton:





