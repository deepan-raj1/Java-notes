// Class and Object Example - Student class
```java
class Student {
    int id;
    String name;

    void display() {
        System.out.println(id + " " + name);
    }
}
public class Main {
    public static void main(String[] args) {
        Student s1 = new Student();
        Student s2 = new Student();

        s1.id = 101;
        s1.name = "Arun";
        
        s2.id = 102;
        s2.name = "Priya";

        s1.display();
        s2.display();
    }
}

//---------------------------------------------------
// Encapsulation Example - Bank Account Balance
class BankAccount {
    private double balance;

    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }

    public double getBalance() {
        return balance;
    }
}
public class Main {
    public static void main(String[] args) {
        BankAccount account = new BankAccount();

        account.deposit(5000);

        System.out.println(account.getBalance());
    }
}

//---------------------------------------------------
// Inheritance Example - class Animal to dog
class Animal {

    void eat() {
        System.out.println("Animal is eating");
    }

    void sleep() {
        System.out.println("Animal is sleeping");
    }
}

class Dog extends Animal {

    void bark() {
        System.out.println("Dog is barking");
    }
}

public class Main {

    public static void main(String[] args) {

        Dog d = new Dog();
        d.eat();
        d.sleep();
        d.bark();
    }
}


//------------------------------------------------------------

// Polymorphism
//A. Method Overloading - Calculator add 
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }

    double add(double a, double b) {
        return a + b;
    }
}

public class Main {

    public static void main(String[] args) {

        Calculator calc = new Calculator();

        System.out.println(calc.add(10, 20));

        System.out.println(calc.add(10, 20, 30));

        System.out.println(calc.add(10.5, 20.5));
    }
}

// B. Method Overriding - Animal sound to dog sound, cat sound

class Animal {

    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {

    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

class Cat extends Animal {

    @Override
    void sound() {
        System.out.println("Cat meows");
    }
}

public class Main {

    public static void main(String[] args) {

        Animal a;

        a = new Dog();
        a.sound();

        a = new Cat();
        a.sound();
    }
}

//------------------------------------------------------------

// Abstraction - Vehicle to Car, start & stop
abstract class Vehicle {

    abstract void start();

    void stop() {
        System.out.println("Vehicle stopped");
    }
}

class Car extends Vehicle {

    @Override
    void start() {
        System.out.println("Car started");
    }
}

public class Main {
    public static void main(String[] args) {

        Vehicle v = new Car();

        v.start();
        v.stop();
    }
}


//--------------------------------------------------------------
// Java Standard Input using Scanner
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

        System.out.print("Enter name: ");
        String name = input.nextLine();

        System.out.print("Enter age: ");
        int age = input.nextInt();

        System.out.print("Enter salary: ");
        double salary = input.nextDouble();

        System.out.println("\n--- Employee Details ---");
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("Salary: " + salary);

        input.close();
    }
}

//----------------------------------------------------------------

// Mini project: Employee Management System

abstract class Employee {

    // Encapsulation: private fields
    private int employeeId;
    private String employeeName;
    private double salary;

    // Constructor
    Employee(int employeeId, String employeeName, double salary) {
        this.employeeId = employeeId;
        this.employeeName = employeeName;
        this.salary = salary;
    }

    // Public Getter methods
    public int getEmployeeId() {
        return employeeId;
    }

    public String getEmployeeName() {
        return employeeName;
    }

    public double getSalary() {
        return salary;
    }

    // Abstract method
    abstract void work();

    // Common concrete method
    void displayDetails() {
        System.out.println("Employee ID: " + employeeId);
        System.out.println("Employee Name: " + employeeName);
        System.out.println("Salary: " + salary);
    }
}

// Inheritance
class Developer extends Employee {

    Developer(int id, String name, double salary) {
        super(id, name, salary);
    }

    // Polymorphism: Method overriding
    @Override
    void work() {
        System.out.println("Developer writes software code");
    }
}

class Trainer extends Employee {

    Trainer(int id, String name, double salary) {
        super(id, name, salary);
    }

    @Override
    void work() {
        System.out.println("Trainer teaches programming");
    }
}

public class Main {

    public static void main(String[] args) {

        Employee e1 =
            new Developer(101, "Arun", 50000);

        Employee e2 =
            new Trainer(102, "Priya", 45000);

        System.out.println("Developer Details");
        e1.displayDetails();
        e1.work();

        System.out.println();

        System.out.println("Trainer Details");
        e2.displayDetails();
        e2.work();
    }
}

```