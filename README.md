# AI Interview

Aplikasi Streamlit untuk wawancara awal: kandidat mengunggah CV (PDF), AI (Groq) menyusun 3–10 pertanyaan, lalu hasil evaluasinya disimpan ke Google Sheets.

## Menjalankan

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Secrets

Isi di `.streamlit/secrets.toml` (lokal) atau **Settings → Secrets** (Streamlit Community Cloud).

```toml
GROQ_API_KEY = "gsk_..."
ADMIN_PASSWORD = "ganti-dengan-password-kuat"
# Opsional, default: openai/gpt-oss-120b
# GROQ_MODEL = "openai/gpt-oss-120b"

[gcp_service_account]
type = "service_account"
# ... salin seluruh isi file JSON service account
```

Dashboard admin tidak aktif selama `ADMIN_PASSWORD` belum diisi.

## Google Sheets

Buat spreadsheet bernama `Data_Hasil_Wawancara_AI`, lalu bagikan ke email service account sebagai Editor. Kolom di sheet pertama:

`Timestamp | Nama Kandidat | Posisi | Skor | Rekomendasi | Detail Evaluasi`

Baris judul dibuat otomatis jika sheet masih kosong.
