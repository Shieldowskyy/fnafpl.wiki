# Jak tworzyć spolszczenia do gier na Unreal Engine? 📝

Ten poradnik pokazuje kompletny proces tworzenia pliku spolszczenia, od eksportu pliku, przez tłumaczenie, po ponowny import do plików gry.
Starałem się napisać go jak najprościej, ale to jeden z pierwszych takich tekstów, więc miej to na uwadze.
Wszystkie błędy zgłaszaj w zakładce Issues lub do mnie na Discordzie: **@shieldziak**

> \[!NOTE]
> Na potrzeby tego poradnika zakładamy, że potrzebny jest plik **DLC.locres**. W innych grach plik ten może mieć nazwę **Game.locres** lub podobną.
> W takim przypadku podmieniaj nazwy plików w komendach i podążaj dalej z poradnikiem.

---

## Spis treści:

[#1 Eksport stringów z plików gry 🎥](https://github.com/Shieldowskyy/fnafpl/wiki/Jak-tworzyć-spolszczenia-do-gier-na-Unreal-Engine-4-5%3F#1-eksport-stringów-z-plików-gry-dvd)\
[#2 Konwersja plików do formatu .pot 📤](https://github.com/Shieldowskyy/fnafpl/wiki/Jak-tworzyć-spolszczenia-do-gier-na-Unreal-Engine-4-5%3F/#2-konwertowanie-plików-do-formatu-pot-outbox_tray)\
[#3 Edycja plików ✍️](https://github.com/Shieldowskyy/fnafpl/wiki/Jak-tworzyć-spolszczenia-do-gier-na-Unreal-Engine-4-5%3F/#3-edycja-plików-writing_hand)\
[#4 Pakowanie plików 📦](https://github.com/Shieldowskyy/fnafpl/wiki/Jak-tworzyć-spolszczenia-do-gier-na-Unreal-Engine-4-5%3F/#4-pakowanie-plików-package)

---

# #1 Eksport stringów z plików gry 🎥

Aby móc edytować teksty w grze, należy najpierw wyeksportować je do formatu obsługiwanego przez narzędzia do edycji.
Gry na silniku **Unreal Engine** najczęściej używają formatu **.pak** lub **.ucas**, ale potrzebujemy formatu **.locres**, z którym możemy coś zrobić.

> \[!NOTE]
> **.locres** to plik generowany przez **Unreal Engine** przy każdej aktualizacji gry.
> Jeśli twórca zmieni jakieś linie tekstu w aktualizacji, Twoje spolszczenie może przestać działać lub działać inaczej!

Oto jak go zdobyć:

1. Pobierz narzędzie **FModel** i wskaż w nim ścieżkę do folderu z plikami gry (folder z plikiem **.exe**).

![image](https://github.com/Shieldowskyy/spolszczenie-fnaf-sb/assets/32707076/27642dfb-7230-47c4-8d94-31c1f46945d1)

2. Dodaj klucz AES, który odszyfruje pakiet z plikami gry (jeśli są zaszyfrowane). Najprościej znaleźć go na reddicie.

![image](https://github.com/Shieldowskyy/spolszczenie-fnaf-sb/assets/32707076/d308401a-b7f7-4ee7-b533-f5421b0e58e1)

3. Otwórz pliki **.pak** i znajdź folder Localization w plikach gry, następnie wejdź do folderu z nazwą zawierającą **"en"**.

![image](https://github.com/Shieldowskyy/spolszczenie-fnaf-sb/assets/32707076/099c1c20-9116-4ec2-80b4-a871f697c92d)

4. Eksportuj plik **DLC.locres** — kliknij na niego prawym przyciskiem i wybierz **Export Raw Data**.

![image](https://github.com/Shieldowskyy/spolszczenie-fnaf-sb/assets/32707076/f76b6c7b-6e8e-44b7-b1df-3d1ec890bbb3)

5. Plik znajdziesz w katalogu, w którym wypakowałeś FModela, z zachowaną strukturą plików, która będzie nam potem potrzebna.

---

# #2 Konwertowanie plików do formatu .pot 📤

Program do tłumaczenia, którego będziemy używać, to **PoEdit** — obsługuje pliki **.po** oraz **.pot**.
Ważne, żeby rozumieć, co one oznaczają.

> \[!NOTE]
>
> * **.pot** — szablon tłumaczenia zawierający tylko oryginalny tekst (zazwyczaj po angielsku).
> * **.po** — plik z tłumaczeniem, zawierający Twoje zmiany oraz szablon.

### 2.0 Konwersja

Aby przekonwertować plik **.locres** do formatu **.pot**, używamy narzędzia **UnrealLocres.exe**:

1. Przejdź do folderu z wyeksportowanym plikiem **.locres** i programem **UnrealLocres.exe**.
2. Wciśnij **Shift + Prawy klik myszy** i wybierz "Otwórz tutaj okno PowerShell".
3. Wpisz komendę:

```powershell
./UnrealLocres.exe export DLC.locres -f pot
```

4. Po chwili pojawi się plik **DLC.pot**, który jest szablonem tłumaczenia.

> \[!WARNING]
> UnrealLocres jest bardzo wybredny na argumenty.
> W kroku eksportu komenda wymaga tylko ścieżki do pliku **.locres**, ale przy imporcie będą potrzebne dwa argumenty — plik **.locres** i plik **.po**.
> Jeśli pojawi się błąd, sprawdź dokładność komendy i czy plik nie jest uszkodzony.

---

# #3 Edycja plików ✍️

Do stworzenia tłumaczenia użyjemy programu, który ułatwia pracę z plikami **.po** na podstawie szablonu **.pot**.
Teoretycznie można edytować w notatniku, ale to niewygodne i ryzykowne.

Polecany program to darmowy **PoEdit**: [https://poedit.net/](https://poedit.net/)
Pozwala bezboleśnie otworzyć plik i edytować tłumaczenia bez błędów.

> \[!TIP]
> Jeśli chcesz tłumaczyć wspólnie, warto rozważyć [Crowdin](https://crowdin.com/project/spolszczenie-fnaf-sb/pl) — ma podpowiedzi i autokorektę, oraz darmowy limit słów.
> Jego konfiguracja wykracza poza ten poradnik.

Pamiętaj, by testować tłumaczenia na łatwo dostępnych tekstach, np. w menu głównym — oszczędzi to czasu.
Nie tłumacz tego, co w grze niewidoczne lub co jest identyczne po polsku (np. liczby, nazwy, skróty typu RTX, HDR).

---

# #4 Pakowanie plików 📦

Po skończeniu tłumaczenia konwertujemy plik z powrotem do **.locres** i pakuje do formatu **.pak**.

### 4.0 Folder roboczy 📁

Stwórz folder roboczy (np. na pulpicie lub w pobranych) i wrzuć do niego program **UnrealLocres.exe**.
Ważne, by nie kolidował z plikami gry!

### 4.1 Import pliku .po do .locres 📥

W folderze umieść:

* Oryginalny plik **.locres** z gry
* Swój plik tłumaczenia **.po**

W PowerShell wpisz:

```powershell
./UnrealLocres import DLC.locres DLC.po --format po
```

Efektem będzie plik **DLC.locres.new** — oryginalny plik z wgranym tłumaczeniem.

### 4.2 Przygotowanie do pakowania 🎯

1. Wejdź do folderu FModela, gdzie eksportowałeś pliki **.locres**.
2. Podmień oryginalny plik **DLC.locres** w folderze Localization na nowy plik (usuń `.new` z nazwy).
3. W folderze **Exports** obok folderu z nazwą gry stwórz nowy folder **Wynik**.
4. Wrzuć do niego folder z nazwą gry.

### 4.3 Pakowanie i testowanie 🧪

1. W osobnym oknie otwórz folder **Narzędzia/UnrealPak**.
2. Przeciągnij folder **Wynik** na plik `_UnrealPak-With-Compression.bat`.
3. Po chwili pojawi się gotowy plik **.pak** obok folderu Export.
4. Zmień nazwę pliku, dodając na końcu `_P.pak`.
5. Skopiuj plik do folderu `Content/Paks` w plikach gry i uruchom grę.

---

# Obsługa polskich znaków

FNAF SB oraz FNAF HW używają domyślnej czcionki Unreal Engine, która obsługuje Unicode — polskie znaki działają bez problemu!