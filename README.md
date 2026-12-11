# YouTube Auto Comment Bot (GitHub Actions — Bulut Sürümü)

Bilgisayarın kapalıyken bile tamamen izole bir GitHub Actions bulut ortamında çalışır.

## Güvenlik Özellikleri
- **Sıfır yerel PC erişimi:** Senin bilgisayarına, dosyalarına veya ağına hiç erişimi yoktur.
- **Sıfır araç/komut erişimi:** Doğrudan Gemini API (`google-genai`) kullanılır; dosya okuma veya terminal çalıştırma aracı yoktur.
- **Gerçek `max_output_tokens=180` sınırı** + **500 karakter girdi kesme** + **1500+ karakter spam ön-atlama**.
- **XML etiket kırma koruması** (`<` / `>` karakterleri escape edilir).
- **Kullanıcı bazlı hız sınırı** (aynı kullanıcıya 24 saatte en fazla 2 yanıt).
- **Çıktı güvenlik filtresi** (URL/link, IP, dosya yolu, API key, şifre, AI/bot kelimesi, sistem promptu sızıntısı engelli).

## Kurulum (3 Adım)
1. GitHub'da **Private (Özel)** bir repo oluştur (ör. `youtube-comment-bot`).
2. Bu klasörü o repoya pushla:
   ```powershell
   git remote add origin https://github.com/<KULLANICI_ADIN>/youtube-comment-bot.git
   git push -u origin main
   ```
3. Repo ayarlarından **Settings → Secrets and variables → Actions → New repository secret** kısmına şu **2 sırrı** ekle:
   - `GEMINI_API_KEY`: https://aistudio.google.com/apikey adresinden ücretsiz aldığın Gemini API anahtarı.
   - `YOUTUBE_TOKEN_JSON`: Bilgisayarındaki `C:\Users\m4491\mcp-servers\youtube-analytics-mcp\token.json` dosyasının tam içeriği.

## Kuralları Düzenleme
GitHub üzerinden doğrudan `comment_rules.md` dosyasını düzenleyip kaydedebilirsin; bir sonraki çalışmada otomatik geçerli olur.
Sana bırakılan yorumlar repodaki `pending_review.md` dosyasına eklenir.

## Zamanlama (Türkiye Saati — UTC+3)
- **10:00 – 00:00 arası:** Her saat başı
- **Gece 01:00 – 10:00 arası:** Sadece 1 kez (**05:00**)
- İstediğin zaman GitHub **Actions → YouTube Auto Comment Bot → Run workflow** butonundan `dry_run: true` seçip manuel test edebilirsin.
