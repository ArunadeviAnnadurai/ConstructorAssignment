# ConstructorAssignment
[Student.java](https://github.com/user-attachments/files/35508861/Student.java)
package com.java.basics;
import java.util.Scanner;

public class Student {
	 int studentId;
	    String studentName;
	    String course;

	    Student() {
	        Scanner sc = new Scanner(System.in);

	        System.out.print("Enter Student ID: ");
	        studentId = sc.nextInt();

	        sc.nextLine();

	        System.out.print("Enter Student Name: ");
	        studentName = sc.nextLine();

	        System.out.print("Enter Course: ");
	        course = sc.nextLine();
	    }

	    void displayDetails() {
	        System.out.println("Student ID: " + studentId);
	        System.out.println("Student Name: " + studentName);
	        System.out.println("Course: " + course);
	    }

	    public static void main(String[] args) {

	        Student obj = new Student();

	        obj.displayDetails();
	    }
}

[Uploading BankAccount.java…]()

package com.java.basics;

public class BankAccount {
		int accountNumber;
	    String holderName;
	    double balance;

	    BankAccount() {
	        accountNumber = 1001;
	        holderName = "Priya";
	        balance = 5000.0;
	    }

	    void displayAccount() {
	        System.out.println("Account Number: " + accountNumber);
	        System.out.println("Holder Name: " + holderName);
	        System.out.println("Balance: " + balance);
	    }

	    public static void main(String[] args) {

	        BankAccount obj1 = new BankAccount();
	       
	        obj1.displayAccount();
	    }
}

[Employee.java](https://github.com/user-attachments/files/35509112/Employee.java)
package com.java.basics;

public class Employee {
	int employeeId;
    String employeeName;
    double salary;

    Employee(int id, String name, double sal) {
        employeeId = id;
        employeeName = name;
        salary = sal;
    }

    double calculateAnnualSalary() {
        return salary * 12;
    }

    void displayDetails() {
        System.out.println("Employee ID: " + employeeId);
        System.out.println("Employee Name: " + employeeName);
        System.out.println("Annual Salary: " + calculateAnnualSalary());
    }

    public static void main(String[] args) {

        Employee obj1 = new Employee(101, "Arun", 25000);
        Employee obj2 = new Employee(102, "Divya", 35000);
        Employee obj3 = new Employee(103, "Kumar", 40000);

        obj1.displayDetails();
        obj2.displayDetails();
        obj3.displayDetails();
    }
}

[Product.java](https://github.com/user-attachments/files/35509459/Product.java)
package com.java.basics;

public class Product {
	int productId;
    String productName;
    double price;

    Product() {
        productId = 0;
        productName = "Unknown";
        price = 0;
    }

    Product(int id, String name) {
        productId = id;
        productName = name;
    }

    Product(int id, String name, double p) {
        productId = id;
        productName = name;
        price = p;
    }

    void displayDetails() {
        System.out.println("Product ID: " + productId);
        System.out.println("Product Name: " + productName);
        System.out.println("Price: " + price);
    }

    public static void main(String[] args) {

        Product obj1 = new Product();

        Product obj2 = new Product(101, "Laptop");

        Product obj3 = new Product(102, "Mobile", 25000);

        obj1.displayDetails();
        obj2.displayDetails();
        obj3.displayDetails();
    }
}

[StudentRecord.java](https://github.com/user-attachments/files/35509586/StudentRecord.java)

package com.java.basics;

public class StudentRecord {
	 int rollNumber;
	    String studentName;
	    int marks;

	    StudentRecord(int roll, String name, int mark) {
	        rollNumber = roll;
	        studentName = name;
	        marks = mark;
	    }

	    StudentRecord(StudentRecord obj) {
	        rollNumber = obj.rollNumber;
	        studentName = obj.studentName;
	        marks = obj.marks;
	    }

	    void displayDetails() {
	        System.out.println("Roll Number: " + rollNumber);
	        System.out.println("Student Name: " + studentName);
	        System.out.println("Marks: " + marks);
	    }

	    public static void main(String[] args) {

	        StudentRecord obj1 = new StudentRecord(101, "Aruna", 90);

	        StudentRecord obj2 = new StudentRecord(obj1);

	        obj2.marks = 95;

	        System.out.println("Original Student:");
	        obj1.displayDetails();

	        System.out.println("Copied Student:");
	        obj2.displayDetails();
	    }
}





