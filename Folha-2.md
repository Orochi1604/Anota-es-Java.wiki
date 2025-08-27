# Pagina de exercicios 2:

Q1:

/*
Q1
Leia dois valores numéricos inteiros e apresente o resultado da diferença do maior valor pelo menor
valor
*/

import java.util.Scanner;
public class MyClass {
  public static void main(String args[]) {
   
   double n1, n2, diferenca;
   Scanner teclado = new Scanner(System.in);
   
   System.out.println("Insira número alto:");
   n1 = teclado.nextDouble();
   
   System.out.println("Insira número baixo:");
   n2 = teclado.nextDouble();
   
   diferenca = (n1 - n2);
   
    System.out.println("A diferença entre esses números é:" + diferenca);
  }
}

Q2:

import java.util.Scanner;

public class MyClass {
  public static void main(String args[]) {

    double numero, calculo;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Insira número");
    numero = teclado.nextDouble();

    if (numero >= 0){
        
        System.out.println("Número positivo analisado: " + numero);
        
    }
    else {
        
        calculo = (numero * -1);
        System.out.println("Número negativo convertido para positivo: " + calculo);
    }
    
  }
}

Q3:

import java.util.Scanner;

public class MyClass {
  public static void main(String args[]) {
    
    double nota1, nota2, nota3, nota4, media;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Insira a nota 1:");
    nota1 = teclado.nextDouble();
    
    System.out.println("Insira a nota 2:");
    nota2 = teclado.nextDouble();
    
    System.out.println("Insira a nota 3:");
    nota3 = teclado.nextDouble();
    
    System.out.println("Insira a nota4:3");
    nota4 = teclado.nextDouble();
    
    media = (nota1 + nota2 + nota3 + nota4) / 4;
    
    if (media >= 5){
        
        System.out.println("Você foi aprovado, sua média final foi: " +  media);
    }
    else {
        
        System.out.println("Você foi reprovado, sua média final foi: " + media);
    }
  }
}

Q4:

import java.util.Scanner;

public class MyClass {
  public static void main(String args[]) {
    
    double nota1, nota2, nota3, nota4, media;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Insira a nota 1:");
    nota1 = teclado.nextDouble();
    
    System.out.println("Insira a nota 2:");
    nota2 = teclado.nextDouble();
    
    System.out.println("Insira a nota 3:");
    nota3 = teclado.nextDouble();
    
    System.out.println("Insira a nota4:3");
    nota4 = teclado.nextDouble();
    
    media = (nota1 + nota2 + nota3 + nota4) / 4;
    
    if (media >= 5){
        
        System.out.println("Você foi aprovado, sua média final foi: " +  media);
    }
    else {
        
        System.out.println("Você foi reprovado, sua média final foi: " + media);
    }
  }
}

Q5:

/*
Q5
Ler três valores numérico (representados por a, b, c) e efetuar o cálculo da equação completa de
segundo grau utilizando a formula de baskara (considere todas as possíveis condições para delta: delta
< 0, delta > 0 e delta = 0). Lembre-se de que é completa a equação de segundo grau que possui
simultaneamente as variáveis A, B e C diferentes de zero. Caso necessário, pesquise como utilizar
operação de raiz quadrada
*/

import java.util.Scanner;
public class MyClass {
  public static void main(String args[]) {
    double a, b, c, baskara, resultados, delta;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Insira número A:");
    a = teclado.nextDouble();
    
    System.out.println("Insira número B:");
    b = teclado.nextDouble();
    
    System.out.println("Insira número C:");
    c = teclado.nextDouble();

    delta = Math.pow (b, 2) - 4 * a * c; 
    
    if (delta > 0){
        
        double x1 =(-b + Math.sqrt(delta)) / (2 * a);
        double x2 =(-b - Math.sqrt(delta)) / (2 * a);
        
        System.out.println("O resultado de X1 é: " + x1);
        System.out.println("O resultado de X2 é: " + x2);
        
    } 
    else if (delta == 0){
        
        double x = (- b / (2 * a));
        System.out.println("A equação possui duas raízes iguais: " + x);
        
    }
    else {
        
    System.out.println("A equação não possui raízes, Delta é menor que 0.");
        
    }

    
  }
}

