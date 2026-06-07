# SeminarGate QR Check-in System

## 1. Ringkasan Sistem

**SeminarGate QR Check-in System** adalah sistem manajemen kehadiran seminar berbasis QR Code yang dirancang untuk mengurangi penumpukan peserta di meja tamu saat proses absensi dan tanda tangan kehadiran.

Masalah utama yang diselesaikan:

- Peserta terlalu lama antre karena panitia mencari nama secara manual.
- Absensi manual rawan salah tulis, duplikasi, dan sulit direkap.
- Tanda tangan fisik membuat proses check-in lambat.
- Panitia kesulitan mengetahui jumlah peserta hadir secara real-time.
- Kartu check-in perlu dikirim massal secara efisien ke peserta.

Solusi sistem:

- Data peserta diimpor dari Excel/XML.
- Sistem membuat token unik untuk setiap peserta.
- Token unik diubah menjadi QR Code.
- Sistem membuat kartu check-in digital berisi QR Code.
- Kartu dikirim ke email peserta.
- Saat peserta datang, panitia cukup scan QR.
- Jika QR valid, sistem mencatat kehadiran otomatis.
- Admin bisa melihat laporan kehadiran secara real-time dan mengekspor data ke Excel/PDF.

---

## 2. Nama Aplikasi

Nama aplikasi yang direkomendasikan:

```text
SeminarGate
```

Alternatif nama:

```text
EventGate QR
SeminarPass
QR Attendance Gate
Smart Check-in Seminar
```

Nama utama yang digunakan dalam rancangan ini:

```text
SeminarGate QR Check-in System
```

---

## 3. Tujuan Sistem

Tujuan utama:

1. Mempercepat proses check-in peserta seminar.
2. Menghilangkan pencarian nama manual di meja tamu.
3. Mengurangi antrean peserta.
4. Mencegah absen ganda.
5. Mencegah QR palsu dengan token unik.
6. Mengirim kartu check-in otomatis melalui email.
7. Menyediakan laporan kehadiran real-time.
8. Memudahkan panitia melakukan validasi peserta.
9. Menyediakan backup check-in manual jika QR tidak terbaca.
10. Membuat proses seminar lebih profesional dan terdokumentasi.

---

## 4. Stack Teknologi yang Direkomendasikan

### 4.1 Backend

```text
Laravel 12
PHP 8.3+
MySQL / MariaDB
Laravel Queue
Laravel Scheduler
```

Alasan:

- Cocok untuk sistem CRUD, import Excel, email queue, laporan, role akses, dan validasi data.
- Mudah dikembangkan menjadi aplikasi event yang lebih besar.
- Laravel punya ekosistem matang untuk email, job queue, export Excel, PDF, dan autentikasi.

### 4.2 Frontend

```text
Vue 3
Inertia.js
Tailwind CSS
Vite
```

Alasan:

- Cocok dengan pola project Laravel modern.
- UI admin bisa dibuat interaktif.
- Scanner QR bisa langsung berjalan di browser.
- Tidak perlu membuat REST API penuh di awal.

### 4.3 Database

```text
MySQL / MariaDB
```

Alasan:

- Stabil untuk aplikasi seminar skala kecil sampai menengah.
- Mudah dipasang di hosting, VPS, aaPanel, XAMPP, atau Laragon.

### 4.4 QR Scanner

```text
html5-qrcode
```

Alasan:

- Bisa menggunakan kamera HP/laptop langsung dari browser.
- Tidak perlu aplikasi Android khusus.
- Cocok untuk mode scanner panitia.

### 4.5 Import Excel/XML

```text
maatwebsite/excel
spatie/array-to-xml atau parser XML bawaan PHP
```

### 4.6 Generate QR

```text
simplesoftwareio/simple-qrcode
endroid/qr-code
```

Rekomendasi:

```text
simplesoftwareio/simple-qrcode
```

karena integrasinya mudah dengan Laravel.

### 4.7 Generate PDF Kartu

```text
barryvdh/laravel-dompdf
```

Digunakan untuk membuat kartu check-in PDF massal.

### 4.8 Email SMTP

Provider awal yang direkomendasikan:

```text
Brevo
SMTP2GO
MailerSend
SendGrid
Mailtrap
```

Prioritas awal:

```text
1. Brevo
2. SMTP2GO
3. MailerSend / Mailtrap untuk testing
```

Catatan:
- Brevo Free Plan menyediakan 300 email per hari.
- SMTP2GO Free Plan menyediakan 1.000 email per bulan, 200 email per hari, dan 25 email per jam sebelum domain sender diverifikasi.
- Limit provider bisa berubah, jadi sistem harus menyimpan limit SMTP secara dinamis di database, bukan hardcode di source code.

---

## 5. Konsep Utama Sistem

### 5.1 Token Unik QR

Setiap peserta memiliki token QR unik.

QR tidak boleh hanya berisi NIM, karena NIM mudah ditebak dan bisa dipalsukan.

Format token yang disarankan:

```text
event_code + random_string + signature
```

Contoh:

```text
SGATE-2026-9F7A8C21B2-D91A
```

Atau dalam bentuk payload:

```json
{
  "event": "SEMINAR-2026",
  "ticket": "9F7A8C21B2",
  "signature": "D91A"
}
```

Namun untuk QR, lebih sederhana menggunakan URL/token:

```text
https://domainkamu.com/checkin/SGATE-2026-9F7A8C21B2-D91A
```

Jika sistem berjalan lokal saat acara:

```text
SGATE-2026-9F7A8C21B2-D91A
```

Scanner akan membaca token, lalu mengirim token tersebut ke endpoint validasi.

---

