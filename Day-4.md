# **Day-4**

## Problem-1:print numbers from 1 to 10

\#include<stdio.h>

int main()

{

&#x20;   int n;

&#x20;   for( n=1; n<=10; n++){

&#x20;   printf("%d\\n",n);

}

return 0;

}



## Problem-2:print even numbers from 0 to 20



\#include<stdio.h>

int main()

{

&#x20;   int n;

&#x20;   for(n=0;n<=20;n++){

&#x20;       if(n%2==0)

&#x20;       printf("%d\\n",n);

&#x20;   }

}



## Problem-3: print 30 odd numbers

\#include <stdio.h>



int main()

{

&#x20;   int n;

&#x20;   printf("Enter initial n value :");

&#x20;   scanf("%d",\&n);

&#x20;   printf("odd numbers : ");

&#x20;   while(n<=30){

&#x20;       if(n%2!=0)

&#x20;       printf("%d ",n);

&#x20;       n++;

&#x20;   }



&#x20;   return 0;

}







## Problem-4: sum of frist 10 natural numbers 



\#include<stdio.h>

int main()

{

&#x09;int i,sum=0;

&#x09;printf("The first 10 natural numbers :\\n");

&#x09;for(i=1; i<=10; i++) 

&#x09;{

&#x09;	printf(" %d ",i);

&#x09;	sum=sum+i;

&#x09;}

&#x09;printf("\\nThe sum is :%d",sum);

&#x09;return 0;



}



## Problem-5: count of first 10 whole numbers





\#include <stdio.h>



int main()

{

&#x20;   int i;

&#x20;   int count=1;

&#x20;   printf("The first 10 whole numbers is :\\n");

&#x20;   for(i=0;i<10;i++){

&#x20;       printf("%d ",i);

&#x20;       count=i+1;

&#x20;   }

&#x20;   printf("\\nThe count is : %d",count);



&#x20;   return 0;

}

