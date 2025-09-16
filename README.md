# 2D Space Shooter - Three.js

Klasyczna gra typu "space shooter" napisana w JavaScript z wykorzystaniem biblioteki Three.js. Gracz steruje statkiem kosmicznym i musi zestrzelić wrogie jednostki, unikając kolizji.

## 🎮 Opis gry

Gra to dwuwymiarowy shooter kosmiczny, w którym:
- Sterujesz niebieskim statkiem kosmicznym (stożek)
- Zestrzeliwujesz czerwone wrogie statki
- Zbierasz punkty za każdego zniszczonego przeciwnika
- Masz 3 życia - tracisz je przy kolizji z wrogiem
- Wrogowie pojawiają się z góry ekranu w losowych pozycjach

## 🚀 Funkcje

- **Płynna grafika 3D** - wykorzystanie Three.js do renderowania
- **System kolizji** - wykrywanie zderzeń między pociskami, statkami i wrogami
- **System punktacji** - zbieranie punktów za zniszczonych przeciwników
- **System żyć** - 3 życia z możliwością restartu gry
- **Efekty wizualne** - świecące obiekty, cienie, animacje
- **Tło z gwiazdami** - dynamiczne tło z animowanymi gwiazdami
- **Responsywny interfejs** - nowoczesny UI z efektami świetlnymi

## 🎯 Sterowanie

- **WASD** lub **strzałki** - poruszanie statkiem
- **SPACJA** - strzał
- **ESC** - pauza/wznowienie gry

## 🛠️ Technologie

- **HTML5** - struktura strony
- **CSS3** - stylowanie i animacje
- **JavaScript (ES6+)** - logika gry
- **Three.js** - renderowanie 3D i grafika

## 📁 Struktura projektu

```
2D-Space-Shooter-vibe/
├── index.html          # Główny plik HTML
├── game.js             # Logika gry (klasa SpaceShooterGame)
├── style.css           # Style CSS
└── README.md           # Ten plik
```

## 🚀 Instalacja i uruchomienie

1. Sklonuj lub pobierz repozytorium
2. Otwórz plik `index.html` w przeglądarce
3. Gra automatycznie się uruchomi

**Wymagania:**
- Nowoczesna przeglądarka z obsługą WebGL
- Połączenie internetowe (do załadowania Three.js z CDN)

## 🎮 Jak grać

1. **Start** - gra rozpoczyna się automatycznie
2. **Poruszanie** - używaj WASD lub strzałek do poruszania statkiem
3. **Strzelanie** - naciśnij SPACJĘ aby strzelić
4. **Cel** - zestrzeliwuj czerwone statki wrogie
5. **Unikaj** - nie pozwól wrogom dotrzeć do dolnej części ekranu
6. **Przetrwaj** - masz 3 życia, po ich utracie gra się kończy

## ⚙️ Konfiguracja gry

W pliku `game.js` możesz dostosować parametry gry:

```javascript
// Prędkość gracza
this.playerSpeed = 0.1;

// Prędkość pocisków
this.bulletSpeed = 0.8;

// Prędkość wrogów
this.enemySpeed = 0.02;

// Częstotliwość pojawiania się wrogów (ms)
this.enemySpawnRate = 2000;

// Cooldown między strzałami (ms)
this.shotCooldown = 200;
```

## 🎨 Personalizacja

Możesz łatwo zmienić wygląd gry edytując:
- **Kolory statków** - w funkcjach `createPlayer()` i `createEnemy()`
- **Kolory pocisków** - w funkcji `shoot()`
- **Tło** - w funkcji `setupScene()`
- **Style UI** - w pliku `style.css`

## 🔧 Możliwe rozszerzenia

- Dodanie dźwięków i muzyki
- Różne typy wrogów
- Power-upy i bonusy
- System poziomów
- Najlepsze wyniki (high scores)
- Multiplayer
- Różne typy broni

## 📝 Licencja

Ten projekt jest dostępny na licencji MIT. Możesz go swobodnie używać, modyfikować i dystrybuować.

## 👨‍💻 Autor

Projekt stworzony jako demonstracja możliwości Three.js w tworzeniu gier 2D/3D w przeglądarce.

---

**Miłej gry! 🚀**