## 6. Alur Sistem

### 6.1 Alur Admin

```mermaid
flowchart TD
    A[Admin Login] --> B[Buat Event Seminar]
    B --> C[Import Data Peserta Excel/XML]
    C --> D[Validasi Data]
    D --> E[Generate Token Unik]
    E --> F[Generate QR Code]
    F --> G[Generate Kartu Check-in]
    G --> H[Kirim Kartu via Email]
    H --> I[Monitoring Status Email]
    I --> J[Live Dashboard Kehadiran]
    J --> K[Export Laporan]
```

### 6.2 Alur Peserta

```mermaid
flowchart TD
    A[Peserta menerima email] --> B[Download / buka kartu check-in]
    B --> C[Datang ke lokasi seminar]
    C --> D[Tunjukkan QR Code]
    D --> E[QR discan panitia]
    E --> F{Valid?}
    F -->|Ya| G[Kehadiran tercatat]
    G --> H[Peserta masuk]
    F -->|Tidak| I[Ditolak / diarahkan ke meja bantuan]
```

### 6.3 Alur Panitia Scanner

```mermaid
flowchart TD
    A[Panitia Login] --> B[Buka Halaman Scanner]
    B --> C[Scan QR Peserta]
    C --> D[Sistem cek token]
    D --> E{Token ditemukan?}
    E -->|Tidak| F[Tampilkan QR tidak valid]
    E -->|Ya| G{Sudah Check-in?}
    G -->|Ya| H[Tampilkan sudah hadir]
    G -->|Tidak| I[Simpan Kehadiran]
    I --> J[Tampilkan berhasil]
```

---

## 7. Fitur Sistem

## 7.1 Fitur Admin

### Event Management

- Tambah event seminar.
- Edit event.
- Hapus event.
- Aktif/nonaktif event.
- Tentukan tanggal, lokasi, dan jam mulai.
- Tentukan template kartu check-in.

### Import Peserta

- Import dari Excel.
- Import dari XML.
- Preview data sebelum disimpan.
- Validasi NIM.
- Validasi email.
- Validasi duplikat peserta.
- Validasi kolom wajib.
- Log error import.

### Generate Ticket

- Generate token unik.
- Generate QR Code.
- Generate backup code.
- Generate kartu check-in.
- Regenerate token jika diperlukan.
- Lock ticket setelah dikirim.

### Email Sender

- Kirim kartu check-in ke email peserta.
- Kirim ulang email ke peserta tertentu.
- Kirim massal berdasarkan kelas/prodi.
- Monitoring status email:
  - queued
  - sending
  - sent
  - failed
  - waiting_quota
  - bounced
- SMTP failover otomatis.
- Perhitungan limit SMTP harian, bulanan, dan per jam.
- Retry email gagal.

### Dashboard

- Total peserta.
- Total sudah dikirim email.
- Total email gagal.
- Total hadir.
- Total belum hadir.
- Persentase kehadiran.
- Grafik check-in per jam.
- Data peserta terakhir check-in.

### Laporan

- Export peserta.
- Export kehadiran.
- Export belum hadir.
- Export email gagal.
- Export PDF daftar hadir.
- Export Excel daftar hadir.

---

## 7.2 Fitur Panitia

- Login panitia.
- Halaman scanner QR.
- Check-in manual dengan NIM/nama/backup code.
- Melihat status peserta.
- Melihat peserta sudah hadir.
- Melihat peserta belum hadir.
- Menandai peserta invalid/manual verification.
- Sinkronisasi real-time dengan dashboard admin.

---

## 7.3 Fitur Peserta

Versi sederhana tidak perlu login peserta.

Peserta hanya menerima email berisi:

- Nama seminar.
- Nama peserta.
- NIM.
- Prodi/kelas.
- QR Code.
- Backup code.
- Instruksi membawa kartu saat acara.
- Tanggal dan lokasi seminar.

---

## 8. Format Data Import

### 8.1 Format Excel

Nama file contoh:

```text
peserta_seminar.xlsx
```

Kolom wajib:

| Kolom | Wajib | Contoh |
|---|---|---|
| nim | Ya | 231001001 |
| nama | Ya | Yogi Syahputra |
| email | Ya | yogi@example.com |
| prodi | Tidak | Teknik Informatika |
| kelas | Tidak | TI-3A |
| no_hp | Tidak | 08123456789 |

Format header Excel:

```text
nim, nama, email, prodi, kelas, no_hp
```

### 8.2 Format XML

Contoh:

```xml
<peserta>
    <mahasiswa>
        <nim>231001001</nim>
        <nama>Yogi Syahputra</nama>
        <email>yogi@example.com</email>
        <prodi>Teknik Informatika</prodi>
        <kelas>TI-3A</kelas>
        <no_hp>08123456789</no_hp>
    </mahasiswa>
</peserta>
```

### 8.3 Aturan Validasi Import

- `nim` wajib diisi.
- `nama` wajib diisi.
- `email` wajib diisi.
- Email harus valid.
- NIM tidak boleh duplikat dalam event yang sama.
- Jika email duplikat, sistem memberi peringatan tetapi tetap bisa disimpan jika admin mengizinkan.
- Data invalid masuk ke tabel log import.

---

## 9. Desain Database

### 9.1 Tabel users

Untuk admin dan panitia.

```text
users
- id
- name
- email
- password
- role
- status
- created_at
- updated_at
```

Role:

```text
admin
panitia
```

---

### 9.2 Tabel events

```text
events
- id
- code
- title
- slug
- description
- location
- event_date
- start_time
- end_time
- status
- created_by
- created_at
- updated_at
```

Status:

```text
draft
active
closed
archived
```

