Anotações Java:

Folha 1:

Calculo circunferência:

import java.util.Scanner;

public class MyClass {
  public static void main(String args[]) {
    
    
    double raio, area;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Informe o Raio da figura");
    raio = teclado.nextDouble();
    
    area = Math.PI * (raio * raio);
    
    System.out.println("Sua cincunferência é aproximadamente:" + area);
  }
}

Gasto de faculdade:

import java.util.Scanner;

public class MyClass {
    public static void main(String args[]) {

    double salario, mensalidade, transporte0, transporte0D, transporte5, transporteM, alimentacao, gastoTotal, restante, ano, gastoAn;
    Scanner teclado = new Scanner(System.in);

    System.out.println("Quanto anos é sua faculdade?");
    ano = teclado.nextDouble();

    System.out.println("Qual seu salário?");
    salario = teclado.nextDouble();

    System.out.println("Quanto é sua mensalidade?");
    mensalidade = teclado.nextDouble();

    System.out.println("Quanto você gasta de passagem?");
    transporte0 = teclado.nextDouble();

    System.out.println("Quantas vezes ao dia você usa transporte?");
    transporte0D = teclado.nextDouble();

    System.out.println("Quantas vezes você usa transporte por semana?");
    transporte5 = teclado.nextDouble();

    System.out.println("Quanto você gasta de alimentação?");
    alimentacao = teclado.nextDouble();

    transporteM = (transporte0 * transporte0D * transporte5) * 4;

    gastoTotal = (mensalidade + transporteM + alimentacao);

    restante = salario - gastoTotal;

    gastoAn = (gastoTotal * 12) * ano;

    System.out.println("Atualmente você tem tido o gasto total de: R$ " + gastoTotal);
    System.out.println("E te irá te sobrar: R$" + restante);
    System.out.println("Você terminará os estudos gastando: R$" + gastoAn);
    }
}

Conversão Monetária:

import java.util.Scanner;

public class MyClass {
  public static void main(String args[]) {
    
    double c, conversao;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Qual a temperatura atual?");
    c = teclado.nextDouble();
    
    conversao = (c * 1.8) + 32;

    System.out.println("Atualmente a temperaatura em Fahrenheit: " + conversao);
  }
}

Volume lata de oleo:

import java.util.Scanner;

public class MyClass {
  public static void main(String args[]) {

    double raio, altura, PI, calculo;
    Scanner teclado = new Scanner(System.in);
    
    System.out.print("Informe Raio:");
    raio = teclado.nextDouble();
    
    System.out.print("Informe Altura:");
    altura = teclado.nextDouble();
    
    PI = 3.14149;
    
    calculo = PI * (raio * raio) * altura;

    System.out.println("O Volume de sua lata de Óleo é:" + calculo);
  }
}

Dias vivos:

import java.util.Scanner;

public class MyClass {
  public static void main(String args[]) {

    double AnoNasc, AnoAtual, dias;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Qual seu ano de nascimento?");
    AnoNasc = teclado.nextDouble();
    
    System.out.println("Qual ano atual?");
    AnoAtual = teclado.nextDouble();
    
    dias = (AnoAtual - AnoNasc) * 0.365;
    
    System.out.println("Você esta vivo a aproximadamente " + dias + "dias");
  }
}

Media de notas:

import java.util.Scanner;

public class MyClass {
  public static void main(String args[]) {
    
    //variaveis
    double N1, N2, NotaInt, media;
    Scanner teclado = new Scanner(System.in);
 
    System.out.println("Insira Nota 1:");
    N1 = teclado.nextDouble();
    
    System.out.println("Insira Nota 2:");
    N2 = teclado.nextDouble();
    
    System.out.println("Insira Nota Integrativa:");
    NotaInt = teclado.nextDouble();
    
    media = (N1 + N2 + NotaInt) / 3;
    
    System.out.println("Sua média é igual a:" + media);
  }
}

Juros:

/*PARCELA EM ATRASO – Crie uma aplicação que é responsável por apresentar o valor total de uma
prestação que foi paga em atraso, a formula para realizar o cálculo da prestação é: PRESTAÇÃO =
VALOR = (VALOR * (TAXA / 100) * TEMPO*/

import java.util.Scanner;

public class MyClass {
  public static void main(String args[]) {
    
    double valor, taxa, tempo, calculo;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Insira valor:");
    valor = teclado.nextDouble();

    System.out.println("Insira taxa:");
    taxa = teclado.nextDouble();
    
    System.out.println("Insira tempo:");
    tempo  = teclado.nextDouble();
    
    calculo = (valor * (taxa / 100) * tempo);
    
    
    System.out.println("Atualmente a parcela paga em atraso foi de: " + calculo);
  }
}

Conversão Monetária:

import java.util.Scanner;

public class MyClass {
  public static void main(String args[]) {

    double Real, ConvertD, ConvertE;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Quanto você gostária converter?");
    Real = teclado.nextDouble();
    
    ConvertD = Real / 5.44;
    
    ConvertE = Real / 6.35;

    System.out.println("Atualmente você teria em dólares U$ " + ConvertD);
    System.out.println("Atualmente você teria em euros: " + ConvertE);
  }
}

Informações Saláriais:

import java.util.Scanner;

public class MyClass {
  public static void main(String args[]) {
      
    double aulasD, valorH, salarioM, iR, iNSS, liquido;
    Scanner teclado = new Scanner(System.in);
    
    System.out.println("Quantidades de aula na semana:");
    aulasD = teclado.nextDouble();
    
    valorH = (aulasD * 25);
    
    salarioM = (valorH * 4) + (valorH * 0.10);
    
    iR = (salarioM * 0.05);
    
    iNSS = (salarioM * 0.07);
    
    liquido = (salarioM - iR) - iNSS;

    System.out.println(":::: Folha de Holerite ::::");
    System.out.println("::::");
    System.out.println(":::: Salario Bruto: " + salarioM);
    System.out.println("::::");
    System.out.println(":::: Descontos IR: " + iR);
    System.out.println(":::: Descontos INSS: " + iNSS);
    System.out.println(":::: Salario Liquido: " + liquido);

  }
}






