> **Topik Paper:** Evaluasi pemahaman bahasa alami (Natural Language Understanding) untuk Bahasa Indonesia, bagian dari bidang Natural Language Processing (NLP).

## Identitas Mahasiswa
|   |   |
|---|---|
| **Nama** | Arman Widodo | 
| **NPM** | 1052600006 | 
| **Mata kuliah** | Implementasi AI – Pertemuan 11 |

---

## 1. Permasalahan

Bahasa Indonesia banyak digunakan di internet, tetapi penelitian Natural Language Processing (NLP) untuk bahasa ini berkembang lambat. Dataset yang ada tersebar, kurang terdokumentasi, dan banyak penelitian tidak menyediakan kode maupun pembagian data uji. Akibatnya hasil penelitian sulit diulang dan dibandingkan. Paper ini menawarkan benchmark standar (IndoNLU), korpus besar (Indo4B), dan model pra-latih khusus Bahasa Indonesia (IndoBERT).

**Jenis data:** teks

## 2. Referensi

| | |
|---|---|
| **Judul paper** | IndoNLU : Benchmark and Resources for Evaluating Indonesian Natural Language Understanding |
| **Penulis & tahun** | Bryan Wilie, Karissa Vincentio, Genta Indra Winata, Samuel Cahyawijaya, Xiaohong Li, Zhi Yuan Lim, Sidik Soleman, Rahmad Mahendra, Pascale Fung, Syafri Bahar, Ayu Purwarianti, (2020) |
| **Jurnal / konferensi** | AACL-IJCNLP 2020 (versi yang direview: arXiv:2009.05387v3) |
| **DOI / link paper** | https://arxiv.org/abs/2009.05387 |
| **Repositori GitHub** | https://github.com/IndoNLP/indonlu |

## 3. Metode

Paper ini memakai Deep Learning berbasis arsitektur Transformer. Penulis melatih dua keluarga model bahasa kontekstual dari awal pada korpus Indo4B :
- IndoBERT : dilatih dengan masked language modeling dan next sentence prediction, tersedia dalam ukuran base (124,5 juta parameter) dan large (335,2 juta).
- IndoBERT-lite : varian berbasis ALBERT yang jauh lebih ringan, yaitu base (11,7 juta parameter) dan large (17,7 juta).

Model pembandingnya adalah Transformer tanpa pra-latih (scratch), Transformer dengan embedding fastText (CC-ID dan Indo4B), serta model multibahasa mBERT, XLM-MLM, dan XLM-R. Model kontekstual dipilih karena mampu memahami makna kata sesuai konteks kalimatnya, tidak seperti word embedding yang memberi satu representasi tetap untuk setiap kata.

## 4. Alur Proses

1. **Data :** Indo4B (sekitar 23 GB, 275 juta kalimat) dikumpulkan dari berita, media sosial, Wikipedia, subtitle, dan korpus paralel. IndoNLU terdiri dari 12 dataset tugas.
2. **Pra-pemrosesan :** dokumen dan kalimat dipisahkan, bentuk asli kata dipertahankan, informasi pribadi pada data Twitter UI disamarkan (dibuang pada Twitter Crawl), lalu teks ditokenisasi dengan SentencePiece (BPE).
3. **Pra-Latih :** model dilatih pada TPU dalam dua fase (panjang sekuens maksimum 128, lalu 512).
4. **Fine-Tuning :** model disesuaikan (fine-tuning) untuk setiap tugas, dengan early stopping berdasarkan data validasi.
5. **Evaluasi :** mkinerja diukur dengan F1-score (macro), dirata-ratakan terpisah untuk klasifikasi dan pelabelan urutan.

### Dua Belas Tugas dalam IndoNLU : 

|   |   |
|---|---|
| **Kelompok** | **Dataset dan Tugas** |
| Klasifikasi kalimat | EmoT (emosi), SmSA (sentimen), CASA dan HoASA (sentimen berbasis aspek) |
| Klasifikasi pasangan kalimat | WReTE (textual entailment) |
| Pelabelan urutan kalimat | POSP dan BaPOS (POS tagging), TermA dan KEPS (ekstraksi span), NERGrit dan NERP (named entity recognition) |
| Pelabelan urutan pasangan kalimat | FacQA (tanya jawab) |

