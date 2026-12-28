---
date: 2026-12-28 T09:00:00+07:00
title: "CSS Colors & CSS Gradients"
group: "CSS"
sorts: 1
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh Colors (advanced) & gradient pada CSS"
---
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
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileOutputStream out = new FileOutputStream("out.txt", true)) {
            out.write(" tambahan".getBytes());
        }
    }
}
```
#### Code Snipet 4: Menulis beberapa baris
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileOutputStream out = new FileOutputStream("baris.txt")) {
            out.write("Satu\nDua\n".getBytes());
        }
    }
}
```
#### Code Snipet 5: Menyalin file
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("asal.txt")) {
            w.write("Isi file");
        }
        try (FileInputStream in = new FileInputStream("asal.txt");
             FileOutputStream out = new FileOutputStream("salinan.txt")) {
            int b;
            while ((b = in.read()) != -1) out.write(b);
        }
    }
}
```
### BufferedReader
#### Code Snipet 1: Membaca 1 baris
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("br.txt")) {
            w.write("Baris satu");
        }
        try (BufferedReader br = new BufferedReader(new FileReader("br.txt"))) {
            System.out.println(br.readLine());
        }
    }
}
```
#### Code Snipet 2: Membaca semua baris
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("br.txt")) {
            w.write("A\nB\nC");
        }
        try (BufferedReader br = new BufferedReader(new FileReader("br.txt"))) {
            String line;
            while ((line = br.readLine()) != null) System.out.println(line);
        }
    }
}
```
#### Code Snipet 3: Menghitung jumlah baris
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("br.txt")) {
            w.write("A\nB\nC");
        }
        try (BufferedReader br = new BufferedReader(new FileReader("br.txt"))) {
            System.out.println(br.lines().count()); // 3
        }
    }
}
```
#### Code Snipet 4: Membaca satu karakter
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("br.txt")) {
            w.write("Java");
        }
        try (BufferedReader br = new BufferedReader(new FileReader("br.txt"))) {
            System.out.println((char) br.read()); // J
        }
    }
}
```
#### Code Snipet 5: Membaca input keyboard
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        System.out.print("Nama: ");
        System.out.println("Halo " + br.readLine());
    }
}
```
### BufferedWriter
#### Code Snipet 1: Menulis teks
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (BufferedWriter bw = new BufferedWriter(new FileWriter("bw.txt"))) {
            bw.write("Halo");
        }
    }
}
```
#### Code Snipet 2: Menulis beberapa baris dengan `newLine()`
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (BufferedWriter bw = new BufferedWriter(new FileWriter("bw.txt"))) {
            bw.write("Baris satu");
            bw.newLine();
            bw.write("Baris dua");
        }
    }
}
```
#### Code Snipet 3: Menambahkan isi
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (BufferedWriter bw = new BufferedWriter(new FileWriter("bw.txt", true))) {
            bw.newLine();
            bw.write("Baris tambahan");
        }
    }
}
```
#### Code Snipet 4: Menulis isi array
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        String[] buah = {"Apel", "Mangga"};
        try (BufferedWriter bw = new BufferedWriter(new FileWriter("buah.txt"))) {
            for (String b : buah) {
                bw.write(b);
                bw.newLine();
            }
        }
    }
}
```
#### Code Snipet 5: Memakai flush() untuk mengosongkan buffer ke tujuan
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (BufferedWriter bw = new BufferedWriter(new FileWriter("bw.txt"))) {
            bw.write("Disimpan sekarang");
            bw.flush(); // isi buffer langsung ditulis
        }
    }
}
```

## Security and Privacy
- Jangan memakai nama file dari pengguna tanpa diperiksa terlebih dahulu.
- Jangan menyimpan kata sandi di file teks biasa.

## Technical Summary
- `try-with-resources` yaitu untuk menutup stream secara otomatis.
- Gunakan byte stream untuk data biner dan character stream untuk teks.

## Spesifications
- Bahasa: Java 9 atau lebih baru
- Paket: `java.io`

## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Windows, macOS, Linux | Didukung melalui JVM| 
| Compiler online | Akses file bisa dibatasi | 


## Reference
- W3Schools. (n.d.). Java I/O streams. https://www.w3schools.com/java/java_io_streams.asp
- W3Schools. (n.d.). Java FileInputStream. https://www.w3schools.com/java/java_fileinputstream.asp
- W3Schools. (n.d.). Java FileOutputStream. https://www.w3schools.com/JAVA/java_fileoutputstream.asp
- W3Schools. (n.d.). Java BufferedReader. https://www.w3schools.com/java/java_bufferedreader.asp
- W3Schools. (n.d.). Java BufferedWriter methods. https://www.w3schools.com/java/java_ref_bufferedwriter.asp





