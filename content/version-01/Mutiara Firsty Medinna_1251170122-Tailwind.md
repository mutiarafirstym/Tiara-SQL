---
date: 2026-12-28 T09:00:00+07:00
title: "Letter Spacing (Tracking) dan Line Height (Leading"
group: "Tailwind"
sorts: 1
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh tracking dan leading pada Tailwind CSS v2"
---

## General
### Letter Spacing (Tracking)
- Yaitu untuk mengatur jarak antarhuruf. Mulai dari yang paling rapat (tracking-tighter) hingga paling renggang (tracking-widest)
### Line Height (Leading)
- Untuk mengatur tinggi baris, ada dua jenis yaitu Relatif (leading-none sampai leading-loose) yang mengikuti ukuran font dan Tetap (leading-3 sampai leading-10) yang tidak bergantung pada ukuran font
## Attribute
 Class | CSS |
 | --- | --- | 
| tracking-tighter | letter-spacing: -0.05em |
| tracking-tight | letter-spacing: -0.025em |
| tracking-normal |	letter-spacing: 0em |
| tracking-wide | letter-spacing: 0.025em |
| tracking-wider | letter-spacing: 0.05em |
| tracking-widest |	letter-spacing: 0.1em |
| leading-none| line-height: 1 |
| leading-tight	| line-height: 1.25 |
| leading-snug | line-height: 1.375 |
| leading-normal | line-height: 1.5 |
| leading-relaxed |	line-height: 1.625 |
| leading-loose	| line-height: 2 |
| leading-3	| line-height: .75rem |
| leading-4	| line-height: 1rem |
| leading-5	| line-height: 1.25rem |
| leading-6 | line-height: 1.5rem |
| leading-7	| line-height: 1.75rem |
| leading-8	| line-height: 2rem |
| leading-9 | line-height: 2.25rem |
| leading-10 | line-height: 2.5rem |
## Example
### Letter Spacing (Tracking)
#### Code Snipet 1: huruf dirapatkan
```
<p class="tracking-tighter">Halo Tailwind</p>
<p class="tracking-tight">Halo Tailwind</p>
```
#### Code Snipet 2: Jarak normal
```
<p class="tracking-normal">Halo Tailwind</p>;
```
#### Code Snipet 3: Huruf direnggangkan
```
<p class="tracking-wide">Halo Tailwind</p>
<p class="tracking-wider">Halo Tailwind</p>
<p class="tracking-widest">Halo Tailwind</p>
```
#### Code Snipet 4: Judul huruf besar
```
<h1 class="text-2xl font-bold uppercase tracking-widest">Pengumuman</h1>
```
#### Code Snipet 5: Berubah tergantung lebar layar
```
<p class="tracking-tight md:tracking-wide">Ubah lebar browser</p>
```
### Line Height (Leading)
#### Code Snipet 1: Jarak baris rapat
```
<p class="w-64 leading-none">Belajar Tailwind itu seru. Teks ini sengaja dibuat agak panjang supaya jarak antarbarisnya terlihat.</p>
```
#### Code Snipet 2: Jarak baris normal
```
<p class="w-64 leading-normal">Belajar Tailwind itu seru. Teks ini sengaja dibuat agak panjang supaya jarak antarbarisnya terlihat.</p>
```
#### Code Snipet 3: Jarak baris longgar
```
<p class="w-64 leading-loose">Belajar Tailwind itu seru. Teks ini sengaja dibuat agak panjang supaya jarak antarbarisnya terlihat.</p>
```
#### Code Snipet 4: Tinggi baris tetap
```
<p class="w-64 leading-10">Belajar Tailwind itu seru. Teks ini sengaja dibuat agak panjang supaya jarak antarbarisnya terlihat.</p>
```
#### Code Snipet 5: Jarak baris sama ukuran huruf diatur berubah bersama sesuai lebar layar
```
<p class="text-lg leading-snug md:text-xl md:leading-loose">Belajar Tailwind itu seru. Teks ini sengaja dibuat agak panjang supaya jarak antarbarisnya terlihat.</p>
```

## Security and Privacy
- Tidak ada dampak keamanan atau privasi yang khusus dari Tailwind ini

## Technical Summary
- Secara bawaan hanya varian responsif yang dibuat.
- Nilai baru bisa ditambahkan lewat letterSpacing dan lineHeight di tailwind.config.js.

## Spesifications
- Framework: Tailwind CSS v2


## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Tailwind CSS v2 | Class dasar tetap ada, konfigurasinya bisa berbeda | 
| Tailwind CSS v3 ke atas | Ada optimize table, tapi tidak mendukung | 
| CSS biasa  | Setara dengan letter-spacing dan line-height | 


## Reference
- Tailwind CSS. (n.d.). Letter spacing (Version 2). https://v2.tailwindcss.com/docs/letter-spacing
- Tailwind CSS. (n.d.). Line height (Version 2). https://v2.tailwindcss.com/docs/line-height


