# Recursividad Fibonacci
empieza con 0 y 1, y tiene la propiedad de que cada número subsiguiente de Fibonacci es la suma de los dos
números Fibonacci anteriores. Esta serie ocurre en la naturaleza y describe una forma de espiral. La proporción
de números de Fibonacci sucesivos converge en un valor constante de 1.618…, un número denominado proporción
dorada, o media dorada. Los humanos tienden a descubrir que la media dorada es estéticamente placentera.
A menudo, los arquitectos diseñan ventanas, cuartos y edifi cios con una proporción de longitud-anchura en la
que se utiliza la media dorada.
1. La serie de Fibonacci se puede defi nir de manera recursiva como:
1. fi bonacci(0) = 0
1. fi bonacci(1) = 1
1. fi bonacci(n) = fi bonacci(n – 1) + fi bonacci(n – 2).

## Fibonacci codigo en Java:

* package calculofibonacci;
* public class CalculoFibonacci
*  {
*  public long fibonacci( long numero )
* {
*  if ( ( numero == 0 ) || ( numero == 1 ) ) 
* return numero;
*  else // paso recursivo
*  return fibonacci( numero - 1 ) + fibonacci( numero - 2 );
*  } 
*  public void mostrarFibonacci()
*  {
*  for ( int contador = 0; contador <= 10; contador++ )
*  System.out.printf( "Fibonacci de %d es: %d\n", contador,
*  fibonacci( contador ) );
*  }
*  public static void main( String args[] )
*  {
*  CalculoFibonacci calculoFibonacci = new CalculoFibonacci();
*  calculoFibonacci.mostrarFibonacci();
*  }
* }

### Resultado:

![](https://lh3.googleusercontent.com/-G_swjz24DNk/Wn-ACxP2VuI/AAAAAAAAAFg/-lJymMmnGV4reWnBBvF8Kgqs8vOAqapEACJoC/w530-h626-n/fibonacci%2Bjava.png)

## Fibonacci en Phyton:

* def fib(n):
*     a, b = 0,1
*     while a < n:
*         print(a, end=' ')
*         a, b = b, a + b
* m = int(input("Ingresa límite máximo de la sucesión: "))     
* fib(m)

### Resultado:
![](https://lh3.googleusercontent.com/-UQm272xZ6b0/Wn-CePxkj3I/AAAAAAAAAGE/gmRb-liaSkwmvtaRYR5DTQQIpfq7zAV0QCJoC/w530-h172-n/secuencia%2Bfibonacii%2Ben%2Bphyton.jpg)





