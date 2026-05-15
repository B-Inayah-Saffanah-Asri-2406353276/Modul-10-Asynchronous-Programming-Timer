# Tutorial 10-Asynchronous Programming-Timer

### Unserstanding how it works
![alt text](image.png)
Terlihat bahwa `Inayah's Komputer:hey hey!`terprint lebih dulu dibandingkan `Inayah's Komputer: howdy!`. Hal ini terjadi karena saat `spawner.spawn`dipanggil, task asynchronous tersebut hanya dimasukkan ke dalam antrean executor, belum langsung dijalankan. Task dieksekusi saat `executor.run()` dipanggil.

### Multiple spawn
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
Terlihat bahwa `howdy!`, `howdy2!`,`howdy3!` terprint secara berurutan karena bagian tersebut dijalankan langsung oleh executor sebelum task mencapai `.await`, sehingga executor mengeksekusi task satu per satu sesuai urutan `spawn`. Namun setelah semua task dipause selama 2 detik, task terbebut akan dibangunkan secara asynchronous dan executor tidak menjamin urutan, sehingga `done!`, `done2!`, `done3!` dapat muncul dengan urutan yang berbeda-beda tiap eksekusi.

### Removing drop
![alt text](image-4.png)
Jika `drop(spawner)` dihapus, program akan infinite loop karena executor terus menunggu task tanpa tahu kapan akan berhenti.