# Latihan Komparasi dan Logika
***

## Program Latihan Komparasi dan Logika
### CODE
````
# Latihan Logika dan Komparasi
# membuat gabungan area rentang dari sebuah angka
# +++++3-----10+++++

input_user = float(input("Masukkan angka ya bernilai kurang dari 3 atau lebih besar dari 10 :")) # variabel input_user diisi dengan nilai yang diinputkan oleh user dan datanya bertipe data float

# +++++3-----
# memeriksa angka kurang dari 3
kurang_dari3 = (input_user < 3) # Variabel kurang_dari3 diisi dengan nilai boolean hasil dari operasi apakah input_user < 3, jika input_user < 3 nilai booleannya adalah True
print ("Kurang dari 3 bernilai :", kurang_dari3) # mencetak nilai berbentuk boolean yg ada di variabel kurang_dari3

# -------10+++++++
# memeriksa angka lebih dari 10
lebih_dari10 = (input_user > 10) # Variabel lebih_dari10 diisi dengan nilai boolean hasil dari operasi apakah input_user > 10, jika input_user > 10 nilai booleannya adalah True
print ("Lebih dari 10 bernilai :", lebih_dari10) # mencetak nilai berbentuk boolean yg ada di variabel lebih_dari10

# penggabungan = or / atau
# Variabel is_correct diisi dengan penggabungan dua ekspresi boolean menggunakan or dan menghasilkan hasil boolean yang baru.
# Jika salah satu dari "kurang_dari3" atau "lebih_dari10" adalah true maka akan menghasilkan nilai true, jika keduanya flase makan hasilnya akan faalse
# kesimpulannya is_correct akan bernilai True jika input_user kurang dari 3 atau lebih dari 10, dan hanya akan bernilai False jika input_user berada dalam rentang antara 3 dan 10 (termasuk 3 dan 10).
is_correct = kurang_dari3 or lebih_dari10
print ("Angka yang anda masukan bernilai :", is_correct) # mencetak nilai berbentuk boolean yg ada di variabel is_correct


# -----3+++++++10-----
# kasus irisan (and)

input_user2 = float(input("Masukan angka yang lebih dari 3 dan kurang dari 10 :"))

# -----3+++++++
# lebih dari 3
lebih_dari3 = input_user2 > 3  # Variabel lebih_dari3 diisi dengan nilai boolean hasil dari operasi apakah input_user2 > 3, jika input_user2 > 3 nilai booleannya adalah True
print ("Lebih dari 3 bernilai :", lebih_dari3) # mencetak nilai berbentuk boolean yg ada di variabel lebih_dari3

# +++++++10-----
# kurang dari 10
kurang_dari10 = input_user2 < 10 # Variabel kurang_dari10 diisi dengan nilai boolean hasil dari operasi apakah input_user2 < 10, jika input_user2 < 10 nilai booleannya adalah True
print ("Kurang dari 10 bernilai :", kurang_dari10) # mencetak nilai berbentuk boolean yg ada di variabel kurang_dari10

# Variabel is_correct2 diisi dengan penggabungan dua ekspresi boolean menggunakan and dan menghasilkan hasil boolean yang baru.
# Dalam hal ini, is_correct2 akan diatur sebagai True hanya jika kedua lebih_dari3 dan kurang_dari10 adalah True. Jika salah satu dari mereka adalah False, maka is_correct2 akan diatur sebagai False.
# kesimpulannya is_correct2 akan bernilai True hanya jika input_user2 lebih dari 3 dan kurang dari 10. 
is_correct2 = lebih_dari3 and kurang_dari10 
print ("Angka yang and masukkan bernilai", is_correct2) # mencetak nilai berbentuk boolean yg ada di variabel is_correct2
````
### Sample Input 1
````
2
9
````
### Sample Output 1
````
Masukkan angka ya bernilai kurang dari 3 atau lebih besar dari 10 :2
Kurang dari 3 bernilai : True
Lebih dari 10 bernilai : False
Angka yang anda masukan bernilai : True
Masukan angka yang lebih dari 3 dan kurang dari 10 :9
Lebih dari 3 bernilai : True
Kurang dari 10 bernilai : True
Angka yang anda masukkan bernilai True
````

### Sample Input 2
````
4
11
````
### Sample Output 2
````
Masukkan angka ya bernilai kurang dari 3 atau lebih besar dari 10 :4
Kurang dari 3 bernilai : False
Lebih dari 10 bernilai : False
Angka yang anda masukan bernilai : False
Masukan angka yang lebih dari 3 dan kurang dari 10 :11
Lebih dari 3 bernilai : True
Kurang dari 10 bernilai : False
Angka yang anda masukkan bernilai : False
````

## Tugas Program Latihan Komparasi dan Logika
````
