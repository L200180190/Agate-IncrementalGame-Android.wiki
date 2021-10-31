`Welcome to the Agate-IncrementalGame-Android wiki!`

# Technical Design Document
## [Incremental Game]

* ### Content Version History
| Time : 06/10/2021 | 
| Version : 0.0 | 
| Author : Ulin Nuha T | 
| Changes : Initial Document |

* ### Table of Contents
[Content Version History](#)      
[Table of Contents](#)
1. [Introduction](#)
2. [Technical Overview](#)
|| [Target System Requirements](#)
| [Tools Used](#)
| [Engines & Middleware](#)
| [File Format](#)
| [Technical Code](#)
3. [Technical Features](#)
4. [Technical Design](#)
|| [System Architecture](#)
| [Class Diagram](#)
| [Database Diagram](#)
5. [Administrative Data](#)
|| [Server](#)
| [Database](#)
| [Other](#)
6. [Reusable Codes](#)
7. [Other Notes](#)

### 1. Introduction
Incremental Game merupakan sebuah game idle yang mana player harus meng-klik atau men-tap icon koin yang tersedia. Hal ini dilakukan agar player dapat memiliki koin tambahan selain koin yang didapatkan secara otomatis pada tiap detiknya. Game ini menerapkan Singleton pada Pemrograman Berbasis Obyek (OOP). Game ini bertujuan untuk mengisi waktu luang dan menghilangkan stres dengan cara meng-klik koin dan dapat melakukan unlock resource. Incremental Game ini akan dilengkapi dengan fitur-fitur berikut : Collect Gold / Coin (Auto Collect dan Tap to Collect), Unlock Resource, Upgrade Level Resource, Save Game secara Lokal, dan Save Game di CLoud.

### 2. Technical Overview
**`Target System Requirements`**     
Platform / OS : Android 4.1 | API Level 31     
RAM : 512MB

**`Tools Used`**     
**Users ||  Tool  ||  Use**      
**Prog**  ||  SDK   ||  JDK 16     
**Prog**  || Unity  ||  2018.3.3 f1     

**`Engines & Middleware`**    
Game Incremental ini menggunakan Unity 2D Game Engine.

**`File Format`**      
Assets   ||   .png   ||   Images used in Game     
Scripts   ||   .cs   ||   Script Games

**`Technical Code`**      
**Platform**   ||   Android      
**Prog. Language**   ||   C#    

### 3. Technical Features
_**Collect Gold**_    
1. Auto Collect Gold     
Dengan fitur ini player akan mendapatkan skor atau koin secara otomatis tiap detiknya.
2. Tap to Collect Gold      
Fitur lain yang dapat mengumpulkan koin atau gold yaitu Tap to Collect Gold. Sesuai dengan namanya, player harus men-tap atau klik icon Gold (Coin) yang tersedia untuk mendapatkan koin atau skor.

_**Unlock Resource**_      
Dalam fitur ini terdapat 4 size atau resource yaitu Click, Intern Magang, Pegawai Tetap, dan Manajer. Resources akan ditampilkan pertama kali saat player membuka dan memainkan game. Kemudian nantinya player akan dapat melakukan unlock resource untuk membuka resource-resource lain dengan cara klik resource yang telah dapat bisa dibuka (unlocked). Tiap resource terdapat minimal koin yang berbeda yang harus dicapai player (untuk dapat membukanya).

_**Upgrade Level Resource**_     
Player dapat melakukan upgrade level pada tiap resource yang dimainkan sesuai dengan minimal koin yang telah ditentukan. Saat player telah mencapai nilai minimal tersebut maka resource lain akan terb uka, dan player dapat memainkan level pada resource tersebut. 

_**Local Save**_      
Jika player exit game, maka progress tidak akan reset dikarenakan terdapat save game. Dimana menggunakan PlayerPrefs yang telah adapada Unity. Sebenarnya dapat melakukan save game secara menual, akan tetapi untuk memudahkan dan mempercepat pengerjaan maka menggunakan fitur PlayerPrefs.

_**Cloud Save**_     
Progress game akan tersimpan pada penyimpanan cloud, dimana disini menggunakan Firebase agar mempermudah karena Firebase didesain untuk aplikasi pada mobile (android, ios, dsb). Sehingga dalam hal ini membutuhkan Firebas Unity SDK untuk melakukan implementasi cloud save ke Firebase.

### 4. Technical Design     
_**`Class Diagram`**_           
![Class Diagram](https://github.com/L200180190/Agate-IncrementalGame-Android/blob/4e51967c9aaf5d1b4b0cbd0c3770b9ade5f65f96/Class%20Diagram.png)

_**`Activity Diagram`**_         
![Activity Diagram](https://github.com/L200180190/Agate-IncrementalGame-Android/blob/cb31c23a4d5f53e0f862499a105d93cbaf3ecc67/Activity%20Diagram.png)

### 5. Administrative Data      
**`Data Akun Firebase`**      
E-mail : utrisiana@gmail.com

### 6. Reusable Codes     
Untuk semua codes dapat dilihat di bagian "<>Code" pada repositori github ini.

### 7. Other Notes    
Project ini untuk keperluan tugas studi. 