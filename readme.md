## INTEROPABILITAS

# Praktikum Persistensi Data

Disusun Oleh: \
Dino Febiyan (362458302043) \
2D Teknologi Rekayasa Perangkat Lunak

## 1. Tujuan

Tugas ini dilakukan untuk mencapai beberapa tujuan, antara lain:

- Mengaplikasikan keterampilan menghubungkan Express ke SQLite pada sumber daya baru,
- Serta, Memperkuat pemahaman tentang penulisan perintah SQL dan penanganan logika asinkron dengan callback.

## 2. Pendahuluan

Dalam pengembangan sebuah perangkat lunak khususnya aplikasi, persistensi data menjadi salah satu hal yang sangat penting. Hal ini dikarenakan data yang tersimpan dapat digunakan kembali di kemudian hari. Tanpa adanya penyimpanan yang baik ini, data yang sebelumnya dibuat akan hilang begitu saja setelah aplikasi dihentikan.\
SQLite digunakan sebagai basis data ringan yang cocok untuk proyek berbasis Node.js, karena mudah diintegrasikan, serta tidak memerlukan konfigurasi server terpisah, serta cukup powerfull untuk proyek dengan skala kecil hingga menengah.\
Sementara itu, Express.js berperan sebagai framework backend yang memudahkan pembuatan REST API, sehingga komunikasi antara aplikasi dan basis data dapat dilakukan secara lebih terstruktur. Kombinasi antara Express dan SQLite ini memungkinkan pengembang membangun aplikasi yang efisien dengan arsitektur yang sederhana namun fungsional.\
Praktikum ini, dilaksanakan untuk memberikan pemahaman mengenai konsep persistensi data dalam pengembangan aplikasi web. Melalui penerapan Express.js sebagai framework backend dan SQLite sebagai basis data, disini saya akan belajar bagaimana data dapat disimpan secara permanen dan diakses kembali melalui endpoint REST API. Selain itu, praktikum ini bertujuan untuk melatih keterampilan teknis saya dalam melakukan modifikasi skema basis data, refactoring kode program, serta pengujian endpoint menggunakan Postman secara sistematis.

## 3. Alat Pendukung

Sebelum melaksanakan kegiatan praktikum, disini saya akan menyiapkan beberapa alat untuk mendukung kegiatan praktikum yang saya lakukan seperti berikut:

- Node.js
- Express.js
- SQLite
- Postman
- VS Code

## 4. Langkah-langkah Praktikum

Untuk melaksanakan kegiatan praktikum, berikut beberapa langkah-langkah yang saya lakukan:

#### 4.1 Modifikasi skema basis data

Langkah pertama yang saya lakukan adalah memodifikasi skema basis data. Sebelumnya di kode awal saya, hanya ada satu database saja yaitu movies yang menyimpan tabel movies. Disini, saya akan membuat database baru Bernama directors dan akan membuat tabel juga didalamnya yang menyimpan data data director. Berikut langkah-langkah yang saya lakukan untuk mencapai tujuan tersebut:

- Menambah DB_SOURCE ke .env\
  Langkah pertama yang saya lakukan adalah menambah dbsource baru di .env. hal ini dilakukan agar nantinya database yang dimasukkan ke dbsource ini bisa diakses di database.js untuk dilakukan manipulasi.
  ![menambah source](images/image.png)
- Membuat director.db\
  Tidak lupa, disini saya juga membuat file db baru yaitu directors.db yang digunakan untuk menyimpan data data db director.
  ![membuat director.db](images/image-1.png)
- Menambah kode untuk membuat database dan insert data\
  Setelah membuat dbsource dan db baru, disini saya menambahkan kode untuk membuat database, tabel dan inser data lkedalam tabel tersebut

          const DBSOURCE2 = process.env.DB_SOURCE2 || "directors.db";
          const db2 = new sqlite3.Database(DBSOURCE2, (err) => {
              if (err) {
                  console.error(err.message);
                  throw err;
              } else {
                  console.log('Connected to the SQLite database.');
                  db2.run(`CREATE TABLE IF NOT EXISTS directors (
                      id INTEGER PRIMARY KEY AUTOINCREMENT,
                      name TEXT NOT NULL,
                      birth_year INTEGER NOT NULL
                  )`, (err) => {
                      if (!err) {
                          db2.get('SELECT COUNT(*) AS count FROM directors', (err, row) => {
                              if (!err && row.count === 0) {
                                  const insert = 'INSERT INTO directors (name, birth_year) VALUES (?,?)';
                                  db2.run(insert, ["Dino Febiyan", 2006]);
                                  db2.run(insert, ["Dimas Adidya", 2000]);
                                  db2.run(insert, ["Sherly Agista", 2007]);
                              }
                          });
                      }
                  });
              }
          });
      Nah disini saya memasukkan dbsource yang tadi dan disini saya juga membuat variable yang berisi sqlite untuk membuat agar data didalam db menjadi presistensi.

