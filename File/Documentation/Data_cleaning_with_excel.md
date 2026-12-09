# **1. Dataset**
Pada dataset yang digunakan terdapat beberapa masalah yang tersedia:
- Nama dengan kapitalisasi tidak konsisten.
- Spasi tambahan.
- Nomor telepon dalam tiga format.
- Tanggal dengan tiga format.
- Duplikasi Customer ID.
- Missing values.
- Nominal pengeluaran dengan simbol mata uang dan teks N/A

![Before Cleaning](https://raw.githubusercontent.com/AMW732/PORTOFOLIO/ca2742e84b525f7166580513baee1a98d938a204/File/Documentation/dataset.png)

# **2. Proses Pembersihan Data**
## **Standarisasi**

Fungsi-fungsi Excel yang digunakan untuk standarisasi data:

- Standardisasi Nama: 
```excel
=PROPER(TRIM(CLEAN(Dataset!B2)))
```
- Standardisasi Email:
```excel
=LOWER(TRIM(CLEAN(Dataset!D2)))
```
- Standardisasi Nomor Telepon:
```excel
="+1"&" "&LEFT(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(Dataset!E2;"-";"");" ";"");")";"");"(";"");3)&"-"&MID(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(Dataset!E2;"-";"");" ";"");")";"");"(";"");4;3)&"-"&RIGHT(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(Dataset!E2;"-";"");" ";"");")";"");"(";"");4)
```
- Standardisasi Nama Kota:
```excel
=PROPER(TRIM(CLEAN(Dataset!F2)))
```
- Standardisasi Nama Negara Bagian:
```excel
=IF(LEN(Dataset!G2)<3;XLOOKUP(Dataset!G2;'Cleaned Data'!$Z$2:$Z$29;'Cleaned Data'!$AA$2:$AA$29;"-";0);PROPER(TRIM(Dataset!G2)))
```
- Standardisasi Tanggal:
```excel
=DATE(LEFT(IF(ISTEXT(Dataset!H2);RIGHT(Dataset!H2;4)&"-"&LEFT(Dataset!H2;2)&"-"&MID(Dataset!H2;4;2);TEXT(Dataset!H2;"yyyy-mm-dd"));4);MID(IF(ISTEXT(Dataset!H2);RIGHT(Dataset!H2;4)&"-"&LEFT(Dataset!H2;2)&"-"&MID(Dataset!H2;4;2);TEXT(Dataset!H2;"yyyy-mm-dd"));6;2);RIGHT(IF(ISTEXT(Dataset!H2);RIGHT(Dataset!H2;4)&"-"&LEFT(Dataset!H2;2)&"-"&MID(Dataset!H2;4;2);TEXT(Dataset!H2;"yyyy-mm-dd"));2))
```
- Standardisasi Total Pesanan:
```excel
=IF(OR(Dataset!J2=0;Dataset!J2="");0;Dataset!J2)
```
- Standardisasi Total Pengeluaran:
```excel
=IF(Dataset!K2="N/A";0;VALUE(SUBSTITUTE(SUBSTITUTE(Dataset!K2;".";",");"$";"")))
```

## **Menghapus Data Duplikat**

Fungsi yang digunakan untuk menghapus data duplikat:
- Identifikasi Data Duplikat: 
```excel
=COUNTIF($A$2:A2;A2)
```
![Duplicate](https://github.com/AMW732/PORTOFOLIO/blob/813810d1592f1363596a42f282d685afde1699c5/File/Documentation/Duplicate.png)

## **Identifikasi dan Penanganan Nilai yang Hilang**
- Pelanggan dengan nol pesanan dan nol pengeluaran: Dipertahankan sebagai catatan yang sah
- Pelanggan dengan total pesanan yang ada namun nilai total pengeluarannya tidak tersedia atau total pesanan tidak ada namun nilai total pengeluarannya ada: Ditandai dengan Need Review untuk pemeriksaan lebih lanjut
- Email kosong dipertahankan karena beberapa data dapat digunakan untuk analisis dan media untuk menyalurkan informasi ke pelanggan dapat dilakukan melalui nomor handphone sebagai gantinya

# 3. **Data Bersih**
Hasil:
- Informasi pelanggan yang sebelumnya tidak konsisten telah diseragamkan ke dalam format yang konsisten.
- Nilai yang hilang dan data ganda telah diidentifikasi serta ditangani.
- Tersedianya kumpulan data yang bersih dan siap untuk dianalisis lebih lanjut.

| Keterangan                       | Jumlah |
| -------------------------------- | ------ |
| Total baris sebelum cleaning     | 1.000  |
| Baris duplikat                   | 40     |
| Baris dihapus                    | 40     |
| Total baris setelah cleaning     | 960    |

![cleaned_data](https://github.com/AMW732/PORTOFOLIO/blob/b7169bf05a46f06b29c21cc043a949c59c7137d8/File/Documentation/cleaned_data.png)

# **4. File Dataset dan Cleaned Data**
[Download Cleaned Dataset](File/Documentation/data_cleaning.xlsx)
