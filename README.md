# MODEL MACHINE LEARNING SEDERHANA MEMAKAI JAVASCRIPT BERBASIS REGRESI LINEAR
## From scratch

1. Persamaan Regresi Linear

$$
\hat{Y} = b_0 + b_1 X
$$

Keterangan:

$\hat{Y}$ = Nilai prediksi

$b_0$ = Konstanta (intercept)

$b_1$ = Koefisien regresi (slope)

$X$ = Variabel independen

2. Menghitung Rata-rata

Rata-rata variabel X:

$$
\bar{X} = \frac{\sum X_i}{n}
$$

Rata-rata variabel Y:

$$
\bar{Y} = \frac{\sum Y_i}{n}
$$

3. Menghitung Slope ($b_1$)

$$
b_1 =
\frac{
\sum (X_i-\bar{X})(Y_i-\bar{Y})
}{
\sum (X_i-\bar{X})^2
}
$$

4. Menghitung Intercept ($b_0$)

$$
b_0 = \bar{Y} - b_1\bar{X}
$$

5. Menghitung Prediksi

Setelah mendapatkan nilai $b_0$ dan $b_1$, masukkan nilai X baru:

$$
\hat{Y} = b_0 + b_1 X_{\text{baru}}
$$

6. Contoh Implementasi

Pada program ini:

X = Semester

Y = IPK

X baru = Semester 9

Hasil perhitungan:

$$
b_1 \approx 0.0738095238095238
$$

$$
b_0 \approx 3.017857142857142
$$

Maka:

$$
\hat{Y} = 3.158214 + (0.042619 \times 9)
$$

$$
\boxed{\hat{Y} \approx 3.68}
$$
