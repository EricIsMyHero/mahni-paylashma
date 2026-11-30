# Vibe — Musiqi və Video Paylaşımı

YouTube, birbaşa video və audio keçidlərini vahid siyahıda toplamaq və brauzerdə oynatmaq üçün Azərbaycan dilində veb interfeys. Media siyahısı Firebase Realtime Database vasitəsilə yenilənir.

[Layihə səhifəsini aç](https://unecstudentshub.com/mahni-paylashma/)

## İmkanlar

- Videoları YouTube və birbaşa keçidlər üzrə filtrləmək.
- Mahnıları daxili pleyerdə növbə ilə dinləmək və səs səviyyəsini tənzimləmək.
- Başlığa görə axtarış etmək və media keçidini kopyalamaq, WhatsApp və ya Telegram vasitəsilə paylaşmaq.

## Lokal işə salmaq

Repozitoriyanın kök qovluğunda Python 3 ilə statik server başladın.

```bash
python3 -m http.server 3000 --bind 127.0.0.1
```

Brauzerdə `http://127.0.0.1:3000/` ünvanını açın. Media siyahısı üçün Firebase SDK və Realtime Database, oynatma üçün müvafiq media ünvanları əlçatan olmalıdır.

Siyahıya qeyd əlavə etmək və silmək konfiqurasiya edilmiş Firebase layihəsinə təsir edir. Bu əməliyyatları sınaqdan keçirmək üçün [script.js](script.js) faylındakı `firebaseConfig`-i öz sınaq layihənizə yönəldin və Realtime Database qaydalarını həmin mühitdə idarə edin.

## Əsas fayllar

| Fayl | Təyinat |
| --- | --- |
| [index.html](index.html) | Media bölmələri, pleyer və paylaşım forması |
| [style.css](style.css) | Komponentlərin görünüşü və ekran ölçülərinə uyğun tərtibat |
| [script.js](script.js) | Media siyahısının sinxronlaşdırılması, filtrlər və pleyer |
