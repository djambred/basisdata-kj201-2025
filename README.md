# Business Requirements Document: Komponen
dan Layanan di Klinik

## 1. DOKTER
- **Deskripsi**: Profesional medis yang
bertanggung jawab untuk mendiagnosis dan
memberikan pengobatan pasien.
- **Fungsi**: Menganalisis gejala, melakukan
pemeriksaan fisik, dan merancang rencana
perawatan.

## 2. PERAWAT
- **Deskripsi**: Karyawan kesehatan yang
membantu dokter dan asisten medis dalam
menjalankan pengobatan.
- **Fungsi**: Melakukan pekerjaan
terapeutik, administratif, dan memantau
kondisi pasien.

## 3. PASIEN
- **Deskripsi**: Orang yang mencari
perawatan medis atau kesehatan dari dokter
dan perawat.
- **Fungsi**: Mungkin datang untuk
pemeriksaan rutin, mengobati penyakit
tertentu, atau melakukan operasi.

## 4. OBAT
- **Deskripsi**: Bahan kimia yang digunakan
dalam pengobatan medis.
- **Fungsi**: Dapat berupa tablet, ampul,
suplemen, dan berbagai bentuk lainnya.

## 5. PAYMENT
- **Deskripsi**: Proses pembayaran biaya
perawatan medis oleh pasien atau asuransi
kesehatan.
- **Fungsi**: Mungkin mencakup biaya dokter,
obat-obatan, pemeriksaan, dan layanan
lainnya.

## 6. INVOICE
- **Deskripsi**: Dokumen resmi yang
mengandung informasi detail tentang jumlah
tagihan yang harus dibayar oleh pasien.
- **Fungsi**: Biasanya diterbitkan setelah
prosedur atau pengobatan selesai.

## 7. STOK OBAT
- **Deskripsi**: Persediaan dan manajemen
inventaris obat di klinik.
- **Fungsi**: Memastikan ada stok yang
mencukupi untuk memenuhi kebutuhan pasien,
serta melakukan pemesanan tambahan jika stok
mulai menipis.

## Kesimpulan
Setiap elemen ini bekerja secara kolaboratif
dalam sistem klinik untuk memberikan layanan
kesehatan berkualitas dan efisien bagi
pasien.

# TIPE KOLOM UMUM 
- id()
- bigIncrements()
- increments()
- string()
- text()
- longText()
- integer()
- bigInteger()
- tinyInteger()
- boolean()
- float()
- decimal()
- date()
- dateTime()
- time()
- timestamp()
- binary()
- json()
- uuid()
- ipAddress()
- macAddress()
- enum ()

# MODIFIER
- unique()
- nullable()
- index()
- unsigned()
- onDelete()
- softDelete()

# FK
- $table->primary('id');
- $table->foreignId('user_id')->constrained();