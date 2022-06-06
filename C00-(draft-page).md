<p align=right>January C Piscine 2022 -- 42 | Adelaide<br>kbrice</p><br>

## Ex00
### ft_putchar.c
```
/* ************************************************************************** */
/*                                                                            */
/*                                                        :::      ::::::::   */
/*   ft_putchar.c                                       :+:      :+:    :+:   */
/*                                                    +:+ +:+         +:+     */
/*   By: kbrice <marvin@42.fr>                      +#+  +:+       +#+        */
/*                                                +#+#+#+#+#+   +#+           */
/*   Created: 2022/01/17 13:37:41 by kbrice            #+#    #+#             */
/*   Updated: 2022/01/21 10:38:02 by kbrice           ###   ########.fr       */
/*                                                                            */
/* ************************************************************************** */
#include <stdio.h>
#include <unistd.h>

void	ft_putchar(char c)

{
		write (1, &c, 1);
}

/*
int main()

{
	ft_putchar('a');
}
*/
```
#### Headers:
<stdio.h> = Standard Input Output<br>
<unistd.h> = Unix Standard

#### void prototype
The void prototype doesn't return a value and can only be used with stand-alone statements.

Function call syntax:<br>
* FunctionName(actual parameter list);<br>
* FunctionName();

#### write() system call 
write(fd, buf, nbytes) // fd = file descriptor, buf = buffer, nbytes = number of bytes.
| File Descriptor No.     | Explanation   |
| ----  | ---- |
|   0   |   Represents standard input   |
|   1   |   Represents standard output   |
|   2   |   Represents standard error   |

Resource on File Descriptors: [IBM](https://www.ibm.com/docs/en/aix/7.1?topic=volumes-using-file-descriptors)

/* */ = multi-line comments

#### int main() 
Executable program.<br>

#### return (0);
It is used when the void return type is used with the function. It is not mandatory to add a 'return 0' statement to the function which doesn't return any value, the compiler adds it virtually.

<hr>

## Ex01
### ft_print_alphabet.c
```
/* ************************************************************************** */
/*                                                                            */
/*                                                        :::      ::::::::   */
/*   ft_print_alphabet.c                                :+:      :+:    :+:   */
/*                                                    +:+ +:+         +:+     */
/*   By: kbrice <marvin@42.fr>                      +#+  +:+       +#+        */
/*                                                +#+#+#+#+#+   +#+           */
/*   Created: 2022/01/20 09:58:32 by kbrice            #+#    #+#             */
/*   Updated: 2022/01/21 10:34:48 by kbrice           ###   ########.fr       */
/*                                                                            */
/* ************************************************************************** */
#include <unistd.h>

void	ft_print_alphabet(void)

{
	char	letter;

	letter = 'a';
	while (letter <= 'z')
	{
		write (1, &letter, 1);
		letter++;
	}
}

/*
int main()

{
	ft_print_alphabet();
}
*/
```

## Ex02 
### ft_print_reverse_alphabet.c
```
/* ************************************************************************** */
/*                                                                            */
/*                                                        :::      ::::::::   */
/*   ft_print_reverse_alphabet.c                        :+:      :+:    :+:   */
/*                                                    +:+ +:+         +:+     */
/*   By: kbrice <marvin@42.fr>                      +#+  +:+       +#+        */
/*                                                +#+#+#+#+#+   +#+           */
/*   Created: 2022/01/17 14:02:29 by kbrice            #+#    #+#             */
/*   Updated: 2022/01/21 10:38:35 by kbrice           ###   ########.fr       */
/*                                                                            */
/* ************************************************************************** */
#include <stdio.h>
#include <unistd.h>

void	ft_print_reverse_alphabet(void)

{
	char	reverseletter;

	reverseletter = 'z';
	while (reverseletter >= 'a')
	{
		write (1, &reverseletter, 1);
			reverseletter--;
	}
}

/*
int main()

{
	ft_print_reverse_alphabet();
}
*/
```

## Ex03 
### ft_print_numbers.c
```
/* ************************************************************************** */
/*                                                                            */
/*                                                        :::      ::::::::   */
/*   ft_print_numbers.c                                 :+:      :+:    :+:   */
/*                                                    +:+ +:+         +:+     */
/*   By: kbrice <marvin@42.fr>                      +#+  +:+       +#+        */
/*                                                +#+#+#+#+#+   +#+           */
/*   Created: 2022/01/17 14:07:08 by kbrice            #+#    #+#             */
/*   Updated: 2022/01/21 10:40:39 by kbrice           ###   ########.fr       */
/*                                                                            */
/* ************************************************************************** */
#include <stdio.h>
#include <unistd.h>

void	ft_print_numbers(void)

{
	char	x;

	x = '0';
	while (x <= '9')
	{
		write (1, &x, 1);
		x++;
	}
}

/*
int main()

{
	ft_print_numbers();
}
*/
```
## Ex04 
### ft_is_negative.c
```
/* ************************************************************************** */
/*                                                                            */
/*                                                        :::      ::::::::   */
/*   ft_is_negative.c                                   :+:      :+:    :+:   */
/*                                                    +:+ +:+         +:+     */
/*   By: kbrice <marvin@42.fr>                      +#+  +:+       +#+        */
/*                                                +#+#+#+#+#+   +#+           */
/*   Created: 2022/01/17 14:09:44 by kbrice            #+#    #+#             */
/*   Updated: 2022/01/21 10:39:13 by kbrice           ###   ########.fr       */
/*                                                                            */
/* ************************************************************************** */
#include <stdio.h>
#include <unistd.h>

void	ft_is_negative(int n)

{
	if (n >= 0)
	{
		write (1, "P", 1);
	}
	else if (n < 0)
	{
		write (1, "N", 1);
	}
}

/*
int main()

{
	ft_is_negative(7);
	ft_is_negative(-3);
}
*/
```
## Ex05 
### ft_print_comb.c
```
/* ************************************************************************** */
/*                                                                            */
/*                                                        :::      ::::::::   */
/*   ft_print_comb.c                                    :+:      :+:    :+:   */
/*                                                    +:+ +:+         +:+     */
/*   By: kbrice <marvin@42.fr>                      +#+  +:+       +#+        */
/*                                                +#+#+#+#+#+   +#+           */
/*   Created: 2022/01/18 10:13:42 by kbrice            #+#    #+#             */
/*   Updated: 2022/01/21 10:41:42 by kbrice           ###   ########.fr       */
/*                                                                            */
/* ************************************************************************** */
#include <stdio.h>
#include <unistd.h>

void	ft_print_comb(void)

{
	int	a;
	int	b;
	int	c;

	a = '0';
	while (a <= '7')
	{
		b = a + 1;
		while (b <= '8')
		{
			c = b + 1;
			while (c <= '9')
			{
				write (1, &a, 1);
				write (1, &b, 1);
				write (1, &c, 1);
				if (a != '7' || b != '8' || c != '9')
					write (1, ", ", 2);
				c++;
			}
			b++;
		}
		a++;
	}
}


/*
int main()

{
	ft_print_comb();
}
*/
```