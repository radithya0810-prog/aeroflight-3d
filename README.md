# Aeroflight 3D

Simulator penerbangan single-file berbasis Three.js (r128 lokal, `three.min.js`). Semua fisika, HUD, dan instrumen ditulis tangan tanpa engine tambahan.

## Jalankan

Buka `aeroflight-3d.html` langsung di browser, atau lewat server statis:

```powershell
node -e "const h=require('http'),f=require('fs');h.createServer((q,s)=>{try{s.end(f.readFileSync('.'+q.url))}catch(e){s.statusCode=404;s.end()}}).listen(8777)"
```

Lalu buka `http://localhost:8777/aeroflight-3d.html`.

## Kontrol

| Tombol | Fungsi |
| --- | --- |
| `↑` `↓` | Pitch |
| `←` `→` | Roll |
| `A` `D` | Yaw / kemudi |
| `W` `S` | Gas |
| `F` `V` | Flaps turun / naik (0–15–30°) |
| `T` `G` | Pitch trim naik / turun |
| `Space` | Rem |
| `X` | Panah vektor gaya 3D |
| `B` | Panel sandbox + grafik CL–α |
| `C` | Kamera kabin (first-person) / eksternal |
| `H` | Info fisika · `M` suara |
| `P` | Jeda · `R` ulang |

## Fitur

- Atmosfer ISA: kepadatan udara turun terhadap ketinggian (lift + thrust ikut turun).
- Aerodinamika: sideslip, adverse yaw, torsi/P-factor, bank stability, ban menahan slip lateral di darat.
- Instrumen: PFD (artificial horizon, pitch ladder, bank, slip ball), compass tape, flaps, trim, PAPI 4 lampu (referensi 3°).
- Visualisasi: panah Lift/Drag/Thrust/Weight/Relative Wind, panel sandbox (massa, luas sayap, angin, cincin on/off, engine failure), grafik CL vs α real-time.
- Tabrakan: pohon dan lereng gunung solid, pesawat hancur dengan ledakan, asap, dan puing.
- HUD angin: komponen headwind/tailwind dan crosswind.

## Struktur

```
aeroflight-3d.html   simulator (HTML + CSS + JS satu file)
three.min.js         Three.js r128 (lokal, tanpa CDN)
```

Versi 2D ada di `aeroflight.html` (tidak termasuk repo ini).
