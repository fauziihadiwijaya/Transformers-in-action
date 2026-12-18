# Transformers in Action: Reproduksi Kode dan Teori

<p align="center">
  <img src="assets/cover.jpg" alt="Sampul buku Transformers in Action karya Nicole Koenigstein" width="260">
</p>

**Nama:** Mohammad Fauzi Hadiwijaya
**NIM:** 101032300044
**Mata kuliah:** Deep Learning, Tugas 2

Repositori ini berisi reproduksi kode dan pembahasan teori dari buku:

> Koenigstein, N. (2026). *Transformers in Action*. Manning Publications.

Setiap bab buku dikerjakan dalam satu notebook Jupyter. Di dalamnya ada ringkasan bab, penjelasan teori sebelum setiap bagian kode, listing kode buku yang dijalankan ulang, dan eksperimen kecil untuk menguji klaim penting buku. Bagian akhir tiap notebook berisi tabel "klaim buku vs status", yaitu catatan apakah sebuah klaim berhasil direproduksi, hanya didukung sebagian, atau ternyata tidak sesuai. Teori ditulis dalam bahasa Indonesia, sedangkan istilah teknis tetap memakai bahasa Inggris.

## Struktur Repositori

```
transformers-in-action/
├── 01.The_Need_for_Transformers.ipynb
├── 02.A_Deeper_Look_into_Transformers.ipynb
├── 03.Model_Families_and_Architecture_Variants.ipynb
├── 04.Text_Generation_Strategies_and_Prompting_Techniques.ipynb
├── 05.Preference_Alignment_and_Retrieval_Augmented_Generation.ipynb
├── 06.Multimodal_Models.ipynb
├── 07.Efficient_and_Specialized_Small_Language_Models.ipynb
├── 08.Training_and_Evaluating_Large_Language_Models.ipynb
├── 09.Optimizing_and_Scaling_Large_Language_Models.ipynb
├── 10.Ethical_and_Responsible_Large_Language_Models.ipynb
├── assets/           # gambar sampul buku untuk README
├── figures/          # gambar hasil eksperimen, dipisah per bab (ch01 ... ch10)
├── requirements.txt  # versi library yang dipakai saat notebook dijalankan
└── README.md
```

## Daftar Bab

Buku terbagi menjadi tiga bagian: *Foundations of modern transformer models* (Bab 1–2), *Generative transformers* (Bab 3–5), dan *Specialized models* (Bab 6–10).

