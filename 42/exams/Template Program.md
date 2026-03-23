***Allowed functions***: `{c} write`, `{c} exit`

> Definition
> 

* rule1

* rule2

### *Example*
```bash
$> ./print_helloworld
Hello World
```

---

```c
#include <unistd.h>
int main(int argc, char *argv[])
{
  write(1, "Hello World", 11);
  return 0;
}
```