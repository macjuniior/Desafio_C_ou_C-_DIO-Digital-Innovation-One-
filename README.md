# 🏦 Desafio de Projeto DIO: Programação Orientada a Aspectos (POA)

Este repositório contém a implementação do desafio de projeto proposto pela **Digital Innovation One (DIO)**: *"Desenvolvendo um Projeto com o Paradigma de Programação Orientado à Aspectos"*.

---

## 📋 Sobre o Desafio

O objetivo deste projeto é aplicar os conceitos da **Programação Orientada a Aspectos (POA)** em conjunto com um paradigma primário — neste caso, a **Programação Orientada a Objetos (POO)** utilizando **Java** e a extensão **AspectJ**.

### 🎯 O Problema Proposto
Em um sistema bancário, um cliente pode realizar saques em diferentes tipos de contas (*Corrente, Salário, Poupança, Investimento*). 

* **Requisito de Negócio:** Antes de liberar o valor do saque, o sistema deve verificar se há saldo disponível. Caso o saldo seja insuficiente perante o valor requisitado, um **log de erro** deve ser gerado informando a insuficiência de saldo.
* **Por que usar Aspectos (POA)?** A verificação de saldo e a geração de log de erro são **preocupações transversais** (*cross-cutting concerns*), pois se repetem em diferentes classes/tipos de conta com o mesmo objetivo. Ao invés de duplicar essa lógica de validação dentro de cada método `sacar()` de cada conta, isolamos essa regra em um **Aspecto**.

---

## 🏗️ Arquitetura e Modelagem (UML)

A estrutura base orientada a objetos segue a hierarquia de contas bancárias ilustrada no diagrama do desafio:

```text
+-----------------------------------+
|               Conta               |
+-----------------------------------+
| - tipoConta: String               |
| - tipoCliente: String             |
| - dataAbertura: LocalDate         |
| - saldo: double                   |
+-----------------------------------+
| + sacar(valor: double): void      |
| + depositar(valor: double): void  |
| + calculaValorTarifaManutencao()  |
+-----------------------------------+
                 ▲
                 | (Herança)
        +--------+--------+
        |                 |
+---------------+ +-------------------+
| ContaPoupanca | | ContaInvestimento |
+---------------+ +-------------------+
| + calcula...()| | + calcula...()    |
+---------------+ +-------------------+
```

---

## 💻 Implementação do Projeto

### 1. Paradigma Orientado a Objetos (Classes Base)

A classe `Conta` concentra os atributos e comportamentos padrão, deixando a regra de saque limpa, focada apenas na operação matemática de subtração do saldo.

#### `Conta.java`
```java
package br.com.dio.banco.model;

import java.time.LocalDate;

public abstract class Conta {
    private String tipoConta;
    private String tipoCliente;
    private LocalDate dataAbertura;
    protected double saldo;

    public Conta(String tipoConta, String tipoCliente, double saldoInicial) {
        this.tipoConta = tipoConta;
        this.tipoCliente = tipoCliente;
        this.dataAbertura = LocalDate.now();
        this.saldo = saldoInicial;
    }

    public void sacar(double valor) {
        this.saldo -= valor;
        System.out.println("Saque de R$ " + valor + " realizado com sucesso na " + tipoConta + ". Saldo atual: R$ " + this.saldo);
    }

    public void depositar(double valor) {
        this.saldo += valor;
        System.out.println("Depósito de R$ " + valor + " realizado na " + tipoConta + ". Saldo atual: R$ " + this.saldo);
    }

    public abstract double calculaValorTarifaManutencao();

    public double getSaldo() {
        return saldo;
    }

    public String getTipoConta() {
        return tipoConta;
    }
}
```

#### `ContaPoupanca.java`
```java
package br.com.dio.banco.model;

public class ContaPoupanca extends Conta {

    public ContaPoupanca(String tipoCliente, double saldoInicial) {
        super("Conta Poupança", tipoCliente, saldoInicial);
    }

    @Override
    public double calculaValorTarifaManutencao() {
        return 0.0; // Isenta de tarifa
    }
}
```

