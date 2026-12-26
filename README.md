# Regresi Linier Berganda Kuat Tekan Beton dari Nol (NumPy)

Notebook: `concrete_strength_numpy_ols.ipynb`

## Masalah & Metode
Memodelkan kuat tekan beton (`MPa`, `n = 1.030`) dari 5 variabel campuran (`Cement`, `BF_Slag`, `Fly_Ash`, `Water`, `Age`) secara manual memakai operasi matriks NumPy tanpa library regresi seperti scikit-learn atau statsmodels. Pemodelan dilakukan bertahap dari 1 hingga 5 variabel, lalu diuji lewat ANOVA, uji F, uji t, dan diagnostik residual.

## Hasil Utama
- **Perkembangan `R²` bertahap:**
  - Model 1 (`Cement`): `0,2478`
  - Model 2 (`+ BF_Slag`): `0,3278`
  - Model 3 (`+ Fly_Ash`): `0,4031`
  - Model 4 (`+ Water`): `0,4430`
  - Model 5 Final (5 variabel): **`R² = 0,6110`** (`Adjusted R² = 0,6091`)
- **Persamaan akhir:** `Ŷ = 34,8258 + 0,1100·Cement + 0,0924·BF_Slag + 0,0796·Fly_Ash - 0,2550·Water + 0,1140·Age`
- **Uji F (ANOVA):** `F = 321,6272` (`F kritis = 2,2228`, `p = 1,11e-16`), signifikan pada `α = 0,05`.

## Catatan Keterbatasan
Uji Shapiro-Wilk pada sampel residual (`n = 500`, `p = 1,00e-03`) menandakan penyimpangan dari normalitas. Hubungan nonlinear antara umur beton (`Age`) dan rasio air-semen dapat dieksplorasi lebih lanjut dengan regresi polinomial atau model berbasis pohon.
