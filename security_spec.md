# Security Specification & Payload-First TDD (`Jurnal Trading Forex`)

## 1. Data Invariants

1. **Isolasi Kepemilikan Pengguna (Strict Tenant Isolation)**
   - Seluruh dokumen (`/users/{userId}/private/preferences`, `/users/{userId}/accounts/{accountId}`, dan `/users/{userId}/accounts/{accountId}/entries/{entryId}`) hanya boleh dibaca, dibuat, diubah, dan dihapus oleh pemilik sah yang terautentikasi (`request.auth != null && request.auth.token.email_verified == true && request.auth.uid == userId`).
2. **Integritas Relasional Induk-Anak (Master Gate)**
   - Setiap catatan trading (`entries/{entryId}`) wajib terikat ke `accountId` induk yang sah dan dimiliki oleh `request.auth.uid`, diverifikasi di level rules menggunakan `get()` / `getAfter()`.
3. **Skema Ketat & Anti-Ghost Fields**
   - Setiap operasi `create` memvalidasi `keys().hasAll(...)` dan `keys().hasOnly(...)` termasuk nested map (`settings`, `visibleColumns`).
   - Setiap operasi `update` diawali oleh fungsi validator `isValid*(incoming())`, mempertahankan field imutabel (`userId`, `accountId`, `createdAt`), dan membatasi perubahan lewat `affectedKeys().hasOnly(...)`.
4. **Integritas Temporal & Validasi ID**
   - `createdAt` dan `updatedAt` wajib sama dengan `request.time` dari server Firestore.
   - Seluruh variabel path ID (`accountId`, `entryId`) divalidasi dengan `isValidId()` (`^[a-zA-Z0-9_\-]+$`, panjang maksimal 128 karakter) pada operasi dokumen tunggal (`get`, `create`, `update`, `delete`).

## 2. The "Dirty Dozen" Adversarial Payloads (Harus Ditolak `PERMISSION_DENIED`)

1. **Unauthenticated Read/Write**: Pembacaan atau penulisan tanpa `request.auth`.
2. **Unverified Email Spoof**: Pengguna dengan `email_verified: false` mencoba menulis dokumen akun atau entri.
3. **Cross-User Access (IDOR)**: Pengguna `uid-B` mencoba `get`/`list`/`write` ke `/users/uid-A/accounts/akun-1`.
4. **Identity Spoofing in Payload**: Pengguna `uid-A` membuat akun di `/users/uid-A/accounts/akun-2` dengan `userId: "uid-B"`.
5. **Ghost Field Injection (Shadow Update)**: Menambahkan field ilegal seperti `isAdmin: true` atau `role: "admin"` pada dokumen akun, entri, atau preferensi.
6. **Immutable Field Tampering**: Mengubah `createdAt`, `userId`, atau `accountId` saat `update`.
7. **Client Timestamp Forgery**: Mengirim `createdAt` atau `updatedAt` bukan `request.time`.
8. **ID Poisoning (Path Traversal / 1.5KB ID)**: Membuat dokumen dengan `accountId` sepanjang 1500 karakter atau mengandung karakter `/` / spasi.
9. **Parent Orphan Write**: Membuat `entries/{entryId}` di bawah `accountId` yang belum/tidak ada atau dimiliki user lain.
10. **Nested Settings Poisoning**: Mengirim `accountType: "VIP"` atau `kursRealtime: -500` atau `defaultPair` > 24 karakter di dalam `settings`.
11. **Entry Schema & Size Poisoning**: Mengirim `tanggal: "2026/10/19"` (format salah), `posisi: "Hack"`, atau `catatan` sepanjang 2000 karakter (> 500).
12. **Blanket List Query Bypass**: Melakukan `list` pada koleksi `entries` dengan `accountId` yang tidak cocok dengan `resource.data.accountId`.