- Menambah db2 ke module.exports\
  Disini saya juga menambahkan db2 kedalam module.exports agar db2 ini nantinya bisa diakses di server.js
  ![penambahan module exports](images/image-2.png)
- Mengecek apakah basis data baru telah terbuat\
  Setelah membuat kode untuk membuat database, tabel dan insert data seperti diatas, selanjutnya saya akan mencoba untuk menjalankannya dan melihat apakah hasilnya sudah benar atau tidak.\
  ![running](images/image-3.png)
  Nah dari proses running diatas, selanjutnya saya akan melihat di file director.js apakah sudah terisi data.\
  ![isi directors.db](images/image-4.png)
  Dari hasil diatas bisa dilihat bahwa sekarang di director.js sudah terisi query sqlite yang berarti sekarang db director sudah terbuat dan terisi.

#### 4.2 Refactoring endpoint

Setelah berhasil membuat database, tabel dan insert data seperti diatas. Selanjutnya saya akan mencoba untuk memodifikasi kode server.js agar bisa membuat endpoint yang bisa digunakan untuk memanipulasi data didalam database directors

- Impor db2 di server.js\
  Pertama tama yang saya lakukan adalah mengimpor db 2 terlebih dahulu agar db director bisa digunakan disini.\
  ![impor db](images/image-5.png)
- Get all data\
  Setelah itu disini saya membuat kode untuk get all data

          app.get('/directors',(req,res) => {
              const sql = 'SELECT * FROM directors order by id asc';
              db2.all(sql, [], (err, rows) => {
                  if (err) {
                  return res.status(400).json({"error": err.message});
                  }
                  res.json({
                      'message': 'success',
                      'data': rows
                  });
              });
          });

- Get data by id\
  Setelah membuat get all data disini saya membuat get data by id untuk bisa melihat isi data berdasarkan id

          app.get('/directors/:id', (req,res) => {
              const sql = 'SELECT * FROM directors WHERE id = ?';
              const params = [req.params.id];
              db2.get(sql, params, (err, row) => {
                  if (err) {
                      return res.status(400).json({"error": err.message});
                  }
                  res.json({
                      'message': 'success',
                      'data': row
                  });
              });
          });

- Post data\
  Setelah menampilkan data, selanjutnya saya akan mencobaz untuk membuat kode untuk post atau menambahkan data seperti berikut

          app.post('/directors', (req,res) => {
              const { name, birth_year } = req.body;
              if (!name || !birth_year) {
                  return res.status(400).json({ error: 'name dan birth_year wajib diisi' });
              }
              const sql = 'INSERT INTO directors (name, birth_year) VALUES (?,?)';
              const params = [name, birth_year];
              db2.run(sql, params, function(err) {
                  if (err){
                      return res.status(500).json({"error": err.message});
                  }
                      res.status(201).json({ id: this.lastID, name, birth_year });
              });
          });

- Put data by id\
  Setelah itu disini saya akan mencoba untuk membuat kode untuk put data seperti berikut

          app.put('/directors/:id', (req, res) => {
              const { name, birth_year } = req.body;
              const { id } = req.params;
              const sql = 'UPDATE directors SET name = ?, birth_year = ? WHERE id = ?';
              const params = [name, birth_year, id];
              db2.run(sql, params, function(err) {
                  if (err) {
                      return res.status(400).json({ "error": err.message });
                  }
                  if (this.changes === 0) {
                      return res.status(404).json({ error: 'Director not found' });
                  }
                  res.json({ message: 'success', data: { id, name, birth_year } });
              });
          });

- Delete data\
  Dan terakhir, saya akan mencoba untuk membuat kode untuk menghapus data seperti berikut

          app.delete('/directors/:id', (req, res) => {
              const { id } = req.params;
              const sql = 'DELETE FROM directors WHERE id = ?';
              db2.run(sql, id, function(err) {
                  if (err) {
                      return res.status(400).json({ "error": err.message });
                  }
                  if (this.changes === 0) {
                      return res.status(404).json({ error: 'Director not found' });
                  }
                  res.json({ message: 'deleted', changes: this.changes });
              });
          });

