Worksyop di MOSC.MY (26th May, 2016 11:00am to 1:00pm) - http://lanyrd.com/2016/moscmy2016/sdzfpk/

## Kenapa menjadi penyumbang ?

* Membina reputasi
* Menimba pengalaman bekerja dalam kumpulan dan usaha koloboratif
* Mencari kepuasan diri
* Tuntutan pekerjaan
    * Company menggunakan code open source dan ada yang perlu dibetulkan
    * Company mensyaratkan semua developer untuk menyumbang kepada project open source
    * Dll

## Projek pilihan
Terdapat banyak sekali projek-projek di Github (atau tempat lain) yang anda boleh pilih untuk memberi sumbangan jadi senarai di sini hanyalah sedikit cadangan untuk anda bermula:-

* Drupal - https://www.drupal.org/contribute
* Wordpress - https://codex.wordpress.org/Contributing_to_WordPress
* ...

Di atas adalah dalam kategori projek-projek besar/mega, jadi mungkin agak susah jika anda baru hendak bermula. Anda boleh juga mencari projek-projek dalam skala kecil mengikut ruang lingkup minat anda (area of interest) dan cuba menyumbang di sana terlebih dahulu.

### Struktur tipikal

* Komuniti
   - Owner
   - Maintainers/Core committer
   - Contributors
   - Community members / Users
* Dokumentasi
   - README.md
   - Wiki
   - Contributing
   - Licence

Untuk latihan, boleh bermula dengan repo berikut:-

* https://github.com/sumberterbuka/workshop

## Peranan

* Programmer - menyumbang code
* Bug reporter
* Penulis dokumentasi/tutorial
* Advocate
* Sysadmin - maintain infrastruktur projek
* Penterjemah (translator)
* UI/UX
* User Support

## Langkah-langkah

### Belajar GIT / Version Control System (VCS)
Selain git, vcs yang ada sekarang adalah seperti subversion (svn) atau mercurial (hg). Konsep kesemuanya sama - untuk menjejaki sebarang perubahan pada *code* atau sebarang fail teks dalam projek.

### Daftar akaun Github

* Email perlu disahkan sebelum boleh terlibat dalam mana-mana projek.

2 langkah di atas seeloknya dilakukan sebelum bengkel bermula.

### Submit Issue/Ticket

* Check isu sedia ada - gunakan fungsi search.
* Terangkan dengan jelas masalah atau bug yang ditemui. Apa hasil yang diharapkan, apa yang berlaku, dan langkah demi langkah bagaimana masalah yang sama dapat ditimbulkan semula (reproduce).
* Jika berkaitan coding, sertakan sekali code snippet atau link ke demo.
* Sertakan maklumat lengkap sistem - OS, browser version, library dll.
* Paste error log (jika ada). Guna backtick ``` supaya formatting lebih jelas.

### Submit PR melalui web interface

* Buka projek - https://github.com/devkini/posui/
* Buka fail - https://github.com/devkini/posui/blob/master/README.md
* Klik butang edit.
* Edit ...
* Tekan butang "Propose file change".
* Page "Comparing changes" akan dipaparkan. Pastikan ianya betul.
* Tekan "Create pull request".

### Change code melalui git

* Fork https://github.com/sumberterbuka/workshop
* `git clone https://github.com/yourname/workshop.git`
* `cd workshop`
* `git remote add upstream https://github.com/sumberterbuka/workshop`
* `git checkout -b add-toc master` **Sentiasa create branch setiap kali ingin buat perubahan**.
* Edit README.md ...
* `git add README.md`
* `git commit -m'Add TOC'`
* `git push origin add-toc`
* Submit PR