---

### 9.3 Tabel participants

```text
participants
- id
- event_id
- nim
- name
- email
- phone
- study_program
- class_name
- metadata
- created_at
- updated_at
```

Index:

```text
unique(event_id, nim)
index(event_id, email)
```

---

### 9.4 Tabel tickets

```text
tickets
- id
- event_id
- participant_id
- token
- token_hash
- qr_code_path
- card_pdf_path
- backup_code
- status
- generated_at
- sent_at
- last_sent_at
- created_at
- updated_at
```

Status:

```text
generated
sent
used
revoked
expired
```

Index:

```text
unique(token)
unique(event_id, participant_id)
unique(event_id, backup_code)
```

Catatan:
- `token` boleh disimpan terenkripsi atau token asli disimpan terbatas.
- `token_hash` digunakan untuk validasi lebih aman.
- Untuk MVP, token asli boleh disimpan, tetapi untuk versi serius gunakan hash.

---

### 9.5 Tabel attendance_logs

```text
attendance_logs
- id
- event_id
- participant_id
- ticket_id
- checked_in_by
- checked_in_at
- scanner_device
- ip_address
- user_agent
- method
- status
- note
- created_at
- updated_at
```

Method:

```text
qr
manual_nim
manual_backup_code
```

Status:

```text
valid
duplicate
invalid
manual_verified
```

Index penting:

```text
unique(event_id, participant_id)
index(event_id, checked_in_at)
```

Tujuan unique index:

```text
Satu peserta hanya boleh tercatat hadir satu kali dalam satu event.
```

---

### 9.6 Tabel smtp_accounts

```text
smtp_accounts
- id
- name
- provider
- host
- port
- encryption
- username
- password_encrypted
- from_email
- from_name
- daily_limit
- monthly_limit
- hourly_limit
- sent_today
- sent_this_month
- sent_this_hour
- priority
- status
- reset_daily_at
- reset_monthly_at
- reset_hourly_at
- cooldown_until
- last_error
- created_at
- updated_at
```

Status:

```text
active
inactive
cooldown
limit_reached
error
```

Catatan keamanan:
- Password SMTP wajib disimpan terenkripsi.
- Jangan hardcode SMTP di `.env` jika ingin multi SMTP dinamis.
- `.env` hanya dipakai untuk SMTP default/testing.

---

### 9.7 Tabel mail_jobs

```text
mail_jobs
- id
- event_id
- participant_id
- ticket_id
- smtp_account_id
- recipient_email
- subject
- status
- attempts
- last_error
- scheduled_at
- sent_at
- created_at
- updated_at
```

Status:

```text
queued
processing
sent
failed
waiting_quota
bounced
cancelled
```

---

### 9.8 Tabel import_batches

```text
import_batches
- id
- event_id
- file_name
- file_type
- total_rows
- success_rows
- failed_rows
- imported_by
- status
- created_at
- updated_at
```

---

### 9.9 Tabel import_errors

```text
import_errors
- id
- import_batch_id
- row_number
- field
- value
- message
- created_at
- updated_at
```

---

## 10. Struktur Folder Project

```text
seminargate/
├── app/
│   ├── Actions/
│   │   ├── Attendance/
│   │   │   ├── CheckInParticipantAction.php
│   │   │   └── ValidateTicketTokenAction.php
│   │   ├── Email/
│   │   │   ├── PickAvailableSmtpAccountAction.php
│   │   │   ├── SendTicketEmailAction.php
│   │   │   └── UpdateSmtpUsageAction.php
│   │   ├── Import/
│   │   │   ├── ImportParticipantsFromExcelAction.php
│   │   │   └── ImportParticipantsFromXmlAction.php
│   │   └── Ticket/
│   │       ├── GenerateTicketAction.php
│   │       ├── GenerateQrCodeAction.php
│   │       └── GenerateTicketCardPdfAction.php
│   │
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Admin/
│   │   │   │   ├── DashboardController.php
│   │   │   │   ├── EventController.php
│   │   │   │   ├── ParticipantImportController.php
│   │   │   │   ├── TicketController.php
│   │   │   │   ├── MailJobController.php
│   │   │   │   └── SmtpAccountController.php
│   │   │   └── Panitia/
│   │   │       ├── ScannerController.php
│   │   │       └── ManualCheckInController.php
│   │   │
│   │   └── Requests/
│   │       ├── StoreEventRequest.php
│   │       ├── ImportParticipantRequest.php
│   │       ├── StoreSmtpAccountRequest.php
│   │       └── CheckInRequest.php
│   │
│   ├── Imports/
│   │   └── ParticipantsImport.php
│   │
│   ├── Jobs/
│   │   ├── SendTicketEmailJob.php
│   │   ├── GenerateTicketCardJob.php
│   │   └── ResetSmtpQuotaJob.php
│   │
│   ├── Mail/
│   │   └── TicketCheckInMail.php
│   │
│   ├── Models/
│   │   ├── Event.php
│   │   ├── Participant.php
│   │   ├── Ticket.php
│   │   ├── AttendanceLog.php
│   │   ├── SmtpAccount.php
│   │   ├── MailJob.php
│   │   ├── ImportBatch.php
│   │   └── ImportError.php
│   │
│   └── Services/
│       ├── TokenService.php
│       ├── QrCodeService.php
│       ├── MailTransportService.php
│       └── AttendanceService.php
│
├── database/
│   ├── migrations/
│   └── seeders/
│
├── resources/
│   ├── js/
│   │   ├── Pages/
│   │   │   ├── Admin/
│   │   │   │   ├── Dashboard.vue
│   │   │   │   ├── Events/
│   │   │   │   ├── Participants/
│   │   │   │   ├── Tickets/
│   │   │   │   ├── MailJobs/
│   │   │   │   └── SmtpAccounts/
│   │   │   └── Panitia/
│   │   │       ├── Scanner.vue
│   │   │       └── ManualCheckIn.vue
│   │   ├── Components/
│   │   └── Layouts/
│   │
│   └── views/
│       ├── pdf/
│       │   └── ticket-card.blade.php
│       └── emails/
│           └── ticket-checkin.blade.php
│
├── routes/
│   ├── web.php
│   └── api.php
│
├── storage/
│   └── app/
│       ├── public/
│       │   ├── qrcodes/
│       │   └── ticket-cards/
│       └── imports/
│
└── README.md
```

