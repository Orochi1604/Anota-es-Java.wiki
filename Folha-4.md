# Códigos parte 3:

/* Q1
ORDENAR – Crie uma aplicação que solicite do usuário 3 valores inteiros quaisquer em qualquer ordem,
os valores deverão ser apresentados ordenados
*/

import java.util.Scanner;
public class MyClass {
  public static void main(String args[]) {
    
    double val1, val2, val3, maior, intermedio, menor;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Insira os valores de sua lista: ");
    
    System.out.println("Insira o valor: ");
    val1 = teclado.nextDouble();
    
    System.out.println("Insira o valor: ");
    val2 = teclado.nextDouble();
    
    System.out.println("Insira o valor: ");
    val3 = teclado.nextDouble();

    menor = val1;
    intermedio = val1;
    maior = val1;

    if (val2 > menor) menor = val2;
    if (val3 > menor) menor = val3;
    
    if (val2 > intermedio) intermedio = val2;
    if (val3 > intermedio) intermedio = val3;
    
    if (val2 > maior) maior = val2;
    if (val3 > maior) maior = val3;
    
    System.out.println("A ordem dos valores dados são: ");
    System.out.println("Primeiro: " + maior);
    System.out.println("Segundo: " + intermedio);
    System.out.println("Terceiro: " + menor);
    }
    
  }

/*
Q2 
MAIOR COM VALIDACAO - Crie uma aplicação que deverá solicitar do usuário dois valores numéricos
inteiros quaisquer, essa deverá exibir na tela o maior valor informado no entanto antes de verificar
qual o maior valor, a aplicação deverá validar se os valores são iguais, e caso sejam, deverá exibir uma
mensagem ao usuário informando que valores iguais não é permitido
*/

import java.util.Scanner;
public class MyClass {
  public static void main(String args[]) {
    
    double n1, n2, maior, menor;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Insira o número: ");
    n1 = teclado.nextDouble();
    
    System.out.println("Insira o número: ");
    n2 = teclado.nextDouble();
    
    maior = n1;
    menor = n1;
    
    if (n1 == n2){
        
        System.out.println("Valores repetidos, operação cancelada");
        
    }
    else {
    
    if (maior < n2) maior = n2;
    if (menor > n2) menor = n2;

    System.out.println("O maior número é: " + maior);
        System.out.println("O menor número é: " + menor);
    }
  }
}

/* Q3
CLASSIFICAR POR IDADE - Crie uma aplicação que deverá solicitar do usuário uma idade qualquer
(número inteiro), com base nessa idade, o sistema deverá exibir diferentes mensagens conforme a
tabela a seguir: a) Idade entre 0 e 10 anos - Olá criança, b) Idade entre 11 e 14 anos - Olá, você é um(a)
pré-adolescente; c) Idade entre 15 e 18 anos - Parabéns, você já pode ser um eleitor; d) Idade entre 19
e 21 anos - Hummm, você já é um adulto; e) Acima de 21 anos - Bem, agora já está na hora de sair de
casa e seguir sua vida.
*/

import java.util.Scanner;
public class MyClass {
  public static void main(String args[]) {

    int idade;
    Scanner teclado = new Scanner(System.in);

    System.out.println("Informe sua idade: ");
    idade = teclado.nextInt();
    
    if (idade > 0 && idade <= 10 ){
        
        System.out.println("Olá criança!");
        
    }
    
    if (idade >= 11 && idade <= 14){
        
        System.out.println("Olá você é um(a) pré-adcolescente!");
        
    }
    
    if (idade >= 15 && idade <= 18) {
        
        System.out.println("Parabéns! Você já pode ser um eleitor");
        
    }
    
    if(idade >= 19 && idade <= 21){
        
        System.out.println("Hummmmm, você já é um adulto");
        
    }
    
    if (idade >= 21){
        
        System.out.println("Bem, agora já está na hora de sair de casa e seguir a vida...");
        
    }

  }
}

/*
Q4 
IMC - Crie uma aplicação para realizar o cálculo do IMC, a aplicação deverá solicitar do usuário o Peso
e a Altura, deverá então processar o Índice de Massa Corporal, e com esse valor exibir as mensagens
de acordo com a tabela de classificação de IMC (Pesquise como calcular o IMC)
*/

