# Manual test checklist: feat/prd-gaps (Laragon)

## Setup (run these yourself)
```bash
git switch feat/prd-gaps && git pull
composer install
php artisan migrate:fresh --seed     # wipes findit_campus and reloads the demo data
php artisan storage:link             # once
php artisan serve                    # terminal 1
php artisan test                     # optional: in-memory SQLite, does not touch MySQL
```
Leave `GEMINI_API_KEY` empty for this run. All passwords are `findit123`. Use a private window for a second user.
Reset between runs with `php artisan migrate:fresh --seed`. Keeping existing data instead? Run `php artisan migrate`: it adds migration 2026_12_11_000008 (the `auto_rejected` column).

| Account | Plays |
|---|---|
| admin@telkomuniversity.ac.id | Admin |
| dimas@student.telkomuniversity.ac.id | Owner: lost motorbike key, Rani's key is a candidate |
| rani@student.telkomuniversity.ac.id | Finder: motorbike key, umbrella, flash drive |
| salsa@student.telkomuniversity.ac.id | Second claimant on the key; finder of the headphones |
| bagas@student.telkomuniversity.ac.id | Pending wallet claim (Nadia's); third claimant on the key |
| nadia@student.telkomuniversity.ac.id | Wallet finder; claimant of the headphones (approved) |

## Finder setup (rani)
- [ ] Create a found report, category Kartu & Dokumen, with Nama di kartu and the 4 NIM digits and a photo → it saves and you see both private fields.
- [ ] Create a found report without a photo → "Foto wajib untuk laporan barang temuan."

## Guest (logged out)
- [ ] Open `/` → the map loads with photo markers.
- [ ] Open Rani's KTM report → the name on the card, the NIM digits and the secret detail are not shown.
- [ ] Open `/claims/1/proof-photo` → you are sent to `/login`.
- [ ] Open the report's `/s/{token}` link and its `/r/{code}` link → both open the same report.

## Owner (dimas)
- [ ] Create a lost report with a wrong captcha sum → "Jawaban hitungan salah, coba lagi.", inputs kept, new sum shown.
- [ ] Submit it with the right sum → it saves and the detail page says it was created.
- [ ] Open the lost motorbike key → Rani's key is listed as a candidate.
- [ ] Claim Rani's key with a proof photo, linking the lost report → the claim is Menunggu and shows the photo.
- [ ] Submit a claim with a 4-character answer → you get the minimum length error.
- [ ] (After Rani approves) the Klaim Saya tab and the linked lost report in Laporan Saya both show "Serah terima berjalan".
- [ ] Click "Saya sudah menerima barang" before Rani confirms → the claim stays Disetujui and Rani gets an alert.
- [ ] Other run, as bagas: cancel the pending wallet claim → it becomes Dibatalkan, Nadia gets an alert, and the stepper shows no red X.
- [ ] As salsa or bagas (a stranger), open Dimas's `/claims/{id}` and `/claims/{id}/proof-photo` → both give 403.

## Finder (rani, with claims on the key from salsa, bagas and dimas)
- [ ] Open a claim → you see the answer, the proof and the proof photo next to your secret detail.
- [ ] Approve Salsa's claim → the chat opens and Bagas and Dimas are auto-rejected, each with an alert that gives the reason.
- [ ] "Batalkan persetujuan" with no reason → error; with the reason `Barang ini sudah disetujui penemu untuk pengklaim lain.` (the auto-reject sentence) → Salsa's claim is Ditolak and the key is Aktif again.
- [ ] As salsa, open "Ajukan Klaim" on the key → refused: "sudah pernah ditolak", even with that reason.
- [ ] As dimas, claim the key again → allowed (he was only auto-rejected).
- [ ] Approve Dimas, then "Saya sudah menyerahkan barang" → the claim stays Disetujui until Dimas confirms, and Dimas no longer sees "Batalkan klaim".
- [ ] After both confirm → the claim is Diserahkan, the key and Dimas's lost report are Selesai, and the chat is read-only.
- [ ] Try to close a report that has an approved claim → told to confirm the handover or contact the admin.
- [ ] Laporan Saya → found report with an approved claim shows "Serah terima berjalan".

## Admin (admin)
- [ ] Open the headphone claim (#2) in Admin → Pantau Klaim → no handover button, only "Batalkan klaim" (for abuse only) with a reason field.
- [ ] Open its "Halaman klaim & chat" → no confirm buttons and no chat input, only "Chat ini hanya untuk penemu dan pengklaim."
- [ ] Cancel it with no reason → error; with a reason → it shows Ditolak with the reason.
- [ ] Log in as nadia and as salsa → both have an alert with the reason.
- [ ] In HeidiSQL: `select * from status_logs where kind='claim' and ref_id=2` → the last row is approved → rejected with the reason (no UI shows the log yet).
- [ ] Hide a report → it leaves the map; a pending claim on it can no longer be approved (409 "Klaim ini sudah diputuskan atau laporannya sudah tidak aktif.").

## Edge cases
- [ ] **Two tabs, decide:** as the finder, open two pending claims on one item; approve one, then approve the other in the stale tab → "Status klaim ini sudah berubah. Periksa lagi sebelum melanjutkan."
- [ ] **Two tabs, handover:** confirm twice from two tabs of the same user → counted once, no error page.
- [ ] **Stale cancel:** the claimant keeps a tab open, the finder confirms, then the claimant clicks "Batalkan klaim" → 409 "Penemu sudah menyerahkan barangnya...".
- [ ] **Stale revoke:** the finder keeps a tab open, the claimant confirms, then the finder revokes → 409 "Pengklaim sudah mengonfirmasi...".
- [ ] **Expiry:** in HeidiSQL set `expires_at` to yesterday on one `open` report, one `in_claim` report with only pending claims, and the headphone report (approved claim). Run `php artisan reports:expire` → "2 laporan kedaluwarsa.": the first two are Kedaluwarsa with claims Dibatalkan and alerts, the headphones are untouched.
- [ ] **Expiry again:** run `php artisan reports:expire` a second time → "0 laporan kedaluwarsa." and no new alerts.
- [ ] **Extend:** as the owner press "Perpanjang 30 hari" → Aktif again; expire it again → the button is gone.
- [ ] **Wrong captcha:** covered in Owner; also an empty answer → "Jawab soal hitungan dulu."
- [ ] **Photo without a Gemini key:** pick a photo in the report form → "Deteksi otomatis tidak tersedia, isi manual." and the report still saves.
- [ ] **Login lock:** 5 wrong passwords → the 6th attempt says to try again in about 15 minutes.
