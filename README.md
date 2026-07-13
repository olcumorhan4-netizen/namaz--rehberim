import 'package:flutter/material.dart';

void main() {
  runApp(const NamazRehberiApp());
}

class NamazRehberiApp extends StatelessWidget {
  const NamazRehberiApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Namaz Rehberi',
      theme: ThemeData(
        primaryColor: const Color(0xFF1E5128), // Koyu Yeşil
        scaffoldBackgroundColor: const Color(0xFFF4F9F4), // Açık Arka Plan
        colorScheme: ColorScheme.fromSeed(
          seedColor: const Color(0xFF1E5128),
          primary: const Color(0xFF1E5128),
          secondary: const Color(0xFF4E9F3D),
        ),
        useMaterial3: true,
      ),
      home: const AnaEkranDengesi(),
    );
  }
}

class AnaEkranDengesi extends StatefulWidget {
  const AnaEkranDengesi({super.key});

  @override
  State<AnaEkranDengesi> createState() => _AnaEkranDengesiState();
}

class _AnaEkranDengesiState extends State<AnaEkranDengesi> {
  int _secilenIndis = 0;

  // Google Play için tasarladığımız sekmelerin sayfaları
  final List<Widget> _sayfalar = [
    const VakitlerSayfası(),
    const KuranSayfası(),
    const DiniGunlerSayfası(),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: IndexedStack(
        index: _secilenIndis,
        children: _sayfalar,
      ),
      bottomNavigationBar: NavigationBar(
        selectedIndex: _secilenIndis,
        onDestinationSelected: (int index) {
          setState(() {
            _secilenIndis = index;
          });
        },
        destinations: const [
          NavigationDestination(
            icon: Icon(Icons.access_time),
            selectedIcon: Icon(Icons.access_time_filled, color: Color(0xFF1E5128)),
            label: 'Vakitler',
          ),
          NavigationDestination(
            icon: Icon(Icons.menu_book),
            selectedIcon: Icon(Icons.menu_book_rounded, color: Color(0xFF1E5128)),
            label: 'Kur\'an-ı Kerim',
          ),
          NavigationDestination(
            icon: Icon(Icons.calendar_month),
            selectedIcon: Icon(Icons.calendar_month_rounded, color: Color(0xFF1E5128)),
            label: 'Dini Günler',
          ),
        ],
      ),
    );
  }
}

// --- 1. VAKİTLER SAYFASI (Geri Sayım, Kerahat Uyarısı ve Günün Sözü) ---
class VakitlerSayfası extends StatelessWidget {
  const VakitlerSayfası({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('🕋 Namaz Rehberi', style: TextStyle(color: Colors.white, fontWeight: FontWeight.bold)),
        backgroundColor: const Color(0xFF1E5128),
        centerTitle: true,
      ),
      body: SingleChildScrollView(
        child: Column(
          children: [
            // Günün Güzel Sözü Kartı (Her gün bildirim olarak da gidecek)
            Container(
              margin: const EdgeInsets.all(15),
              padding: const EdgeInsets.all(15),
              decoration: BoxDecoration(
                color: Colors.white,
                borderRadius: BorderRadius.circular(15),
                border: Border.all(color: const Color(0xFFD8E9A8)),
              ),
              child: const Column(
                children: [
                  Text(
                    "Günün Güzel Sözü",
                    style: TextStyle(fontWeight: FontWeight.bold, color: Color(0xFF1E5128), fontSize: 14),
                  ),
                  SizedBox(height: 8),
                  Text(
                    "\"Sizin en hayırlınız, Kur'an-ı öğrenen ve öğreteninizdir.\" (Hadis-i Şerif)",
                    textAlign: TextAlign.center,
                    style: TextStyle(fontStyle: FontStyle.italic, color: Colors.black87),
                  ),
                ],
              ),
            ),

            // Geri Sayım ve Kerahat Uyarı Alanı
            Container(
              margin: const EdgeInsets.symmetric(horizontal: 15),
              padding: const EdgeInsets.all(20),
              decoration: BoxDecoration(
                color: const Color(0xFF4E9F3D),
                borderRadius: BorderRadius.circular(20),
              ),
              child: Column(
                children: [
                  const Text("İkindi Vaktine Kalan Süre", style: TextStyle(color: Colors.white70, fontSize: 16)),
                  const SizedBox(height: 5),
                  const Text("00:42:15", style: TextStyle(color: Colors.white, fontSize: 36, fontWeight: FontWeight.bold)),
                  const SizedBox(height: 12),
                  // Son 45 dakika kala düşen Kerahat Görsel Uyarısı
                  Container(
                    padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 6),
                    decoration: BoxDecoration(
                      color: Colors.orange.shade900,
                      borderRadius: BorderRadius.circular(30),
                    ),
                    child: const Row(
                      mainAxisSize: MainAxisSize.min,
                      children: [
                        Icon(Icons.warning_amber_rounded, color: Colors.white, size: 18),
                        SizedBox(width: 6),
                        Text("Kerahat Vakti! Namazı kaza etmemeye dikkat edin.", style: TextStyle(color: Colors.white, fontSize: 12, fontWeight: FontWeight.bold)),
                      ],
                    ),
                  ),
                ],
              ),
            ),
            
            const SizedBox(height: 15),
            const Text("Ezan Vakitleri Listesi Gelecek...", style: TextStyle(color: Colors.grey)),
          ],
        ),
      ),
    );
  }
}