| Bab | Judul dan topik | Ringkasan isi notebook | Penyesuaian perangkat |
|---|---|---|---|
| 1 | [The Need for Transformers](01.The_Need_for_Transformers.ipynb)<br>Keterbatasan RNN, attention, multihead attention, penggunaan model pretrained | Bab ini konseptual dan tidak punya listing, jadi kodenya saya tulis sendiri untuk menguji klaim buku dengan model Hugging Face. Hasilnya: cross-attention model terjemahan memang sebagian besar mengarah ke padanan kata, tetapi head dengan bobot *not*→*bad* terbesar ternyata head posisional, bukan bukti langsung adanya "head negasi". Klaim paralelisasi juga hanya didukung sebagian karena di CPU biaya O(n²) attention terasa untuk sekuens panjang. | Tidak ada |
| 2 | [A Deeper Look into Transformers](02.A_Deeper_Look_into_Transformers.ipynb)<br>Vanishing/exploding gradient, positional encoding, scaled dot-product attention, multihead attention, FFN | Listing 2.1–2.6 direproduksi. Eksperimen gradien menunjukkan sinyal LSTM meluruh pada kalimat panjang, sedangkan transformer tidak. Ada bug `self.d_v` di Listing 2.4 yang diperbaiki; setelah itu output-nya identik dengan `nn.MultiheadAttention`. Untuk scaling √d_k, saya menambahkan koreksi bahwa efek utamanya adalah mencegah saturasi softmax. | Tidak ada |
| 3 | [Model Families and Architecture Variants](03.Model_Families_and_Architecture_Variants.ipynb)<br>Decoder-only (GPT-2), encoder-only (BERT), embedding model, Mixture of Experts | Listing 3.1–3.9. Banyak listing berupa potongan dari kode sumber asli, jadi bagian yang hilang dilengkapi seminimal mungkin lalu divalidasi terhadap implementasi resmi (tokenizer BPE dan blok GPT-2 identik dengan versi resmi). Ditemukan dua bug: `mask_attn_weights` di Listing 3.2 tidak memberi efek mask, dan random routing GShard di Listing 3.9 tidak berjalan karena `masked_fill` bukan operasi in-place. | Tidak ada |
| 4 | [Text Generation Strategies and Prompting Techniques](04.Text_Generation_Strategies_and_Prompting_Techniques.ipynb)<br>Greedy, beam search, top-k, top-p, temperature, CoT, self-consistency, Tree of Thoughts | Listing 4.1–4.5 direproduksi dan dibandingkan secara kuantitatif. Beam search memang menghasilkan log-probabilitas lebih tinggi, tetapi klaim bahwa beam search "mendiversifikasi" output tidak didukung. Angka pada Gambar 4.4 tidak sesuai rumus temperature, meskipun arah efeknya benar. Teknik prompting didemonstrasikan dengan model 0,5B sehingga hasilnya ilustratif. | Listing 4.6 dan 4.7 butuh API berbayar, diganti padanan lokal |
| 5 | [Preference Alignment and RAG](05.Preference_Alignment_and_Retrieval_Augmented_Generation.ipynb)<br>RLHF, SFT dengan LoRA, DPO, GRPO, RAG dengan reranker | Listing 5.1–5.25. SFT 60 langkah menurunkan eval loss dari 2,23 ke 1,45. DPO mencapai akurasi preferensi 82% di data train, tetapi hanya 40% di data held-out, artinya belum menggeneralisasi. GRPO gagal belajar karena sebagian besar langkah tidak punya variasi reward. Reward function buku ternyata hampir identik dengan panjang teks (r = 0,997). Di RAG, retrieval sudah relevan, tetapi generator kecil gagal memakai konteks. | Model 4-bit Unsloth diganti SmolLM2-135M + PEFT; data DPO diperkecil; trlX (butuh GPU) diganti padanan offline; JinaRerank diganti cross-encoder lokal |
| 6 | [Multimodal Models](06.Multimodal_Models.ipynb)<br>Vision transformer, token video dan audio, MLLM, RAG multimodal dari PDF | Listing 6.1–6.19. Patch embedding ViT diverifikasi identik dengan Conv2d resmi, dan rumus jumlah token video (Persamaan 6.1) dicek memakai processor resmi Qwen2.5-Omni. Pipeline PDF → gambar → indeks Qdrant/CLIP berjalan, tetapi CLIP tidak lebih baik daripada acak untuk halaman yang padat teks. VLM kecil bisa membaca judul dan menghitung objek, tetapi gagal mengekstraksi isi tabel. | Llama 4 Scout, Qwen2.5-Omni-7B, dan GPT-4o tidak dijalankan (API berbayar atau butuh GPU besar); diganti SmolVLM, SmolVLM2, AST, dan Whisper. Video dan audio uji dibuat sendiri karena file penulis tidak disertakan |
| 7 | [Efficient and Specialized Small Language Models](07.Efficient_and_Specialized_Small_Language_Models.ipynb)<br>Metrik klasifikasi, fine-tuning ModernBERT, SFT Gemma 3 270M untuk nada prososial dan terjemahan | Listing 7.1–7.27. ModernBERT dengan konfigurasi yang sama dengan buku mencapai akurasi 0,978 dan F1 0,967 (buku: 0,956 / 0,937). Perplexity Gemma setelah SFT prososial turun dari 274 ke 7,8, tetapi sebagian besar penurunan berasal dari hafalan template prompt. Untuk terjemahan, BLEU naik dari 3,4 ke 11,4. Listing 7.25–7.27 tidak bisa dijalankan apa adanya karena ada fungsi yang tidak didefinisikan. | Data Gemma diperkecil (240 contoh prososial, 400 pasangan terjemahan, 1 epoch); ModernBERT tetap sesuai buku |
| 8 | [Training and Evaluating Large Language Models](08.Training_and_Evaluating_Large_Language_Models.ipynb)<br>Hyperparameter, Ray Tune, W&B sweep, LoRA, DoRA, quantization, QLoRA, LQ-LoRA | Efek learning rate direproduksi (lr 0,26 divergen, sesuai batas teori 0,25). Ray Tune + ASHA berjalan dengan 8 trial. LoRA diverifikasi sebagai aproksimasi low-rank, dengan koreksi dimensi matriks A di buku. NF4 terbukti lebih baik daripada INT4 untuk bobot berdistribusi normal (galat 31% lebih kecil). Keunggulan DoRA atas LoRA tidak terlihat pada skala sekecil ini. | Unsloth, bitsandbytes 4-bit, dan Falcon 7B butuh GPU NVIDIA, jadi diberi guard; konsepnya diuji ulang di CPU dengan MiniLM dan SmolLM2-135M. W&B diganti Optuna; QLoRA disimulasikan secara numerik |
| 9 | [Optimizing and Scaling Large Language Models](09.Optimizing_and_Scaling_Large_Language_Models.ipynb)<br>Pruning, distillation, sharding, KV cache, paged attention, FlashAttention, RoPE, PI, YaRN | KV cache mempercepat generasi 3,15× untuk 256 token dengan output identik. Unstructured pruning 70% tidak membuat model lebih cepat, sedangkan structured pruning lebih cepat 1,35× tetapi merusak model bila tidak dilatih ulang. Algoritma FlashAttention terbukti eksak (galat sekitar 10⁻⁷). Untuk konteks panjang, RoPE tidak mampu mengekstrapolasi sendiri, linear scaling merusak kinerja pada konteks pendek, dan YaRN paling stabil tanpa retraining. Listing vLLM di buku memuat tiga kesalahan. | Model 3B–8B, vLLM, dan FlashAttention-3 butuh GPU NVIDIA, jadi diberi guard; konsepnya diuji di CPU dengan SmolLM/SmolLM2-135M dan simulasi numerik |
| 10 | [Ethical and Responsible Large Language Models](10.Ethical_and_Responsible_Large_Language_Models.ipynb)<br>Bias dan toksisitas, Captum, LIME, kontrol output, FMTI, LLM Guard, Prompt Guard, Llama Guard | Classifier toksisitas yang dipakai buku ternyata bias sendiri: kalimat dengan kata "gay" diberi skor sekitar 34%, sementara "straight" 0,01%. Captum dan LIME berjalan setelah beberapa perbaikan kompatibilitas. Listing token penalization (10.14) tidak bekerja karena empat bug, dan `bad_words_ids` masih bisa ditembus lewat tokenisasi lain. Padanan LLM Guard menangkap semua kasus berbahaya (8/8), tetapi juga menolak 5 dari 8 kasus aman. | Llama 3 8B 4-bit diganti Qwen2.5-0.5B-Instruct; Llama Guard 4 dan Prompt Guard 2 (gated, butuh GPU besar) diberi guard; pustaka LLM Guard diganti implementasi lokal dengan classifier kecil |

