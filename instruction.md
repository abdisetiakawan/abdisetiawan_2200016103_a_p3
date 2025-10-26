### b.

Menambahkan Dependensi ^4^

**Buka file **`<span class="citation-31">pubspec.yaml</span>`, lalu tambahkan package berikut di bagian `<span class="citation-31">dependencies</span>`: ^5^

**YAML**

```
[cite_start]dependencies: [cite: 60]
  [cite_start]flutter: [cite: 60]
    [cite_start]sdk: flutter [cite: 61]
  [cite_start]sqflite: 2.3.3 [cite: 61]
  [cite_start]path: 1.9.0 [cite: 61]
```

**Kemudian jalankan: **^6^

**Bash**

```
$ flutter pub get [cite: 63]
```

**Bisa juga menggunakan perintah: **^7^

**Bash**

```
$ flutter pub add sqflite path [cite: 66]
```

**Package **`<span class="citation-28">sqflite</span>` digunakan untuk operasi database SQLite, sedangkan `<span class="citation-28">path</span>` membantu menentukan lokasi penyimpanan database di perangkat. ^8^

---

### c.

Membuat Model Data (models/note.dart) ^9^

**Model digunakan untuk merepresentasikan data dalam bentuk objek Dart. **^10^

**Dart**

```
class Note { [cite: 69]
  final int? id; [cite: 70]
  final String title; [cite: 71]
  final String content; [cite: 72]

  Note({ [cite: 73]
    this.id, [cite: 75]
    required this.title, [cite: 76]
    required this.content, [cite: 77]
  }); [cite: 74]

  Map<String, dynamic> toMap() { [cite: 78]
    return { [cite: 79]
      'id': id, [cite: 80]
      'title': title, [cite: 81]
      'content': content, [cite: 82]
    }; [cite: 83]
  } [cite: 84]

  factory Note.fromMap(Map<String, dynamic> map) { [cite: 85]
    return Note( [cite: 86]
      id: map['id'], [cite: 87]
      title: map['title'], [cite: 88]
      content: map['content'], [cite: 89]
    ); [cite: 90]
  }
}
```

---

### d.

Membuat Database Helper (db/database_helper.dart) ^11^

**Bagian ini bertanggung jawab mengatur semua proses penyimpanan, pembacaan, dan penghapusan data. **^12^

**Dart**

```
import 'package:sqflite/sqflite.dart'; [cite: 93]
import 'package:path/path.dart'; [cite: 94]
import '../models/note.dart'; [cite: 95]

class DatabaseHelper { [cite: 96]
  static final DatabaseHelper instance = DatabaseHelper._init(); [cite: 97]
  static Database? _database; [cite: 98, 99]

  DatabaseHelper._init(); [cite: 100]

  Future<Database> get database async { [cite: 101]
    if (_database != null) return _database!; [cite: 103]
    _database = await _initDB('notes.db'); [cite: 104, 105]
    return _database!; [cite: 106]
  } [cite: 102]

  Future<Database> _initDB(String filePath) async { [cite: 107]
    final dbPath = await getDatabasesPath(); [cite: 109]
    final path = join(dbPath, filePath); [cite: 110]
    return await openDatabase(path, version: 1, onCreate: _createDB); [cite: 111]
  } [cite: 108]

  Future _createDB(Database db, int version) async { [cite: 112]
    await db.execute(''' [cite: 113]
      CREATE TABLE notes ( [cite: 114]
        id INTEGER PRIMARY KEY AUTOINCREMENT, [cite: 115]
        title TEXT NOT NULL, [cite: 116]
        content TEXT NOT NULL [cite: 117]
      ) [cite: 118]
    ''');
  } [cite: 119]

  Future<int> insert(Note note) async { [cite: 120]
    final db = await instance.database; [cite: 121]
    return await db.insert('notes', note.toMap()); [cite: 122]
  } [cite: 123]

  Future<List<Note>> getAllNotes() async { [cite: 124]
    final db = await instance.database; [cite: 126, 127]
    final result = await db.query('notes', orderBy: 'id DESC'); [cite: 128, 129]
    return result.map((e) => Note.fromMap(e)).toList(); [cite: 130]
  } [cite: 125]

  Future<int> update(Note note) async { [cite: 131]
    final db = await instance.database; [cite: 132, 133]
    return await db.update( [cite: 134]
      'notes', [cite: 135]
      note.toMap(), [cite: 136]
      where: 'id = ?', [cite: 137]
      whereArgs: [note.id], [cite: 138]
    ); [cite: 139]
  } [cite: 140]

  Future<int> delete(int id) async { [cite: 141]
    final db = await instance.database; [cite: 143]
    return await db.delete('notes', where: 'id = ?', whereArgs: [id]); [cite: 144]
  } [cite: 142]

  Future close() async { [cite: 145]
    final db = await instance.database; [cite: 146]
    db.close(); [cite: 147]
  } [cite: 148]
} [cite: 149]
```

