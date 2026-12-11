---
title: "Vánoční dárek: nastavení Živé tabule s vámi na každém zařízení"
date: 2026-12-08
category: "Novinky"
description: "Přihlášení přenáší vybraná nastavení mezi zařízeními. Vysvětlujeme, co se ukládá, jak chráníme soukromí a jak účet smazat."
---

Vánoce jsou za dveřmi a přinášíme vám dárek, o který jste dlouho volali: možnost uchovávat vybraná nastavení Živé tabule napříč zařízeními.

Přihlášení je dobrovolné a funguje přes Google nebo Microsoft. Při prvním přihlášení se účet vytvoří automaticky. Nastavení se potom synchronizují automaticky. Pokud už účet nastavení obsahuje, při připojení nového zařízení dostanou přednost nastavení uložená v účtu. Pokud v účtu ještě žádná nejsou, uloží se do něj nastavení z tohoto zařízení. Synchronizaci můžete kdykoliv vypnout.

### Co se ukládá do účtu

Synchronizují se pouze vybrané předvolby:

- jazyk a informace, zda jste jej zvolili ručně,
- zvolené pozadí tabule,
- zobrazení hodin a jejich vzhled,
- režim skrytí ostatních prvků tabule,
- pořadí nástrojů,
- vlastní předvolby odpočtu,
- oblíbené sady Spojovačky a její nastavení míchání otázek a délky hry,
- velikost písma ve Velkém textu.

Běžná synchronizace nastavení nepřenáší seznamy žáků, výsledky, soubory, poznámky ani obsah tabule. Nepřenáší ani celé úložiště prohlížeče.

[Profily tříd](/clanky/2026-12-10-profily-trid-pripravu-na-dalsi-hodinu-mate-po-ruce/) se ukládají odděleně od těchto předvoleb. Profil vytvořený po přihlášení může obsahovat i seznam žáků. Ukládá se do účtu šifrovaně a synchronizuje se samostatně, i když vypnete synchronizaci nastavení. Profil vytvořený bez přihlášení zůstává jen v daném prohlížeči a po přihlášení se do účtu automaticky nepřenese.

### Co ví Živá tabule o přihlášeném uživateli

Přihlášení je přes Google nebo Microsoft, ale Živá tabule od nich nepožaduje e-mail, jméno ani profilovou fotografii. Aplikace používá pouze technický údaj potřebný k rozpoznání stejného účtu. Ten ukládá v podobě pseudonymního HMAC identifikátoru, nikoliv jako původní identifikátor od poskytovatele. V účtu zůstává také interní náhodné ID a informace, který způsob přihlášení je propojený.

Předvolby se před uložením šifrují. Přihlašovací token neukládáme v původní podobě; server uchovává jeho hash a dobu platnosti relace. Google nebo Microsoft samozřejmě mohou vědět, že jste se přihlásili právě u nich. Přesnější než úplná anonymita je proto říct, že uživatel zůstává v Živé tabuli pseudonymní a aplikace neukládá jeho běžné osobní údaje.

### Účet máte pod kontrolou

Odhlášení samo o sobě uložená nastavení nemaže. Synchronizaci lze vypnout a nastavení z účtu smazat samostatně. V ikoně uživatele můžete také zvolit **Smazat účet**. Tím se odstraní účet, propojené způsoby přihlášení, uložená nastavení i relace na ostatních zařízeních. Smazání je nevratné; místní obsah tabule v tomto prohlížeči zůstane beze změny.

Začínáme s pečlivě vybraným seznamem nastavení. Pokud se objeví problémy, budeme je dál řešit. Další možnosti ukládání budeme přidávat podle toho, co budete skutečně potřebovat.