### Ringkasan hasil (rata-rata F1, %) :
|   |   |   |
|---|---|---|
| **Model** | **Klasifikasi** | **Pelabelan Urutan** |
| Scratch |	66,49 |	44,03 |
| fastText-indo4b |	75,97	| 58,28 |
| mBERT	| 78,54 |	76,36 |
| XLM-R large |	88,27	| 81,92 |
| IndoBERT large (fase 1) |	88,43	| 81,21 |
| IndoBERT large (fase 2) |	88,02 |	81,26 |

## 5. Kelebihan

- Mencakup 12 tugas dengan domain dan gaya bahasa beragam (formal dan sehari-hari).
- Kode, model pra-latih, dan sebagian besar data dibagikan terbuka sehingga penelitian lebih mudah diulang.
- Perbandingan dengan banyak baseline membuat kontribusi model terlihat jelas.
- IndoBERT-lite large setara dengan XLM-R base menurut penulis, dengan parameter sekitar 16 kali lebih sedikit.
- FastText yang dilatih pada Indo4B lebih baik daripada versi CC-ID pada 10 dari 12 tugas, walaupun korpusnya jauh lebih kecil.

## 6. Keterbatasan

- Beberapa dataset sangat kecil, misalnya WReTE hanya memiliki 100 data uji, sehingga skornya bisa kurang stabil.
- IndoBERT masih kalah dari model multibahasa pada sebagian tugas seperti NERGrit dan FacQA. Penulis menduga hal ini karena banyaknya istilah asing.
- Pra-latih membutuhkan sumber daya besar (TPU, hingga sekitar 134 jam pada fase pertama untuk satu model).
- Data Twitter tidak dibagikan, sehingga Indo4B tidak dapat direproduksi sepenuhnya.
- Menurut tabel hyperparameter, fine-tuning memakai satu seed (42), sehingga variasi hasil antar percobaan tidak dilaporkan.
- Terdapat ketidakkonsistenan angka, misalnya jumlah tag BaPOS disebut 23 di teks tetapi 41 di Tabel 1

## 7. Insight

Model yang dilatih khusus pada satu bahasa dapat menyaingi model multibahasa yang lebih besar, tetapi tidak unggul di semua tugas. Untuk mini project berbasis teks Bahasa Indonesia, saya dapat memulai dari IndoBERT base atau IndoBERT-lite agar hemat komputasi, menyesuaikan data latih dengan gaya bahasa pengguna (formal atau sehari-hari), dan menilai model dengan F1-score, bukan akurasi saja.

## 8. Uji Coba di Google Colab

**Notebook yang dicoba:** notebook finetune_smsa.ipynb, pada repositori IndoNLP/indonlu. di Google Colab.

*<img width="1773" height="641" alt="Screenshot 2026-12-17 140337" src="https://github.com/user-attachments/assets/36c175c9-f7a9-4d04-9392-c79104023754" />*
*<img width="909" height="646" alt="Screenshot 2026-12-17 140351" src="https://github.com/user-attachments/assets/b5c5353d-715f-4c62-b40a-5812b1aa37ee" />*

Contoh jika error :
> Muncul `ModuleNotFoundError: No module named 'utils'`. Saya menambahkan sel `!git clone https://github.com/IndoNLP/indonlu.git` dan
`%cd indonlu/examples`, lalu menjalankan ulang notebook dari atas. Setelah itu notebook berjalan.

## 9. Sumber

1. Wilie, B., Vincentio, K., Winata, G. I., Cahyawijaya, S., Li, X., Lim, Z. Y., Soleman, S., Mahendra, R., Fung, P., Bahar, S., & Purwarianti, A. (2020). IndoNLU: Benchmark and Resources for Evaluating Indonesian Natural Language Understanding. Proceedings of AACL-IJCNLP 2020. https://arxiv.org/abs/2009.05387
2. Repositori IndoNLU : https://github.com/IndoNLP/indonlu
