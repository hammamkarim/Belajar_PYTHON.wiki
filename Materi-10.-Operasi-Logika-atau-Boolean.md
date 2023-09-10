# Operasi Logika atau Boolean

## Pengenalan
Operasi logika atau boolean dalam konteks pemrograman mengacu pada penggunaan operasi logika untuk memanipulasi nilai-nilai boolean. Operasi ini digunakan untuk mengambil keputusan dalam alur program, menguji kondisi, dan mengontrol aliran eksekusi program.

## Operasi Logika
Dalam bahasa pemrograman python ada beberapa operasi logika dasar dalam pemrograman yang sering digunakan dalam ekspresi kondisional, pengontrol alur, dan pernyataan berbasis logika. Adapun beberapa Operasi logika yang biasanya digunakan dalam bahasa python adalah : NOT, OR, AND, XOR.

### NOT
Operasi NOT digunakan untuk mengubah nilai boolean menjadi sebaliknya. Jadi, jika A adalah benar, maka A NOT akan bernilai salah, dan sebaliknya.

**CODE**
````
## NOT
print ("=====NOT=====")
a = False # inisialisasi variabel a dengan nilai False
b = not a # Inisialisasi variabel b dengan melakukan operasi not pada variabel a

print ("Data a =", a) # cetak data a
print ("-------NOT")
print ("Data b =", b) # cetak data b, ini akan menampilkan nilai kebalikan dari a
````

**OUTPUT**
````
=====NOT=====
Data a = False
-------NOT
Data b = True
````