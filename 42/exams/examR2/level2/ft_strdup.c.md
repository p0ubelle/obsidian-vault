***Allowed functions***: `{c} malloc`

**Write the following function:**
`{c icon} char    *ft_strdup(char *src);`

>Creates an exact duplicate of a string by automatically allocating a brand new block of
>memory for it behind the scenes.

### ~~Example~~
```bash

```

---

```c
#include <stdlib.h>

char    *ft_strdup(char *src)
{
  int i = 0;
  while (src[i])
    i++;

  char *ret = malloc(sizeof(char) * (i + 1));
  if (!ret)
    return NULL;

  i = 0;
  while (src[i])
  {
    ret[i] = src[i];
    i++;
  }
  ret[i] = '\0';

  return ret;
}
```