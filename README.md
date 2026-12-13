# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
## 5. Implementation of one-dimensional array and multidimensional array.
## 6. Implementation of string manipulation.
# Ex.No:11
  Formulate a C program to convert a given decimal number into its binary equivalent and display it.
# Date : 05-10-2026
# Aim:
To formulate a C program to convert a decimal number into its binary equivalent and display it.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare variables: num (input number), rem (remainder), binary[] (array to store binary digits), and loop counters i and k.
### Step 4: 
  Read the decimal number from the user.
### Step 5: 
  Initialize i = 0.
### Step 6: 
  Repeat while num > 0:
  Divide num by 2 and store the remainder in binary[i].
  Increment i.
  Update num = num / 2.
### Step 7: 
  Display the binary digits in reverse order (from i-1 down to 0).
### Step 8: 
   Stop
# Program:
#include <stdio.h>

int main()
{
    int num, rem, i = 0, k;
    int binary[32];

    printf("Enter a decimal number: ");
    scanf("%d", &num);

    int original = num;

    if (num == 0)
    {
        binary[i++] = 0;
    }

    while (num > 0)
    {
        rem = num % 2;
        binary[i] = rem;
        i++;
        num = num / 2;
    }

    printf("Binary equivalent of %d is: ", original);
    for (k = i - 1; k >= 0; k--)
    {
        printf("%d", binary[k]);
    }
    printf("\n");

    return 0;
}

# Output:
<img width="1507" height="847" alt="Screenshot 2026-12-13 132350" src="https://github.com/user-attachments/assets/1616e223-dce0-439f-8a11-75abd967bb07" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:12
  Develop a C program to read a matrix and find its saddle point. A saddle point is an element that is the minimum in its row and also the maximum in its column. If such an element exists, display its position and value.
# Date : 05-10-2026
# Aim:
  To develop a C program that inputs a matrix, checks each row for its minimum element, verifies whether that element is also the maximum in its corresponding column, and displays the saddle point and its position if it exists.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
 Declare variables i, j, k, m, min, max and a position array pos[2][2].
### Step 4: 
 Read the order of the square matrix m.
### Step 5: 
 Declare an m × m matrix and read its elements.
### Step 6: 
 Display the matrix.
### Step 7: 
   For each row `i` from `0` to `m−1`:
- **Step 7.1:** Set `min` as the first element of the row.  
- **Step 7.2:** Scan the row to find its minimum element and store its position in `pos[0]`.  
- **Step 7.3:** Let `j` be the column of this minimum element.  
- **Step 7.4:** Set `max` as the first element of column `j`.  
- **Step 7.5:** Scan column `j` to find its maximum element and store its position in `pos[1]`.  
### Step 8: 
  Check if the row minimum equals the column maximum:
- If `min == max` **and their positions match**, then the element is a **saddle point**.
- Print the saddle point value and its position.
### Step 9: 
  Stop
# Program:
#include <stdio.h>

int main()
{
    int i, j, k, m, min, max, found = 0;
    int pos[2][2];   // pos[0] = position of row minimum, pos[1] = position of column maximum

    printf("Enter the order of the square matrix: ");
    scanf("%d", &m);

    int a[m][m];

    printf("Enter %d elements:\n", m * m);
    for (i = 0; i < m; i++)
    {
        for (j = 0; j < m; j++)
        {
            scanf("%d", &a[i][j]);
        }
    }

    printf("\nThe matrix is:\n");
    for (i = 0; i < m; i++)
    {
        for (j = 0; j < m; j++)
        {
            printf("%4d", a[i][j]);
        }
        printf("\n");
    }

    for (i = 0; i < m; i++)
    {
        // Find the minimum element of row i
        min = a[i][0];
        pos[0][0] = i;
        pos[0][1] = 0;
        for (j = 1; j < m; j++)
        {
            if (a[i][j] < min)
            {
                min = a[i][j];
                pos[0][0] = i;
                pos[0][1] = j;
            }
        }

        // Find the maximum element of the column containing that minimum
        j = pos[0][1];
        max = a[0][j];
        pos[1][0] = 0;
        pos[1][1] = j;
        for (k = 1; k < m; k++)
        {
            if (a[k][j] > max)
            {
                max = a[k][j];
                pos[1][0] = k;
                pos[1][1] = j;
            }
        }

        // Check for saddle point
        if (min == max && pos[0][0] == pos[1][0] && pos[0][1] == pos[1][1])
        {
            printf("\nSaddle point found: %d at position (Row %d, Column %d)\n",
                   min, pos[0][0] + 1, pos[0][1] + 1);
            found = 1;
        }
    }

    if (!found)
    {
        printf("\nNo saddle point exists in the matrix.\n");
    }

    return 0;
}
# Output:
<img width="1615" height="2251" alt="Ex12_program_and_output" src="https://github.com/user-attachments/assets/b75bdd7e-6362-4c9a-9771-4104b29dd99e" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:13
  Formulate a C program to reverse a string entered by the user and display the reversed string.
# Date : 05-10-2026
# Aim:
  To formulate a C program that reads a string from the user, reverses it, and prints the reversed string.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two character arrays: `s` to store the input string and `d` to store the reversed string.
### Step 4: 
  Read the string from the user using `scanf("%[^\n]s", s);`
