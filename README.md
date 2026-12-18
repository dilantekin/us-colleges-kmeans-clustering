# College Data Clustering with K-Means

[English](#english) | [Türkçe](#türkçe)

---

<a name="english"></a>
## English

Unsupervised clustering project applying **K-Means** to segment US colleges and universities using admission metrics and graduation rates, while holding out the `Private` indicator strictly for post-hoc evaluation.

### Scope & Stack
- **Method:** K-Means Clustering (`scikit-learn`)
- **Evaluation:** Confusion matrix & classification report against held-out `Private` labels
- **Stack:** Python, `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`
- **File:** `US-Colleges-KMeans-Clustering.ipynb`

### Dataset Note
The raw `College_Data` CSV file is excluded from version control via `.gitignore`. Place the file locally in your working directory before re-running the notebook.

---

<a name="türkçe"></a>
## Türkçe

ABD üniversitelerini kabul istatistikleri ve mezuniyet oranlarına göre **K-Means** ile segmentlere ayıran; eğitim sırasında dışarıda bırakılan `Private` etiketini ise sonuçları kıyaslamak için değerlendirmede kullanan denetimsiz öğrenme çalışmasıdır.

### Kapsam ve Araçlar
- **Yöntem:** K-Means Kümeleme (`scikit-learn`)
- **Değerlendirme:** Gizlenen `Private` etiketine göre karışıklık matrisi ve sınıflandırma raporu
- **Araçlar:** Python, `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`
- **Dosya:** `US-Colleges-KMeans-Clustering.ipynb`

### Veri Seti Notu
Ham `College_Data` CSV dosyası `.gitignore` ile depo dışında bırakılmıştır. Notebook'u yeniden çalıştırmadan önce dosyayı yerel çalışma klasörünüze ekleyin.
