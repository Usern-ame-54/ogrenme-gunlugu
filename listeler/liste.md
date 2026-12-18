| Tarih | Konu | Not dosyası |
|---|---|---|
|17.12.2026|Github|İlk Not|
# C++'ta dizilerin boyutunu ayarlama
## Nerede karşılaştım?
Bu konuyla Programlamaya Giriş Dersinin github sayfasında ders çalışırken karşılaştım.
## Ne öğrendim?
C++'ta dizilerin boyutunu atarken CONST tipli değerlerin kullanılması gerektiğini öğrendim.
## Örnek
	int size = 10;
	int arrayOfInt[size] = { 0 }; //Hata verir

  	const int size = 10;
	int arrayOfInt[size] = { 0 }; // Hata vermez

## Kaynak
[13_eleman_sayisi_sabit_ile_belirtilebilir.cpp](https://github.com/sinanilyas/cpp/blob/master/Windows/22%20diziler/13_eleman_sayisi_sabit_ile_belirtilebilir.cpp)
