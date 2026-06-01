Liora: Terminal AI Agent

🔒 Gizlilik Notu: Liora'nın çekirdek kaynak kodları, fikri mülkiyet ve güvenlik prensipleri gereği kapalı (Private) bir depoda tutulmaktadır. İş başvuruları ve teknik mülakat süreçlerinde talep edilmesi halinde, yetkili kişilere "okuma (read-only)" erişimi sağlanacak veya ekran paylaşımı üzerinden detaylı kod incelemesi yapılacaktır.


Liora, gelişmiş bilişsel yeteneklere, duygu durum motoruna ve proaktif etkileşim kapasitesine sahip otonom bir yapay zeka ajanıdır. Bu proje, standart dil modellerinin ötesine geçmeyi amaçlayarak hafıza yönetimi, internet erişimi ve kod yürütme gibi özellikleri izole bir terminal ortamında bir araya getirir.

🚀 Temel Özellikler
🧠 Bilişsel Hafıza (Cognitive Memory): Liora, iki katmanlı bir hafıza mimarisine sahiptir.

Kısa Vadeli Hafıza: Anlık diyalog akışını ve bağlamı korumak için SQLite kullanır.

Uzun Vadeli Hafıza: Geçmiş etkileşimleri vektörel olarak saklayıp geri çağırmak için ChromaDB altyapısını kullanır.

🎭 Duygu Motoru (Emotion Engine): Liora, kullanıcının girdilerini analiz ederek kendi anlık duygu durumunu belirler. Bu sistem, RoBERTa ve Emotiongo modellerinin Google Çeviri entegrasyonu ile oluşturulan özel bir pipeline üzerinden çalışır.

🗣️ Proaktif Mod (Proactive Mode): Sadece pasif bir yanıtlayıcı değildir. Belirli aralıklarla inisiyatif alarak sohbet başlatabilir. Bu sistemi beslemek için hem ChromaDB'deki geçmiş konuşma bağlamlarını hem de rastgele tetikleyicileri (random triggers) kullanır.

🌐 Web Erişimi: DDGS entegrasyonu sayesinde ihtiyaç duyduğunda kısıtlı ve güvenli bir şekilde internet aramaları yaparak güncel verilere ulaşabilir.

💻 Execution Sandbox: Kendisine verilen görevleri yerine getirmek için izole edilmiş (sandbox) bir ortamda kendi Python kodlarını yazıp çalıştırabilir.


🛠️ Kurulum
Projeyi yerel bilgisayarınıza klonlayın ve gerekli kütüphaneleri yükleyin:

Bash
# Depoyu klonla / Clone the repository
git clone https://github.com/CoderHrsts6234/Liora-AI-Showcase.git

# Dizin içine gir / Navigate to directory
cd Liora

# Gereksinimleri yükle / Install requirements
pip install -r requirements.txt


🖥️ Kullanım
Liora, terminal üzerinden çalışacak şekilde tasarlanmıştır. Başlatmak için ana dosyayı çalıştırmanız yeterlidir:

Python
from main import Liora
from liora.utils.terminal_ui import TerminalUI

# Arayüzü başlat / Init UI
ui = TerminalUI()
ui.liora_boot_sequence()

# Liora nesnesi / Liora instance
liora = Liora()

# Ana döngü / Main loop
while True:
    text = input("Siz: ")
    
    # Çıkış kontrolü / Exit check
    if text.lower() in ["çıkış", "exit"]:
        break
        
    # Boş mesaj kontrolü / Empty message check
    if not text.strip():
        continue
        
    # Liora yanıt üretimi / Liora generates response
    result = liora.think(text)
    
    # Format kontrolü / Format check
    if isinstance(result, tuple) and len(result) == 2:
        response_text, current_emotion = result
    else:
        response_text = str(result)
        
    print(f"\nLiora: {response_text}\n")


🏗️ Mimari ve Bağımlılıklar
Dil: Python 3.x

Veritabanı: ChromaDB (Vektör), SQLite (İlişkisel)

NLP/Duygu Analizi: Transformers, RoBERTa, Emotiongo

Arama Entegrasyonu: DuckDuckGo Search (DDGS)


👨‍💻 Geliştirici
Olgu Lican AÇIKGÖZ
Liora'nın çekirdek sistemleri, hafıza yönetimi ve otonom davranış algoritmaları bu repoda açık kaynaklı bir iskelet olarak sunulmuştur. Özel arayüz entegrasyonları ve animasyonlu yüz modülleri bu deponun dışındadır. T

## 📜 Lisans ve Telif Hakkı (License & Copyright)

**© 2026 Olgu Lican AÇIKGÖZ. Tüm Hakları Saklıdır (All Rights Reserved).**

Bu depoda (repository) bulunan tüm kaynak kodlar, sistem mimarisi, yapay zeka entegrasyonları ve Liora'nın otonom yapısına dair mantıksal tasarımlar Olgu Lican AÇIKGÖZ'e aittir. 

Projenin kodları açık kaynaklı **değildir**. Kodların kopyalanması, dağıtılması, değiştirilmesi, başka projelerde kullanılması veya ticari/bireysel amaçlarla kullanılması yazarın açık izni olmadan **kesinlikle yasaktır.** Sadece eğitim ve inceleme amacıyla (view-only) GitHub üzerinden erişime açık tutulmuştur.