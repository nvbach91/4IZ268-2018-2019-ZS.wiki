## Návod pro rozchození externí RestDB pro vytváření a načítání custom dat
**Tento návod slouží pro potřebu hostování aplikačních dat na externím serveru, na který je možný zavolat pro získávání či manipulaci s těmito daty**.
- Zajděte na **https://restdb.io/signup/** a přihlášte se přes Google+.
- Na **https://restdb.io/account/databases/** si poté založte Databázi (Create New) s vhodným názvem pro váš projekt.
- Klikněte na **Settings** vytvořené databáze a vyberte záložku API.
  - Zde si vytvořte nový **API key** **[Add new]**.
  - Zadejte do **Description** popis, k čemu slouží API klíč, např. "read products".
  - Zaškrtněte REST metodu **GET** a uložte.
  - Zkopírujte nově vytvořený API klíč - ten budete potřebovat v kódu později.
- Klikněte na URL databáze (je to hned nad těmito záložkami).
  - Dostanete se do prostředí, ve kterém budete vytvářet či nahrávat svá data.
- Klikněte na tlačítko s ozubeným kolečkem vpravo nahoře pro zapnutí **vývojářského režimu**.
- V levém panelu klikněte na **[Collections +]**
  - Zadejte název kolekce, tj. pokud tato kolekce bude obsahovat produkty, tak ji pojmenujte "products", a dále i nějaký popisek a ikonu pro lepší orientaci a uložte
- V levém panelu se vám objeví tato kolekce. Klikněte na šipku vedle ni a klikněte na settings.
- Zde v záložce Fields nadefinujete názvy polí pro vaše záznamy. Např. pokud se jedná o produkty, tak pole mohou být: **name**, **price**, **sizes**. Pro každé pole specifikujte jeho datový typ. Např. **name** by byl string, **price** by byl number, a "sizes" by byl custom type JSON (vnořené pole)
- Poté jste připraveni k vytváření samotných dat. V levém panelu klikněte na kolekci. Tady přidávejte nová data pomocí tlačítka **[New +]**
- Zobrazí se vám formulář s těmi poli, které jste nadefinovali v předchozím kroku. Sem zadejte data a uložte. Např. pokud jsou pole name, price a sizes, tak 
  - do pole **name** zadáte **Yellow Coat**, 
  - do pole **price** zadáte **1500** a 
  - do pole **sizes** zadáte JSON array **[35, 36, 37, 38]** 
- Po skončení zadávání dat přejděte ještě jednou do settings pod touto kolekcí a klikněte na záložku **API docs** a pod záložku **JavaScript** najdete **AJAX kódy pro další použití** (načítání produktů, přidávání produktu, aktualizace produktu a smazání produktu) ve vašem projektu.
- Vyzkoušejte zadat uvedený URL (vypadá takto: https://xxx-1234.restdb.io/rest/products) do prohlížeče a zkontrolujte, zda se vám načetla ta tada, která jste zadali v předchozích krocích.
- Také **vyzkoušejte AJAX kód, který vám poskytnula tato služba v předchozím kroku**. Pozor, před použitím je potřeba do tohoto kódu **zadat API key**, které jste vytvořili na začátku tohoto návodu.
- Také zkuste přidat nový záznam (produkt) do vaší kolekce a načíst je přes AJAX kód znova. V nově načtených datech by měla být přidán tento nový záznam.