---

### e.

Membuat Tampilan Daftar Catatan (screens/home_screen.dart) ^13^

**Tampilan utama untuk menampilkan dan menghapus data catatan. **^14^

**Dart**

```
import 'package:flutter/material.dart'; [cite: 152]
import '../db/database_helper.dart'; [cite: 153]
import '../models/note.dart'; [cite: 154]
import 'note_form.dart'; [cite: 155]

class HomeScreen extends StatefulWidget { [cite: 156]
  const HomeScreen({super.key}); [cite: 158]
  @override [cite: 159]
  State<HomeScreen> createState() => _HomeScreenState(); [cite: 160]
} [cite: 157]

class _HomeScreenState extends State<HomeScreen> { [cite: 161]
  final db = DatabaseHelper.instance; [cite: 162, 163]
  List<Note> notes = []; [cite: 164]

  @override [cite: 165]
  void initState() { [cite: 166]
    super.initState(); [cite: 168]
    _loadNotes(); [cite: 169]
  } [cite: 167]

  Future<void> _loadNotes() async { [cite: 170]
    final data = await db.getAllNotes(); [cite: 172]
    setState(() => notes = data); [cite: 173]
  } [cite: 171]

  void _openForm({Note? note}) async { [cite: 174]
    final result = await Navigator.push( [cite: 175]
      context, [cite: 177]
      MaterialPageRoute(builder: (context) => NoteForm(note: note)), [cite: 178]
    ); [cite: 176]
    if (result == true) { [cite: 179]
      _loadNotes(); [cite: 180]
    } [cite: 181]
  } [cite: 182]

  @override [cite: 183]
  Widget build(BuildContext context) { [cite: 184]
    return Scaffold( [cite: 185]
      appBar: AppBar(title: const Text('Catatan SQLite')), [cite: 186]
      floatingActionButton: FloatingActionButton( [cite: 187, 191]
        onPressed: () => _openForm(), [cite: 188, 189]
        child: const Icon(Icons.add), [cite: 190]
      ), [cite: 191]
      body: notes.isEmpty [cite: 192]
          ? const Center(child: Text('Belum ada catatan.')) [cite: 193]
          : ListView.builder( [cite: 194]
              itemCount: notes.length, [cite: 195]
              itemBuilder: (context, i) { [cite: 196]
                final note = notes[i]; [cite: 198, 200]
                return Card( [cite: 199]
                  margin: const EdgeInsets.symmetric(horizontal: 12, vertical: 6), [cite: 201]
                  child: ListTile( [cite: 202]
                    title: Text(note.title, style: const TextStyle(fontWeight: FontWeight.bold)), [cite: 203]
                    subtitle: Text( [cite: 204]
                      note.content, [cite: 205]
                      maxLines: 2, [cite: 206]
                      overflow: TextOverflow.ellipsis, [cite: 207]
                    ), [cite: 208]
                    onTap: () => _openForm(note: note), [cite: 209, 210]
                    trailing: IconButton( [cite: 211]
                      icon: const Icon(Icons.delete, color: Colors.redAccent), [cite: 212]
                      onPressed: () async { [cite: 213]
                        await db.delete(note.id!); [cite: 214]
                        _loadNotes(); [cite: 215]
                      }, [cite: 216]
                    ), [cite: 216]
                  ), [cite: 217]
                ); [cite: 217]
              }, [cite: 197]
            ), [cite: 218]
    ); [cite: 219]
  } [cite: 220]
}
```

---

### f.

Membuat Form Tambah/Edit Catatan (screens/note_form.dart) ^15^

