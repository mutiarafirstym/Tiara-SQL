---
date: 2026-12-28 T09:00:00+07:00
title: "Node.js Child Process, Cluster, dan Worker Threads pada Node.js"
group: "Node.js"
sorts: 1
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh Child Process, Cluster, dan Worker Threads pada Node.js"
---
Date
---

## General
### Child Process Module
- Modul untuk menjalankan proses lain dari program Node.js, misalnya perintah sistem atau file JavaScript lain
  
### Cluster Module
- Node.js secara bawaan berjalan single-threaded. Cluster membuat beberapa proses worker agar aplikasi bisa memakai banyak inti CPU, dan worker dapat berbagi port server yang sama.
  
### Worker Threads
- Menjalankan JavaScript secara paralel di beberapa thread. Cocok untuk perhitungan berat agar thread utama tidak terhambat.

## Attribute
- `exec()` / `execFile()`: Menjalankan perintah dan menampung hasilnya
- `spawn()`:	Menjalankan proses dengan output bertahap
- `fork()`: Proses Node.js baru dengan jalur pesan
- `cluster.isPrimary`:	Mengecek proses utama
- `cluster.fork()`	Membuat worker
- `new Worker()`: Membuat worker thread
- `postMessage()`:	Mengirim pesan antar thread


## Example

### Child Process Module 
#### Code Snipet 1: `exec()`: menjalankan perintah
```
const { exec } = require('child_process');

exec('node --version', (err, stdout) => {
  if (err) throw err;
  console.log(stdout);
});
```
#### Code Snipet 2: `execFile()` menjalankan program tanpa shell
```
const { execFile } = require('child_process');

execFile('node', ['--version'], (err, stdout) => {
  if (err) throw err;
  console.log(stdout);
});
```
#### Code Snipet 3: `spawn()` menerima output secara bertahap
```

```
#### Code Snipet 4: `close` untuk melihat kode keluar
```
const { spawn } = require('child_process');

const child = spawn('node', ['-e', 'process.exit(0)']);
child.on('close', (code) => console.log(`Selesai dengan kode ${code}`));
```
#### Code Snipet 5: `fork() proses Node.js baru yang bisa bertukar pesan`
```
const { fork } = require('child_process');

if (process.argv[2] === 'anak') {
  process.send('Halo dari anak');
  process.disconnect();
} else {
  const child = fork(__filename, ['anak']);
  child.on('message', (pesan) => console.log(pesan));
}
```
### Cluster Module
#### Code Snipet 1: Membuat 1 worker
```
const cluster = require('cluster');

if (cluster.isPrimary) {
  cluster.fork();
} else {
  console.log('Saya worker');
  process.exit();
}
```
#### Code Snipet 2: Membuat beberapa worker
```
const cluster = require('cluster');

if (cluster.isPrimary) {
  for (let i = 0; i < 3; i++) cluster.fork();
} else {
  console.log(`Worker ${process.pid}`);
  process.exit();
}
```
#### Code Snipet 3: Mengetahui worker selesai
```
const cluster = require('cluster');

if (cluster.isPrimary) {
  cluster.fork();
  cluster.on('exit', (worker) => console.log(`Worker ${worker.id} selesai`));
} else {
  process.exit();
}
```
#### Code Snipet 4: Mengirim pesan dari worker
```
const cluster = require('cluster');

if (cluster.isPrimary) {
  const worker = cluster.fork();
  worker.on('message', (pesan) => {
    console.log(pesan);
    worker.kill();
  });
} else {
  process.send('Halo dari worker');  
}
```
#### Code Snipet 5: Server yang berbagi dengan port
```const cluster = require('cluster');

const http = require('http');

if (cluster.isPrimary) {
  cluster.fork();
  cluster.fork();
} else {
  http.createServer((req, res) => res.end(`Worker ${process.pid}`)).listen(3000);
}
```
### Worker Threads
#### Code Snipet 1: Membuat worker thread
```
const { Worker, isMainThread } = require('worker_threads');

if (isMainThread) {
  new Worker(__filename);
} else {
  console.log('Halo dari thread');
}
```
#### Code Snipet 2: Mengirim pesan dari thread utama
```
const { Worker, isMainThread, parentPort, workerData } = require('worker_threads');

if (isMainThread) {
  new Worker(__filename).on('message', (pesan) => console.log(pesan));
} else {
  parentPort.postMessage('Selesai');
}
```
#### Code Snipet 3: Mengirim data dengan workerData
```
const { Worker, isMainThread, parentPort, workerData } = require('worker_threads');

if (isMainThread) {
  new Worker(__filename, { workerData: 'Budi' });
} else {
  console.log(`Halo ${workerData}`);
}
```
#### Code Snipet 4: Perhitungan di worker
```
const { Worker, isMainThread, parentPort, workerData } = require('worker_threads');

if (isMainThread) {
  new Worker(__filename, { workerData: 100 })
    .on('message', (hasil) => console.log(hasil)); // 5050
} else {
  let total = 0;
  for (let i = 1; i <= workerData; i++) total += i;
  parentPort.postMessage(total);
}
```
#### Code Snipet 5: Komunikasi dua arah
```
const { Worker, isMainThread, parentPort, workerData } = require('worker_threads');

if (isMainThread) {
  const worker = new Worker(__filename);
  worker.on('message', (pesan) => console.log(pesan));
  worker.postMessage('Ping');
} else {
  parentPort.once('message', (pesan) => parentPort.postMessage(`${pesan} - Pong`));
}
```

## Security and Privacy
- Jangan memasukkan input pengguna langsung ke exec() karena bisa terjadi command injection.

## Technical Summary
- Child Process dan Cluster memakai proses terpisah dengan memori masing-masing.
- Worker Threads berjalan dalam satu proses dan bisa berbagi memori.

## Spesifications
- Bahasa: Node.js atau lebih baru


## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Node.js | Didukung | 
| Browser | Tidak tersedia | 


## Reference
- W3Schools. (n.d.). Node.js child process module. https://www.w3schools.com/nodejs/nodejs_child_process.asp
- W3Schools. (n.d.). Node.js cluster module. https://www.w3schools.com/nodejs/nodejs_cluster.asp
- W3Schools. (n.d.). Node.js worker threads module. https://www.w3schools.com/nodejs/nodejs_worker_threads.asp




