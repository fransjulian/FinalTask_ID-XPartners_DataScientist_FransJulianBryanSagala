Project Overview:
Proyek ini bertujuan untuk membangun model machine learning yang mampu memprediksi risiko gagal bayar (credit risk) nasabah pada sebuah perusahaan multi-finance. Dengan latar belakang Accounting, proyek ini tidak hanya fokus pada akurasi teknis, melainkan juga pada mitigasi kerugian finansial akibat kredit macet.

Business Problem:
Tujuan utama model ini adalah meminimalkan False Negatives (Nasabah yang diprediksi baik padahal sebenarnya berisiko macet). Karena dalam bisnis kredit, kerugian akibat salah memberikan pinjaman jauh lebih besar daripada kehilangan satu calon nasabah potensial.

Tech Stack & Methods:
Language: Python
Libraries: Pandas, Scikit-Learn, XGBoost, Matplotlib, Seaborn
Preprocessing: Penanganan data imbalance, seleksi 36 fitur numerik esensial.
Model Comparison: Logistic Regression, Random Forest, dan XGBoost.

Key Results (Model Performance):
Model XGBoost terpilih sebagai model terbaik dengan performa sebagai berikut:
F2 Score (Priority)	0.9473
ROC AUC	0.9946
Generalization Gap0.0443 (Good Fit)

Business Recommendations:
1. Risk-Based Thresholding: Implementasi strategi 3 zona (Hijau, Kuning, Merah) untuk otomasi persetujuan kredit.
2. Risk-Based Pricing: Penerapan bunga dinamis berdasarkan profil risiko nasabah untuk memaksimalkan profitabilitas.
3. Early Warning System: Melakukan re-scoring berkala pada nasabah aktif untuk mendeteksi potensi gagal bayar sejak dini.

Conclusion:
Model ini dinyatakan Lulus Audit dan Ready for Production karena memiliki kemampuan generalisasi yang sangat stabil (selisih performa train vs test < 5%). Dengan skor F2 di atas 90%, perusahaan dapat secara signifikan menekan angka Non-Performing Loan (NPL).