#### 4.3 Pengujian endpoint

Setelah mencoba untuk membuat endpoint-enpoint diatas yang bisa digunakan untuk read, insert, update dan delete data. Selanjutnya saya akan mencoba untuk mengecek dan menguji apakah endpoint enpoint yang saya buat sebelumnya bisa atau tidak seperti berikut:

- Get all data\
  Pengujian yang pertama saya lakukan adalah get all data\
  ![get all data](images/image-6.png)
  Dari hasil diatas bisa dilihat bahwa endpoint ini sudah bisa dipakai dan berfungsi seperti seharusnya.
- Get data by id\
  Pengujian selanjutnya yang saya coba adalah get data by id\
  ![get data by id](images/image-7.png)
  Dari hasil diatas bisa dilihat bahwa endpoint ini sudah bisa dipakai dan berfungsi seperti seharusnya.
- Post data\
  Selanjutnya disini saya akan mencoba untuk menggunakan post data\
  ![data yang akan dimasukkan](images/image-8.png)
  Disini saya memasukkan data nama dan tahun lahir baru di raw bodi berbentuk json seperti diatas.
  ![post data](images/image-9.png)
  Dari hasil diatas bisa dilihat bahwa method ini sudah bisa digunakan.
  Selanjutnya saya akan mengecek apakah method tersebut benar benar berhasil untuk diguanakan membuat data baru. Saya akan mencoba untuk menggunakan\
  ![get all data](images/image-10.png)
  Dari hasil tersebut bisa dilihat bahwa sekarang method tersebut benar benar bisa digunakan untuk insert data.
- Put data by id\
  Setelah melakukan post, disini saya akan mencoba untuk mengedit data seperti berikut
  ![raw json](images/image-11.png)
  Sama seperti sebelumnya, disini saya juga memasukkan data baru seperti diatas.
  Selanjutnya saya mencoba untuk memilih id, disini saya mencoba untuk mengedit data ke-4.\
  ![put data](images/image-12.png)
  Dari hasil diatas bisa dilihat bahwa data tersebut telah berhasil diupdate.
  Selanjutnya saya juga akan mencoba untuk melihat data, apakah data bernomor id 4 sudah berubah.\
  ![get all data](images/image-13.png)
  Dari hasil tersebut bisa dilihat bahwa hasilnya adalah data keempat sudah berubah sesuai dengan data yang saya masukkan tadi.
- Delete data\
  Dan terakhir, disini saya akan mencoba untuk menghapus data, disini saya akan mencoba menghapus data dengan id 4 seperti berikut.\
  ![delete data](images/image-14.png)
  Dari hasil diatas bisa dilihat bahwa hasilnya adalah success, untuk memastikan selanjutnya saya akan mencoba untuk menampilkan seluruh data dari tabel directors\
  ![get all data](images/image-15.png)
  Dari hasil diatas bisa diluhat bahwa sekarang hanya ada 3 data dan data dengan id 4 sudah tidak ada.

## 5. Hasil dan Pembahasan

Pada tahap implementasi pada subbab 4, bisa dilihat bahwa kode program berhasil dimodifikasi sesuai instruksi yang diberikan. Database directors juga dapat dibuat dan bisa menyimpan tabel directors dan data data didalamnya, serta endpoint /directors juga telah berhasil menggunakan query SQL untuk mengakses, menyimpan serta mengelola data.\

Pengujian menggunakan Postman menunjukkan bahwa data sutradara dapat ditambahkan, diperbarui, dihapus, dan ditampilkan secara persisten. Hal ini membuktikan bahwa integrasi antara Express dan SQLite ini telah berjalan sesuai harapan.\

Tantangan yang saya hadapi antara lain adalah memastikan struktur query SQL benar, serta menangani error handling ketika data yang diminta tidak tersedia atau format input tidak sesuai. Melalui proses ini, saya berharap pemahaman saya tentang penggunaan callback dalam logika asinkron ini akan semakin meningkat.

## 6. Kesimpulan

Praktikum ini berhasil menunjukkan bahwa data dapat disimpan secara persisten menggunakan kombinasi SQLite dan Express.js. Saya juga memahami bagaimana cara melakukan refactoring endpoint serta menguji API menggunakan Postman. Dengan demikian, praktikum ini meningkatkan keterampilan saya dalam menghubungkan Node.js dengan basis data dan saya berharap dapat mengimplementasikan apa yang saya pelajari sekarang pada pengembangan proyek-proyek lain kedepannya.