// --- 2. KUR'AN-I KERİM SAYFASI (Arapça Metin ve Türkçe Meal) ---
class KuranSayfası extends StatelessWidget {
  const KuranSayfası({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('📖 Kur\'an-ı Kerim', style: TextStyle(color: Colors.white, fontWeight: FontWeight.bold)),
        backgroundColor: const Color(0xFF1E5128),
      ),
      body: ListView.builder(
        itemCount: 3, // Örnek olarak 3 sure
        itemBuilder: (context, index) {
          return Card(
            margin: const EdgeInsets.symmetric(horizontal: 15, vertical: 8),
            color: Colors.white,
            child: ExpansionTile(
              title: Text('${index + 1}. Sure Başlığı', style: const TextStyle(fontWeight: FontWeight.bold, color: Color(0xFF1E5128))),
              subtitle: const Text('Mekki / Medeni'),
              children: [
                Padding(
                  padding: const EdgeInsets.all(15.0),
                  child: Column(
                    crossAxisAlignment: CrossAxisAlignment.end,
                    children: [
                      const Text(
                        "بِسْمِ اللّٰهِ الرَّحْمٰنِ الرَّح۪يمِ",
                        style: TextStyle(fontSize: 22, fontWeight: FontWeight.bold, color: Colors.black87),
                      ),
                      const SizedBox(height: 10),
                      Align(
                        alignment: Alignment.centerLeft,
                        child: Text(
                          "Türkçe Meali: Rahman ve Rahim olan Allah'ın adıyla.",
                          style: TextStyle(color: Colors.grey.shade800, fontSize: 14),
                        ),
                      ),
                    ],
                  ),
                )
              ],
            ),
          );
        },
      ),
    );
  }
}

// --- 3. DİNİ GÜNLER VE ANLAMLARI SAYFASI ---
class DiniGunlerSayfası extends StatelessWidget {
  const DiniGunlerSayfası({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('📅 Dini Günler ve Geceler', style: TextStyle(color: Colors.white, fontWeight: FontWeight.bold)),
        backgroundColor: const Color(0xFF1E5128),
      ),
      body: ListView(
        padding: const EdgeInsets.all(15),
        children: const [
          DiniGunKartı(baslik: "Ramazan Bayramı", tarih: "1 Şevval", anlam: "Oruç ibadetinin tamamlanmasının ardından Müslümanların bir arada kutladığı şükür ve sevinç günüdür."),
          DiniGunKartı(baslik: "Kadir Gecesi", tarih: "27 Ramazan", anlam: "Kur'an-ı Kerim'in indirilmeye başlandığı, bin aydan daha hayırlı olan mübarek gecedir."),
          DiniGunKartı(baslik: "Mevlid Kandili", tarih: "12 Rebiülevvel", anlam: "Peygamber Efendimiz Hz. Muhammed'in (s.a.v.) dünyaya teşrif ettiği mübarek doğum gecesidir."),
        ],
      ),
    );
  }
}

class DiniGunKartı extends StatelessWidget {
  final String baslik;
  final String tarih;
  final String anlam;

  const DiniGunKartı({super.key, required this.baslik, required this.tarih, required this.anlam});

  @override
  Widget build(BuildContext context) {
    return Card(
      margin: const EdgeInsets.bottom(12),
      color: Colors.white,
      child: Padding(
        padding: const EdgeInsets.all(15.0),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Row(
              mainAxisAlignment: MainAxisAlignment.between,
              children: [
                Text(baslik, style: const TextStyle(fontSize: 16, fontWeight: FontWeight.bold, color: Color(0xFF1E5128))),
                Text(tarih, style: TextStyle(color: Colors.amber.shade900, fontWeight: FontWeight.w500)),
              ],
            ),
            const Divider(height: 20),
            Text(anlam, style: const TextStyle(color: Colors.black87, fontSize: 14)),
          ],
        ),
      ),
    );
  }
}
