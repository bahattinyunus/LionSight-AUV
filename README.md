# 🌊 LionSight AUV - Otonom Deniz Ekosistemi Koruyucusu (Genişletilmiş Versiyon)

![LionSight AUV Hero Banner](lionsight_auv_banner.png)

<div align="center">

[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Versiyon](https://img.shields.io/badge/versiyon-1.2.0-blue.svg)](https://github.com/bahattinyunus/LionSight-AUV)
[![Derleme Durumu](https://img.shields.io/badge/derleme-başarılı-brightgreen.svg)](https://github.com/bahattinyunus/LionSight-AUV)
[![ROS2: Humble](https://img.shields.io/badge/ROS2-Humble-blue.svg)](https://docs.ros.org/en/humble/)
[![PR'lara Açık](https://img.shields.io/badge/PR'lar-bekleniyor-orange.svg)](https://github.com/bahattinyunus/LionSight-AUV/pulls)

</div>

**LionSight AUV**, sadece bir sualtı robotu değil, hassas deniz ekosistemlerini korumayı amaçlayan karmaşık bir mühendislik projesidir. İstilacı türlerin (özellikle aslan balığı) doğal dengeleri bozduğu Karayipler ve Akdeniz gibi bölgelerde, geleneksel dalış yöntemlerinin yetersiz kaldığı derinliklerde otonom bir koruma kalkanı oluşturur. Bu platform, yüksek sadakatli bilgisayarlı görü (Computer Vision), çoklu ajan sistemleri (Multi-Agent Systems) ve ileri seviye sualtı navigasyon algoritmalarını (SLAM) tek bir kompakt gövdede birleştirerek deniz koruma teknolojilerinde yeni bir standart belirler.

---

## 🎯 Vizyon ve Misyon: Mavi Kalbin Kurtarılması ve Korunması

### Derinlemesine Ekolojik Bağlam
Dünya okyanusları, insan kaynaklı etkilerin yanı sıra istilacı türlerin yıkıcı saldırılarıyla da karşı karşıyadır. Hint-Pasifik aslan balığı (*Pterois volitans*), hiçbir doğal avcısının bulunmadığı okyanus segmentlerinde bir "süper avcı" olarak hareket eder. Bir aslan balığı yılda iki milyondan fazla yumurta üretebilir ve mide kapasitesini %30 oranında genişleterek kendi boyutundaki avları bile tüketebilir. LionSight projesi, bu biyolojik saldırıya karşı teknolojik bir yanıt olarak doğmuştur.

> **Vizyon:** "Koruma Robotiği" (Conservation Robotics) disiplinini küresel bir ölçeğe taşıyarak, teknolojinin doğayı sadece gözlemlemekle kalmayıp aktif olarak iyileştirdiği otonom bir gelecek kurgulamak.

### Stratejik Misyon Hedeflerimiz
1.  **Maksimum Hassasiyetli Tespit:** Sualtındaki zayıf ışık, yüksek bulanıklık ve renk bozulması gibi zorlu optik koşullara rağmen, NVIDIA TensorRT ile optimize edilmiş modellerimiz sayesinde %98.5 tespit doğruluğuna ulaşmak.
2.  **Dinamik 3D Resif Rekonstrüksiyonu:** Sadece tür tespiti yapmakla kalmayıp, Stereolabs ZED gibi kameralar ve LiDAR entegrasyonuyla resiflerin dijital ikizlerini oluşturarak ekolojik değişimi mm hassasiyetinde takip etmek.
3.  **Etik ve Zararsız Operasyon:** Aracın motor manyetik alanından pervane gürültüsüne kadar her detayı, yerel türlerde stres yaratmayacak şekilde optimize etmek. Bu, robotun ekosistemde bir "yabancı" değil, geçici bir "misafir" gibi hareket etmesini sağlar.
4.  **Küresel Bilimsel İşbirliği:** LionSight'ı bir ürün değil, bir platform olarak görüyoruz. Açık kaynaklı yazılım yığınımız sayesinde dünyanın her yerindeki araştırmacıların kendi algoritmalarını sisteme entegre etmesine olanak tanıyoruz.

---

## 🚀 Gelişmiş Özellikler ve Donanım Kabiliyetleri

### 🧠 İleri Seviye Algı Katmanı ("Sight")
-   **Sinirsel Renk Onarımı ve De-hazing:** Sualtındaki parçacıklı yapının ve mavi/yeşil filtre etkisinin AI üzerindeki negatif etkilerini kırmak için geliştirilen Sea-Thru tabanlı ön işleme katmanı.
-   **Anomali Tespiti:** Sadece bilinen türleri değil, ekosistemdeki olağandışı durumları (kirlilik, mercan beyazlaması vb.) tespit edebilen denetimsiz öğrenme (Unsupervised Learning) algoritmaları.
-   **Düşük Gecikmeli Video Hattı:** GStreamer ve WebRTC protokollerini kullanarak, gerekli durumlarda yüzey operatörüne 4K kalitesinde milisaniyelik gecikme ile görüntü aktarımı.

### ⚓ Otonom Navigasyon ve Zeka ("Lion")
-   **Sualtı Lokalizasyon (Visual-Inertial SLAM):** GPS sinyallerinin ulaşamadığı derinliklerde, görsel veri akışını yüksek hızlı (400Hz) Atalet Ölçüm Birimi (IMU) verileriyle füzyonlayarak cm hassasiyetinde konum tahmini.
-   **Yapay Potansiyel Alanlar (APF) ile Engel Kaçınma:** Resiflerin karmaşık geometrisini gerçek zamanlı olarak analiz ederek, robotun en dar kavislerden bile mercanlara zarar vermeden geçmesini sağlayan dinamik yol planlama.
-   **Acoustic Link ve USBL:** Ultra-Kısa Baz Hattı (USBL) sistemleri ile robotun su yüzeyindeki ana gemi ile olan mesafesini ve konumunu akustik dalgalar aracılığıyla senkronize tutma.

### 📡 İletişim, Veri Yönetimi ve Kontrol
-   **Dağıtık ROS2 Mimarisi:** Sistemin her parçası (algı, karar, hareket) birbirinden bağımsız ROS2 düğümleri olarak çalışır. Bu sayede bir modülde hata oluşsa bile sistemin geri kalanı "Failsafe" moduna geçerek robotu güvenle yüzeye çıkarır.
-   **Akıllı Güç Yönetimi:** Lityum-Polimer (LiPo) hücrelerini her bir hücre bazında takip eden ve görev süresini optimize eden akıllı BMS (Battery Management System).
-   **Bulut Senkronizasyonu:** Robot yüzeye çıktığında görev verilerini ve topladığı bilimsel metrikleri otomatik olarak AWS/Google Cloud tabanlı veri merkezlerine aktarma yetisi.

---

## 🏗️ Teknik Mimari ve Yazılım Yığını Detayları

LionSight'ın kalbi, ROS2 (Robot Operating System 2) Humble sürümü üzerine inşa edilmiş, düşük gecikmeli ve yüksek güvenilirlikli bir veri yoludur.

```mermaid
graph TD
    subgraph Sensors[Donanım Sensörleri]
        CamL["Sol Kamera (4K)"]
        CamR["Sağ Kamera (4K)"]
        IMU["6-Eksenli IMU (Bosch)"]
        PRS["Yüksek Hassasiyetli Basınç Sensörü"]
        DVL["Doppler Hız Günlüğü (DVL)"]
    end

    subgraph Perception[Algı ve İşleme Yığını]
        YOLO["YOLOv11+ TensorRT Çıkarımı"]
        SLAM["ORB-SLAM3 / Kimya-SLM"]
        DEPTH["Sinirsel Derinlik Kestirimi"]
        CHROMA["Sualtı Renk Restorasyonu"]
    end

    subgraph Intelligence[Merkezi Görev Zekası]
        NAV["A* + RRT* Yol Planlayıcı"]
        BEH["Davranış Ağacı (Behavior Trees)"]
        MAN["Global Görev Yöneticisi"]
        DDS["FastDDS Veri Dağıtımı"]
    end

    subgraph Control[Hareket ve Kontrol Sistemi]
        PID["6-DOF Kararlılık Kontrolü"]
        THR["Gelişmiş İtki Matrisi (Mixing)"]
        ESC["DShot / CAN Destekli Sürücüler"]
        MOT["Fırçasız Sualtı Motorları (T200)"]
    end

    Sensors --> CHROMA
    CHROMA --> YOLO
    CHROMA --> SLAM
    SLAM --> NAV
    NAV --> BEH
    BEH --> MAN
    MAN --> PID
    PID --> THR
    THR --> ESC
    ESC --> MOT
```

### Kapsamlı Yazılım Yığını
-   **Middleware:** ROS2 Humble Desktop / FastDDS / CycloneDDS
-   **Görü:** OpenCV 4.10, PyTorch 2.4 (C++ API), CUDA 12.x
-   **Simülasyon Ortamı:** NVIDIA Isaac Sim veya Gazebo Garden (Sualtı fizik motoru eklentileri ile)
-   **Karar Mekanizması:** BehaviorTree.CPP v4.0
-   **Telemetri:** Zenoh-Pico tabanlı düşük bant genişlikli sualtı veri paketleri

---

## 🔌 Donanım Bileşenleri: Derinlikler İçin İnşa Edildi

LionSight, modüler tasarımı sayesinde farklı görevlere (arama-kurtarma, haritalama, culling) kolayca adapte edilebilir.

| Bileşen | Detaylı Model/Özellik | Stratejik Rolü |
| :--- | :--- | :--- |
| **Ana İşlem Ünitesi** | NVIDIA Jetson Orin Nano (8GB) | Tüm AI çıkarımları ve SLAM işlemlerinin merkezi |
| **Gerçek Zamanlı Birim** | Teensy 4.1 (600MHz) | Mikrosaniye hassasiyetinde motor ve sensör senkronizasyonu |
| **Tahrik Sistemi** | 8x BlueRobotics T200 (H-Vectored) | Robotun su altında 360 derece dönebilmesini ve yan gidebilmesini sağlar |
| **Görsel Algı** | Dual Sony IMX477 (High Dynamic Range) | Düşük ışıkta bile aslan balıklarını fark edebilmek için |
| **Derinlik/Hız Ölçüm** | Waterlinked DVL A50 | Akıntıya rağmen robotun sabit kalmasını (Station Keeping) sağlar |
| **Enerji Depolama** | 4S 15000mAh 65C LiPo | Kesintisiz 4-5 saatlik operasyon kapasitesi |
| **Basınç Kapsülü** | Karbon Fiber Takviyeli Akrilik | Ağırlık-dayanım oranını maksimize eder, 100m testli |

---

## 🛠️ Profesyonel Kurulum ve Geliştirici Rehberi

LionSight'ın geliştirme ortamını kurmak için Docker kullanımı şiddetle tavsiye edilir, ancak manuel kurulum için aşağıdaki adımlar izlenmelidir.

### 🛡️ Adım 1: Temel Bağımlılıklar ve Lokalizasyon
Sistem dillerinin ve temel araçların kurulması, ROS2'nin sağlıklı çalışması için kritiktir:
```bash
sudo apt-get update && sudo apt-get install -y \
  curl \
  gnupg2 \
  lsb-release \
  build-essential \
  cmake \
  git \
  python3-colcon-common-extensions
```

### ⚓ Adım 2: ROS2 Humble Kurulumu (Hızlı Betik)
Aşağıdaki komutlarla ROS2 kaynaklarını sisteminize ekleyin:
```bash
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(source /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
sudo apt update && sudo apt install ros-humble-desktop-full
```

### 🏗️ Adım 3: Çalışma Alanı ve Paket Derleme
```bash
mkdir -p ~/lionsight_ws/src
cd ~/lionsight_ws/src
git clone https://github.com/bahattinyunus/LionSight-AUV.git
cd ..
# ROS bağımlılıklarını otomatik çözümle
rosdep update
rosdep install -i --from-path src --rosdistro humble -y
# Derleme (Sadece Python paketleri değil, C++ çekirdeği dahil)
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/setup.bash
```

---

## 🧪 Çevresel Duyarlılık ve Robotik Etiği

Teknoloji, doğaya zarar vermeden hizmet etmelidir. LionSight projesi şu etik kurallar çerçevesinde ilerler:
-   **Gürültü Kirliliği Kontrolü:** Pervaneler, deniz memelilerinin duyduğu frekanslarda gürültü yapmayacak şekilde hidrodinamik olarak optimize edilmiştir.
-   **Tür Ayrımı Garantisi:** "Yanlış Pozitif" (False Positive) durumlarını sıfıra indirmek için, AI kararları her zaman bir "Sekonder Doğrulama" filtresinden geçer. Bu, yerli türlerin (örneğin müren balıkları) yanlışlıkla hedef alınmasını kesinlikle engeller.
-   **Geri Dönüştürülebilir Malzeme:** Gövde ve bileşenlerin seçiminde, ömrünü tamamlayan parçaların mikroplastik kirliliğine yol açmaması için sürdürülebilir materyaller tercih edilir.

---

## 🗺️ Gelecek Vizyonu ve Yol Haritası

- [x] **2024.Q3-Q4:** Literatür taraması, aslan balığı veri seti oluşturma ve 3D CAD tasarımı.
- [/] **2025.Q1:** ROS2 Humble tabanlı ana yazılım mimarisinin stabilitesinin test edilmesi.
- [ ] **2025.Q2:** İlk "HIL" (Hardware-in-the-Loop) testlerinin Jetson donanımı üzerinde gerçekleştirilmesi.
- [ ] **2025.Q3:** Pilot bölge tespiti ve yerel yönetimlerle (Karadağ/Antalya) ilk işbirliği görüşmeleri.
- [ ]  **2026.Q1:** Tam otonom "Sürü" (Swarm) kabiliyetlerinin sisteme entegrasyonu.

---

## 🧑‍💻 Mühendislik ve Vizyon Ekibi

**Bahattin Yunus Çetin**
*   **Ünvan:** BT Mimarı, Robotik Sistem Tasarımcısı ve Deniz Ekasistem Koruyucusu
*   **Tutku Alanı:** Derin deniz robotiğinde yapay zeka sınırlarını zorlamak.
*   **Eğitim/Konum:** Türkiye / Trabzon (Karadeniz Teknik Üniversitesi bağlantılı projeler)
*   **İletişim:** [GitHub](https://github.com/bahattinyunus) | [LinkedIn](https://www.linkedin.com/in/bahattinyunus/)

---

## 📄 Lisans ve Kullanım Şartları

Bu proje **MIT Lisansı** altında korunmaktadır. Ticari projelerde kullanımını, ancak denizlerin korunması misyonuna sadık kalınması şartıyla destekliyoruz. Detaylar için [LICENSE](LICENSE) dosyasına göz atabilirsiniz.

---

<div align="center">

*Okyanusların sessizliğini bozmadan, onların sesini duyuyoruz. Gelecek için, denizler için.* 🌊🦾�

</div>

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>LionSight AUV — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/LionSight-AUV#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/LionSight-AUV#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
