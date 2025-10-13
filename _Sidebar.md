# POO_Aula10b_ListaExercicios_Poo_Parte1
//
Q1
ALUNOS – Crie uma classe chamada Aluno, adicione a esta classe os seguintes atributos: RA, NOME,
IDADE, CPF, SEXO, EMAIL, TELEFONE. Para cada atributo crie uma propriedade pública.
Para testar, crie um menu interativo com as opções:
Adicionar – Deverá instanciar um objeto do tipo Aluno e carregar com informações fornecidas pelo
usuário.
Exibir – Deverá exibir o objeto Aluno instanciado e as informações carregas pelo usuário://

Pasta Aluno:

public class Aluno {
    
    //ATRIBUTOS
private int ra;
private String nome;
private int idade;
private double cpf;
private String sexo;
private String email;
private int telefone;

    //PROPRIEDADES

    public void setRa(int ra) {
        this.ra = ra;
    }
    public int getRa() {
        return ra;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }
    public String getNome() {
        return nome;
    }
    public void setIdade(int idade) {
        this.idade = idade;
    }
    public int getIdade() {
        return idade;
    }
    public void setCpf(int cpf) {
        this.cpf = cpf;
    }
    public double getCpf() {
        return cpf;
    }
    public void setSexo(String sexo) {
        this.sexo = sexo;
    }
    public String getSexo() {
        return sexo;
    }
    public void setEmail(String email) {
        this.email = email;
    }
    public String getEmail() {
        return email;
    }
    public void setTelefone(int telefone) {
        this.telefone = telefone;
    }
    public int getTelefone() {
        return telefone;
    }
}

Pasta Nova Aula:

public class NovaAula{

    public static void main(String[] args) {
    Menu menu = new Menu();
    menu.exibirMenu();}
}

Pasta Menu:

import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;
public class Menu {
    
    public void exibirMenu() {
        Scanner scanner = new Scanner(System.in);
        List<Aluno> alunos = new ArrayList<>();
        int opcao = 0;

        do{
            
        System.out.println("Menu de Opções:");
        System.out.println("1. Cadastrar Aluno");
        System.out.println("2. Listar Alunos");
        System.out.println("3. Sair");
        opcao = scanner.nextInt();

        switch(opcao) {
            case 1:
                Aluno aluno = new Aluno();
                System.out.print("Digite o RA: ");
                aluno.setRa(scanner.nextInt());
                scanner.nextLine(); // Limpar o buffer
                System.out.print("Digite o Nome: ");
                aluno.setNome(scanner.nextLine());
                System.out.print("Digite a Idade: ");
                aluno.setIdade(scanner.nextInt());
                System.out.print("Digite o CPF: ");
                aluno.setCpf(scanner.nextInt());
                scanner.nextLine(); // Limpar o buffer
                System.out.print("Digite o Sexo: ");
                aluno.setSexo(scanner.nextLine());
                System.out.print("Digite o Email: ");
                aluno.setEmail(scanner.nextLine());
                System.out.print("Digite o Telefone: ");
                aluno.setTelefone(scanner.nextInt());
                
                alunos.add(aluno);
                System.out.println("Aluno cadastrado com sucesso!");
                break;
            case 2:
                System.out.println("Lista de Alunos:");
                for (Aluno a : alunos) {
                    System.out.println("RA: " + a.getRa() + ", Nome: " + a.getNome() + ", Idade: " + a.getIdade() +
                                       ", CPF: " + a.getCpf() + ", Sexo: " + a.getSexo() +
                                       ", Email: " + a.getEmail() + ", Telefone: " + a.getTelefone());
                }
                break;
            case 3:
                System.out.println("Saindo do programa...");
                break;
            default:
                System.out.println("Opção inválida! Tente novamente.");
        }
    } while (opcao != 3);
}
}