---

## 11. Desain Halaman

### 11.1 Admin Dashboard

Komponen:

- Card total peserta.
- Card total hadir.
- Card total belum hadir.
- Card email terkirim.
- Card email gagal.
- Grafik check-in per waktu.
- Tabel peserta terakhir hadir.
- Tabel email gagal terbaru.

### 11.2 Halaman Event

Fitur:

- List event.
- Tambah event.
- Edit event.
- Aktifkan event.
- Tutup event.
- Detail event.

### 11.3 Halaman Import Peserta

Fitur:

- Pilih event.
- Upload Excel/XML.
- Preview data.
- Tampilkan error validasi.
- Tombol proses import.
- Tampilkan ringkasan import.

### 11.4 Halaman Ticket / Kartu QR

Fitur:

- Generate semua ticket.
- Generate ulang ticket tertentu.
- Download kartu peserta.
- Download semua kartu ZIP/PDF.
- Kirim email semua.
- Kirim ulang email yang gagal.
- Filter status:
  - belum dikirim
  - terkirim
  - gagal
  - sudah digunakan

### 11.5 Halaman SMTP Account

Fitur:

- Tambah SMTP account.
- Edit SMTP account.
- Test SMTP.
- Lihat pemakaian harian.
- Lihat pemakaian bulanan.
- Reset counter manual.
- Aktif/nonaktif SMTP.
- Atur prioritas.

### 11.6 Halaman Scanner

Tampilan sederhana dan cepat:

```text
[ Kamera Scanner ]

Status:
Menunggu scan...

Hasil Scan:
Nama  : -
NIM   : -
Kelas : -
Status: -
```

Jika sukses:

```text
✅ CHECK-IN BERHASIL
Nama  : Yogi Syahputra
NIM   : 231001001
Kelas : TI-3A
Waktu : 08:12:03
```

Jika sudah hadir:

```text
⚠️ SUDAH CHECK-IN
Nama  : Yogi Syahputra
Waktu sebelumnya: 08:12:03
```

Jika QR tidak valid:

```text
❌ QR TIDAK VALID
Silakan arahkan peserta ke meja bantuan.
```

---

## 12. Alur Email Kartu Check-in

### 12.1 Alur Pengiriman Email

```mermaid
flowchart TD
    A[Admin klik kirim kartu] --> B[Sistem buat mail_jobs]
    B --> C[Queue berjalan]
    C --> D[Pilih SMTP tersedia]
    D --> E{Kuota tersedia?}
    E -->|Ya| F[Kirim email]
    F --> G{Berhasil?}
    G -->|Ya| H[Status sent]
    G -->|Tidak| I[Status failed/retry]
    E -->|Tidak| J[Cari SMTP berikutnya]
    J --> K{Ada SMTP lain?}
    K -->|Ya| D
    K -->|Tidak| L[Status waiting_quota]
```

### 12.2 Isi Email

Subject:

```text
Kartu Check-in Seminar - {{ nama_event }}
```

Body:

```text
Halo {{ nama_peserta }},

Berikut kartu check-in Anda untuk mengikuti acara:

Nama Acara : {{ nama_event }}
Tanggal    : {{ tanggal_event }}
Lokasi     : {{ lokasi_event }}

Silakan tunjukkan QR Code pada kartu check-in saat tiba di lokasi acara.

Kode Cadangan:
{{ backup_code }}

Catatan:
- Jangan membagikan QR Code ini ke orang lain.
- QR hanya berlaku untuk satu kali check-in.
- Jika QR tidak terbaca, tunjukkan kode cadangan kepada panitia.

Terima kasih.
Panitia {{ nama_event }}
```

Attachment:

```text
kartu-checkin-{{ nim }}.pdf
```

---

## 13. Template Kartu Check-in

Ukuran kartu:

```text
A6 portrait
```

Isi kartu:

```text
================================
        SEMINARGATE
   KARTU CHECK-IN SEMINAR
================================

Nama Acara : Seminar 10 Pohon Ilmu
Tanggal    : 10 Juni 2026
Lokasi     : Aula Kampus

Nama       : Yogi Syahputra
NIM        : 231001001
Prodi      : Teknik Informatika
Kelas      : TI-3A

          [ QR CODE ]

Kode Cadangan:
A8K921

Tunjukkan kartu ini kepada panitia
saat memasuki lokasi acara.

QR hanya berlaku untuk satu peserta.
================================
```

Desain warna:

```text
Primary   : #2563EB
Secondary : #0F172A
Accent    : #F59E0B
Background: #F8FAFC
Success   : #16A34A
Danger    : #DC2626
```

Style UI:

```text
Modern, clean, mirip dashboard SaaS.
Gunakan Tailwind CSS.
```

---

## 14. Algoritma Token QR

### 14.1 Generate Token

Pseudo-code:

