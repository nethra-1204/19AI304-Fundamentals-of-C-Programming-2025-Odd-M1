# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M1
# IAPR-1- Module 1 - FoC
## 1. Implementation of basic C programs using Literals,Consonants, Variables, Data types.
## 2. Implementation of different categories of operators.
# Ex.No:1
  Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.  
# Date : 13/10/2026
# Aim:
To build a C program that prints integer, float,character, and string literals on the console using the printf() function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside the main() function, use printf() to display each literal along with its size in bytes using sizeof() :
  
   3.1 Integer literal (e.g., 10) using `%d`
   
   3.2 Float literal (e.g., 3.14) using `%f`
   
   3.3 Character literal (e.g., 'A') using `%c`
   
   3.4 String literal (e.g., "Hello C") using `%s`
   
### Step 4: 
   Stop
# Program:

#include <stdio.h>

int main()
{
    // Integer literal
    int age = 18;

    // Float literal
    float height = 5.8f;

    // Character literal
    char grade = 'A';

    // String literal
    char name[] = "John";

    // Display the values
    printf("Integer Literal: %d\n", age);
    printf("Float Literal: %.2f\n", height);
    printf("Character Literal: %c\n", grade);
    printf("String Literal: %s\n", name);

    return 0;
}

# Output:
<img width="1920" height="1080" alt="Screenshot (225)" src="https://github.com/user-attachments/assets/659c8d64-d269-4893-bf33-0bc77525a508" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:2
build a C program to display the value of  macro constant and a constant variable.
# Date : 
# Aim:
  To build a C program that demonstrates the use of macro constants and constant variables.
# Algorithm:
### Step 1:
  Start  
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Define a macro constant `PI` with value `3.14159` using `#define`.
### Step 4: 
   Inside `main()`:
   
   4.1 Declare a constant integer variable `DAYS`
   
   4.2 Initialize it with the value `7`
   
### Step 5:  
  Use `printf()` to display the values of `PI` and `DAYS`.     
### Step 6:  
  Stop
# Program:

#include <stdio.h>

// Macro constant
#define PI 3.14

int main()
{
    // Constant variable
    const int MAX = 100;

    // Display the values
    printf("Macro Constant PI = %.2f\n", PI);
    printf("Constant Variable MAX = %d\n", MAX);

    return 0;
}

# Output:
<img width="1372" height="553" alt="Screenshot 2026-12-12 232611" src="https://github.com/user-attachments/assets/02be1091-4169-416b-8c66-a1e00b94a97c" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:3
  Build a C program to demonstrate the use of different data types such as int, float, double, and char, and display their values using printf().
# Date : 
# Aim:
  To build a C program that declares variables of various data types—integer, float, double, and character—initializes them, and prints their values on the screen.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside main(), declare and initialize variables of types int, float, double, and char.
### Step 4: 
   Display their values using printf().
### Step 5:    
   Stop
# Program:

#include <stdio.h>

int main()
{
    // Declare variables of different data types
    int age = 18;
    float price = 25.50f;
    double salary = 45678.9876;
    char grade = 'A';

    // Display the values
    printf("Integer value: %d\n", age);
    printf("Float value: %.2f\n", price);
    printf("Double value: %.4lf\n", salary);
    printf("Character value: %c\n", grade);

    return 0;
}

# Output:
<img width="1287" height="645" alt="Screenshot 2026-12-12 232759" src="https://github.com/user-attachments/assets/26875a06-d5b8-4d2f-bbd1-99c43cd9d159" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.
# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:4
  Build a C program to perform arithmetic and bitwise operations on two integers entered by the user. The program should display: Arithmetic operations: addition, subtraction, multiplication, division, and remainder. Bitwise operations: AND, OR, XOR, left shift, right shift, and NOT.
# Date : 
# Aim:
  To build a C program that takes two integers as input and demonstrates the arithmetic and bitwise operations, displaying the results of each operation.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two integer variables a and b.
### Step 4: 
   Prompt the user to enter two integers and read the input using scanf().
### Step 5:    
   Perform arithmetic operations on a and b:
   #### Sum (a + b)
   #### Difference (a - b)
   #### Product (a * b)
   #### Quotient (a / b)
   #### Remainder (a % b)
### Step 6: 
  Perform bitwise operations on a and b:
  #### AND (a &amp; b)
  #### OR (a | b)
  #### XOR (a ^ b)
  #### Left shift (a << b)
  #### Right shift (a >> b)
  #### Bitwise NOT of a (~a) and b (~b)
### Step 7:   
  Display the results of all operations using printf().
### Step 8:   
  Stop
# Program:

#include <stdio.h>

int main()
{
    int a, b;

    // Get input from the user
    printf("Enter two integers: ");
    scanf("%d %d", &a, &b);

    // Arithmetic Operations
    printf("\n--- Arithmetic Operations ---\n");
    printf("Addition = %d\n", a + b);
    printf("Subtraction = %d\n", a - b);
    printf("Multiplication = %d\n", a * b);

    if (b != 0)
    {
        printf("Division = %d\n", a / b);
        printf("Modulus = %d\n", a % b);
    }
    else
    {
        printf("Division and Modulus are not possible by zero.\n");
    }

    // Bitwise Operations
    printf("\n--- Bitwise Operations ---\n");
    printf("Bitwise AND = %d\n", a & b);
    printf("Bitwise OR = %d\n", a | b);
    printf("Bitwise XOR = %d\n", a ^ b);
    printf("Bitwise NOT of a = %d\n", ~a);
    printf("Left Shift of a = %d\n", a << 1);
    printf("Right Shift of a = %d\n", a >> 1);

    return 0;
}

# Output:
<img width="1412" height="610" alt="Screenshot 2026-12-12 233015" src="https://github.com/user-attachments/assets/87df8658-7f83-4b62-ba66-9c3f8f592cf5" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:5
  Develop a C program to check whether a given character is a vowel, consonant, digit, or special symbol using the ternary operator.
# Date : 
# Aim:
  To develop and implement a C program that classifies a character as a vowel, consonant, digit, or special symbol using the ternary operator.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Input a character ch from the user.
### Step 4: 
   Check if ch is a digit ('0' to '9').
   
   If true → Print "Digit" → Go to Step 8.
   
   If false → Go to Step 5.
   
### Step 5:    
   Check if ch is an alphabet letter ('A' - 'Z' or 'a' – 'z').
   
   If true → Go to Step 6.
   
   If false → Go to Step 7.
   
### Step 6: 
   Check if ch is a vowel (a, e, i, o, u or A, E, I, O, U).
   
   If true → Print "Vowel" → Go to Step 8.
   
   If false → Print "Consonant" → Go to Step 8.
   
### Step 7:   
   Print "Special Symbol".
### Step 8:   
  Stop
# Program:

#include <stdio.h>

int main()
{
    char ch;

    printf("Enter a character: ");
    scanf(" %c", &ch);

    (ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z') ?
        ((ch == 'a' || ch == 'e' || ch == 'i' ||
          ch == 'o' || ch == 'u' || ch == 'A' ||
          ch == 'E' || ch == 'I' || ch == 'O' ||
          ch == 'U') ?
          printf("%c is a Vowel\n", ch) :
          printf("%c is a Consonant\n", ch)) :
    (ch >= '0' && ch <= '9') ?
        printf("%c is a Digit\n", ch) :
        printf("%c is a Special Symbol\n", ch);

    return 0;
}

# Output:
<img width="1346" height="620" alt="Screenshot 2026-12-12 233138" src="https://github.com/user-attachments/assets/e6a5a9e6-9711-4009-885e-6bda79f014e0" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


