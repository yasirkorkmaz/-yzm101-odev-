# -yzm101-odev-# 
YZM101 - Ödev: Algoritma ve Dokümantasyon 
* Öğrenci Adı Soyadı:** [Eyüp Yasir KORKMAZ]   
* Öğrenci Numarası:** [260411245]   
* Seçilen Senaryo:** [Senaryo B]
#include <stdio.h>
#include <stdlib.h>

/* vize  final not ortalaması */

int main() {
	float not1,not2,ort;
	
	printf("lutfen 1. notu giriniz:");
	scanf("%f",&not1);
	
	printf("lutfen 2. notu giriniz:");
	scanf("%f",&not2);
	
	ort=(not1+not2) / 2;
	printf("Ortalama: %.2f\n", ort);
	
    if (ort >= 90)      printf("AA");
    else if (ort >= 85) printf("BA");
    else if (ort >= 80) printf("BB");
    else if (ort >= 75) printf("CB");
    else if (ort >= 70) printf("CC");
    else if (ort >= 65) printf("DC");
    else if (ort >= 60) printf("DD");
    else if (ort >= 50) printf("FD");
    else                printf("FF");


	return 0;
}
![Akış Şeması](akis.png)