```php
$eventCode = $event->code;
$random = strtoupper(Str::random(16));
$signature = substr(hash_hmac('sha256', $eventCode . $random, config('app.key')), 0, 8);

$token = "{$eventCode}-{$random}-{$signature}";
```

Contoh hasil:

```text
SMG2026-9F7A8C21B2X9ZQ7P-D91A23BC
```

### 14.2 Validasi Token

Langkah validasi:

1. Terima token dari QR.
2. Cari token di tabel `tickets`.
3. Pastikan event aktif.
4. Pastikan ticket belum revoked.
5. Pastikan peserta ditemukan.
6. Cek apakah sudah ada attendance log.
7. Jika belum ada, simpan kehadiran.
8. Ubah status ticket menjadi `used`.

Pseudo-code:

```php
DB::transaction(function () use ($token, $user) {
    $ticket = Ticket::where('token', $token)->lockForUpdate()->first();

    if (!$ticket) {
        throw new InvalidTicketException();
    }

    if ($ticket->status === 'revoked') {
        throw new RevokedTicketException();
    }

    $alreadyCheckedIn = AttendanceLog::where('event_id', $ticket->event_id)
        ->where('participant_id', $ticket->participant_id)
        ->exists();

    if ($alreadyCheckedIn) {
        throw new DuplicateCheckInException();
    }

    AttendanceLog::create([
        'event_id' => $ticket->event_id,
        'participant_id' => $ticket->participant_id,
        'ticket_id' => $ticket->id,
        'checked_in_by' => $user->id,
        'checked_in_at' => now(),
        'method' => 'qr',
        'status' => 'valid',
    ]);

    $ticket->update([
        'status' => 'used',
    ]);
});
```

Catatan:
- Gunakan `lockForUpdate()` untuk mencegah scan bersamaan membuat data ganda.
- Tetap pasang unique index `event_id + participant_id`.

---

## 15. SMTP Multi Account dan Auto Switch

### 15.1 Prinsip

Sistem boleh auto-switch SMTP, tetapi harus menghormati limit resmi provider.

Tujuan auto-switch:

- Menghindari pengiriman gagal karena kuota SMTP utama habis.
- Mengatur distribusi pengiriman email secara tertib.
- Menjaga reputasi sender.
- Mencegah spam dan blokir akun.

Sistem tidak boleh:

- Menggunakan akun orang lain.
- Memaksa bypass limit provider.
- Membuat akun massal untuk menghindari kebijakan layanan.
- Mengirim ke email yang tidak memiliki dasar penerima yang jelas.

### 15.2 Strategi SMTP

Contoh konfigurasi:

| Priority | Provider | Daily Limit | Monthly Limit | Hourly Limit | Status |
|---|---:|---:|---:|---:|---|
| 1 | Brevo | 300 | 9000 | 100 | active |
| 2 | SMTP2GO | 200 | 1000 | 25 | active |
| 3 | Mailtrap | 100 | 1000 | 50 | testing |

Catatan:
- Nilai limit disimpan di database.
- Admin bisa mengubah limit sesuai akun yang dipakai.
- Sistem tidak perlu hardcode limit provider.

### 15.3 Algoritma Pilih SMTP

```php
$smtp = SmtpAccount::query()
    ->where('status', 'active')
    ->whereColumn('sent_today', '<', 'daily_limit')
    ->whereColumn('sent_this_month', '<', 'monthly_limit')
    ->whereColumn('sent_this_hour', '<', 'hourly_limit')
    ->where(function ($query) {
        $query->whereNull('cooldown_until')
              ->orWhere('cooldown_until', '<=', now());
    })
    ->orderBy('priority')
    ->first();

if (!$smtp) {
    $mailJob->update([
        'status' => 'waiting_quota',
        'last_error' => 'Semua SMTP sudah mencapai limit.',
    ]);

    return;
}
```

### 15.4 Jika SMTP Gagal

Jika error karena limit:

```text
status = limit_reached
cooldown_until = waktu reset berikutnya
```

Jika error karena login salah:

```text
status = error
last_error = pesan error
```

Jika error sementara:

```text
status = cooldown
cooldown_until = now + 15 menit
```

### 15.5 Retry Email

Aturan retry:

```text
Maksimal percobaan: 3 kali
Jarak retry:
- Retry 1: 5 menit
- Retry 2: 15 menit
- Retry 3: 1 jam
```

Jika tetap gagal:

```text
status = failed
```

Admin bisa klik:

```text
Kirim ulang email gagal
```

---

## 16. Queue dan Scheduler

### 16.1 Queue

Gunakan Laravel Queue untuk mengirim email agar tidak timeout.

Konfigurasi awal:

```env
QUEUE_CONNECTION=database
```

Command:

```bash
php artisan queue:table
php artisan migrate
php artisan queue:work
```

### 16.2 Scheduler

Gunakan scheduler untuk:

- Reset limit hourly.
- Reset limit daily.
- Reset limit monthly.
- Memproses ulang email waiting_quota.
- Membersihkan file sementara.

Contoh:

```php
Schedule::command('smtp:reset-hourly')->hourly();
Schedule::command('smtp:reset-daily')->dailyAt('00:00');
Schedule::command('smtp:reset-monthly')->monthlyOn(1, '00:00');
Schedule::command('mail:retry-waiting-quota')->everyTenMinutes();
```

---

## 17. Command Artisan yang Dibutuhkan

```text
php artisan make:command SmtpResetHourlyCommand
php artisan make:command SmtpResetDailyCommand
php artisan make:command SmtpResetMonthlyCommand
php artisan make:command RetryWaitingQuotaMailCommand
php artisan make:command GenerateEventTicketsCommand
```

Contoh command:

