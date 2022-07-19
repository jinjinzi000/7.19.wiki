#include<stdio.h>
int main()
{
	printf("%d\n",'\n');
	return 0;
}
#include<stdio.h>
int main()
{
	int ch=0;
	while((ch=getchar())!=EOF)
	{
		if(ch<'0'||ch>'9')
		continue;
		putchar(ch);
	}
	return 0;
	
}
#include<stdio.h>
int main()
{
	for(int i=1;i<=10;i++){
		if(i==5)
		continue;
	printf("%d ",i);	//TODO
	}
	return 0;
} 
#include<stdio.h>
int main()
{
	int arr[10]={1,2,3,4,5,6,7,8,9,10};
	int i=0;
	for(i=0;i<10;i++)
	{
		printf("%d ",arr[i]);
	}
	return 0;
	
}
#include<stdio.h>
int main()
{
	int i=0;
	for(i=0;i<10;i++)
	{
		int j=0;
		for(j=0;j<10;j++)
		{
			printf("hehe\n");
			//TODO
		}
		//TODO
	}
	return 0;
}
#include<stdio.h>
int main()
{
	int i=1;
	do
	{	printf("%d ",i);
		i++;
	}
	while(i<=10);
	return 0;
}