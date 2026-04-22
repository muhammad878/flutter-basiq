# Jawaban Tugas Latihan 1

1. **Bagaimana cara membuat project Flutter menggunakan terminal/cmd?**
Menggunakan perintah: `flutter create nama_project_anda` lalu tekan Enter.

2. **Apa aturan dalam memberikan nama project pada Flutter?**
Nama project harus menggunakan huruf kecil semua. Bila terdiri lebih dari 1 kata, dipisahkan oleh karakter garis bawah (_underscore_).

3. **Apa saja folder yang secara khusus disiapkan oleh Flutter untuk menjalankan aplikasi pada platform tertentu?**
`android`, `ios`, `linux`, `macos`, `windows`, dan `web`.

4. **Apa fungsi dari folder .dart_tools dan .idea?**
- `.dart_tool`: Menyimpan konfigurasi _package_ buatan internal/generate dari Flutter yang digunakan saat runtime/build.
- `.idea`: Tempat file konfigurasi yang dibutuhkan oleh editor Android Studio beroperasi.

5. **Bagaimana cara membuka project Flutter menggunakan Visual Studio Code?**
Menuju direktori yang dibuat lewat cmd (contoh: `cd project_flutter_pertama`), selanjutnya jalankan `code .`. Atau via UI VS Code dengan tombol masuk ke Open Folder.

6. **Mengapa kita perlu memastikan Android SDK terinstall untuk menjalankan aplikasi Flutter di sistem operasi Android?**
Android SDK diperlukan untuk menyuntikkan/_compile_ kumpulan program native agar Flutter dapat dijalankan ke dalam _environment_ platform Android dengan alat simulator _virtual device_ bawaan.

7. **Apa langkah-langkah untuk mengatasi masalah "Android Toolchain error" pada perintah flutter doctor?**
Kita perlu menginstal Android Studio, membuka SDK Manager, mendownload _Android SDK Command-line Tools_, lalu menyetujui lisensi menggunakan perintah `flutter doctor --android-licenses`.

8. **Bagaimana cara menambahkan Android SDK Command-line tools melalui Android Studio?**
Pada Android Studio, buka "SDK Manager", menuju tab "SDK Tools", centang *Android SDK Command-line Tools (latest)*, lalu apply dan ikuti instruksi download.

9. **Apa fungsi dari file .gitignore dalam struktur folder Flutter?**
Menyediakan aturan dan pengecualian atas folder atau file yang seharusnya tidak diikutsertakan dan diunggah ke dalam *repository Git*.

10. **Mengapa file pubspec.yaml sangat penting dalam pengembangan aplikasi Flutter?**
Karena fungsinya menangani pengelolaan library dependensi dari _repository_ pihak ketiga secara langsung, menata aset seperti font dan gambar, serta konfigurasi identitas dasar proyek.

11. **Apa yang dimaksud dengan widget dalam konteks Flutter?**
Sebutan bagi tiap elemen dan komponen antarmuka yang nampak maupun yang menyusun struktur _layout_ dalam Flutter. Singkatnya blok bangunan (building block).

12. **Bagaimana pewarisan (inheritance) digunakan dalam pembuatan widget Flutter?**
Kustomisasi Widget dibuat dengan cara mendeklarasikan `class` baru di mana pewarisannya (_extends_) menggunakan dasar `StatelessWidget` atau `StatefulWidget` dari _library_ bawaan Flutter.

13. **Apa peran widget MaterialApp dalam pembuatan aplikasi Flutter?**
Sebagai wadah/_root_ utama pembungkus material desain dan sistem kerangka untuk konfigurasi aplikasi seperti navigasi (home), penerapan _theme_, maupun pengaturan parameter lainnya.

14. **Mengapa kita membutuhkan fungsi runApp untuk menjalankan aplikasi Flutter?**
Untuk memulai pemuatan pada widget tree dalam siklus life cycle, lalu menempelkan blok dasar ini untuk dimanipulasi dengan UI di _screen_.

15. **Apa kegunaan widget Scaffold dalam struktur aplikasi Flutter?**
Berfungsi membuat kanvas standar material secara mandiri untuk kemudahan integrasi menu standar (layout) misalnya membuat judul pada `appBar`, isian di `body`, hingga _navigation_ secara langsung.

16. **Bagaimana cara menambahkan app bar dan body pada widget Scaffold?**
Di dalam blok sintaks Widget Scaffold, Anda mengisi parameternya seperti ini:
`Scaffold( appBar: AppBar(..), body: Container(..) )`

17. **Apa perbedaan antara Stateless Widget dan Stateful Widget?**
_Stateless Widget_ cocok untuk parameter yang _viewing_-nya konsisten tak berubah, di mana _Stateful Widget_ dapat diubah kondisinya (states/data binding) saat aplikasi hidup memakan komputasi dari _render UI._

18. **Mengapa Stateful Widget disebut memiliki state internal?**
Karena _value/state_ milik widget ini diikat menggunakan deklarasi terpisah dari *method build* yang memungkinkannya meng-update layarnya hanya dengan metode bantuan terstruktur `setState()` setiap kali valuenya memicu perubahan *run-time*.

19. **Berikan contoh penggunaan Stateless Widget dalam pembuatan aplikasi Flutter.**
Halaman yang isinya hanya Label / Teks informatif seperti "About App".
Contoh kodenya:
```dart
class ShowTextWidget extends StatelessWidget {
  final String text;
  const ShowTextWidget({super.key, required this.text});
  @override
  Widget build(BuildContext context) => Text(text);
}
```

20. **Berikan contoh penggunaan Stateful Widget dalam pembuatan aplikasi Flutter beserta alasan penggunaannya.**
Layar pengubah Jam ataupun input centang box yang mana waktu/checkbox berubah sesuai aksi user. Alasannya tentu _widget_ perlu memicu refresh elemennya dengan data variabel secara reaktif di setiap input, misal memanggil `setState(() { ... })`.
