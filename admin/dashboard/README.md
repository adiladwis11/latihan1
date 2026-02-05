Latihan 1
Eksperimen 1
sessionTest: [hilang/ada?] ada
persistentTest: [hilang/ada?] ada

Eksperimen 2
|Halaman                    |cookieRoot|cookieAdmin|
|/index.html                |Muncul    |Tdk Muncul |
|/admin/index.html          |Muncul    |Muncul     |
|/admin/dashboard/index.html|Muncul    |Muncul     |

Cookie dengan Path=/admin akan dikirim ke:
- /admin ✓ atau ✗? _✓_
- /admin/dashboard ✓ atau ✗? _✓_
- /profile ✓ atau ✗? _✗_
- / ✓ atau ✗? _✗_

Eksperimen 3
Cookie Secure tersimpan di localhost HTTP? __Ya__ (Ya/Tidak)
Mengapa bisa tersimpan? Di localhost, Secure cookie bisa tersimpan karena browser exception. Di production HTTP, cookie akan ditolak - harus pakai HTTPS.