## Catatan Penyesuaian Perangkat

Seluruh notebook dijalankan di CPU. Laptop yang saya pakai memiliki RAM 8 GB, prosesor Ryzen 3, dan tidak memiliki GPU NVIDIA. Sesuai arahan dosen agar pengerjaan disesuaikan dengan spesifikasi masing-masing, bab yang berat (terutama Bab 5 sampai 10) mengalami beberapa penyesuaian:

- Model besar diganti model kecil dari keluarga atau fungsi yang sama.
- Jumlah data, epoch, langkah training, atau trial hyperparameter dikurangi.
- Listing yang butuh CUDA, API berbayar, atau akun pihak ketiga tetap ditampilkan, tetapi dibungkus *guard* sehingga tidak dieksekusi. Hasil dari sel tersebut tidak saya klaim.

Setiap perubahan ditandai di kode dengan komentar berikut:

| Tanda | Arti |
|---|---|
| `# [BUKU]` | Kode sesuai buku |
| `# [PENYESUAIAN]` | Diubah dari buku, disertai alasan dan dampaknya terhadap hasil |
| `# [TAMBAHAN]` | Kode tambahan untuk eksperimen atau verifikasi yang tidak ada di buku |

Karena skalanya diperkecil, angka pada bab yang disesuaikan menunjukkan **arah** efek suatu metode, bukan angka akhir yang setara dengan buku. Teori dan teknik tetap mengacu pada buku.

