# Java-Program-6
Practice program
import java.util.Scanner;

public class FactorialRecursion {
static long factorial(int n) {
if (n < 0) {
throw new IllegalArgumentException("Number must not be negative.");
}
if (n == 0 || n == 1) return 1;
return n * factorial(n - 1);
}

public static void main(String[] args) {  
    Scanner sc = new Scanner(System.in);  
    System.out.print("Enter a non-negative integer: ");  
    int number = sc.nextInt();  

    try {  
        System.out.println("Factorial = " + factorial(number));  
    } catch (IllegalArgumentException e) {  
        System.out.println(e.getMessage());  
    }  
    sc.close();  
}

}
Output :

Enter a non-negative integer: 5
Factorial = 120