```bash
php artisan smtp:reset-daily
php artisan mail:retry-waiting-quota
php artisan event:generate-tickets {event_id}
```

---

## 18. Routes

### 18.1 Admin Routes

```php
Route::middleware(['auth', 'role:admin'])->prefix('admin')->name('admin.')->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index'])->name('dashboard');

    Route::resource('/events', EventController::class);

    Route::get('/events/{event}/participants', [ParticipantController::class, 'index'])->name('participants.index');
    Route::post('/events/{event}/participants/import', [ParticipantImportController::class, 'store'])->name('participants.import');

    Route::post('/events/{event}/tickets/generate', [TicketController::class, 'generate'])->name('tickets.generate');
    Route::post('/events/{event}/tickets/send-email', [TicketController::class, 'sendEmail'])->name('tickets.send-email');

    Route::resource('/smtp-accounts', SmtpAccountController::class);
    Route::post('/smtp-accounts/{smtpAccount}/test', [SmtpAccountController::class, 'test'])->name('smtp-accounts.test');

    Route::get('/mail-jobs', [MailJobController::class, 'index'])->name('mail-jobs.index');
    Route::post('/mail-jobs/retry-failed', [MailJobController::class, 'retryFailed'])->name('mail-jobs.retry-failed');
});
```

### 18.2 Panitia Routes

```php
Route::middleware(['auth', 'role:panitia'])->prefix('panitia')->name('panitia.')->group(function () {
    Route::get('/scanner/{event}', [ScannerController::class, 'index'])->name('scanner');
    Route::post('/scanner/{event}/checkin', [ScannerController::class, 'checkIn'])->name('scanner.checkin');
    Route::post('/manual-checkin/{event}', [ManualCheckInController::class, 'store'])->name('manual-checkin');
});
```

---

## 19. API Check-in Response

### 19.1 Success

```json
{
  "status": "success",
  "message": "Check-in berhasil.",
  "data": {
    "name": "Yogi Syahputra",
    "nim": "231001001",
    "class_name": "TI-3A",
    "checked_in_at": "2026-06-07 08:12:03"
  }
}
```

### 19.2 Duplicate

```json
{
  "status": "duplicate",
  "message": "Peserta sudah check-in sebelumnya.",
  "data": {
    "name": "Yogi Syahputra",
    "checked_in_at": "2026-06-07 08:12:03"
  }
}
```

### 19.3 Invalid

```json
{
  "status": "invalid",
  "message": "QR tidak valid atau tidak ditemukan."
}
```

---

## 20. Keamanan Sistem

### 20.1 Keamanan QR

- QR tidak menggunakan NIM langsung.
- QR menggunakan token acak.
- Token memiliki signature.
- Token bisa di-revoke.
- Token hanya valid untuk event tertentu.
- Token hanya bisa dipakai sekali.
- Gunakan transaksi database saat check-in.
- Gunakan unique index agar tidak terjadi double check-in.

### 20.2 Keamanan SMTP

- Password SMTP disimpan terenkripsi.
- SMTP account hanya bisa diakses admin.
- Jangan tampilkan password SMTP di halaman edit.
- Gunakan test connection sebelum mengaktifkan SMTP.
- Catat log pengiriman email.
- Batasi retry agar tidak dianggap spam.
- Gunakan domain resmi jika memungkinkan.
- Setup SPF, DKIM, dan DMARC pada domain.

### 20.3 Keamanan Admin

- Login wajib.
- Role admin dan panitia dipisah.
- Panitia tidak bisa melihat setting SMTP.
- Panitia hanya bisa check-in.
- Gunakan CSRF protection.
- Gunakan rate limit untuk endpoint check-in.
- Simpan log aktivitas penting.

---

## 21. Mode Operasional Saat Acara

### 21.1 Mode Online

Cocok jika internet stabil.

```text
Server online/VPS
Panitia scan pakai HP
Data masuk real-time ke server
```

Kelebihan:

- Bisa diakses dari mana saja.
- Data langsung aman di server.
- Email dan dashboard berjalan normal.

Kekurangan:

- Bergantung internet lokasi.

### 21.2 Mode Lokal

Cocok jika lokasi seminar internetnya tidak stabil.

```text
Laptop panitia jadi server lokal
Router Wi-Fi lokal
HP panitia connect ke Wi-Fi yang sama
Scanner akses IP laptop
```

Contoh akses:

```text
http://192.168.1.10:8000/panitia/scanner/1
```

Kelebihan:

- Check-in tetap cepat walaupun internet buruk.
- Tidak bergantung hosting.

Kekurangan:

- Email sebaiknya dikirim sebelum acara.
- Data harus dibackup setelah acara.

Rekomendasi final:

```text
Email kartu dikirim sebelum acara dari server online.
Saat hari acara, sistem check-in bisa dijalankan online atau lokal.
```

---

## 22. Strategi Mengurangi Antrean

Gunakan beberapa scanner sekaligus.

Contoh:

```text
Pintu masuk
├── Scanner 1
├── Scanner 2
├── Scanner 3
└── Scanner 4
```

Aturan lapangan:

1. Peserta wajib membuka kartu QR sebelum mendekati meja check-in.
2. Buat jalur antrean lurus.
3. Sediakan satu meja bantuan untuk peserta yang QR-nya bermasalah.
4. Scanner utama jangan menangani pencarian manual.
5. Peserta tanpa QR diarahkan ke meja bantuan.
6. Tampilkan papan instruksi: "Siapkan QR Code Anda".

Estimasi:

```text
1 scanner = ±5-8 peserta/menit
4 scanner = ±20-32 peserta/menit
```

Dengan 300 peserta, check-in bisa selesai sekitar 10-15 menit jika peserta sudah siap membuka QR.

