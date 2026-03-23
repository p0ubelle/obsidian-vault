***Allowed functions***: *malloc

**Write the following function:**
`{c icon} int     *ft_range(int start, int end);`

>It must allocate (with malloc()) an array of integers, fill it with consecutive
>values that begin at start and end at end (Including start and end !), then
>return a pointer to the first value of the array.

see [[ft_rrange.c]]

### *Example*
```bash
- With (1, 3) you will return an array containing 1, 2 and 3.
- With (-1, 2) you will return an array containing -1, 0, 1 and 2.
- With (0, 0) you will return an array containing 0.
- With (0, -3) you will return an array containing 0, -1, -2 and -3.
```

---

```c
#include <stdlib.h>

int *ft_range(int start, int end)
{
    int *array;
    int i;
    int n;
    int step;

    /* 1. Calculate the total number of elements */
    if (start > end)
        n = start - end + 1;
    else
        n = end - start + 1;

    /* 2. Allocate memory and protect malloc */
    array = (int *)malloc(sizeof(int) * n);
    if (!array)
        return (NULL);

    /* 3. Determine the direction/step of the range */
    if (start > end)
        step = -1;
    else
        step = 1;

    /* 4. Fill the array starting from 'start' */
    i = 0;
    while (i < n)
    {
        array[i] = start;
        start += step;
        i++;
    }

    return (array);
}
```