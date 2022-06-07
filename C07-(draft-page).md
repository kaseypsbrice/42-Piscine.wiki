<p align=right>January C Piscine 2022 -- 42 | Adelaide<br>kbrice</p><br>

## Ex00
### ft_strdup.c
```
/* ************************************************************************** */
/*                                                                            */
/*                                                        :::      ::::::::   */
/*   ft_strdup.c                                        :+:      :+:    :+:   */
/*                                                    +:+ +:+         +:+     */
/*   By: kbrice <marvin@42.fr>                      +#+  +:+       +#+        */
/*                                                +#+#+#+#+#+   +#+           */
/*   Created: 2022/02/03 12:54:30 by kbrice            #+#    #+#             */
/*   Updated: 2022/02/22 11:59:34 by kbrice           ###   ########.fr       */
/*                                                                            */
/* ************************************************************************** */
#include <stdio.h>
#include <unistd.h>
#include <stdlib.h>

char	*ft_strdup(char *src)

{
	char	*copy;
	int		i;

	copy = malloc (sizeof(*src));
	if (copy == NULL)
		return (NULL);
	i = 0;
	while (src[i] != '\0')
	{
		copy[i] = src[i];
		i++;
	}
	copy[i] = '\0';
	return (copy);
}
/*
int	main(void)

{
	printf("%s", ft_strdup("source"));
	return (0);
}
*/
```

#### malloc
> The C library function void *malloc(size_t size) allocates the requested memory and returns a pointer to it.<br> This function returns a pointer to the allocated memory, or NULL if the request fails.

<hr>

## Ex01
### ft_range.c
```
/* ************************************************************************** */
/*                                                                            */
/*                                                        :::      ::::::::   */
/*   ft_range.c                                         :+:      :+:    :+:   */
/*                                                    +:+ +:+         +:+     */
/*   By: kbrice <marvin@42.fr>                      +#+  +:+       +#+        */
/*                                                +#+#+#+#+#+   +#+           */
/*   Created: 2022/02/06 09:49:55 by kbrice            #+#    #+#             */
/*   Updated: 2022/02/06 10:12:10 by kbrice           ###   ########.fr       */
/*                                                                            */
/* ************************************************************************** */
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int	*ft_range(int min, int max)

{
	int	i;
	int	*range;

	if (min >= max)
		return (0);
	range = malloc(sizeof(int) * (max - min));
	i = 0;
	while (min < max)
	{
		range[i] = min;
		i++;
		min++;
	}
	return (range);
}
/*
int	main(void)

{
	int min = -10;
	int max = 10;

	printf("%d\n", *ft_range(min, max));
}
*/
```
> Create a function ft_range which returns an array of ints. This int array should contain all values between min and max.

[malloc(sizeof(int))](https://stackoverflow.com/questions/15222774/mallocsizeofint-vs-mallocsizeofint-vs-int-mallocsizeofint) means you are allocating space off the heap to store an int. You are reserving as many bytes as an int requires.<br><br>
malloc(sizeof(int) * (max - min)); // a block of memory the size of an integer(filled with this variable type) x (max - min) to create the length which includes all values between min and max.

<hr>

## Ex02
### ft_ultimate_range.c 
```
/* ************************************************************************** */
/*                                                                            */
/*                                                        :::      ::::::::   */
/*   ft_ultimate_range.c                                :+:      :+:    :+:   */
/*                                                    +:+ +:+         +:+     */
/*   By: kbrice <marvin@42.fr>                      +#+  +:+       +#+        */
/*                                                +#+#+#+#+#+   +#+           */
/*   Created: 2022/02/06 10:02:33 by kbrice            #+#    #+#             */
/*   Updated: 2022/02/06 10:11:41 by kbrice           ###   ########.fr       */
/*                                                                            */
/* ************************************************************************** */
#include <stdio.h>
#include <unistd.h>
#include <stdlib.h>

int	*ft_range(int min, int max)

{
	int	*res;
	int	i;

	if (min >= max)
		return (0);
	i = 0;
	res = (int *)malloc (sizeof(int) * (max - min));
	while (i < max - min)
	{
		res[i] = i + min;
		i++;
	}
	return (res);
}

int	ft_ultimate_range(int **range, int min, int max)

{
	*range = ft_range(min, max);
	if (*range == NULL)
	{
		*range = 0;
		return (0);
	}
	return (max - min);
}
/*
int	main(void)

{
	int size;
	int	*test;
	int	min;
	int	max;

	min = -10;
	max = 10;

	size = ft_ultimate_range(&test, min, max);
	printf("\nsize = %d\n", size);
}
*/
```

(array type specified *)malloc(sizeof(int) * length); // reminder that malloc is a void type function. Specifying a variable type is known as [typecasting](https://www.tutorialspoint.com/cprogramming/c_type_casting.htm). While it isn't required to do typecasting for this project, you'll find it'll be useful for future 42 projects such as [libft](https://github.com/kaseypsbrice/42-Cursus/tree/main/Libft) when dealing with other functions.

> In C, you don’t have to typecast the pointer value returned by malloc (or other functions in its family), as long as you’re storing it into a pointer variable (or argument). C will implicitly cast the void pointer to whatever type of pointer you’re assigning into.<br> However, some coding standards want you to explicitly perform the cast in C anyway, to clearly document what’s going on, and to keep the source code forward-compatible with C++, if there are plans to port the code to C++ in the future.

<hr>

## Ex03
### ft_strjoin.c
```
/* ************************************************************************** */
/*                                                                            */
/*                                                        :::      ::::::::   */
/*   ft_strjoin.c                                       :+:      :+:    :+:   */
/*                                                    +:+ +:+         +:+     */
/*   By: kbrice <marvin@42.fr>                      +#+  +:+       +#+        */
/*                                                +#+#+#+#+#+   +#+           */
/*   Created: 2022/02/06 10:03:42 by kbrice            #+#    #+#             */
/*   Updated: 2022/02/06 10:37:41 by kbrice           ###   ########.fr       */
/*                                                                            */
/* ************************************************************************** */
#include <stdio.h>
#include <unistd.h>
#include <stdlib.h>

char	*ft_strjoin(int size, char **strs, char *sep)
{
	char	*s;
	int		i;
	int		j;
	int		c;

	s = malloc(sizeof(strs));
	i = 0;
	c = 0;
	while (i < size)
	{
		j = 0;
		while (strs[i][j] != '\0')
		{
			s[c++] = strs[i][j++];
		}
		j = 0;
		while (sep[j] != '\0' && i != size - 1)
		{
			s[c++] = sep[j++];
		}
		i++;
	}
	s[c] = '\0';
	return (s);
}
/*
int	main(void)
{
	int	index;
	char	**strs;
	char	*sep;
	char	*res;
	int	size;

	size = 3;
	strs = (char **)malloc(3 * sizeof(char *));
	strs[0] = (char *)malloc(sizeof(char) * 5 + 1);
	strs[1] = (char *)malloc(sizeof(char) * 9 + 1);
	strs[2] = (char *)malloc(sizeof(char) * 15 + 1);
	strs[0] = "Hello";
	strs[1] = "evaluator,";
	strs[2] = "you are amazing";
	sep = " ";
	res = ft_strjoin(size, strs, sep);
	printf("%s\n", res);
	free(res);
}
*/
```