Q6:

/*
Ler quatro valores numéricos inteiros e apresentar os valores que são divisíveis por 2 e 3. Caso
necessário, pesquise como é possível obter o resto da divisão para saber se os números são divisíveis.
*/

import java.util.Scanner;
public class MyClass {
  public static void main(String args[]) {
        Scanner leitor = new Scanner(System.in);

        System.out.println("Digite quatro números inteiros:");

        // 2. Loop para ler os quatro números
        for (int i = 0; i < 4; i++) {
            System.out.print("Digite o " + (i + 1) + "º número: ");
            int numero = leitor.nextInt();

            // 3. Verifica se o número é divisível por 2 E por 3
            if (numero % 2 == 0 && numero % 3 == 0) {
                System.out.println("O número " + numero + " é divisível por 2 e 3.");
            }
        }

        // 4. Fecha o leitor para liberar recursos
        leitor.close();
    }
}


Q7:

import java.util.Scanner;
public class MyClass {
  public static void main(String args[]) {
        Scanner leitor = new Scanner(System.in);

        System.out.println("Digite quatro números inteiros:");

        // 2. Loop para ler os quatro números
        for (int i = 0; i < 4; i++) {
            System.out.print("Digite o " + (i + 1) + "º número: ");
            int numero = leitor.nextInt();

            // 3. Verifica se o número é divisível por 2 E por 3
            if (numero % 2 == 0) {
                System.out.println("O número " + numero + " é divisível por 2.");
            }
        } 
         if (numero % 3 == 0){
            
            System.out.println("O número " + numero + " é divisível por 3.");
            
        }

        // 4. Fecha o leitor para liberar recursos
        leitor.close();
    }
}

Q8:

/*
Ler 5 valores numéricos inteiros, identificar e apresentar o maior e o menor dentre os valores
informados. Não execute a ordenação dos valores
*/

import java.util.Scanner;

public class MyClass {
  public static void main(String args[]) {

    double valores, maior, menor, n1, n2, n3, n4, n5;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Insira Primeiro valor: ");
    n1 = teclado.nextDouble();
    
        System.out.println("Insira segundo valor: ");
    n2 = teclado.nextDouble();
    
        System.out.println("Insira terceiro valor: ");
    n3 = teclado.nextDouble();
    
        System.out.println("Insira quarto valor: ");
    n4 = teclado.nextDouble();
    
        System.out.println("Insira quinto valor: ");
    n5 = teclado.nextDouble();

    maior = n1;
    menor = n1;
    
    if (n2 > maior) maior = n2;
    if (n3 > maior) maior = n3;
    if (n4 > maior) maior = n4;
    if (n5 > maior) maior = n5;
    
    if (n2 < menor) menor = n2;
    if (n3 < menor) menor = n3;
    if (n4 < menor) menor = n4;
    if (n5 < menor) menor = n5;
    
    
    System.out.println("O número maior é: " + maior);
    System.out.println("O número menor é: " + menor);
    
  }
}

Q9:

import java.util.Scanner;

public class MyClass {
  public static void main(String args[]) {

    double valor;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Insira valor");
    valor = teclado.nextDouble();
    
    if (valor % 2 == 0) {
        
        System.out.println("Número par");
        
    }
    
    else {
        
        System.out.println("Número impar");
        
    }
  }
}

Q10:

/*Ler um valor numérico inteiro que esteja na faixa de valores de 1 até 9. O programa deverá apresentar
a mensagem “O valor está na faixa permitida”, caso o valor informado esteja entre 1 e 9. Se o valor
estiver fora da faixa, o programa deverá apresentar a mensagem “O valor está fora da faixa permitida”.*/

import java.util.Scanner;

public class MyClass {
  public static void main(String args[]) {

    Double valor;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Insira valor");
    valor = teclado.nextDouble();
    
    if (valor < 9){
        
        System.out.println("Valor permitido");
        
    }
    
    else if (valor >= 1) {
        
        System.out.println("Valor permitido");
        
    }
    else {
        
        System.out.println("Valor não permitido");
        
    }
    
  }
}
