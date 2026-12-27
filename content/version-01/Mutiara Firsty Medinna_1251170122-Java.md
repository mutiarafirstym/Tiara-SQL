---
date: 2026-12-28 T09:00:00+07:00
title: "Java I/O Streams (I/O Streams, FileInputStream, FileOutputStream, BufferedReader, BufferedWriter)"
group: "Java"
sorts: 1
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh I/O Streams pada Java"

Date
---

## General
### I/O Streams
- I/O Streams (Input/Output) dipakai untuk membaca dan menulis data. Beda dengan file yang hanya mengurus informasi dari file, stream membaca dan menulis isinya. Ada 2 jenis stream: byte stream unutuk data biner dan character stream untuk teks.
  
### FileInputStream
- Untuk membaca data file sebagai byte. `read()` yaitu untuk mengembalikan -1 jika data sudah habis

### FileOutputStream
- Menulis data byte ke file, isi file lama ditimpa dan berikan `true` sebagai argumen yang kedua

### BufferedReader
- Yaitu untuk membaca teks dengan buffer secara lebih cepat, dan bisa membaca perbaris dengan `readLine(), biasanya dipasangkan dengan `FileReader`

### BufferedWriter
- Untuk menulis teks dengan buffer. `newLine()` membuat baris baru, biasanya dipasangkan dengan `FileWriter`

## Attribute
- `read()`:	Membaca satu byte atau karakter
- `write()`: Menulis data
- `readLine()`:	Membaca satu baris
- `newLine()`: Membuat baris baru
- `flush()`: Mengosongkan buffer ke tujuan
- `try`: Mencoba untuk menjalankan kode
- `catch: Membenarkan yang error
- `close()`: Menutup stream


## Example

### I/O Streams
#### Code Snipet 1: Menulis byte, sebagai output stream
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (OutputStream out = new FileOutputStream("a.txt")) {
            out.write(65); // huruf A
        }
    }
}
```
#### Code Snipet 2: Menulis lalu membaca byte
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("a.txt")) {
            w.write("Halo");
        }
        try (InputStream in = new FileInputStream("a.txt")) {
            System.out.println((char) in.read()); // H
        }
    }
}
}
```
#### Code Snipet 3: Menulis teks (character stream)
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("b.txt")) {
            w.write("Belajar Java");
        }
        System.out.println("Selesai");
    }
}
```
#### Code Snipet 4: Membaca teks (character stream)
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("b.txt")) {
            w.write("Java");
        }
        try (Reader r = new FileReader("b.txt")) {
            int c;
            while ((c = r.read()) != -1) System.out.print((char) c);
        }
    }
}
```
#### Code Snipet 5: Menangani yang error dengan try dan catch
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("in.txt")) {
            w.write("Java");
        }
        try (FileInputStream in = new FileInputStream("in.txt")) {
            System.out.println((char) in.read()); // J
        }
    }
}
}
```
### FileInputStream
#### Code Snipet 1: Membaca satu byte
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("in.txt")) {
            w.write("Java");
        }
        try (FileInputStream in = new FileInputStream("in.txt")) {
            System.out.println((char) in.read()); // J
        }
    }
}
```
#### Code Snipet 2: Membaca sampai file akhir
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("in.txt")) {
            w.write("Halo dunia");
        }
        try (FileInputStream in = new FileInputStream("in.txt")) {
            int i;
            while ((i = in.read()) != -1) System.out.print((char) i);
        }
    }
}
```
#### Code Snipet 3: Membaca ke dalam array
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("in.txt")) {
            w.write("Halo");
        }
        try (FileInputStream in = new FileInputStream("in.txt")) {
            byte[] data = new byte[100];
            int n = in.read(data);
            System.out.println(new String(data, 0, n));
        }
    }
}
```
#### Code Snipet 4: Menghitung jumlah byte
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("in.txt")) {
            w.write("12345");
        }
        try (FileInputStream in = new FileInputStream("in.txt")) {
            System.out.println(in.readAllBytes().length); // 5
        }
    }
}
```
#### Code Snipet 5: Melewati beberapa byte
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("in.txt")) {
            w.write("12345");
        }
        try (FileInputStream in = new FileInputStream("in.txt")) {
            System.out.println(in.readAllBytes().length); // 5
        }
    }
}
```
### FileOutputSystem
#### Code Snipet 1: Menulis teks sebagai byte
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileOutputStream out = new FileOutputStream("out.txt")) {
            out.write("Halo".getBytes());
        }
    }
}
```
#### Code Snipet 2: Menulis 1 byte
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileOutputStream out = new FileOutputStream("out.txt")) {
            out.write(66); // huruf B
        }
    }
}
```
#### Code Snipet 3: `interface` class
```
interface class Printer {
  void cetak() {}
}
class PrinterKu implements Printer {
  @override
  void cetak() => print('Mencetak');
}

void main() {
  PrinterKu().cetak();
}
```
#### Code Snipet 4: `final` class
```
final class Akun {
  final String pemilik;
  Akun(this.pemilik);
}

void main() {
  print(Akun('Budi').pemilik);
}
```
#### Code Snipet 5: `mixin` class
```
mixin class Berenang {
  void renang() => print('Berenang');
}
class Bebek with Berenang {}

void main() {
  Bebek().renang();
}
```
## Security and Privacy
- Class modifiers membatasi cara kode untuk dipakai, tetapi tidak mengenkripsi data atau melindunginya

## Technical Summary
- Switch expression harus semua kemungkinan tertangani (exhaustive)
- Sealed class sifatnya abstrak
- Menambah subclass pada sealed class membuat switch yang belum menanganinya menjadi error.


## Spesifications

## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Dart 3+ | Didukung | 
| Dart 2 | Tidak didukung | 
| Flutter | Didukung jika memakai Dart 3+ | 

## Reference
- W3Schools. (n.d.). Dart switch expressions. https://www.w3schools.com/dart/dart_switch_expressions.php
- W3Schools. (n.d.). Dart sealed classes. https://www.w3schools.com/dart/dart_sealed_classes.php
- W3Schools. (n.d.). Dart class modifiers. https://www.w3schools.com/dart/dart_class_modifiers.php







