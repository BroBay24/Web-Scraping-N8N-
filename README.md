# Web Scraping n8n → Firecrawl → Google Sheets & Airtable

Workflow n8n ini melakukan scraping halaman web menggunakan Firecrawl, mengekstrak Title, Description (OpenGraph), Markdown content, dan URL, lalu menyimpan/menyinkronkan hasilnya ke Google Sheets serta Airtable dengan mekanisme upsert untuk mencegah duplikasi.

File workflow: [WebScrapeN8N.json](https://github.com/BroBay24/Web-Scraping-N8N-/blob/ac49dce3a16c1e3144494079ccb8556f3333f297/WebScrapeN8N.json)

Preview: 

<img width="1642" height="546" alt="image" src="https://github.com/user-attachments/assets/8b73c862-56d7-45e6-8d2e-61921a3038f0" />

---

## Fitur Utama

- Menentukan daftar URL sumber dalam array (contoh disediakan).
- Scrape menggunakan Firecrawl.dev untuk mengambil:
  - Title
  - Description (og:description)
  - Markdown content
  - Link sumber
- Menyimpan hasil ke:
  - Google Sheets (Append or Update berdasarkan kolom Title)
  - Airtable (Upsert berdasarkan kolom Title)
- Pengaturan batching dan jeda (Wait 45 detik) agar hemat kredit API dan menghindari rate limit:
  - Limit 40 item per eksekusi
  - Proses 10 item per batch
  - Tunggu 45 detik setelah batch disinkronkan

---

## Prasyarat

- Akun dan instance n8n (self-hosted atau cloud).
- API Key Firecrawl.
- Kredensial Google Sheets (OAuth2) yang telah terhubung di n8n.
- Airtable Personal Access Token (PAT), beserta Base ID (`app...`) dan Table ID (`tbl...`) tujuan.
- Akses ke Google Sheet tujuan (Document ID) dan nama sheet.

---

## Cara Import Workflow

1. Unduh [WebScrapeN8N.json](https://github.com/BroBay24/Web-Scraping-N8N-/blob/ac49dce3a16c1e3144494079ccb8556f3333f297/WebScrapeN8N.json).
2. Di n8n, klik Import > Import from file dan pilih file JSON tersebut.
3. Buka workflow yang diimpor dan sesuaikan konfigurasi pada node-node yang relevan (lihat bagian “Konfigurasi yang Perlu Diubah”).

---

## Konfigurasi yang Perlu Diubah

1) Sumber URL (node “Example fields from data source”)
- Lokasi: Node Set bernama “Example fields from data source”.
- Ubah array `Page` menjadi daftar URL yang ingin Anda scrape, misal:
  ```
  ["https://narotama.ac.id/", "https://itats.ac.id/"]
  ```
- Alternatif: Sambungkan node “Get urls from own data source” ke sumber data Anda sendiri yang menghasilkan field `Page` (array of string).

2) Firecrawl API Key (node “Retrieve Page Markdown and Links”)
- Lokasi: Node HTTP Request bernama “Retrieve Page Markdown and Links”.
- Gantilah header Authorization yang sekarang hardcoded menjadi penggunaan kredensial atau environment variable.
- Rekomendasi (lebih aman): Gunakan environment variable n8n.
  - Tambahkan variabel lingkungan pada instance n8n Anda, misalnya: `FIRECRAWL_API_KEY=fc-...`
  - Pada header Authorization, pakai expression:
    ```
    Bearer {{$env.FIRECRAWL_API_KEY}}
    ```
- Body request sudah dinamis:
  ```
  {
    "url": "{{$json['Page']}}"
  }
  ```

PENTING: Jangan commit API Key ke repository publik. Jika API Key ada di file workflow, ganti sebelum commit atau gunakan kredensial/env var.

3) Google Sheets (node “Append or update row in sheet”)
- Lokasi: Node Google Sheets bernama “Append or update row in sheet”.
- Pastikan kredensial “Google Sheets account” sudah terhubung di n8n.
- Ganti Document ID dan Sheet sesuai milik Anda:
  - Document ID diambil dari URL Google Sheets: `https://docs.google.com/spreadsheets/d/<DOCUMENT_ID>/edit`
  - Sheet Name: misal “Sheet1”
- Mapping kolom:
  - title → Title
  - description → Description
  - content → Content
  - links → Links
- Mode: Append or Update dengan Matching Columns = `title` agar baris dengan title sama akan diperbarui.

4) Airtable (node “Create or update a record”)
- Lokasi: Node Airtable bernama “Create or update a record”.
- Pastikan kredensial “Airtable Personal Access Token account” sudah terhubung di n8n.
- Isi Base (`app...`) dan Table (`tbl...`) sesuai lingkungan Anda.
- Mapping kolom:
  - Title ← `{{$json.title}}`
  - Description ← `{{$json.description}}`
  - Content ← `{{$json.content}}`
  - Links ← `{{$json.links}}`
- Mode: Upsert dengan Matching Columns = `Title`.

5) Batching dan Rate Limit
- Limit (node “40 items at a time”): Maksimal 40 item sekali eksekusi.
- Split in Batches (node “10 at a time”): Proses 10 item per batch.
- Wait (node “Wait”): 45 detik antara batch untuk menghemat kredit API dan mencegah rate limit.
- Sesuaikan angka-angka ini sesuai kebutuhan dan batasan API Anda.

---

## Alur Kerja (Urutan Node)

1. Manual Trigger: Menjalankan workflow secara manual (“When clicking ‘Test workflow’”).
2. Get URLs: Node “Example fields from data source” menyiapkan array `Page` berisi daftar URL.
3. Split Out: Node “Split out page URLs” memecah array menjadi item per URL.
4. Limit: Node “40 items at a time” membatasi jumlah item per eksekusi.
5. Batching: Node “10 at a time” memproses 10 URL dalam satu batch.
6. HTTP Request (Firecrawl): Node “Retrieve Page Markdown and Links”
   - POST ke `https://api.firecrawl.dev/v1/scrape`
   - Header Authorization: Bearer <API_KEY>
   - Body: `{"url": "<URL>"}`
7. Set Fields: Node “Markdown data and Links”
   - Memetakan response ke field: `title`, `description`, `content`, `links`
8. Google Sheets: Node “Append or update row in sheet” (upsert by `title`)
9. Airtable: Node “Create or update a record” (upsert by `Title`)
10. Wait: Node “Wait” (45 detik), lalu loop kembali ke “10 at a time” untuk batch berikutnya.

---

## Output

- Google Sheets:
  - Kolom: `title`, `description`, `content`, `links`
  - Mode: Append or Update berdasarkan `title`
- Airtable:
  - Kolom: `Title`, `Description`, `Content`, `Links`
  - Mode: Upsert berdasarkan `Title`

---

## Tips Hemat Kredit API

- Gunakan Limit dan Split in Batches untuk mengontrol throughput.
- Tambahkan jeda (Wait) antar batch (sudah diatur 45 detik).
- Cache URL yang sudah diproses agar tidak di-scrape berulang (opsional, dapat ditambahkan node IF/Database).
- Filter hanya domain/halaman yang penting.

---

## Troubleshooting

- 401/403 dari Firecrawl:
  - Periksa API Key dan header Authorization.
  - Pastikan tidak ada spasi/quote
