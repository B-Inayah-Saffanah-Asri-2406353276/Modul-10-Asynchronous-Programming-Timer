# Tutorial 10-Asynchronous Programming-Timer

### Unserstanding how it works
![alt text](image.png)
Terlihat bahwa `Inayah's Komputer:hey hey!`terprint lebih dulu dibandingkan `Inayah's Komputer: howdy!`. Hal ini terjadi karena saat `spawner.spawn`dipanggil, task asynchronous tersebut hanya dimasukkan ke dalam antrean executor, belum langsung dijalankan. Task dieksekusi saat `executor.run()` dipanggil.

