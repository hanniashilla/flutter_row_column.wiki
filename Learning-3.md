
## Learning
```dart
// Code

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: Text("Latihan Row dan Column"),),
        body: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          crossAxisAlignment: CrossAxisAlignment.start,
          children: <Widget>[
            Text("Text 1"),
            Text("Text 2"),
            Text("Text 3"),
            Row(
              children: <Widget>[
              Text("Text 4"),
              Text("Text 5"),
              Text("Text 6"),                
              ],
            )
          ],
        ),
        //  body: Row(
        //   mainAxisAlignment: MainAxisAlignment.center,
        //   children: <Widget>[
        //     Text("Text 1"),
        //     Text("Text 2"),
        //     Text("Text 3"),
        //   ],
        // ),
      ),
    );
  }
}
```

- `Column` digunakan untuk membuat kolom, disini widget yg di isi kedalam kolom akan secara otomatis ditempatkan dibawah widget sebelumnya
- `Row` digunakan untuk membuat baris, disini widget yg di isi kedalam kolom akan secara otomatis ditempatkan disebelah widget sebelumnya
- `<Widget>[]` digunakan untuk menampung widget
- `MainAxisAlignment` digunakan untuk membuat pengaturan _alignment_. Pada Column, akan diatur secara vertikal. Untuk Row akan diatur secara horizontal
- `CrossAxisAlignment` digunakan untuk memberikan tambahan pengaturan alignment