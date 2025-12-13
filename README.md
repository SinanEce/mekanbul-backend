# Mekanbul Backend

**DEMO:** [Bana Tıkla](https://mekanbul-backend-nu.vercel.app/)

Bu repo **Mekanbul Backend** uygulamasının basit **Node.js + Express + Mongoose** backend’idir.

## Kısa Açıklama

* API, mekan (venue) verilerini yönetir: listeleme, ekleme, görüntüleme, güncelleme ve silme.
* MongoDB Cloud kullanır. Bağlantı bilgisi için: `app_api/models/db.js`

## Kurulum

```bash
cd /path/to/mekanbul-backend
npm install
```

## Uygulamayı Çalıştırma

```bash
npm start
```

## API Endpoints

* Tüm mekanları listele: **GET** `/api/venues`
* Yeni mekan ekle: **POST** `/api/venues`
* Mekan detayını getir: **GET** `/api/venues/:venueid`
* Mekanı güncelle: **PUT** `/api/venues/:venueid`
* Mekanı sil: **DELETE** `/api/venues/:venueid`
* Yorum ekle (mekana): **POST** `/api/venues/:venueid/comments`
* Yorum getir: **GET** `/api/venues/:venueid/comments/:commentid`
* Yorum güncelle: **PUT** `/api/venues/:venueid/comments/:commentid`
* Yorum sil: **DELETE** `/api/venues/:venueid/comments/:commentid`

## Postman Test Sonucu

Aşağıda Postman ile alınmış test sonuçlarının ekran görüntüsü bulunmaktadır.

![MEKAN LISTELE](./tests/MEKAN%20LISTELE.png)
![MEKAN EKLE](./tests/MEKAN%20EKLE.png)
![MEKAN GETIR](./tests/MEKAN%20GETIR.png)
![MEKAN GUNCELLE](./tests/MEKAN%20GUNCELLE.png)
![MEKAN SIL](./tests/MEKAN%20SIL.png)
![YORUM EKLE](./tests/YORUM%20EKLE.png)
![YORUM GETIR](./tests/YORUM%20GETIR.png)
![YORUM GUNCELLE](./tests/YORUM%20GUNCELLE.png)
![YORUM SIL](./tests/YORUM%20SIL.png)