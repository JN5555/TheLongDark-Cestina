
# The Long Dark – Česká lokalizace

[![Download Latest](https://img.shields.io/badge/Download-Latest%20Release-blue?style=for-the-badge)](https://github.com/LurkCZE/TheLongDark-Cestina/releases)

Česká lokalizace pro **The Long Dark**.  
Komunitní překlad, který přináší příběh i survival zážitek v češtině.

---

## 📥 Stažení

➡️ **[Stáhnout nejnovější verzi](https://github.com/LurkCZE/TheLongDark-Cestina/releases)**

---

## 🧊 O projektu

Cílem tohoto projektu je zpřístupnit hru **The Long Dark** českým hráčům.

- 🎮 Kompletní survival zážitek v češtině
- 📖 Podpora příběhového režimu (Wintermute)
- 🧩 Pravidelné aktualizace a vylepšení

---

## 📦 Instalace – Windows

```bash
1. Stáhni .exe soubor
2. Spusť instalátor jako správce
3. Vyber složku s hrou (automatická detekce podporována)
4. Dokonči instalaci
```

✔️ **Podporované verze**
- Steam
- Epic Games

---

## 🐧 Instalace – Linux (Steam)

Češtinu lze nainstalovat pomocí nástrojů **Proton** a **Protontricks**, které umožňují spustit Windows instalátor v prostředí Linuxu.

### 1. Nastavení Steamu

The Long Dark nabízí také nativní linuxovou verzi. Pro tento postup je potřeba použít Windows verzi hry prostřednictvím Protonu.

1. Otevři Steam.
2. Klikni pravým tlačítkem na The Long Dark a vyber **Vlastnosti**.
3. Přejdi do sekce **Kompatibilita**.
4. Zaškrtni možnost vynutit použití konkrétního nástroje kompatibility Steam Play.
5. Vyber **Proton Experimental**.
6. Počkej na stažení potřebných souborů.
7. Spusť hru alespoň do hlavního menu a následně ji ukonči.

### 2. Instalace Protontricks

Otevři terminál a nainstaluj Protontricks podle své distribuce.

**Arch Linux / CachyOS / EndeavourOS / Manjaro**

```bash
sudo pacman -S protontricks
```

**Fedora**

```bash
sudo dnf install protontricks
```

**Ubuntu / Debian / Linux Mint**

```bash
sudo apt install protontricks
```

**Flatpak (alternativní instalace)**

```bash
flatpak install flathub com.github.Matoking.protontricks
```

### 3. Stažení češtiny

➡️ **[Stáhnout nejnovější verzi](https://github.com/LurkCZE/TheLongDark-Cestina/releases)**

Stáhni instalační `.exe` soubor.

### 4. Spuštění instalátoru

Nejprve ověř, zda Protontricks hru rozpozná:

```bash
protontricks -s "The Long Dark"
```

Spusť instalační soubor pomocí následujícího příkazu:

```bash
protontricks-launch --appid 305620 "/cesta/k/instalatoru.exe"
```

Pokud používáš Flatpak:

```bash
flatpak run --command=protontricks-launch com.github.Matoking.protontricks --appid 305620 "/cesta/k/instalatoru.exe"
```

💡 **Tip:** Nemusíš ručně zadávat cestu k instalačnímu souboru. Stačí napsat příkaz `protontricks-launch --appid 305620`, přidat mezeru a přetáhnout stažený `.exe` soubor ze správce souborů do terminálu.

### 5. Výběr složky s hrou

Pokud instalátor automaticky nenajde složku s hrou, zadej její cestu ručně.

Při běžné instalaci Steamu:

```text
Z:\home\UZIVATEL\.local\share\Steam\steamapps\common\TheLongDark\
```

Nahraď `UZIVATEL` svým uživatelským jménem.

Pokud máš hru nainstalovanou v jiné složce nebo na jiném disku, její umístění zjistíš ve Steamu:

**Vlastnosti → Nainstalované soubory → Procházet**

Disk `Z:` představuje v prostředí Protonu kořenový adresář Linuxu.

### 6. Dokončení instalace

- Dokonči instalaci češtiny.
- Spusť hru běžným způsobem prostřednictvím Steamu.
- Ponech aktivní kompatibilitu prostřednictvím Protonu.

### 🔧 Řešení problémů

Pokud Protontricks nemůže najít hru:

- Zkontroluj, zda máš ve Steamu aktivní Proton.
- Ujisti se, že jsi hru po aktivaci Protonu alespoň jednou spustil.
- Ověř, zda Protontricks hru rozpozná pomocí příkazu `protontricks -s "The Long Dark"`.

Pokud používáš Flatpak, může být nutné povolit přístup k instalačnímu souboru nebo vlastní knihovně Steamu.

Instalátor češtiny není nutné spouštět pomocí `sudo`.

⚠️ **Upozornění:** Jedná se o komunitní postup pro Linux. Kompatibilita s nativní linuxovou verzí hry ani s verzí z Epic Games nebyla ověřena.

---

## 🔄 Odinstalace

- Použij přiložený odinstalátor
- Původní soubory hry budou automaticky obnoveny

---

## ⚠️ Upozornění

> Toto je **fanouškovská lokalizace**  
> The Long Dark je majetkem *Hinterland Studio Inc.*  
> Tento projekt není oficiálně podporován ani schválen vývojáři.

---

## ❤️ Autoři

- **LurkCZE** – překlad
- **Drejks** – korekce

🙏 Děkuji komunitě za pomoc, testování a zpětnou vazbu

---

## 💬 Komunita

💬 Připoj se na Discord:  
👉 https://discord.gg/JQqcpqdEmP

---

## ☕ Podpora projektu

Pokud se ti lokalizace líbí, můžeš projekt podpořit:

👉 https://www.paypal.me/lurkcz

---

## 📊 Stav projektu

| Stav | Informace |
|------|----------|
| 🟢 | Aktivně vyvíjeno (od prosince 2019) |
| 🟢 | Podpora komunity |
| 🟡 | Průběžné aktualizace |

---

## 📜 Licence

Tento projekt je určen pouze pro osobní použití.

Veškerý původní obsah hry patří společnosti *Hinterland Studio Inc.*  
Další šíření nebo úpravy bez souhlasu autora nejsou povoleny.

---

## ❄️ Závěrem

> Přežij v mrazivé divočině Great Bear Island…