#### `ContaInvestimento.java`
```java
package br.com.dio.banco.model;

public class ContaInvestimento extends Conta {

    public ContaInvestimento(String tipoCliente, double saldoInicial) {
        super("Conta Investimento", tipoCliente, saldoInicial);
    }

    @Override
    public double calculaValorTarifaManutencao() {
        return 15.90; // Tarifa padrão de manutenção
    }
}
```

---

### 2. Paradigma Orientado a Aspectos (AspectJ)

Aqui está o coração do desafio. O aspecto intercepta **qualquer chamada** ao método `sacar(double)` em qualquer subclasse de `Conta` **antes** (`@Before` / `around`) que a execução ocorra.

#### `VerificacaoSaldoAspect.aj` (Sintaxe AspectJ)
```java
package br.com.dio.banco.aspect;

import br.com.dio.banco.model.Conta;

public aspect VerificacaoSaldoAspect {

    // Pointcut: Intercepta a execução do método sacar(double) em qualquer objeto do tipo Conta
    pointcut operacaoSaque(Conta conta, double valor): 
        execution(* Conta+.sacar(double)) && target(conta) && args(valor);

    // Advice (Around): Executa ao redor da chamada original, decidindo se prossegue ou bloqueia
    void around(Conta conta, double valor): operacaoSaque(conta, valor) {
        System.out.println("[LOG ASPECTO] Verificando saldo disponível na " + conta.getTipoConta() + "...");
        
        if (conta.getSaldo() < valor) {
            System.err.println("[ERRO DE SALDO] Saldo insuficiente na " + conta.getTipoConta() + 
                               "! Tentativa de saque: R$ " + valor + 
                               " | Saldo disponível: R$ " + conta.getSaldo());
        } else {
            // Libera a execução original do método sacar()
            proceed(conta, valor);
        }
    }
}
```

---

### 3. Classe Principal para Testes (`Main.java`)

```java
package br.com.dio.banco;

import br.com.dio.banco.model.Conta;
import br.com.dio.banco.model.ContaInvestimento;
import br.com.dio.banco.model.ContaPoupanca;

public class Main {
    public static void main(String[] args) {
        Conta poupanca = new ContaPoupanca("Pessoa Física", 500.00);
        Conta investimento = new ContaInvestimento("Pessoa Jurídica", 1000.00);

        System.out.println("--- Teste 1: Saque com saldo suficiente ---");
        poupanca.sacar(200.00);

        System.out.println("\n--- Teste 2: Saque com saldo insuficiente (Dispara o Log do Aspecto) ---");
        poupanca.sacar(400.00);

        System.out.println("\n--- Teste 3: Saque em outra conta com saldo insuficiente ---");
        investimento.sacar(1500.00);
    }
}
```

---

## 🖥️ Exemplo de Saída no Console

Ao executar o programa com o compilador AspectJ (`ajc`) habilitado, a saída será:

```text
--- Teste 1: Saque com saldo suficiente ---
[LOG ASPECTO] Verificando saldo disponível na Conta Poupança...
Saque de R$ 200.0 realizado com sucesso na Conta Poupança. Saldo atual: R$ 300.0

--- Teste 2: Saque com saldo insuficiente (Dispara o Log do Aspecto) ---
[LOG ASPECTO] Verificando saldo disponível na Conta Poupança...
[ERRO DE SALDO] Saldo insuficiente na Conta Poupança! Tentativa de saque: R$ 400.0 | Saldo disponível: R$ 300.0

--- Teste 3: Saque em outra conta com saldo insuficiente ---
[LOG ASPECTO] Verificando saldo disponível na Conta Investimento...
[ERRO DE SALDO] Saldo insuficiente na Conta Investimento! Tentativa de saque: R$ 1500.0 | Saldo disponível: R$ 1000.0
```

---

## 🛠️ Tecnologias Utilizadas

* **Java (JDK 17+)**
* **AspectJ** (Extensão para Programação Orientada a Aspectos em Java)
* **Paradigmas:** Orientação a Objetos (POO) + Orientação a Aspectos (POA)

---

## 👨‍💻 Autor
Marcio Valadares
Desenvolvido como parte do bootcamp da **DIO (Digital Innovation One)**.
