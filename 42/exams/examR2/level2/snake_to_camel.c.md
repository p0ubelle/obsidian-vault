***Allowed functions***: `{c} write`

>Write a program that takes a single string in snake_case format
>and converts it into a string in lowerCamelCase format.


* A snake_case string is a string where each word is in lower case, separated by
an underscore _ 

* A lowerCamelCase string is a string where each word begins with a capital letter
except for the first one.

### *Example*
```bash
$>./snake_to_camel "here_is_a_snake_case_word"
hereIsASnakeCaseWord
$>./snake_to_camel "hello_world" | cat -e
helloWorld$
$>./snake_to_camel | cat -e
$
```

---

```c
#include <unistd.h>

int main(int argc, char **argv)
{
    int i = 0;
    int capitalize_next = 0;

    // Only process if exactly one string argument is provided
    if (argc == 2)
    {
        while (argv[1][i] != '\0')
        {
            if (argv[1][i] == '_')
            {
                // Set the flag to capitalize the next character we see
                capitalize_next = 1;
            }
            else
            {
                char c = argv[1][i];
                
                // If the flag is set and it's a lowercase letter, capitalize it
                if (capitalize_next == 1 && c >= 'a' && c <= 'z')
                {
                    c = c - 32;
                }
                
                // Write the character and reset the flag
                write(1, &c, 1);
                capitalize_next = 0;
            }
            i++;
        }
    }
    
    // The examples show a newline at the end, regardless of input
    write(1, "\n", 1);
    
    return (0);
}```