# TugasPBO9
# JASPER REPORT
JasperReport merupakan library di lingkungan Java untuk pemroses laporan. Dengan library ini, kita dapat menampilkan laporan dalam bentuk print preview, melakukan export ke beberapa format dokumen lain (antara lain PDF, HTML, text, Excel), menampilkan gambar, grafik maupun tabel. Berikut beberapa library lain yang digunakan juga dalam JasperReport : jasperreport.jar, absoluteLayout.jar, commons-beanutils.jar, commons-collections.jar, commons-digester.jar, commons-logging.jar, itext-.jar, groovy-all.jar
# iREPORT
iReport adalah merupakan perangkat lunak bantu untuk perancangan laporan secara visual yang nantinya dapat di kompilasi dengan menggunakan JasperReport sehingga menjadi file *.jasper atau *.jrxml yang dapat langsung dipanggil oleh program Java.
# STEPS PROJECT
1. Pada lanjutan tugaspbo5 kemarin, klik kanan project lalu pilih report wizard. Namun sebelumnya harus sudah menginstall plugin ireport
2. Setelah itu klik next lalu pilih layout blank dengan ukuran kertas A4 lalu klik next.
3. Selanjutnya memberi nama pada file report wizard.
4. Pilih database JDBC connection sebagai datasource nya. Kalu klik next.
5. Lalu beri nama pada Database JDBC connerction lalu klik save.
6. Lalu masukkan query SELECT * FROM table yang sudah terhubung databse. Pada kasus ini nama table nya “datasiswa”.
Selanjutnya akan muncul wizard report yang telah di setting, lalu masuk tahap designer. Pada tahap ini mulai mendesain bagaiamana bentukan wizard report yang kita mau. Pertama saya ingin memberi tampilan seperti kop surat pada bagian title. Lalu memberi garis pada bagian page header.
<img width="931" height="730" alt="image" src="https://github.com/user-attachments/assets/95db13ed-8a42-4dd5-b044-5b31433f9e5c" />

8. beri nama sekolah dan alamat sekolah di bagian title menggunakan static text dan diedit diproperti
9. beri logo sekolah denngan menambah elemen image dan memilih gambar logo yang sudah disimpan
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c3a5db1b-3929-4edd-99f2-ad8f58bcd49f" />

10. menambah fields kedalam detail report dengan diseret kedalam kertas
11. menambah kota surabaya, kepala sekolah dan nama kepsek dengan static text
12. lalu menambah tanggal dengan cara nemabha text field dan mengganti code dengan new java.util.Date()
<img width="551" height="522" alt="image" src="https://github.com/user-attachments/assets/6ba5d5c7-65a4-48ea-9783-1e362157e69f" />

13. hasil akhir setelah dirun
<img width="719" height="916" alt="image" src="https://github.com/user-attachments/assets/69949d2e-7f81-4111-9b03-7725c80bd185" />




