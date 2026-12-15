[English](README.md) | **Türkçe**

# RAC-LAB ROVER — Otonom İnsansız Kara Aracı

**TEKNOFEST 2026 İnsansız Kara Aracı (İKA) Yarışması · En İyi Tasarım Ödülü**

Konya Teknik Üniversitesi Robotik, Otomasyon ve Kontrol Ar-Ge Laboratuvarı'nda
(RAC-LAB) Kapsül RAC-LAB ROVER Takımı tarafından geliştirilen tam otonom bir kara
aracı. Haritasız yerel navigasyon, çoklu sensör füzyonu, gerçek zamanlı algılama ve
otonom lazer nişan taretinden oluşan bir ROS 2 yazılım yığını üzerinde çalışır.

> Bu depo bir proje tanıtımıdır. Kaynak kod gizli bir depoda tutulmaktadır;
> istek üzerine kod erişimi paylaşılabilir.

<p align="center">
  <img src="images/vehicle.jpeg" alt="RAC-LAB ROVER aracı" width="480"/>
</p>

<!-- FOTOĞRAF / VİDEO YERİ: buraya yarışma günü fotoğrafı veya demo videosu linki ekleyin -->

---

## Sonuçlar

**TEKNOFEST 2026 Güneydoğu, İnsansız Kara Aracı Yarışması**'nda:

- **En İyi Tasarım Ödülü**
- Kayan engeli geçen **ilk ve tek takım**
- Atış görevinde hedefi **tam merkezden** vurma
- Yarışma günü parkuru otonom olarak bitiren **ilk ve tek takım**

---

## Görev

Yarışma parkuru birkaç otonom görevi tek bir koşuda birleştirir:

| Bölüm | Görev |
|:-----:|:-----|
| 1 | Düz parkurda serbest sürüş |
| 2–4 | Tabela tespiti ve hız uyarlama |
| 5 | Koni slalomu (zig-zag manevrası) |
| 6 | Kayan engeli geçme (20 cm/s hızla hareket eden engel) |
| 7 | Sınırlandırılmış viraj (doğru şerit takibi) |
| — | Eşmerkezli daire hedefe lazerle nişan / atış |

<p align="center">
  <img src="images/senaryo.png" alt="Yarışma parkuru" width="720"/>
</p>

---