**Form ini digunakan untuk menambah atau mengedit data catatan. **^16^

**Dart**

```
import 'package:flutter/material.dart'; [cite: 223]
import '../db/database_helper.dart'; [cite: 223]
import '../models/note.dart'; [cite: 224]

class NoteForm extends StatefulWidget { [cite: 225]
  final Note? note; [cite: 225]
  const NoteForm({super.key, this.note}); [cite: 227]
  @override [cite: 228]
  State<NoteForm> createState() => _NoteFormState(); [cite: 229]
} [cite: 226]

class _NoteFormState extends State<NoteForm> { [cite: 230]
  final _formKey = GlobalKey<FormState>(); [cite: 231]
  final _titleController = TextEditingController(); [cite: 232]
  final _contentController = TextEditingController(); [cite: 233, 237]

  @override [cite: 234]
  void initState() { [cite: 235]
    super.initState(); [cite: 236]
    if (widget.note != null) { [cite: 238]
      _titleController.text = widget.note!.title; [cite: 239, 241]
      _contentController.text = widget.note!.content; [cite: 240, 242]
    } [cite: 243]
  } [cite: 244]

  @override [cite: 245]
  void dispose() { [cite: 246]
    _titleController.dispose(); [cite: 248]
    _contentController.dispose(); [cite: 249]
    super.dispose(); [cite: 250]
  } [cite: 247]

  Future<void> _saveNote() async { [cite: 251]
    if (_formKey.currentState!.validate()) { [cite: 252]
      final db = DatabaseHelper.instance; [cite: 254, 255]
      final newNote = Note( [cite: 256]
        id: widget.note?.id, [cite: 258]
        title: _titleController.text.trim(), [cite: 259]
        content: _contentController.text.trim(), [cite: 260]
      ); [cite: 257]

      if (widget.note == null) { [cite: 261]
        await db.insert(newNote); [cite: 262]
      } else { [cite: 263]
        await db.update(newNote); [cite: 265]
      } [cite: 264]
      Navigator.pop(context, true); [cite: 266]
    } [cite: 253]
  }

  @override [cite: 267]
  Widget build(BuildContext context) { [cite: 268]
    return Scaffold( [cite: 269]
      appBar: AppBar( [cite: 270]
        title: Text(widget.note == null ? 'Tambah Catatan' : 'Edit Catatan'), [cite: 271]
      ), [cite: 272]
      body: Padding( [cite: 273]
        padding: const EdgeInsets.all(16), [cite: 274]
        child: Form( [cite: 275]
          key: _formKey, [cite: 276]
          child: Column( [cite: 277]
            children: [ [cite: 278]
              TextFormField( [cite: 279]
                controller: _titleController, [cite: 280]
                decoration: const InputDecoration( [cite: 281]
                  labelText: 'Judul', [cite: 282]
                  border: OutlineInputBorder(), [cite: 283]
                ), [cite: 284]
                validator: (value) => [cite: 285]
                    value == null || value.isEmpty ? 'Judul tidak boleh kosong' : null, [cite: 286]
              ), [cite: 287]
              const SizedBox(height: 12), [cite: 288]
              TextFormField( [cite: 289]
                controller: _contentController, [cite: 290]
                maxLines: 5, [cite: 291]
                decoration: const InputDecoration( [cite: 292]
                  labelText: 'Isi Catatan', [cite: 293]
                  border: OutlineInputBorder(), [cite: 294]
                ), [cite: 295]
                validator: (value) => [cite: 296]
                    value == null || value.isEmpty ? 'Isi catatan tidak boleh kosong' : null, [cite: 297]
              ), [cite: 298]
              const SizedBox(height: 20), [cite: 299]
              ElevatedButton.icon( [cite: 300]
                onPressed: _saveNote, [cite: 301]
                icon: const Icon(Icons.save), [cite: 302]
                label: const Text('Simpan'), [cite: 303]
              ), [cite: 304]
            ], [cite: 305]
          ), [cite: 306]
        ), [cite: 307]
      ),
    ); [cite: 307]
  }
}
```

---

### g.

Menjalankan Aplikasi ^17^

**Gunakan perintah: **^18^

**Bash**

```
$ flutter run [cite: 310]
```
