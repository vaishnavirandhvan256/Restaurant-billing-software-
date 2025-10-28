# Restaurant-billing-software-
// Online C compiler to run C program online
#include <stdio.h>

int main() {
    char Name[30], product1[20], product2[20], product3[20];
    int Invoice[6],Table[3],Date[10],price1,price2,price3,Qty1,Qty2,Qty3,total1,total2,total3,totals,totalf,c1,s1;
    
   printf("Enter your product name:");
    scanf("%s", product1);
    printf("product price:");
    scanf("%d", &price1);
    printf("product Qty:");
    scanf("%d", &Qty1);
    printf("Enter your product name:");
    scanf("%s", product2);
    printf("product price:");
    scanf("%d", &price2);
    printf("product Qty:");
    scanf("%d", &Qty2);
     printf("Enter your product name:");
    scanf("%s", product3);
    printf("product price:");
    scanf("%d", &price3);
    printf("product Qty:");
    scanf("%d", &Qty3);
    printf("\n----------------------------------------------------------------\n");   
    printf("\n                   Sriganda Palace\n");
    printf("      Service Rd, T.K.Reddy Layout, Annaiah Reddy Layout,\n           Banaswadi, Bengaluru, Karnataka 560043\n");
    printf("                  GST No 29ADDPR8125K1Z2\n");
    
  printf("--------------------------RECEPT----------------------------\n");
    printf("Name:");
    scanf("%s", &Name);
    printf("Invoice No.:");
    scanf("%d", &Invoice);
    printf("Table:");
    scanf("%d", &Table);
    printf("Date:");
    scanf("%d", &Date);
    printf("-------------------------------------------------------------\n");
    
  printf("-------------------------------------------------------------\n");
    printf("Item\t");
    printf("             Price\t");
    printf("     Qty\t");
    printf("            Total\n");
    printf("%s",product1);
    printf("                 %d",price1);
    printf("             %d\t",Qty1); 
    total1=price1*Qty1;
    printf("            %d\n",total1);
    printf("%s\t",product2);
    printf("              %d\t",price2);
    printf("        %d\t",Qty2);
    total2=price2*Qty2;
    printf("             %d\n",total2);
    printf("%s\t",product3);
    printf("           %d",price3);
    printf("             %d\t",Qty3);
    total3=price3*Qty3;
    printf("                 %d\n",total3);
  printf("--------------------------------------------------------------\n");
    totals=total1+total2+total3;
    printf("                           Sub-Total:\t   %d",totals);
    c1=totals*0.025;
    printf("\n                                CGST:  2.5percent   %d",c1);
    s1=totals*0.025;
    printf("\n                                SGST:  2.5percent   %d",s1);
    printf("\n                       ---------------------------------------- \n");
    printf("                              Mode:Cash\t");
    totalf=totals+c1+s1;
    printf("        Total:\t  %d",totalf);
    printf("\n---------------------------------------------------------------\n");
    
return 0;
}

    

    