import java.util.Scanner;
public class MyClass {
  public static void main(String args[]) {

    double peso, altura, imc;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Indique seu peso: ");
    peso = teclado.nextDouble();
    
    System.out.println("Indique sua altura: ");
    altura = teclado.nextDouble();
    
    imc = peso / (altura * altura);

    System.out.println("Seu Índice de Massa Corporal: " + imc);
  }
}

/*
Q5
APROVADO/REPROVADO - Crie uma aplicação que deverá solicitar do usuário (aluno) três notas, sendo
que a primeira corresponderá a nota da avaliação 01, a segunda da avaliação 02 e a terceira referente
a entrega de um trabalho, com base nestas três notas, aplique os seguintes pesos para calcular a média:
30%, 40% e 30%. Com a média calculada verifique se o aluno foi aprovado ou reprovado conforme
orientações que seguem: a) Se a média estiver entre 0 e 4.99 - "Reprovado"; b) Se a média estiver entre
5.00 e 7.49 - "Aprovado"; c) Se a média estiver acima de 7.50 - "Parabéns, você foi aprovado com
excelência"
*/

import java.util.Scanner;
public class MyClass {
  public static void main(String args[]) {
    double n1, n2, trab, media;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Insira a nota da primeira prova: ");
    n1 = teclado.nextDouble();
    
    System.out.println("Insira a nota da segunda prova: ");
    n2 = teclado.nextDouble();
    
    System.out.println("Insira a nota do trabalho: ");
    trab = teclado.nextDouble();

    media = (n1 * 0.30) + (n2 * 0.40) + (trab * 0.30) / 3;
    
    if (media >= 0 && media <= 4.99){
        
        System.out.println("Reprovado: " + media);
        
    }
    
    if (media >= 5.00 && media <= 7.49){
        
        System.out.println("Aprovado: " + media);
        
    }
    
    if (media >= 7.50){
        
        System.out.println("Parabéns, você foi aprovado com exelência: " + media);
        
    }
    
  }
}

/*
Q6 
ORDENAR COM BLOQUEIO DE VALORES REPETIDOS - Crie uma aplicação que deverá solicitar do usuário
03 valores, assim que a aplicação contiver os três valores, a mesma deverá exibi-los em ordem
crescente. A aplicação não deverá permitir que sejam fornecidos valores repetidos

*/
import java.util.Scanner;
public class MyClass {
  public static void main(String args[]) {

    double val1, val2, val3, maior, menor, medio;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Insira valor: ");
    val1 = teclado.nextDouble();
    
    System.out.println("Insira valor: ");
    val2 = teclado.nextDouble();
    
    System.out.println("Insira valor: ");
    val3 = teclado.nextDouble();
    
    maior = val1;
    medio = val1;
    menor = val1;
    
    if (val1 == val2 || val1 == val3 || val2 == val3){
        
        System.out.println("Valor não podem ser iguais.");
      
    }
    
    else{
    
    if (maior < val2) maior = val2;
    if (maior < val3) maior = val3;

    if (menor > val2) menor = val2;
    if (menor > val3) menor = val3;
       
    if (val1 != maior && val1 != menor) {
            medio = val1;
        } 
    else if (val2 != maior && val2 != menor) {
            medio = val2;
        } 
    else {
            medio = val3;
        }

    System.out.println("Os valores informados do maior para o menor são:");
    System.out.println("Maior: " + maior);
    System.out.println("Médio: " + medio);
    System.out.println("Menor: " + menor);
}
  }
}

/*
Q7
CONTAR PARES E IMPARES – Crie uma aplicação que deve solicitar do usuário 5 valores inteiros
quaisquer, a aplicação deverá apresentar duas mensagens de saída, a primeira deverá informar a
quantidade de números pares e impares fornecidos, a segunda deverá informar qual foi o tipo de
número (par/impar) mais fornecido
*/
import java.util.Scanner;
public class MyClass {
  public static void main(String args[]) {

  
   Scanner teclado = new Scanner(System.in);

        for (int i = 0; i < 5; i++) {
        System.out.print("Digite o " + (i + 1) + "º número: ");
        int numero = teclado.nextInt();

    }
    
        if (numero % 2 == 0) {
        
        System.out.println("Esses são os números pares: " + numero);
        
    }
    
    else {
        
        System.out.println("Esses são os números impares: " + numero);
            

  }
}
}