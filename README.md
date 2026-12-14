# BLM101_26360859411_ALI-AZA-MAHAMAT-AHMAT
Ali Aza Mahamat Ahmat
#include <fstream>   // PPM dosyasını oluşturmak ve içine yazmak için
#include <iostream>  // Konsola bilgilendirme mesajı yazdırmak için
#include <string>    // Karakter dizilerini (satırları) işlemek için
#include <vector>    // Çizim satırlarını tutmak için

// Bir pikselin RGB renk değerlerini (0 - 255 arası) tutan yapı
struct Renk {
    int r;
    int g;
    int b;
};

// Taslaktaki her karakteri karşılık gelen RGB rengine çevirir
Renk harfRengi(char harf) {
    if (harf == 'R') return {230, 57, 70};                  // Canlı kırmızı
    if (harf == 'Y') return {241, 196, 15};                 // Altın sarısı
    if (harf == 'W') return {248, 249, 250};                // Beyaz
    if (harf == 'C' || harf == 'c') return {46, 196, 182}; // Turkuaz
    return {20, 24, 38}; // Varsayılan koyu lacivert arka plan (ör. '.' için)
}

int main() {
    // 10 sütun ve 8 satırdan oluşan karakter taslağı
    std::vector<std::string> cizim = {
        "..RR..RR..",
        ".RRRRRRRR.",
        "RRWWWRWWRR",
        "RRRRRRRRRR",
        ".RYYYYYYR.",
        "..RRRRRR..",
        "...CCCC...",
        "..CC..CC.."
    };

    const int taslakYukseklik = static_cast<int>(cizim.size());
    const int taslakGenislik = static_cast<int>(cizim[0].size());
    const int buyutme = 20; // Her pikseli 20x20 büyütür

    const int yeniGenislik = taslakGenislik * buyutme;   // 200 px
    const int yeniYukseklik = taslakYukseklik * buyutme; // 160 px

    std::ofstream dosya("resmim.ppm");
    if (!dosya.is_open()) {
        std::cerr << "Hata: resmim.ppm dosyasi olusturulamadi!\n";
        return 1;
    }

    // Metin tabanlı PPM (P3) dosyasının zorunlu başlık satırları
    dosya << "P3\n";
    dosya << yeniGenislik << " " << yeniYukseklik << "\n";
    dosya << "255\n";

    // Büyütülmüş nihai resmin tüm piksellerini gezme
    for (int y = 0; y < yeniYukseklik; ++y) {
        int kaynakSatir = y / buyutme; // Dikey tekrar için tam sayı bölmesi

        for (int x = 0; x < yeniGenislik; ++x) {
            int kaynakSutun = x / buyutme; // Yatay tekrar için tam sayı bölmesi

            char karakter = cizim[kaynakSatir][kaynakSutun];
            Renk rgb = harfRengi(karakter);

            dosya << rgb.r << " " << rgb.g << " " << rgb.b << "\n";
        }
    }

    dosya.close();
    std::cout << "'resmim.ppm' basariyla olusturuldu ("
              << yeniGenislik << "x" << yeniYukseklik << ").\n";

    return 0;
}
