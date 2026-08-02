import java.util.*;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.println("Enter first number");
        int n1 = sc.nextInt();

        System.out.println("Enter operator (+, -, *, /)");
        char op = sc.next().charAt(0);

        System.out.println("Enter second number");
        int n2 = sc.nextInt();

        if (op == '+') {
            System.out.println(n1 + n2);
        } 
        else if (op == '-') {
            System.out.println(n1 - n2);
        } 
        else if (op == '*') {
            System.out.println(n1 * n2);
        } 
        else if (op == '/') {
            if (n2 != 0) {
                System.out.println(n1 / n2);
            } else {
                System.out.println("Cannot divide by zero");
            }
        } 
        else {
            System.out.println("INVALID INPUT");
        }

        sc.close();
    }
}
