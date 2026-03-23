***Allowed functions***: `{c} none`

**Write the following function:**
`{c icon} char    *ft_strcpy(char *dest, char *source);`

>Copies the contents of a source string (including the null terminator `'\0'`) into a destination
>buffer that already exists.

### ~~Example~~
```bash

```

---

```c
char *ft_strcpy(char *s1, char *s2)
{
    int i = 0;

    // Loop until we hit the null terminator in the source string (s2)
    while (s2[i] != '\0') 
    {
        s1[i] = s2[i]; // Copy from source to destination
        i++;
    }
    
    // Manually add the null terminator at the final index
    s1[i] = '\0'; 
    
    // Return the destination string
    return s1; 
}
```