## Sisteme Genel Bakış

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     ROVER YAZILIM YIĞINI (ROS 2)                         │
│                                                                          │
│  SENSÖRLER                  NAVİGASYON                                   │
│  2x RPLidar S2         ──▶  çift LiDAR tarama birleştirme                │
│  ZED 2 stereo kamera   ──▶  rf2o lazer odometrisi + EKF sensör füzyonu   │
│  2x IMU                     frontier "havuç" hedef üretici (C++)         │
│                             Nav2 MPPI kontrolcü + yerel maliyet haritası │
│                             takılma önleme ve hareket ayrıştırma (C++)   │
│                                                                          │
│  ALGILAMA                   KONTROL                                      │
│  YOLOv8 (ONNX) koni ve      Davranış Ağacı orkestrasyonu                 │
│  tabela tespiti             PID koridor takibi (C++)                     │
│  eşmerkezli hedef           otonom lazer nişan + pan-tilt taret          │
│  tespiti (OpenCV)                                                        │
└──────────────────────────────────────────────────────────────────────────┘
```

### Navigasyon

- **Haritasız yerel navigasyon:** bir C++ düğümü birleştirilmiş LiDAR taramasını ileri
  bir sektörde analiz eder ve aracın önüne dinamik bir "havuç" hedef koyar. Bir köprü
  düğümü bunu Nav2 **MPPI** kontrolcüsü için ara noktalı bir yola çevirir.
- **Takılma önleme:** aracın yük altında durduğunu algılar ve komutu adım adım artırır.
- **PID koridor takibi:** aracı engellerin ortasında tutan, acil kaçınma içeren
  alternatif bir mod.
- **Donanımsız test:** bir C++ simülatörü slalom, kayan engel ve viraj bölümlerini
  ışın izlemeli (raycast) LiDAR ile sentezler; böylece yığın Gazebo olmadan masaüstünde
  test edilebilir.

### Sensör Füzyonu

- İki RPLidar S2 tek bir taramada birleştirilir.
- ZED stereo kamera odometrisi, 2 IMU, 2 LiDAR ve rf2o lazer odometrisi tek bir
  **Genişletilmiş Kalman Filtresi (EKF)** içinde birleştirilerek bütünleşik ve sağlam
  bir odometri elde edilir.

### Algılama — Tabela Okuma

Bir YOLOv8s modeli parkurdaki 13 tabela sınıfını (1–11 arası sayılar, DUR ve üzeri
çizili 11) okur. Kararlı okuma katmanı bir tabelayı ancak art arda birkaç karede
gördükten sonra onaylar; bu da yanlış tetiklemeyi önler.

| Metrik (doğrulama seti, modelin hiç görmediği 612 görsel) | Değer |
|:--|:--:|
| mAP@50 | 0.992 |
| mAP@50-95 | 0.944 |
| Precision / Recall | 0.98 / 0.98 |
| Hız | 31.6 FPS (RTX 3050) |

Model yapay olarak bozulmuş koşullarda da (kırmızı tabela, karanlık, aşırı güneş,
bulanıklık, gürültü) mAP@50 = 0.992 değerini korudu. Model Jetson üzerinde ONNX Runtime
veya TensorRT ile çalışır.

### Otonom Lazer Nişan (Hava Savunma Sistemi görevi)

- ZED kamera görüntüsünde eşmerkezli daire hedefi tespit eder ve merkezini alt-piksel
  hassasiyetle bulmak için **üzerine zoom yapar** (sentetik testte yaklaşık 0.11 px
  merkez hatası).
- Bir durum makinesi **SEARCH → ALIGN → FIRE → DONE** akışını yürütür. Nişan lazer
  kapalıyken alınır; lazer açıkken gimbal kilitlenir ve hareket komutu almaz.
- Elektronik ekibinin micro-ROS / STM32 pan-tilt taretine, onların arayüzünü
  değiştirmeden, ayar dosyasıyla yönetilen bir ROS 2 adaptörü üzerinden bağlanır.

<!-- FOTOĞRAF / VİDEO YERİ: buraya taretin hedefe kilitlendiği kısa bir video ekleyin -->

---

## Araç

<p align="center">
  <img src="images/ktr.png" alt="Araç ölçüleri" width="640"/>
</p>

---

## Teknolojiler

| Alan | Araçlar |
|:--|:--|
| Ara katman | ROS 2 Humble, Ubuntu 22.04 |
| Navigasyon | Nav2 (MPPI kontrolcü, costmap 2D), özel C++ düğümleri |
| Konumlama | robot_localization EKF, rf2o lazer odometrisi, TF2 |
| Algılama | YOLOv8, ONNX Runtime, TensorRT, OpenCV, ZED SDK |
| Davranış | BehaviorTree.CPP |
| Donanım | 2x RPLidar S2, ZED 2 stereo kamera, 2x IMU, NVIDIA Jetson, STM32 (micro-ROS) |
| Diller | C++17, Python 3 |

---

## Benim Rolüm

**Ahmet Selim İlhan** — Otonom Sistemler Yazılım Geliştiricisi (Eylül 2025 – günümüz)

- ZED stereo kamera odometrisini, 2 IMU'yu, 2 LiDAR'ı ve rf2o lazer odometrisini tek
  bir EKF içinde birleştirerek bütünleşik ve sağlam bir odometri elde ettim.
- Takımın haritasız yerel haritalama yaklaşımı ve özgün bir waypoint atama algoritması
  üzerinde çalıştım; bu sayede dinamik engelli parkurda otonom navigasyon sağlandı.
- Aracın Hava Savunma Sistemi'nin otonom hedefleme yazılımını ZED kamera görüntüsü
  üzerinde OpenCV ve YOLO tabanlı hedef tespitiyle geliştirdim ve sistemin kontrol
  arayüzünü tasarladım.

GitHub: [aSelim-Ilhan](https://github.com/aSelim-Ilhan)

---

<p align="center">
  <strong>Kapsül RAC-LAB ROVER Takımı</strong><br/>
  RAC-LAB, Konya Teknik Üniversitesi
</p>
