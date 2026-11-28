# C ile Algoritma Alıştırmaları

Algoritma ve Programlama dönem ödevindeki yedi bağımsız C programı. Her dosya ayrı derlenir.

## Labirentte yol bulma

[soru5.c](soru5.c), sol üst köşeden sağ alt köşeye yürünebilir bir yol arar. Program aşağı, sağ, yukarı ve sol yönlerini sırayla dener. Bir kol çıkmaza girdiğinde son adımın işaretini kaldırır ve başka bir yönü dener.

```text
Labirent       Bulunan yol
1 0 1 1 1      1 0 0 0 0
1 0 1 0 1      1 0 0 0 0
1 1 1 0 1      1 1 1 0 0
0 0 1 1 1      0 0 1 1 1
1 1 1 0 1      0 0 0 0 1
```

Solda 1 geçilebilir hücreyi, 0 duvarı gösterir. Sağda 1 yalnızca bulunan yolun üzerindeki hücreleri gösterir.

### Çalıştırma

Depo klasöründe GCC ile derleyip üç haritayı da deneyebilirsin. Komutlar PowerShell, Linux ve macOS kabuklarında kullanılabilir.

```sh
gcc -std=c11 -Wall -Wextra soru5.c -o labirent.exe
./labirent.exe
./labirent.exe yol-yok
./labirent.exe kapali
```

| Senaryo | Haritadaki durum | Beklenen sonuç |
| --- | --- | --- |
| Parametresiz | Giriş ve çıkış arasında geçiş var | Yukarıdaki yol matrisi yazdırılır. |
| `yol-yok` | Çıkış açık, iki komşusu da duvar | `Cikis yolu bulunamadi.` |
| `kapali` | Çıkış hücresi duvar | `Hata: Giris veya Cikis kapali.` |

## Alıştırmalar

| Kaynak | Ne yapar? |
| --- | --- |
| [soru1.c](soru1.c) | Aylık ciroları yatay ve dikey yıldız grafikleriyle gösterir. |
| [soru2.1.c](soru2.1.c) | Üçgen sayılarını özyinelemeyle hesaplar. Örneğin 5 için ilk beş değer `1 3 6 10 15` olur. |
| [soru2.2.c](soru2.2.c) | Girilen yükseklikte bir sayı üçgeni çizer. |
| [soru3.c](soru3.c) | Gezegen Bob için üç harfli isimleri kurallara göre üretir ve sayar. |
| [soru4.1.c](soru4.1.c) | Mesajın harflerini girilen anahtar kadar kaydırarak şifreler. |
| [soru4.2.c](soru4.2.c) | Anahtarı kullanarak harf kaydırmasını geri alır. |
| [soru5.c](soru5.c) | Labirentte geri izleme yöntemiyle yol arar. |
