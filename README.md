## TUGAS PERTEMUAN 10

### Identitas

- Nama: **Diana Amelia**
- NIM: **255410042**
- Kelas: **Informatika-1**

# Sertifikasi YugabyteDB University: Basics of Distributed SQL

### 1. Introduction to Distributed SQL (Practitioner - Skills)

Modul pertama ini membahas konsep fundamental mengenai evolusi basis data menuju arsitektur _cloud-native_ dan _distributed SQL_[cite: 3].

- **Latar Belakang & Masalah Skala:** Memahami keterbatasan basis data RDBMS monolitik tradisional dalam menangani skalabilitas horizontal serta kelemahan basis data NoSQL yang mengorbankan konsistensi data demi ketersediaan.
- **Konsep Distributed SQL:** Mengenal karakteristik utama _distributed SQL_, seperti dukungan penuh terhadap transaksi ACID terdistribusi, konsistensi kuat (_strong consistency_), serta kemampuan _horizontal scaling_ secara otomatis.
- **Teorema CAP & Konsensus:** Memahami bagaimana sistem terdistribusi menyeimbangkan _Consistency_ dan _Availability_ saat terjadi _Partition_ (CP dalam teorema CAP) menggunakan protokol konsensus terdistribusi seperti Raft.

![Lencana Introduction to Distributed SQL - Practitioner Skills](images/Introduction%20to%20Distributed%20SQL.png)

_Lencana ini menjadi bukti penyelesaian modul. Sebagai mahasiswa, saya belajar bagaimana konsistensi dan ketersediaan data dijaga ketika sistem terdistribusi menghadapi gangguan jaringan._

### 2. Introduction to YugabyteDB (Practitioner - Skills)

Modul kedua berfokus pada pengenalan arsitektur internal, komponen utama, dan cara kerja YugabyteDB sebagai sistem manajemen basis data terdistribusi[cite: 2].

- **Arsitektur Berlapis (_Layered Architecture_):**
  - **Yugabyte Query Layer (YQL):** Lapisan atas yang menangani pemrosesan _query_ dan kompatibilitas API, meliputi **YSQL** (kompatibel dengan PostgreSQL) dan **YCQL** (berbasis Apache Cassandra).
  - **DocDB (Distributed Document Store):** Lapisan penyimpanan bawah yang mengelola _sharding_ (pemecahan data menjadi _tablet_), replikasi data berbasis Raft, serta transaksi terdistribusi.
- **Komponen Cluster (`yb-master` & `yb-tserver`):** Memahami peran `yb-master` sebagai pengelola metadata sistem dan penyeimbang beban (_load balancer_), serta `yb-tserver` yang bertugas menyimpan data aktual dan melayani permintaan _input/output_ dari klien.
- **High Availability & Fault Tolerance:** Cara YugabyteDB mempertahankan ketersediaan layanan dan mencegah kehilangan data secara otomatis ketika terjadi kegagalan pada _node_ atau zona ketersediaan (_availability zone_).

![Lencana Introduction to YugabyteDB - Practitioner Skills](images/Introduction%20to%20YugabyteDB.png)

_Lencana ini menandai penyelesaian materi arsitektur YugabyteDB. Saya memahami pembagian peran antara lapisan kueri, penyimpanan, dan komponen cluster dalam mengelola data terdistribusi._

### 3. Basics of Distributed SQL Exam (Practitioner - Exam)

Tahap evaluasi akhir untuk memvalidasi pemahaman teoretis dan praktis dari keseluruhan materi _learning path_[cite: 1].

- **Cakupan Evaluasi:** Menguji pemahaman menyeluruh terkait prinsip dasar _distributed SQL_, mekanisme replikasi dan _sharding_ pada DocDB, perbedaan penggunaan YSQL dan YCQL, serta penerapan arsitektur _high availability_ pada YugabyteDB.
- **Hasil:** Berhasil menyelesaikan ujian sertifikasi tingkat _Practitioner_ sebagai bukti penguasaan dasar-dasar sistem basis data terdistribusi menggunakan YugabyteDB[cite: 1].

![Lencana Basics of Distributed SQL - Practitioner Exam](images/Basics%20of%20Distributed%20SQL%20Exam.png)

_Lencana ujian ini menjadi bukti evaluasi akhir. Proses belajar dan ujian membantu saya menghubungkan konsep sistem terdistribusi dengan penerapannya pada basis data._
