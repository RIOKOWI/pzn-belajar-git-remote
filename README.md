# Git Remote
[https://docs.google.com/presentation/d/1-niKm6ktEhS8gQTu4kTUrLJmYlcyBZ8TT1ldmW1XRHo/edit?slide=id.p#slide=id.p](https://docs.google.com/presentation/d/1-niKm6ktEhS8gQTu4kTUrLJmYlcyBZ8TT1ldmW1XRHo/edit?slide=id.p#slide=id.p)

# Pengenalan Git Remote
## Git Remote
- Sebelumnya kita sudah belajar semua fitur yang terdapat di Git
- Namun semua fitur yang kita bahas, masih kita lakukan di local komputer kita masing-masing
- Saat nanti bekerja dengan tim, atau berkolaborasi, kita tidak hanya akan menyimpan git repository pada satu komputer saja
- Tiap anggota tim, kemungkinan akan meng-copy git repository yang kita buat, dan juga melakukan kontribusi ke git repository nya
- Git mendukung centralized server, dimana kita bisa menyimpan perubahan git repository di komputer ke Git server
- Karena Git merupakan distributed version control, walaupun kita gunakan Git Server, tapi kita tidak wajib terkoneksi ketika ingin mengelola git repository
- Hanya ketika kita ingin mengirim perubahan atau mengambil perubahan, baru kita butuh terkoneksi ke Git Server

## Diagram Git Remote
[https://docs.google.com/presentation/d/1-niKm6ktEhS8gQTu4kTUrLJmYlcyBZ8TT1ldmW1XRHo/edit?slide=id.g10e87c17925_0_57#slide=id.g10e87c17925_0_57](https://docs.google.com/presentation/d/1-niKm6ktEhS8gQTu4kTUrLJmYlcyBZ8TT1ldmW1XRHo/edit?slide=id.g10e87c17925_0_57#slide=id.g10e87c17925_0_57)

## Multiple Git Server
- Karena Git merupakan distributed system, jadi kita tidak hanya bisa menggunakan satu Git Server
- Jika kita mau, kita juga bisa menggunakan beberapa Git Server sekaligus ketika membuat git repository
- Nanti kita bisa memilih, mau mengirim perubahan atau mengambil perubahan ke Git Server yang mana

## Diagram Multiple Git Server
[https://docs.google.com/presentation/d/1-niKm6ktEhS8gQTu4kTUrLJmYlcyBZ8TT1ldmW1XRHo/edit?slide=id.g10e87c17925_0_68#slide=id.g10e87c17925_0_68](https://docs.google.com/presentation/d/1-niKm6ktEhS8gQTu4kTUrLJmYlcyBZ8TT1ldmW1XRHo/edit?slide=id.g10e87c17925_0_68#slide=id.g10e87c17925_0_68)

---

# Git Server
## Git Server
- Git Server adalah Server yang bisa digunakan untuk menyimpan repository git yang sudah kita buat di local
- Ada banyak sekali Git Server yang tersedia, baik itu yang gratis atau pun berbayar
- Kelebihan ketika kita menggunakan Git Server adalah, data repository aman tersimpan di Server, sehingga jika kita hapus git repository nya di local, repository akan tetap aman di Server

## Contoh Git Server
- Ada banyak sekali Git Server yang tersedia, kita bisa gunakan salah satunya
- Github : [https://github.com/](https://github.com/)
- Gitlab : [https://gitlab.com/](https://gitlab.com/)
- Bitbucket : [https://bitbucket.org/](https://bitbucket.org/)
- Dan lain-lain

## Github
- Pada kelas ini, kita akan menggunakan Git Server yang paling populer dan banyak digunakan, yaitu Github
- Github memiliki versi gratis dan versi berbayar
- Banyak sekali project Open Source yang menggunakan Github untuk menyimpan git repository nya
Silahkan membuat akun terlebih dahulu di Github
- [https://github.com/](https://github.com/)

---


# Git Server Repository
## Git Server Repository
- Tiap Git Server biasanya memiliki fitur untuk membuat Git Repository
- Tidak wajib kita harus membuat Git Repository di local dulu jika ingin membuat Git Repository di Git Server
- Sekarang silahkan buat Git Repository di Github dengan nama belajar-git-remote
- [https://github.com/new](https://github.com/new)

---