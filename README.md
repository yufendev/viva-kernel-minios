# viva-minios — Kernel 4.14.186 + KernelSU (GitHub Actions)

Folder ini siap langsung di-push ke repo GitHub **baru** milikmu supaya kamu bisa compile kernel `viva` **4.14.186** (cocok dengan `lineage-18.1-20230928-UNOFFICIAL-viva.zip`) tanpa berat-beratin PC lokal.

## Cara Pakai
1. Buat repo baru di GitHub (misal `viva-kernel-minios`).
2. Push isi folder `kernel-ksu-gha` ini ke repo tersebut:
   ```powershell
   cd "C:\Users\yufendev\.gemini\antigravity\scratch\viva-minios\kernel-ksu-gha"
   git init
   git add .
   git commit -m "Add viva 4.14.186 KernelSU GitHub Actions workflow"
   git branch -M main
   git remote add origin https://github.com/<USERNAME>/viva-kernel-minios.git
   git push -u origin main
   ```
3. Buka tab **Actions** di GitHub → pilih **Build viva 4.14.186 Kernel + KernelSU Next** → klik **Run workflow**.
4. Tunggu ~15–25 menit → download artifact **`viva-4.14.186-minios.zip`** (format AnyKernel3, tinggal flash di recovery/OrangeFox, atau ambil `Image.gz-dtb` untuk repack `boot.img`).

## Catatan Penting (Kernel 4.14 Non-GKI)
- Branch resmi Xiaomi `MiCode/Xiaomi_Kernel_OpenSource` (`viva-r-oss`) tepat berada di **Linux 4.14.186**, cocok dengan kernel prebuilt di `boot.img` LineageOS 18.1 kamu.
- Untuk kernel **4.14**, `CONFIG_KPROBES=y` kadang kurang stabil di sebagian SoC MediaTek. Kalau workflow sukses tapi HP *bootloop*/reboot sendiri, coba ganti ke **manual hook** atau jalankan workflow dengan `enable_ksu=false` dulu untuk memastikan kernel polosnya boot normal!
- **Selalu tes dulu atau simpan backup `boot.img` asli** (`C:\Users\yufendev\Downloads\Telegram Desktop\LINEAGE11\boot.img`) sebelum flash.
