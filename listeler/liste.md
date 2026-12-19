# C++'ta dizilerin boyutunu atama
## Nerede karşılaştım?
Bu konuyla Sinan İlyas Hoca'nın github sayfasında programlamaya giriş dersine çalışırken karşılaştım.
## Ne öğrendim?
C++'ta bir dizinin boyutunu atarken girilen değerin const tipli olması gerektiğini öğrendim.
## Örnek
```
const int MAX = 30;
int yas = 30;
char adSoyadConst[MAX]; //Program hata vermez
char adSoyadNotConst[yas];//Program hata verebilir
```
## Kaynak
[14_eleman_sayisi_degisken_olmamalidir.cpp](https://github.com/sinanilyas/cpp/blob/master/Windows/22%20diziler/14_eleman_sayisi_degisken_olmamalidir.cpp)
