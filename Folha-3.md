# Códigos parte 2:

/* Q1
Ler cinco valores numéricos inteiros, identificar e apresentar o maior e o menor valor informado dentre
os valores lidos. Atenção, não deve ser realizada ordenação dos mesmos, não deve ser realizado uso
de vetores e nem comandos de repetição
*/

import java.util.Scanner;
public class MyClass {
  public static void main(String args[]) {
    
    double n1, n2, n3, n4, n5, maior, menor;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Insira 5 números: ");
    System.out.println("Insira valor 1: ");
    n1 = teclado.nextDouble();
    
    System.out.println("Insira valor 2: ");
    n2 = teclado.nextDouble();
    
    System.out.println("Insira valor 3: ");
    n3 = teclado.nextDouble();

    System.out.println("Insira valor 4: ");
    n4 = teclado.nextDouble();
    
    System.out.println("Insira valor 5: ");
    n5 = teclado.nextDouble();
    
    menor = n1;
    maior = n1;
    
    if (n2 > maior) maior = n2;
    if (n3 > maior) maior = n3;
    if (n4 > maior) maior = n4;
    if (n5 > maior) maior = n5;
    
    
    if (n2 < menor) menor = n2;
    if (n3 < menor) menor = n3;
    if (n4 < menor) menor = n4;
    if (n5 < menor) menor = n5;
    
    System.out.println("Números coletados e verificados número maior é: " + maior + " E o número menor é: " + menor);
  }
}

/*
Q2
Ler um valor inteiro e apresentar uma mensagem informando se o valor é um número par ou ímpar
*/

import java.util.Scanner;
public class MyClass {
  public static void main(String args[]) {
    
    double numero;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Insira o número para descobrir se é par ou ípar ");
    numero = teclado.nextDouble();
    
    if(numero % 2 == 0){
        
        System.out.println("Número par");
        
    }
    
    else {
        
        System.out.println("Número ímpar");
        
    }
    
  }
}

/*
Q3
Ler um valor numérico inteiro que seja na faixa de valores de 1 até 9. O programa deve apresentar a
mensagem “O valor está na faixa permitida!”, caso o valor esteja fora da faixa deverá exibir a
mensagem “O valor informado não é permitido pois não está na faixa de 1 a 9”
*/

import java.util.Scanner;
public class MyClass {
  public static void main(String args[]) {
    double valor;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Insira valor: ");
    valor = teclado.nextDouble();
    
    if(valor > 0 == valor < 9){
    
    System.out.println("Número permitido");
    
    }
    
    else {
        
        System.out.println("Número não permitido");
        
    }

  }
}



