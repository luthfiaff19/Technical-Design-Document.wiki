                                                                                                                           Technical Design Document
                                                                                                                              [Incremental Firebase]

Bisa Dilihat juga di Notion.so supaya lengkap, Klik Link dibawah :

[Technical Design Document - Incremental Firebase](https://cosmic-brie-853.notion.site/Tugas-TDD-template-Luthfi-Alfikri-ID-Agate-144-19552011187-874775c8429f41809fb5b1ff90cfcdcc)
             
             Content version history :

             (Time)	     /  (Ver) / (Author) / (Changes/improvement)
             ______________________________________________________________________________________________________________

             03-10-2021  /   0.0  /  Luthfi  / Update README.md.
 
             03-10-2021  /   0.0  /  Luthfi  / Initial Document Project di bagian Branches.

             03-10-2021  /   1.0  /  Luthfi  / Initial Commit Assets Build Gameplay Incremental Firebase di bagian Releases.


             1 Introduction
             Incremental Game (Game Inkremental), juga dikenal sebagai game clicker, game mengklik, atau game ketuk, adalah game video yang 
             gameplaynya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar berulang kali. Game ini tampaknya menentang 
             logika konvensional tentang desain game yang bagus namun tetap saja menarik basis pemain yang substansial.
                  
                1.1	Purpose & Objective
                Incremental Game sangat menarik dan membingungkan yang berupa lingkaran akumulasi, reinvestasi, dan akselerasi yang mendefinisikan 
                genre dan membedakannya dari permainan yang hanya memiliki skor yang semakin meningkat.
                Target utama di Incremental Game ini ketika kita terus mengklik dan akhirnya membuka kunci sesuatu yang harus dibuka setelah 
                mendapatkan gelar/jabatan dan Sekarang jumlahnya terus naik bahkan saat kita tidak sedang bermain dan mengulangi proses klik.


                1.2	Project Scope

                Pada game ini diimplementasikan fitur-fitur sebagai berikut:
                1.	Menghadirkan minimal dua coin atau angka Ketika di klik,
                2.	Upgrade suatu gelar/jabatan sehingga dapat meningkat Ketika coin atau angka di klik,
                3.	Membuka suatu gelar/jabatan dan membuka Achievement,  
                4.	Dapat berlanjut Ketika game ini disimpan kedalam Firebase/Ketika kita pilih Load From Cloud.

             2 Technical Overview
                2.1	Target System Requirements
                    Platform/OS: Android 4.1 API Level 16
                    RAM: 512MB

                2.2	Tools Used
                Users	               Tool	                        Use
                _____________________________________________________________________________
                Programming	       Java SDK	                        Jdk_v8.3.0 dan Jre_v8.3.0
                Programming	       Unity 	                        Ver 2018.3.3f1
                Programming	       Unity Setup Android Support	Ver 2018.3.3f1
                Programming	       Firebase Analiytics &Storage	Dotnet4 v8.3.0

                2.3	Engines & Middleware
                Deskripsi mengenai engine yang akan digunakan dan middleware jika bila diperlukan 

                Game ini akan dibuat dengan menggunakan Unity2D game engine. Physics dalam game pun akan menggunakan fitur Physics2D dari Unity 
                untuk mempermudah pengerjaan.

                2.4	File Format
               File type	   Extension	        Description
               ________________________________________________________________________________________
               Assets	   .png	                Image used in game
               Code Script	   .cs	                Game Script
               SFX	           .mp3/.ogg	        Sound in game
               SDK	           .json	        Google services/Implementation game into firebase
               Build	   .apk	                StandAlone Application Android

                2.5	Technical Code
                  2.5.1	Technical specification
                   Type	                             Description
                   __________________________________________________________
                   Platform :	                     Android Mobile
                   Programming Language :	             C#
                   OS Version :	                     Android 4.1 API Level 16

             3 Technical Feature
                3.1	Button Klik Objek
                Penjelasan fitur dan problem yang dihadapi, dan solusinya

                Pada game, objek-objek seperti Coin, Upgrade dan Achievement akan terpengaruh pada Klik Button, sehingga Button Coin, Upgrade tidak 
                akan bisa di klik, ketika dimainkan

                  3.1.1	Implementation 1  - Physics 2D Unity
                  Technical klik untuk menyelesaikan fitur ini.
                  Setiap game object akan diberikan komponen Rigidbody2D. Komponen ini akan mensimulasikan Physics2d pada Unity, termasuk dengan 
                  gaya gravitasi. 
                  
                  3.1.2	Solution 2
                  Technical klik lainnya yang dapat digunakan untuk menyelesaikan fitur yang ada 
                  Ex. 
                  Membuat script yang akan mensimulasikan pengklikan dengan mengimplementasikan rumus fisika ke dalam script dan menambahkan script 
                  ke setiap game object.

                  3.1.3	Selected Implementation
                  Solusi yang dipilih dan alasannya 
                  Physics2D dari Unity akan digunakan untuk mensimulasikan pengklikan pada setiap objek game yang membutuhkan. Dengan menggunakan 
                  Rigidbody2D, selain Klik, kita juga dapat mengatur komponen physics lainnya dari sebuah objek, misalnya Notifikasi Achievement 
                  ketika button upgrade/membuka objek lain.

                3.2	Coin
                Penjelasan fitur dan problem yang dihadapi, dan solusinya

                Pada game ini, kita akan menggambarkan Coin Ketika di klik.

                  3.2.1	Implementation 1  - Instantiate image object
                  Image dari Coin akan diinisiasi dengan menginisiasi objek baru yang memiliki komponen image dari Coin setiap x seconds.

                  3.2.2	Implementation 2  - Coin renderer
                  Menambahkan komponen CoinRenderer pada Coin yang akan kita klik agar menambah suatu objek angka yang akan menaikan gelar/jabatan.

                  3.2.3	Selected Implementation

                  Solusi yang dipilih dan alasannya

                  Inisiasi gameobject dengan image Coin akan digunakan Ketika coin di klik. Hal ini dikarenakan Coin yang diinginkan bersifat 
                  statis (tidak terus bergerak mengikuti Coin). Selain itu ukuran Coin yang dihasilkan oleh CoinRenderer lebih mudah untuk diubah 
                  sesuai dengan ukuran yang diinginkan.

              4 Technical Design
                 4.1	Class Diagram
                 Diagram class yang digunakan dalam game adalah sebagai berikut.

![Class Diagram](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/61647de9-9600-430b-b33a-dd096ad59137/Class_DiagramTTD.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20211004%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211004T152331Z&X-Amz-Expires=86400&X-Amz-Signature=a1fb279fe25f7714de45360d4a8547f557ce8263b14172757e9c0faa9c7bcfa1&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Class%2520DiagramTTD.jpg%22)

                 4.2	Activity Diagram
                 Diagram aktivitas untuk menggambarkan alur permainan dalam Incremental Game adalah sebagai berikut.
![Activity Diagram](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/cad3f8ad-e013-4c0f-b4aa-a6f49f6c901e/FlowchartTTD.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20211004%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211004T152603Z&X-Amz-Expires=86400&X-Amz-Signature=6f37ee611e378c4033dd9c8087967f0478ffc0004b9a7cb1701e2f3cdf826262&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22FlowchartTTD.jpg%22)

                 Jika Class Diagram dan Activity Diagram tidak terlihat boleh klik Link dibawah ini:
[GDrive - StarUML Class & Activity Diagram](https://drive.google.com/drive/folders/13BUWC05lnAbTepEewQZFnnSyDXCzNXnX?usp=sharing)

               5	Reusable Codes
               Dokumentasikan seluruh reusable code dalam project bila ada.

                 5.1	 Object Pools Module
                    5.1.1 Description
                    Modul ini digunakan untuk mengimplementasikan konsep object pooling. Misalkan object pooling untuk game object meteor pada 
                    Space Shooter tutorial Unity. Modul ini dapat menginisiasi objek sejumlah N (bergantung pada nilai yang dimasukkan oleh 
                    developer), kemudian menentukan apakah pools akan terus bertambah jika objek yang dibutuhkan melebihi jumlah objek yang 
                    terdapat dalam pools. Setelah objek selesai digunakan, maka objek akan dikembalikan ke dalam pools agar dapat digunakan untuk 
                    kebutuhan yang mendatang.
                    Modul ini terdiri dari class bernama ObjectPools.cs.

                    5.1.2 How to Use
                    Bila terdapat sebuah class yang memerlukan object pool, tambahkan class ObjetcPools sebagai attribute ke dalam class tersebut. 
                    Kemudian panggil method GetObject dari class ObjectPools untuk mendapatkan GameObject yang bersangkutan. Ketika GameObject 
                    selesai digunakan, disable game object tersebut lalu panggil method ReturnObject dari class ObjectPools.

               6	Other Notes
               Notes lain yang perlu dicatat dalam project yang ada.

               Boleh dilihat pada tugas Shapter-8, link ada dibawah :
[GitHub Chapter 8 - Implementasi Game](https://github.com/luthfiaff19/ImplementasiFirebase.git)



