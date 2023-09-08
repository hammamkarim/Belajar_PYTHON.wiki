# Latihan Perhitungan Sederhana

## Program Konversi Satuan Temperatur, dari Celcius ke Satuan Lain

### CODE
````
# Latihan Perhitungan Sederhana


# Latihan Konversi Satuan Temperatur

# Program konversi celcius ke satuan lain
print("\nPROGRAM KONVERSI TEMPERATUT\n")

celcius = float(input("Masukan suhu dalam celsius : ")) # variabel celsius diisi dengan inputan dari user dengan tipe data float
print ("Suhu adalah :", celcius, "Celcius") # Mencetak nilai dari variabel celcius

# Reamur
reamur = (4 / 5) * celcius # variabel reamur diisi dengan rumus (4 / 5) * celcius 
print ("Suhu dalam reamur adalah :", reamur, "Reamur") # mencetak variabel reamur

# Fahrenheit
fahrenheit = ((9 / 5) * celcius) + 32 # variabel reamur diisi dengan rumus ((9 / 5) * celcius) + 32
print ("Suhu dalam fahrenheit adalah :", fahrenheit, "Fahrenheit") # Mencetak nilai yang ada pada variabel fahrenheit

# Kelvin
kelvin = celcius + 273 # variabel reamur diisi dengan rumus celcius + 273
print ("Suhu dalam kelvin adalah :", kelvin, "Kelvin") # Mencetak nilai yang ada pada variabel kelvin
````

### OUTPUT
````
PROGRAM KONVERSI TEMPERATUT

Masukan suhu dalam celsius : 50
Suhu adalah : 50.0 Celcius
Suhu dalam reamur adalah : 40.0 Reamur
Suhu dalam fahrenheit adalah : 122.0 Fahrenheit
Suhu dalam kelvin adalah : 323.0 Kelvin
````

## Program Konversi dari Fahrenheit ke Kelvin dan Sebaliknya.
### CODE
````
# fahrenheit ke kelvin = T (K) = 5/9 ( T derajat F – 32) + 273.
# kelvin ke fahrenheit = T (derajat F) = 9/5 (TK-273) + 32

# Fahrenheit to kelvin
fahrenheit_input = float(input("Masukan Suhu Fahrenheit :"))
kelvin_output = ((5 / 9) * (fahrenheit_input - 32)) + 273
print ("Suhu Fahrenheit = ", fahrenheit_input, "Fahrenheit")
print (fahrenheit_input, "Fahrenheit, jika diubah Kelvin =", kelvin_output, "Kelvin")

# Kelvin to fahrenheit
kelvin_input = float(input("Masukan suhu Kelvin :"))
fahrenheit_output = ((9 / 5) * (kelvin_input - 273)) + 32
print ("Suhu Kelvin =", kelvin_input, "Kelvin")
print (kelvin_input, "Kelvin, jika diubah Fahrenheit =", fahrenheit_output, "Fahrenheit")
````

### OUTPUT
````
Masukan Suhu Fahrenheit :70
Suhu Fahrenheit =  70.0 Fahrenheit
70.0 Fahrenheit, jika diubah Kelvin = 294.1111111111111 Kelvin
Masukan suhu Kelvin :400
Suhu Kelvin = 400.0 Kelvin
400.0 Kelvin, jika diubah Fahrenheit = 260.6 Fahrenheit
````