---

## 23. Tahapan Pengembangan

### Tahap 1 — MVP

Target: sistem bisa dipakai untuk seminar nyata.

Fitur:

- Login admin.
- Login panitia.
- CRUD event.
- Import peserta Excel.
- Generate token QR.
- Generate kartu PDF.
- Kirim email kartu.
- Scanner QR.
- Catat kehadiran.
- Export laporan Excel.

Estimasi modul:

```text
Admin
Panitia
Event
Peserta
Ticket
Scanner
Email
Laporan
```

### Tahap 2 — SMTP Manager

Fitur:

- Multi SMTP account.
- SMTP auto-switch.
- Hitung limit daily/monthly/hourly.
- Retry email gagal.
- Monitoring email queue.
- Test SMTP.
- Waiting quota.

### Tahap 3 — Optimasi Event

Fitur:

- Dashboard real-time.
- Grafik check-in.
- Mode lokal.
- Backup code.
- Manual verification.
- Export kartu per kelas.
- Cetak kartu massal.

### Tahap 4 — Advanced

Fitur:

- Multi event.
- Template kartu custom.
- Sertifikat otomatis.
- QR untuk konsumsi.
- QR untuk doorprize.
- API webhook.
- Realtime broadcast dengan Laravel Reverb.

---

## 24. Package Laravel yang Dibutuhkan

Install package:

```bash
composer require laravel/breeze
composer require inertiajs/inertia-laravel
composer require maatwebsite/excel
composer require simplesoftwareio/simple-qrcode
composer require barryvdh/laravel-dompdf
composer require spatie/laravel-permission
composer require spatie/laravel-activitylog
```

NPM:

```bash
npm install @inertiajs/vue3
npm install html5-qrcode
npm install chart.js
npm install sweetalert2
```

---

## 25. Contoh Environment

```env
APP_NAME=SeminarGate
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=seminargate
DB_USERNAME=root
DB_PASSWORD=

QUEUE_CONNECTION=database

MAIL_MAILER=smtp
MAIL_HOST=
MAIL_PORT=587
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=no-reply@domainkamu.com
MAIL_FROM_NAME="SeminarGate"
```

Catatan:
- Untuk multi SMTP, konfigurasi utama disimpan di database.
- `.env` hanya untuk fallback atau testing.

---

## 26. Rekomendasi SMTP

### 26.1 Brevo

Cocok untuk:

- Pengiriman kartu check-in massal.
- Event kecil sampai menengah.
- Kebutuhan gratis 300 email per hari.

Kelebihan:

- Free plan cukup besar untuk banyak seminar kampus.
- Mendukung transactional email.
- Bisa menggunakan SMTP relay/API.
- Cocok untuk pemula.

Kekurangan:

- Ada limit harian di free plan.
- Perlu pengaturan sender dan domain agar lebih stabil.

### 26.2 SMTP2GO

Cocok untuk:

- Backup SMTP.
- Pengiriman email transactional.
- Testing dan event kecil.

Kelebihan:

- Free plan tersedia.
- Mendukung SMTP relay.
- Ada monitoring email.
- Mendukung SPF/DKIM.

Kekurangan:

- Free plan lebih kecil.
- Ada limit hourly jika domain belum diverifikasi.
- Membutuhkan email domain kerja untuk pendaftaran.

### 26.3 Rekomendasi Praktis

Untuk MVP:

```text
SMTP utama   : Brevo
SMTP backup  : SMTP2GO
SMTP testing : Mailtrap
```

Untuk event besar:

```text
Gunakan domain resmi + Brevo paid / SMTP2GO paid.
```

---

## 27. Strategi Pengiriman Email Peserta

### 27.1 Jika Peserta 100

```text
Cukup Brevo free.
Kirim semua dalam 1 hari.
```

### 27.2 Jika Peserta 300

```text
Cukup Brevo free.
Kirim semua dalam 1 hari.
```

### 27.3 Jika Peserta 500

```text
Hari H-3: 300 email via Brevo.
Hari H-2: 200 email via Brevo setelah reset atau SMTP2GO backup.
```

### 27.4 Jika Peserta 1000

```text
Gunakan kombinasi:
- Brevo
- SMTP2GO
- pengiriman bertahap 3-4 hari sebelum acara
- atau gunakan SMTP paid
```

Rekomendasi terbaik:

```text
Jangan kirim semua email pada hari acara.
Kirim kartu minimal H-2 atau H-1.
```

---

## 28. Laporan yang Harus Ada

### 28.1 Laporan Peserta

Kolom:

```text
NIM
Nama
Email
Prodi
Kelas
Status Ticket
Status Email
Status Hadir
```

### 28.2 Laporan Kehadiran

Kolom:

```text
No
NIM
Nama
Prodi
Kelas
Waktu Check-in
Metode Check-in
Petugas
Status
```

### 28.3 Laporan Email

Kolom:

```text
No
Nama
Email
Provider SMTP
Status
Attempts
Waktu Kirim
Error
```

---

## 29. Risiko dan Solusi

| Risiko | Solusi |
|---|---|
| Email masuk spam | Setup SPF, DKIM, DMARC, gunakan subject jelas |
| Peserta tidak membuka email | Kirim H-2, kirim reminder, sediakan meja bantuan |
| QR disebarkan ke orang lain | Token hanya sekali pakai, tampilkan data nama saat scan |
| Internet lokasi buruk | Gunakan mode lokal |
| SMTP limit penuh | Queue + waiting_quota + auto-switch |
| Scan ganda | Unique index + validasi duplicate |
| Data Excel berantakan | Preview import + validasi error |
| Kamera HP tidak terbaca | Gunakan backup code |
| Peserta lupa kartu | Check-in manual dengan NIM/email |
| Server lambat saat acara | Gunakan index database dan halaman scanner ringan |

