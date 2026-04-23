# React Routing dan Form Lab

## Overview

Lab ini mendemonstrasikan implementasi konsep dasar React menggunakan:

* React Router (Routing sisi client)
* Controlled Components (Penanganan Form)
* Validasi Form
* Manajemen State dengan Hooks

Project ini berfokus pada pembuatan aplikasi multi-halaman sederhana dengan form interaktif dan validasi input.

---

## Tujuan Pembelajaran

Setelah menyelesaikan lab ini, konsep berikut dapat dipahami:

* Mengimplementasikan routing menggunakan React Router
* Mengelola input form menggunakan `useState`
* Membuat form terkontrol (controlled components)
* Melakukan validasi input pengguna
* Menangani submit form dan menampilkan data secara dinamis

---

## Setup Project

Membuat project:

```id="dmp4pz"
npx create-react-app react-routing-forms
cd react-routing-forms
npm install react-router-dom
npm start
```

---

## Struktur Project

```id="qv1t6u"
src/
├── components/
│   ├── Home.js
│   ├── About.js
│   ├── Contact.js
│   ├── Form.js
├── App.js
├── index.js
```

---

## Fitur yang Diimplementasikan

### 1. Routing — React Router

Aplikasi ini:

* Menggunakan `BrowserRouter`, `Routes`, dan `Route`
* Menyediakan navigasi antar halaman:

  * Home
  * About
  * Contact
  * Form
* Menggunakan `Link` untuk berpindah halaman tanpa reload

---

### 2. Form Handling — Controlled Components

Form yang dibuat:

* Menggunakan `useState` untuk mengelola input:

  * name
  * email
  * message
* Memperbarui state menggunakan `onChange`
* Menangani submit menggunakan `onSubmit`

---

### 3. Validasi Form

Validasi yang diterapkan:

* Name tidak boleh kosong
* Email harus mengandung "@"
* Message tidak boleh kosong

Jika tidak valid:

* Pesan error ditampilkan di bawah input
* Form tidak akan disubmit

---

### 4. Submit Form

Jika semua input valid:

* Data akan ditampilkan di console browser menggunakan `console.log()`

Contoh output:

```id="89h3n5"
{
  name: "yuna",
  email: "yyy@gmail.com",
  message: "hello"
}
```

---

## Output yang Diharapkan

### Kondisi Awal

Semua field form masih kosong

---

### Kondisi Validasi

Pesan error muncul jika:

* Field kosong
* Email tidak valid

Contoh:

```id="1q8ozm"
Name wajib diisi
Email tidak valid
Message wajib diisi
```

---

### Setelah Submit Berhasil

Output di console:

```id="v6k7bc"
{ name: "yuna", email: "yyy@gmail.com", message: "hello" }
```

---

## Menjalankan Project

```id="jbn6o5"
npm install
npm start
```

---

## Checklist Validasi

### Routing

✔ Navigasi berjalan dengan baik
✔ Halaman berpindah tanpa reload

### Form Handling

✔ useState digunakan
✔ Input terhubung dengan state

### Validasi

✔ Error ditampilkan saat input salah
✔ Input tidak valid tidak bisa disubmit

### Submit

✔ Data muncul di console
✔ Hanya submit jika valid

---

## Kendala yang Dihadapi

* Memahami struktur React Router
* Mengelola banyak state dalam form
* Membuat validasi yang tepat
* Mencegah form submit saat data tidak valid

---

## Solusi

* Menggunakan `react-router-dom` untuk routing
* Menggunakan `useState` untuk mengelola data form
* Membuat fungsi validasi
* Menggunakan kondisi untuk mengontrol submit

---

## Teknologi yang Digunakan

* React
* JavaScript (ES6)
* React Router DOM
* Create React App

---

## Author

Yuna
