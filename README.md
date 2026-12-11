# NemesIIS PoC (CVE-2026-142748)

![CVE](https://img.shields.io/badge/CVE-2026--142748-critical-red?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square&logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

**Pre-Authentication Remote Code Execution in Microsoft IIS + ASP.NET Framework**

Bu proje, IIS ve ASP.NET Framework üzerinde çalışan sistemlerde (Windows Server 2016, 2019, 2022) kimlik doğrulaması gerektirmeyen (Pre-Auth) Uzaktan Kod Yürütme (RCE) zafiyeti olan **CVE-2026-142748**'yi (NemesIIS) test etmek ve sömürmek için geliştirilmiş gelişmiş bir Python PoC aracıdır.

> ⚠️ **Yasal Uyarı (Disclaimer):** Bu araç sadece **eğitim**, **yetkili sızma testleri (Pentest)** ve **CTF/Lab** ortamları için geliştirilmiştir. İzinsiz sistemlerde kullanılması yasa dışıdır. Kullanımdan doğacak tüm sorumluluk kullanıcıya aittir.

---

## 🚀 Özellikler (Features)

Bu araç, standart PoC'lerden farklı olarak "Red Team" operasyonlarına uygun şu gelişmiş özellikleri barındırır:

*   **Raw Socket Kullanımı:** `requests` veya `urllib` kütüphaneleri yerine ham TCP socket kullanır. Bu sayede HTTP.sys'nin (Windows Kernel) URL karakter bozulmalarını ve `400 Bad Request` engellerini atlatır.
*   **Dinamik Padding (Dolgu):** URL uzunluğunu `MAX_PATH` (260 karakter) sınırına göre matematiksel olarak hesaplar (`(depth + 6) * 3`). 404 hatalarını önler.
*   **CORPUS Kelime Hazinesi:** Farklı Windows sürümleri ve mimarilerine (x86, x64, ARM64) ait 40'tan fazla bilinen `WinSxS` dosya yolunu otomatik olarak dener.
*   **İnteraktif Shell:** `--shell` parametresi ile hedefe etkileşimli bir komut satırı (CMD) bırakır. `cd` komutunu takip ederek dizinler arası geçiş yapmanızı sağlar.
*   **HTTPS Desteği:** `--https` parametresi veya `443` portu ile SSL/TLS şifreli bağlantıları destekler.
*   **Chunked Decoder:** Sunucudan gelen `Transfer-Encoding: chunked` yanıtlarını (garip `1c`, `30c` rakamlarını) otomatik temizler.

---

## 🧠 Nasıl Çalışır? (How It Works)

Zafiyet, IIS ve ASP.NET mimarisindeki üç farklı mantık hatasının (Gadget) zincirlenmesiyle çalışır:

1.  **Gadget A (Legacy Path Traversal):** `targetFramework` 4.6.2'den küçük olduğunda devreye giren eski .NET yol normalizasyonu kullanılır. URL'deki `...` ifadeleri, 260 karakter sınırı aşılarak `IsSuspiciousPhysicalPath` kontrolünden kaçırılır ve `..` (dizin aşımı) olarak çözilir.
2.  **Gadget B (Cookieless Rewrite Bypass):** `/(X(A))/` token'ı ile IIS'in path/query ayrım mantığı şaşırtılır. Bu sayede `\..\` dizileri HTTP.sys filtresinden kaçırılarak sistemin `PathInfo` kısmına sızdırılır.
3.  **Gadget C (VB.NET Code Injection):** Sistemdeki `default.aspx` (genellikle WinSxS altında) VB.NET olarak derlenirken, dosya adındaki Unicode karakterler (`”` ve `U+2028`) kullanılarak `#ExternalSource` satırı kırılır. Enjekte edilen `Shared Sub New` (statik kurucu) kodu sayfa yüklenirken çalıştırılır.

---

## 🛠️ Kurulum (Installation)

Araç sadece Python standart kütüphanelerini kullanır. Harici bir kütüphane yüklemenize gerek yoktur.

```bash
git clone https://github.com/ahmedeaygoren/NemesIIS-RCE-PoC
cd NemesIIS-RCE-PoC
python exploit.py --host 192.168.74.148 --cmd whoami
```
Çıktı:
```text
[*] Hedef: http://192.168.74.148
[*] Çalıştırılan Komut: whoami  

[+++] KOMUT ÇIKTISI:
========================================
iis apppool\defaultapppool
========================================
```
---

## Detection

Windows defender şuanda exploiti yakalayıp engelliyebiliyor

```text
The following error occurred: Error code 0x80508023. The program could not find the malware and other potentially unwanted software on this computer. 

Category: Exploit

Description: This program is dangerous and exploits the computer on which it is run.

Recommended action: Remove this software immediately.

Items: 
file:C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Temporary ASP.NET Files\root\e22c2559\92c7e946\App_Web_default.aspx.721ba3a2.k3fbl9_m.0.vb->(UTF-8)
file:C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Temporary ASP.NET Files\root\e22c2559\92c7e946\App_Web_default.aspx.e54e41e2.lln8hrgl.0.vb->(UTF-8)
file:C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Temporary ASP.NET Files\root\e22c2559\92c7e946\App_Web_dudyvxor.0.vb->(UTF-8)
file:C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Temporary ASP.NET Files\root\e22c2559\92c7e946\App_Web_ivs0gpbo.0.vb->(UTF-8)

Get more information about this item online.
```
