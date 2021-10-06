|Time|Ver|Author|Changes|
|:----------|:----------|:----------|:----------|
|12.09.2021|V.0.0|Jihan Aferiansyah|Initial Document Core Gameplay|
|03.09.2021|V.0.1|Jihan Aferiansyah |Penambahan fitur load system |
|03.09.2021|V.0.1|Jihan Aferiansyah |Penambahan fitur Cloud system dan pengupload-an game ke server firebase|

# 1. Introduction
Incremental Game adalah game 2D sederhana yang dimana pemain dapat menaikan level selama permainan. Incremental Game terdapat resources yang dimana nantinya digunakan pemain untuk menaikkan level permainan. Pada permainan ini menggunakan Tap-Tap untuk menaikan level.
## 1.1	Purpose & Objective
Permainan Incremental Game adalah game hyper casual yang mudah untung dimainkan pemain hanya perlu Tap-tap pada bagian coin.
Permainan ini bertujuan untuk menaikan level selama permainan berlangsung. Pada playfield game pemain haru menekan asset coin secara terus-menerus untuk mendapatkan level yang tinggi. 
## 1.2	Project Scope
Pada game ini akan di implementasikan fitur-fitur berikut:
•	Achivment Pop Up 
•	Incremental Tap 
•	Local dan Cloud Save 
#2	Technical Overview
## 2.1. Target System Requirements
* Platform/OS: Android 4.1 API level 16
* RAM: 512MB
## 2.2	Tools Used
|Users|Tool|Use|
|:----------|:----------|:----------|
|Programmer|Unity|Version 2018.3.3f1|
|Programmer|Firebase Storage|Version 8.3.0|
|Programmer|Firebase Analytics|Version 8.3.0|

## 2.3	Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity2D. Kemudian Physics dalam game pun akan menggunakan fitur Physics2D dari Unity 
## 2.4. File Format
|Users|Tool|Use|
|:----------|:----------|:----------|
|Assets|.png|Image used in game|
|Code Scripts|.cs|Game script|
## 2.5	Technical Code
### 2.5.1	Technical specification
|Type	|Description|
|:----------|:----------|
|Platform |	Android Mobile|
|Programming Language	|C#|
# 3	Technical Feature
## 3.1	Achivment pop up 
Pada permainan ini terdapat achivement poin yang digunakan untuk melihat level pemain.  
### 3.1.1	Solution 1  
Technical strategy untuk menyelesaikan fitur ini
Membuat game object image achivment pop up dan fungsikan nantinya sebagai pop up ketika pemain mendapatkan achivment 
### 3.1.2	Solution 2
Technical strategy untuk menyelesaikan fitur ini
Membuat script yang difungsikan untuk dapat mengimplementasikan fitur achivment, scrpt ini akan dibuat sebagai silington. agar memudahkan pemanggilan event achievement yang terlalu beragam
### 3.1.3	Selected Implementation

Solusi yang dipilih dan alasannya
Achivment Pop Up digunakan agar pemain mendapatkan experince ketika bermain incremental game hal yang dilukan agar memunculkan pop up tersebut adalah membuat sebuah game object yang dimana dilengkap script achivment. Pada script terdapat  fungsi pemanggilan pop up achivment dan mencari data list achivment setiap kali pemain bermain. 
## 3.2. Incremental Tap 
Penjelasan fitur dan problem yang dihadapi, dan solusinya
Permaian ini mengharuskan pemian melakukan tap pada gold untuk mendapatkan poin 
### 3.1.1.	Solution 1  
Technical strategy untuk menyelesaikan fitur ini
Menambahkan child baru pada game object canvas dan fungsikan  child tersebut untuk dapatmelakukan tap setiap pemain melakukan tap pada gold.
### 3.1.2.	Selected Implementation
Technical strategy untuk menyelesaikan fitur ini
Membuat game object image baru yang merupakan child dari canvas yang digunakan sebagai inisasi tap area saat pemain melakukan tap pada gold. Atur inspector-nya agar menjadi Nilai Color yang berubah hanya pada alpha-nya saja, ubah nilai alpha-nya menjadi 1, karena kita tidak ingin object ini terlihat namun tetap bisa di-tap nantinya.
## 3.3. Save Local and Cloud

Pemain dapat mentimpan skor permainan secara local dan cloud, yang merupakan fitur seperti Local Save, namun penyimpanan progress user menggunakan server sebagai tempat penyimpanannya
### 3.2.1.	Solution 1 
  Technical strategy untuk menyelesaikan fitur ini
Membuat script UserProgressData sebagai object untuk menyimpan progress user yang dapat digunakan untuk menyimpan poin selama user bermain dan membuat server yang digunakan untuk simpan secara cloud.
### 3.2.2.	Solutin 2 
   Technical strategy untuk menyelesaikan fitur ini
Mengimplementasikan json dan Firebase sebagai server penyimpanan cloud 
### 3.2.3.	Selected Implemtation 
Technical strategy untuk menyelesaikan fitur ini
Pada penyimpanan local kita menambahkan code pada game manager untuk dapat melakukan penyimpanan secara local dan tambahkan variabel save kemudian tambahkan index private int _index; dan private int _level. Untuk dapat melakukan penyimpanan secara cloud perlu memasukan firebase SDK sebagai server kemudian Meng-convert JSON ke object class
# 4. Technical Diagram 
## 4.1. Class Diagram 
![Class Diagram](https://user-images.githubusercontent.com/49224537/136231862-072cbd51-1b33-422a-8a6f-7525096d2c68.jpg)
## 4.2. Activity Diagram
![WhatsApp Image 2021-10-06 at 21 45 08](https://user-images.githubusercontent.com/49224537/136232260-847a378e-a6de-4dd0-8819-56a62897e1a3.jpeg)

# 5. Administrative Data
## 5.1 Cloud Storage
|Item|Value|Note|
|:----------|:----------|:----------|
|Cloud Save|Firebase||
|Project Name|DILo - Incremental Game||
|Project ID|dilo-incremental-game-df4d0||
|Project Number|586956017822||
|Email| jihanaferian@gmail.com||

# 6.Reusable Codes
Dokumentasikan seluruh reusable code dalam project bila ada.
## 6.1.	Cloud Save 
### 6.1.1 Description
Cloud Save merupakan fitur seperti Local Save, namun penyimpanan progress user menggunakan server sebagai tempat penyimpanannya, bukan lokal. Jadi, player membutuhkan koneksi untuk melakukan save/load dengan metode ini. 
### 6.1.2 How To Use 
Memasukan SDK Firebase didalam Game yang akan digunakan, kemudian memangil modul tersebut apabila fungsi bernilai true maka akan tersimpan di cloud
# 7. Other Noutes














