DAY 2
1.Question :

The Robot Communication System
Concept: Recursive Number System Conversion
Problem Statement:
An engineering student named Aakash develops a robot that communicates using only two symbols, 0 and 1 (binary language). However, the robot's control application accepts instructions in the decimal number system.
To establish communication between the application and the robot, Aakash needs to develop a translation module that converts decimal numbers into their equivalent binary representation using recursion.
Write a Java program to implement the translation module using recursion.
Input Format:
- A single non-negative integer N representing the decimal number.
Output Format:
- Print the equivalent binary representation of N.
 Sample input 1 :

10

Sample output 1 

1010 

Sample input 2 :

25

Sample output 2 :  

11001

Sample input 3 :

32

Sample output 3:  

100000

Constraints:
0 ≤ N ≤ 10⁹
Define a recursive function convertToBinary(int n).
Loops, arrays and built-in number conversion methods are not allowed.
Code: 
import java.util.*;
public class Main {
  public static void main (String[] args) {
  Scanner sc = new Scanner(System.in);
  int a =  sc.nextInt();
  if(a==0){
    System.out.print(0);
  }else{
  binary(a);
}}
public static void binary (int n) {
   if(n==0){
    return;
   }
   binary(n/2);
   System.out.print(n%2+"");
}
}
Output: 

1)
      2)               3)   


2. Question:

The Mountain Climbing Challenge
Concept: Multiple Recursive Calls and Memoization
Problem Statement:
An adventure club organizes a mountain climbing competition where participants must reach the top of a staircase containing N steps.
Participants are allowed to climb either one step or two steps at a time.
Different climbing sequences are considered separate ways if the order of movements differs.
For example:
●	1 step + 2 steps
●	2 steps + 1 step
Both are considered different climbing sequences.
The event coordinator, Sneha, wants to calculate the total number of possible ways to reach the top of the staircase.
Write a Java program to calculate the total number of possible climbing sequences using recursion and memoization.
Input Format:
- A single integer N representing the number of steps.
Output Format:
- Print the total number of possible climbing sequences.
Sample Input 1:
3
Sample output 1:
3
Sample Input 2:
5
Sample output 2:
8
Sample Input 3:
7
Sample output 3:
21
Constraints:
1 ≤ N ≤ 45
Define a recursive function countWays(int n).
Use memoization to avoid repeated calculations.
Expected time complexity: O(N).
CODE:
import java.util.*;
class Main {
    static int[] dp = new int[46];
    static int countWays(int n) {
        if (n == 1)
            return 1;
        if (n == 2)
            return 2;
        if (dp[n] != 0)
            return dp[n];
        dp[n] = countWays(n - 1) + countWays(n - 2);
        return dp[n];
    }
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        System.out.println(countWays(n));  
  } }
OUTPUT:
