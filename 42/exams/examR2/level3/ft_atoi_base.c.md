***Allowed functions***: *none*

**Write the following function**:
`{c icon} int	ft_atoi_base(const char *str, int str_base);`

>It must converts the string argument str (base N <= 16)
>to an integer (base 10) and returns it.

* The characters recognized in the input are: <mark style="background: #FFB86CA6;">0123456789abcdef</mark>

* Those are, of course, to be trimmed according to the requested base. For
example, base 4 recognizes "0123" and base 16 recognizes "0123456789abcdef".

* Uppercase letters must also be recognized: "12fdb3" is the same as "12FDB3".

* Minus signs ('-') are interpreted only if they are the first character of the
string.

---

```c
int	ft_atoi_base(const char *str, int str_base)
{
	char	*number;
	int		result;
	int		sign;
	int		i;

	i = 0;
	sign = 1;
	number = (char *)str;
	if (number[i] == '-')
	{
		sign *= -1;
		i++;
	}
	result = 0;
	while (number[i] != '\0')
	{
		if (number[i] >= '0' && number[i] <= '9')
			result = result * base + number[i] - '0';
		else if (number[i] >= 'A' && number[i] <= 'F')
			result = result * base + number[i] - '7';
		else if (number[i] >= 'a' && number[i] <= 'f')
			result = result * base + number[i] - 'W';
		i++;
	}
	return (sign * result);
}
```

