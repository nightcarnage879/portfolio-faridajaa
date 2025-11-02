# Setup EmailJS untuk Form Contact

Form contact Anda sudah dikonfigurasi untuk menggunakan EmailJS. Ikuti langkah-langkah berikut untuk mengaktifkan pengiriman email:

## Langkah 1: Buat Akun EmailJS

1. Kunjungi website EmailJS: https://www.emailjs.com/
2. Klik **Sign Up** dan buat akun gratis
3. Verifikasi email Anda

## Langkah 2: Tambahkan Email Service

1. Setelah login, masuk ke dashboard EmailJS
2. Klik **Add New Service** di bagian "Email Services"
3. Pilih penyedia email yang Anda gunakan:
   - **Gmail** (direkomendasikan)
   - **Outlook**
   - Atau penyedia lain
4. Ikuti instruksi untuk menghubungkan email Anda
5. **Catat Service ID** yang diberikan (contoh: `service_xxxxx`)

## Langkah 3: Buat Email Template

1. Di dashboard EmailJS, klik **Email Templates**
2. Klik **Create New Template**
3. Isi template dengan informasi berikut:

**Template Name:** Contact Form Message

**Subject:** 
```
Pesan Baru dari Portfolio: {{subject}}
```

**Content:**
```
Anda menerima pesan baru dari portfolio website:

Nama: {{from_name}}
Email: {{from_email}}
Subject: {{subject}}

Pesan:
{{message}}

---
Dikirim dari Portfolio Website
```

4. Klik **Save**
5. **Catat Template ID** yang diberikan (contoh: `template_xxxxx`)

## Langkah 4: Dapatkan Public Key

1. Di dashboard EmailJS, klik **Account** atau **Integration**
2. Cari bagian **Public Key** atau **API Keys**
3. **Salin Public Key** Anda (contoh: `xxxxx_xxxxxxxxxx`)

## Langkah 5: Update Kode JavaScript

Buka file `script.js` dan ganti nilai berikut di baris 265, 297:

```javascript
// Baris 265 - Ganti dengan Public Key Anda
emailjs.init("YOUR_PUBLIC_KEY");

// Baris 297 - Ganti dengan Service ID dan Template ID Anda
emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', formData)
```

### Contoh setelah diganti:

```javascript
// Baris 265
emailjs.init("abcd1234_xyz567890");

// Baris 297
emailjs.send('service_gmail123', 'template_abc456', formData)
```

## Langkah 6: Update Email Penerima (Opsional)

Di baris 285 pada file `script.js`, pastikan email penerima sudah benar:

```javascript
to_email: 'faridattar005@gmail.com' // Email ini akan menerima pesan
```

## Langkah 7: Test Form

1. Simpan semua perubahan
2. Buka website di browser
3. Isi form contact dan klik **Send Message**
4. Cek email Anda untuk memastikan pesan terkirim

## Troubleshooting

### Pesan tidak terkirim?
- Pastikan Public Key, Service ID, dan Template ID sudah benar
- Pastikan service email sudah terhubung dengan benar
- Cek console browser (F12) untuk melihat error
- Pastikan variabel template ({{from_name}}, dll) sesuai dengan yang ada di template

### Error di console?
- Pastikan script EmailJS sudah dimuat (cek network tab di DevTools)
- Pastikan form memiliki id="contact-form"
- Pastikan semua field form memiliki name attribute

## Catatan Penting

- **Gratis**: EmailJS menyediakan plan gratis dengan 200 email/bulan
- **Keamanan**: Jangan commit Public Key, Service ID, dan Template ID ke repository public
- **Rate Limit**: Ada batasan pengiriman email per bulan pada plan gratis

## Alternatif Lain

Jika Anda memiliki backend server (Node.js, PHP, dll), Anda juga bisa:
- Membuat API endpoint sendiri untuk mengirim email
- Menggunakan service seperti Formspree, Netlify Forms, atau SendGrid

---

**Jika ada pertanyaan atau masalah, silakan hubungi support EmailJS atau cek dokumentasi mereka di https://www.emailjs.com/docs/**


