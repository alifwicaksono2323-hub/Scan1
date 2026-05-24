<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Scanner Kasir Web</title>
    <!-- Memuat Library QuaggaJS dari CDN -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/quagga/0.12.1/quagga.min.js"></script>
    <style>
        #interactive { width: 100%; max-width: 500px; margin: auto; }
        video { width: 100%; border: 2px solid #333; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
    </style>
</head>
<body>

    <h2 style="text-align:center;">Scanner Kasir Minimarket</h2>
    <div id="interactive" class="viewport"></div>

    <table id="resultTable">
        <thead>
            <tr>
                <th>Kode Barcode</th>
                <th>Nama Produk</th>
                <th>Harga</th>
            </tr>
        </thead>
        <tbody></tbody>
    </table>

    <script>
        // Simulasi Database Produk
        const databaseProduk = {
            "8991234567890": { nama: "Mie Instan", harga: 3000 },
            "8993988055174": { nama: "Joyko Ct-522", harga: 6000 },
            "8992858213119": { nama: "Bioplacenton", harga: 13500 }
        };

        // Inisialisasi Kamera
        Quagga.init({
            inputStream: {
                type: "LiveStream",
                constraints: {
                    facingMode: "user" // "user" untuk depan, "environment" untuk belakang
                }
            },
            decoder: { readers: ["ean_reader", "code_128_reader"] }
        }, function(err) {
            if (err) { console.log(err); return; }
            Quagga.start();
        });

        // Deteksi Barcode
        Quagga.onDetected(function(result) {
            let code = result.codeResult.code;
            tampilkanHasil(code);
        });

        function tampilkanHasil(code) {
            const table = document.getElementById("resultTable").getElementsByTagName('tbody')[0];
            const produk = databaseProduk[code] || { nama: "Produk Tidak Dikenal", harga: "-" };
            
            // Cek duplikasi agar tidak menambah baris yang sama terus menerus
            const rows = table.getElementsByTagName('tr');
            for(let r of rows) { if(r.cells[0].innerText === code) return; }

            const row = table.insertRow();
            row.insertCell(0).innerText = code;
            row.insertCell(1).innerText = produk.nama;
            row.insertCell(2).innerText = produk.harga;
        }
    </script>
</body>
</html>
