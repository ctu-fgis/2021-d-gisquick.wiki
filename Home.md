Welcome to the 2021-d-gisquick wiki!

## Nápady:
* česká lokalizace (https://github.com/gisquick/gisquick/blob/master/clients/gisquick-web/lang/cs.po)
* vkládání vlastních bodů
* jiné barevné UI aplikace - stačilo by třeba jen světlé/tmavé
* nastavení průhlednosti u jednotlivých vrstev zvlášť
* posouvání vrstev "nahoru/dolu" mezi sebou
* porovnávací lišta - porovnává 2 vybrané vrstvy

## Youtube návody
* využití demodat
1) HOTOVO - instalace pluginu
2) HOTOVO - publikování dat + ukázka různých nastavení aplikace
3) HOTOVO - measure tool
4) HOTOVO - ukázka schopností aplikace - pop-up. práce s vrstvami
5) print tool


## Opravy/úpravy databáze
* vyměnit obrázek s přehledem pluginů v sekci publishing (je tam ukázán i starý plugin)
* kde se nastaví print tool? Toto lépe popsat v dokumentaci
* HOTOVO - dopsání postupů z odstraněné sekce Traditional publishing = více přiblížit přípravu mapy v pluginu před publikací
* HOTOVO - odstranění částí se starým pluginem

## Chyby
* nefunkční print tool - při kliknutí na tlačítka "tisk" nebo "uložit" se nic neděje - ozkoušeno ve více prohlížečích (Chrome, Edge)
1) úprava demodat Prahy - odstanění 2 qgs souborů (viz obrázek). S jejich přítomností se aplikace nenačte. ![](https://i.ibb.co/sPs3FfF/qgs-projekty-smazat.png)
2) úprava demodat Prahy - odstranění vrstev "Ortophoto map" a "Population statistics". Nelze se k jejich souborům dostat automaticky. Orotofoto by asi šlo načíst, ale tu populaci bych odstranil úplně.
* Při publikaci projektu se nepřeklikávají záložky v rámci kroku 3.SETTINGS - respektive je stále zobrazena záložka Project a nelze překliknout na Layers nebo Topics. 
* při publikaci se nezobrazí vrstvy "ukryté" v .gpkg - následně v seznamu vrstev jsou, ale nejdou zobrazit a mají prázdnou atributovou tabulku
* pop-up zmizí po vypnutí atributové tabulky
* plugin neumí načíst předdefinovaná měřítka z QGISu - nebo je možná chyba na mé straně. U demodat vše funguje, nicméně ani přes úpravu nastavení jsem nedokázal tuto funkci umožnit u mých projektů.
* HOTOVO - pop-upy se nezobrazují přes ikonu i
* HOTOVO - měření polohy - perimetr v km, ale plocha v m2


