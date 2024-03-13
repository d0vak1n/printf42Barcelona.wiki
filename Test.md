Testing file
```
#include "./libft/libft.h"
#include "ft_printf.h"
#include <unistd.h>
#include <stdlib.h>
#include <limits.h>
#include <stdarg.h>
#include <stdio.h>

int	main(void)
{
	/*
	ft_printf("%c", 'a');
	char i = 'a';
	while(++i < 'z')
	{
		ft_printf("%c", i);
	}
	ft_printf("%c", '0');
	
	ft_printf("%c %c\n", 'a', '1');

	ft_printf("%s %s\n", "Que pasa viejo", "como est4s");

	ft_printf("%s%c\n\n", "Que pasa viej", 'a');


	//Strings
	ft_printf("STRINGS: \n\n");

	ft_printf("MAC printf\t");
	printf("NULL %s NULL\n", NULL);

	ft_printf("RAUL ft_printf\t");
	ft_printf("NULL %s NULL\n", NULL);
	*/
	//Pointers
	
	ft_printf("POINTERS: \n\n");
	int one;
	int *uno;

	one = 1;
	uno = &one;
	
	ft_printf("MAC printf\t");
	printf("%lu\n", (unsigned long)uno);
	printf("%p\n", uno);
	ft_printf("RAM printf\t");
	ft_printf("%p\n", uno);

	int lenMAC, lenMINE;

	ft_printf("MAC printf\t");
	lenMAC = printf(" %p \n", uno);
	ft_printf("RAM printf\t");
	lenMINE = ft_printf(" %p \n", 5);

	printf("lenMAC: %d, lenMINE %d\n", lenMAC, lenMINE);

	//ft_printf("MAC printf\t");
	//printf(" %p %p \n", LONG_MIN, LONG_MAX);
	ft_printf("MAC printf\t");
	ft_printf(" %p %p \n", LONG_MIN, LONG_MAX);


	return (0);
}
```