## Cara Menjalankan

**Google Colab.** Setiap notebook memiliki tombol *Open in Colab* di bagian atas. Cara ini paling praktis untuk bab yang butuh banyak library, dan dengan GPU T4 nilai data atau epoch yang dikurangi bisa dinaikkan kembali.

**Lokal.**

```bash
git clone https://github.com/fauziihadiwijaya/transformers-in-action.git
cd transformers-in-action
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Beberapa hal yang perlu diperhatikan:

- `requirements.txt` mencatat versi library saat notebook dijalankan (Python 3.13, CPU). Paket dikelompokkan per bab, jadi kalau hanya ingin menjalankan satu bab, cukup pasang bagian yang relevan.
- Bab 6 membutuhkan **ffmpeg** di sistem untuk memproses video dan audio. Di Colab sudah tersedia; di Windows atau Linux perlu dipasang terpisah.
- `torchvision` perlu dipilih versinya agar cocok dengan versi `torch` yang terpasang.
- `tensorflow-cpu` (Bab 3) dan `wandb` (Bab 8) bersifat opsional. `vllm`, `kernels` (Bab 9), dan `llm-guard` (Bab 10) tidak perlu dipasang karena listing yang memakainya diberi guard atau diganti padanan lokal.
- Bab 8 menjalankan Ray Tune dalam mode Ray Train V1, sehingga notebook mengatur `RAY_TRAIN_V2_ENABLED=0`.
- Beberapa model mengunduh bobot dari Hugging Face saat pertama kali dijalankan, jadi koneksi internet diperlukan.

Perkiraan waktu di CPU: Bab 5 sekitar 30 menit, Bab 7 sekitar 20 menit, Bab 9 dan 10 masing-masing sekitar 10 menit, sedangkan bab lain umumnya beberapa menit.

## Reproducibility

- Semua notebook memakai `SEED = 42` untuk Python, NumPy, dan PyTorch.
- Versi library dicetak di sel Setup setiap notebook dan dicatat di `requirements.txt`.
- Output tiap notebook disimpan apa adanya dari hasil eksekusi, sehingga hasilnya bisa dibaca tanpa menjalankan ulang.
- Gambar hasil eksperimen disimpan di `figures/chXX/`.

Walaupun seed sudah ditetapkan, hasil training di CPU dan GPU bisa sedikit berbeda karena perbedaan operasi numerik dan versi library.

## Keterbatasan

- Eksperimen pada bab yang disesuaikan memakai model kecil dan data terbatas. Perbedaan kecil antarmetode (misalnya LoRA dan DoRA di Bab 8) belum tentu bertahan pada skala model 7B.
- Listing yang membutuhkan API berbayar (OpenAI, Novita, Jina) atau GPU besar tidak dijalankan. Konsepnya diuji dengan padanan lokal, tetapi hasilnya tidak bisa dibandingkan langsung dengan buku.
- Beberapa evaluasi memakai sampel kecil (misalnya 60 kalimat untuk BLEU di Bab 7), sehingga selisih yang kecil masih bisa dipengaruhi pemilihan sampel.
- Uji bias dan evaluasi guardrail di Bab 10 memakai kalimat buatan sendiri dalam jumlah kecil, sehingga hasilnya menunjukkan arah masalah, bukan tingkat kesalahan yang bisa digeneralisasi.
- Penilaian kualitatif seperti "respons lebih empatik" (Bab 7) atau "jawaban lebih baik" (Bab 5) masih berdasarkan pengamatan contoh, belum melalui penilai manusia.

Detail keterbatasan setiap bab ada di bagian "Yang belum dapat dipastikan" dan tabel kesimpulan pada notebook masing-masing.

## Referensi Utama

Koenigstein, N. (2026). *Transformers in Action*. Manning Publications.

Referensi tambahan (paper asli setiap metode) dicantumkan di bagian akhir setiap notebook.
