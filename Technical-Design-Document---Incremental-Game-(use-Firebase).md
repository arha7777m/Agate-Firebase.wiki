## Content History
| Time | Ver | Author | Changes |
| ---- | --- | ------ | ------- |
| 09-09-2021 | 0.0 | Agate |Inisiasi Project|
| 02-10-2021 | 0.1 | Arham | Add local save|
|03-10-2021|0.2|Arham|Add cloud save|

## Table of content

## 1. Introduction
Incremental Game merupakan sebuah casual game dimana pemain mengumpulkan koin sebanyak-banyaknya agar dapat meng-upgrade resource yang akan mempermudah player dalam mengumpulkan koin. Game ini mengsimulasikan kegiatan incremental didalamnya.
### 1.1 Purpose & Objective
Incremental game ditargetkan untuk pemain casual, dimana mereka bermain disela aktifitas pemain. Target dari game ini adalah meraih koin sebanyak-banyaknya. Pemain akan mengklik icon koin yang ada dalam game untuk menambah jumlah koinnya. Selain itu, pemain dapat mengupgrade resource yang ada untuk meningkatkan nilai setiap kali ikon koin diklik.
### 1.2 Project Scope
- Auto collect system
- Unlock Resources
- Upgrade Resources
- Achievement
- Local & Cloud Save

## 2. Technical Overview
### 2.1 Target System Requirements
- Platform/OS: Android(Mobile)
- RAM: 512MB
### 2.2 Tools Used
| Users | Tools | Use |
| ----- | ----- | --- |
| Programmer | Unity | v2019.3.3f1 |
| Programmer | AndroidSDK | v31 |
| Programmer | Firebase | v8.3.0 |
### 2.3 Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity2D game engine. Untuk menyimpan progress nya akan digunakan penyimpanan local dan Cloud dengan menggunakan firebase.
### 2.4 File Format
| File | Extension | Description |
| ---- | --------- | ----------- |
| Asset | png | Image used in game |
| Code Script | cs | Logic to run the game |
### 2.5 Technical Code
#### 2.5.1 Technical Spesification
| Type | Description |
| ---- | ----------- |
| Platform | Android(Mobile) |
| Programming Language | C# |

## 3. Technical Feature
### 3.1 Auto Collect 
#### 3.1.1 Use Function CollectPerSecond()
Fungsi ini menambahkan gold secara otomatis dengan rate yang telah ditentukan. Fungsi ini dipanggil pada void Update().
#### 3.1.2 Use IENumerator
Metode ini akan mengambilkan nilai gold tiap waktu yang telah ditentukan. Fungsi ini juga dipanggil pada void Update().
#### Selected Implementation
Fungsi CollectPerSecond(). Karena lebih efisien dibanding menggunakan IENumerator.

### 3.2 Unlocked Resource
#### 3.2.1 Show All at the beginning
Semua resources dimunculkan diawal game.
#### 3.2.2 Show resources gradually
Resource muncul secara bertahap setiap satu resource sebelumnya dibuka.
#### Selected Implementation
Show resources gradually. Karena dengan memunculkan resources secara bertahap, membuat player tetap ingin bermain dengan adanya hal baru.

### 3.3 Upgrade Resource
#### Implementation
Resource dapat diupgrade jika gold yang dimiliki telah mencukupi.

### 3.4 Achievement
#### 3.4.1 Manually assign
Setiap event yang akan memunculkan achievement, harus meng-assign terlebih dahulu gameobject achievement.
#### 3.4.2 Use Singleton
Setiap event yang akan memunculkan achievement, langsung memanggil satu script tanpa perlu meng-assignnya.
#### Selected Implementation
Use singleton. Lebih efektif, hemat memori.

### 3.5 Save System
#### 3.5.1 Use PlayerPrefs
Menyimpan nilai gold menggunakan PlayerPrefs.SetInt().
#### 3.5.2 Use Cloud (Firebase)
Menyimpan nilai gold pada cloud dengan langsung menggunakan fungsi yang disediakan Firebase.
#### Selected Implementation
Use Cloud (Firebase), karena memori lebih hemat dan juga sulit untuk dimanipulasi.

## 4. Technical Design
### 4.1 Class Diagram
![image](https://user-images.githubusercontent.com/57084294/136268658-5c01af25-9e58-451b-8646-2fe6b66411af.png)

### 4.2 Activity Diagram
![image](https://user-images.githubusercontent.com/57084294/136268483-f9a6eecd-f091-428e-a2bc-694a717097ec.png)

## 5. Administrative Data
### 5.1 Other
| Item | Value | Note |
| ---- | ----- | ---- |
| Google Firebase | Member | arham@gmail.com (owner) & mentordga@gmail.com (editor) |
| Project ID | dilo---incremental-game-cf780 | |
| Package Name | com.arhamgt.incrementalgame | |

## 6. Reusable Codes
### 6.1 Achievement
#### 6.1.1 Description
Code ini memudahkan developer setiap ada event yang ingin diberi achievement.
#### 6.1.2 How to use
- Pada hierarchy, tambahkan gameobject kosong, lalu tambahkan komponen script AchievementController.cs.
- Assign gameobject Achievement pada script ini.
- Jika ingin menambahkan jenisnya, tambahkan pada enum AchievementType
- Isi setiap achievement yang diinginkan dengan menambah kata kunci, serta pesan achievement tersebut.
- Untuk memunculkan achievement ini, tambahkan fungsi UnlockAchievement(AchievementType, pesan).
- Run, lalu saat event tersebut terpanggil maka gameobject achievement akan muncul.