---

## 30. Roadmap Build

### Minggu 1

- Setup Laravel + Vue + Inertia.
- Auth admin/panitia.
- CRUD event.
- Database schema.
- Import peserta Excel.

### Minggu 2

- Generate token.
- Generate QR.
- Generate kartu PDF.
- Download kartu.
- Scanner QR.

### Minggu 3

- Email sending.
- Queue.
- SMTP account manager.
- Auto-switch SMTP.
- Monitoring mail jobs.

### Minggu 4

- Dashboard.
- Export laporan.
- Testing event dummy.
- Optimasi UI.
- Simulasi check-in dengan beberapa scanner.

---

## 31. Checklist MVP Siap Pakai

Sistem dianggap siap dipakai jika:

- [ ] Admin bisa login.
- [ ] Panitia bisa login.
- [ ] Admin bisa membuat event.
- [ ] Admin bisa import Excel.
- [ ] Sistem bisa validasi data import.
- [ ] Sistem bisa generate token unik.
- [ ] Sistem bisa generate QR.
- [ ] Sistem bisa generate kartu PDF.
- [ ] Sistem bisa kirim kartu via email.
- [ ] Sistem bisa scan QR.
- [ ] Sistem bisa menolak QR invalid.
- [ ] Sistem bisa menolak check-in ganda.
- [ ] Sistem bisa check-in manual.
- [ ] Admin bisa melihat dashboard hadir.
- [ ] Admin bisa export laporan.
- [ ] SMTP limit dihitung.
- [ ] Email gagal bisa dikirim ulang.
- [ ] Backup database tersedia sebelum acara.

---

## 32. Rekomendasi Final

Untuk sistem pertama, gunakan pendekatan berikut:

```text
Backend      : Laravel
Frontend     : Vue 3 + Inertia
UI           : Tailwind CSS
Database     : MySQL
QR Scanner   : html5-qrcode
QR Generator : simplesoftwareio/simple-qrcode
PDF          : laravel-dompdf
Import       : Laravel Excel
Email        : Laravel Mail + Queue
SMTP utama   : Brevo
SMTP backup  : SMTP2GO
```

Prioritas build:

```text
1. Import peserta
2. Generate QR token
3. Generate kartu check-in
4. Kirim email kartu
5. Scanner check-in
6. Dashboard laporan
7. SMTP failover
```

Keputusan penting:

```text
QR harus memakai token unik, bukan NIM.
Email harus dikirim lewat queue, bukan langsung dari request.
SMTP auto-switch harus berbasis kuota resmi, bukan bypass.
Check-in harus memakai transaksi database dan unique index.
```

---

## 33. Catatan Implementasi untuk AI Coding Assistant

Gunakan instruksi berikut jika project ini dikembangkan dengan AI coding assistant:

```text
Bangun aplikasi Laravel 12 + Vue 3 + Inertia + Tailwind bernama SeminarGate.
Aplikasi digunakan untuk manajemen check-in seminar berbasis QR Code.

Fitur utama:
1. Auth admin dan panitia.
2. CRUD event seminar.
3. Import peserta dari Excel dan XML.
4. Validasi data import.
5. Generate ticket peserta dengan token unik.
6. Generate QR Code berdasarkan token unik.
7. Generate kartu check-in PDF.
8. Kirim kartu check-in ke email peserta.
9. Multi SMTP account dengan auto-switch berdasarkan limit daily, monthly, dan hourly.
10. Queue email menggunakan database queue.
11. Scanner QR berbasis browser menggunakan html5-qrcode.
12. Validasi check-in:
   - token harus valid,
   - event harus aktif,
   - peserta belum pernah check-in,
   - ticket tidak revoked.
13. Catat attendance log.
14. Cegah check-in ganda dengan unique index.
15. Dashboard admin berisi total peserta, hadir, belum hadir, email terkirim, email gagal.
16. Export laporan kehadiran ke Excel/PDF.
17. UI clean modern menggunakan Tailwind.

Gunakan struktur folder:
- app/Actions
- app/Services
- app/Jobs
- app/Mail
- app/Imports
- app/Models
- resources/js/Pages/Admin
- resources/js/Pages/Panitia

Gunakan token QR random dan signature.
Jangan gunakan NIM sebagai isi QR.
Simpan password SMTP secara terenkripsi.
Jangan hardcode limit SMTP di source code.
```

---

## 34. Versi MVP yang Disarankan

Jika ingin cepat dibangun, mulai dari versi ini:

```text
MVP SeminarGate v1
```

Isi MVP:

```text
- Admin login
- Panitia login
- Event
- Import Excel
- Generate QR
- Generate kartu PDF
- Kirim email via 1 SMTP
- Scanner QR
- Attendance log
- Export Excel
```

Setelah MVP berjalan, lanjut ke:

```text
v1.1 Multi SMTP + auto-switch
v1.2 Dashboard realtime
v1.3 Mode lokal/offline event
v1.4 Sertifikat otomatis
```

---

## 35. Referensi Provider SMTP

Periksa ulang limit provider sebelum implementasi produksi karena kebijakan dapat berubah.

- Brevo Help Center: Free plan menyediakan 300 email per hari dan reset harian.
- Brevo Pricing Help: Free plan mencakup 300 email harian dan penyimpanan kontak.
- SMTP2GO Pricing FAQ: Free account menyediakan 1.000 email per bulan, 200 email per hari, dan 25 email per jam sebelum domain sender diverifikasi.
