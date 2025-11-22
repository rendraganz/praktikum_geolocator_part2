## MUHAMMAD RENDRA IRAWAN || 362458302036

### Praktikum Aplikasi Geo Catatan

**Tugas 1 KustomisasiMarker:** Ubah ikon marker agar berbeda-beda tergantung jenis catatan (misal:Toko,Rumah,Kantor).

Disini saat pengguna menekan lama/`long press` pada map, aplikasi akan menampilkan dialog untuk memilih jenis lokasi.

````
  Future<String?> _selectTypeDialog() async {
    return showDialog<String>(
      context: context,
      builder: (context) {
        return SimpleDialog(
          title: Text("Pilih lokasi"),
          children: [
            SimpleDialogOption(
              child: Row(
                children: [
                  Icon(Icons.home_outlined, color: Colors.black87),
                  SizedBox(width: 4),
                  Text("Rumah"),
                ],
              ),
              onPressed: () => Navigator.pop(context, "rumah"),
            ),
            SimpleDialogOption(
              child: Row(
                children: [
                  Icon(Icons.store_outlined, color: Colors.black87),
                  SizedBox(width: 4),
                  Text("Toko"),
                ],
              ),
              onPressed: () => Navigator.pop(context, "toko"),
            ),
            SimpleDialogOption(
              child: Row(
                children: [
                  Icon(Icons.home_work_outlined, color: Colors.black87),
                  SizedBox(width: 4),
                  Text("Kantor"),
                ],
              ),
              onPressed: () => Navigator.pop(context, "kantor"),
            ),
            SimpleDialogOption(
              child: Row(
                children: [
                  Icon(Icons.school_outlined, color: Colors.black87),
                  SizedBox(width: 4),
                  Text("Kampus"),
                ],
              ),
              onPressed: () => Navigator.pop(context, "kampus"),
            ),
            
          ],
        );
      },
    );
  }
````

Lalu ada fungsi `_buildMarkerIcon`. fungsi ini menerima parameter `type` lalu mereturn beberapa icon seperti, rumah, toko, kantor, dan kampus.

````
  Icon _buildMarkerIcon(String type) {
    switch (type) {
      case "rumah":
      return Icon(Icons.home, color: Colors.red, size: 35);
      case "toko":
      return Icon(Icons.store, color: Colors.yellow, size: 35);
      case "kantor":
      return Icon(Icons.home_work, color: Colors.green, size: 35);
      case "kampus":
      return Icon(Icons.home_work, color: Colors.blue[900], size: 35);
      default:
      return Icon(Icons.location_on, color: Colors.blue, size: 35);
    }
  }
````

**Tugas 2 Hapus Data:** Tambahkan fitur untuk menghapus marker yang sudah dibuat.
Pada fitur menghapus marker ini saya gabung dengan detail marker, jadi ketika marker/icon ditekan fungsi `_showMarkerDetail` dipanggil dan menampilkan dialog yang berisi alamat, jenis lokasi, dan tombol hapus.

````
  void _showMarkerDetail(CatatanModel model) {
    showDialog(
      context: context,
      builder: (_) => AlertDialog(
        title: Text(model.note, style: TextStyle(fontWeight: FontWeight.bold)),
        content: Column(
          mainAxisSize: MainAxisSize.min,
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text("Alamat: ${model.address}"),
            SizedBox(height: 6),
            Text("Jenis Lokasi: ${model.type}"),
          ],
        ),
        actions: [
          TextButton(
            onPressed: () {
              _deletemarker(model);
              Navigator.pop(context);
            },
            child: Text("Hapus", style: TextStyle(color: Colors.red)),
          ),
          TextButton(
            onPressed: () => Navigator.pop(context),
            child: Text("Tutup"),
          ),
        ],
      ),
    );
  }
````

**Tugas 3 Simpan Data:** (Opsional) Gunakan `SharedPreferences` atau `Hive` agar data tidak hilang saat aplikasi ditutup.

fungsi `_savedMarkers()` digunakan untuk menyimpan marker memakai `sharedpreferences`. fungsi ini mengconvert setiap objek `CatatanModel` menjadi json string lalu disimpan ke `sharedpreferences` dalam `list<string>`.  
````
  Future<void> _savedMarkers() async {
    SharedPreferences prefs = await SharedPreferences.getInstance();
    List<String> raw = _savedNotes.map((e) => e.toJson()).toList();
    prefs.setStringList("markers", raw);
  }
````

Fungsi `_loadSavedMarkers()` digunakan untuk memuat marker yang tersimpan ketika aplikasi dibuka. jadi fungsi ini memanggil `sharedpreferences` lalu mengambil data list string dengan key "markers". jika belum ada maka kosong/null.
````
  Future<void> _loadSavedMarkers() async {
    SharedPreferences prefs = await SharedPreferences.getInstance();
    List<String> raw = prefs.getStringList("markers") ?? [];

    setState(() {
      _savedNotes.clear();
      _savedNotes.addAll(raw.map((e) => CatatanModel.fromJson(e)).toList());
    });
  }
````

### Hasil Akhir

#### Tampilan Awal Map
- ![tampilan awal map](media/tampilan_awal.jpg)

#### Tampilan Fungsi Find Location
- ![findMyLoacation](media/tampilan_find.jpg)

#### Tampilan Menu Pilihan Jenis Lokasi
- ![menu](media/tampilan_menu.jpg)

#### Tampilan Marker di Map
- ![marker yoman](media/tampilan_marker.jpg)

#### Tampilan Detail Lokasi
- ![info lokasi dan hapus](media/info_lokasi.jpg)