### Step 5: 
  Find the length of the string `s` by traversing it until the null character `'\0'` is encountered.
### Step 6: 
  Initialize a counter `j` for the reversed string.
### Step 7: 
  Copy characters from the end of `s` to the beginning of `d` using a loop until all characters are copied in reverse order.
### Step 8: 
  Terminate the reversed string `d` with the null character `'\0'`.
### Step 9: 
  Print the reversed string.
### Step 10: 
  Stop
# Program:
#include <stdio.h>

int main()
{
    char s[100], d[100];
    int i, j, len = 0;

    printf("Enter a string: ");
    scanf("%[^\n]s", s);

    // Find the length of the string
    while (s[len] != '\0')
    {
        len++;
    }

    // Copy characters from the end of s to the beginning of d
    j = 0;
    for (i = len - 1; i >= 0; i--)
    {
        d[j] = s[i];
        j++;
    }
    d[j] = '\0';

    printf("Reversed string: %s\n", d);

    return 0;
}
# Output:
<img width="1542" height="855" alt="Screenshot 2026-12-13 133854" src="https://github.com/user-attachments/assets/d4ee6293-9fdc-41c7-872b-161e543e1ffc" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:14
  Formulate a C program to count the frequency of each character in a given string and display the count of every character.
# Date : 05-10-2026
# Aim:
  To formulate a C program that accepts a string from the user and calculates the frequency of each character in the string.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare a character array `s[100]` to store the input string, an integer array `visited[256]` initialized to `0`, and variables `i`, `n`, and `count`.
### Step 4: 
  Read the string from the user using `scanf("%[^\n]", s);`
### Step 5: 
  Calculate the length of the string using `strlen(s)` and store it in `n`.
### Step 6: 
 For each character `s[i]` in the string (from `i = 0` to `n - 1`):
 - If `visited[(unsigned char)s[i]] == 0` (character not yet counted):  
  - Initialize `count = 0`.  
  - Loop through the string again and increment `count` for every occurrence of `s[i]`.  
  - Print `s[i]` and its count.  
  - Set `visited[(unsigned char)s[i]] = 1` to mark it as counted.
### Step 7: 
  Repeat Step 6 for all characters.
### Step 8:
  Stop
# Program:
#include <stdio.h>
#include <string.h>
int main()
{
    char s[100];
    int visited[256] = {0};
    int i, j, n, count;
    printf("Enter a string: ");
    scanf("%[^\n]", s);
    n = strlen(s);
    printf("\nCharacter frequencies:\n");
    for (i = 0; i < n; i++)
    {
        if (visited[(unsigned char)s[i]] == 0){
        count = 0;
            for (j = 0; j < n; j++)
            {
                if (s[j] == s[i])
                {
                    count++;
                }
            }
            printf("'%c' = %d\n", s[i], count);
            visited[(unsigned char)s[i]] = 1;
        }
    }
return 0;
}
# Output:
<img width="1465" height="857" alt="Screenshot 2026-12-13 135120" src="https://github.com/user-attachments/assets/9311c68c-28d3-4d23-929d-569a8b01de08" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:15
  Formulate a C program to remove duplicate words from a given string and display the string with only unique words.
# Date : 05-10-2026
# Aim:
  To formulate a C program to remove duplicate words from a given string and display the string with only unique words.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare a character array `str` to store the input string and a 2D array `words` to store individual words.
### Step 4: 
  Read the input string using `scanf("%[^\n]s", str);`
### Step 5: 
 Split the string into words:
 - Traverse the string character by character.  
 - When a space is encountered, terminate the current word with `'\0'` and move to the next row in `words`.  
 - Otherwise, copy the character into the current word.
### Step 6: 
  Compare each word with all other words to detect duplicates:
  - If a duplicate is found, mark it by setting the first character to `'\0'`.
### Step 7: 
  Print all words that are not marked as duplicates.
### Step 8: 
  Stop
# Program:
#include <stdio.h>
#include <string.h>
int main()
{
    char str[200], words[50][50];
    int i, j, k = 0, w = 0, n;
    printf("Enter a string: ");
    scanf("%[^\n]s", str);
    // Split the string into words
    for (i = 0; str[i] != '\0'; i++)
    {
        if (str[i] == ' ')
        {
            if (k > 0)                  // end of a word (ignores extra spaces)
            {
                words[w][k] = '\0';
                w++;
                k = 0;
            }
        }
        else
        {
            words[w][k++] = str[i];
        }
    }
    if (k > 0)                          // last word (no space after it)
    {
        words[w][k] = '\0';
        w++;
    }
    n = w;
    // Mark duplicate words by setting their first character to '\0'
    for (i = 0; i < n; i++)
    {
        if (words[i][0] == '\0')
            continue;
        for (j = i + 1; j < n; j++)
        {
            if (strcmp(words[i], words[j]) == 0)
            {
                words[j][0] = '\0';
            }
        }
    }
    // Print only the unique words
    printf("String with unique words: ");
    for (i = 0; i < n; i++)
    {
        if (words[i][0] != '\0')
        {
            printf("%s ", words[i]);
        }
    }
    printf("\n");
    return 0;
}
# Output:
<img width="1807" height="1678" alt="unique_words_program" src="https://github.com/user-attachments/assets/fafe1cd9-815b-4bb6-aeeb-3e875a255140" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

