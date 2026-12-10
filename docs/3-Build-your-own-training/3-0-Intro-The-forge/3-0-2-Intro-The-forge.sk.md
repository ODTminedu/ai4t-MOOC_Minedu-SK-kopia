---
title: "3.0.2 Forge a viacjazyčnosť"
description: Predstavenie platformy forge využívanej v projekte AI4T a jej možností pri tvorbe viacjazyčného obsahu. Online nástroj na spoločnú tvorbu vzdelávacích materiálov.
contributor: Marie, Collin - Inria
              Bénédicte, Cardon - Inria
              Laurence, Farhi - Inria
              Benoit, Rospars - Inria
---

## Čo je forge?

**Forge (softvérová vývojová platforma)** [^forgedef] je pôvodne online nástroj určený na spoluprácu pri vývoji softvéru. Možno ho však využiť aj širšie, napríklad na spoločnú úpravu a publikovanie digitálnych materiálov, ako sú webové stránky, databázy či vzdelávacie dokumenty.

Platforma forge ponúka :

- **Online úložisko súborov**, ktoré možno synchronizovať s vlastným počítačom, aby boli údaje vždy dostupné.

- **Nástroje na správu verzií**, ktoré umožňujú uchovávať históriu vykonaných zmien.

- **Nástroje na spoluprácu**, pomocou ktorých možno opravovať chyby a navrhovať nové riešenia.

- **Nástroje na tvorbu a publikovanie obsahu**, napríklad na vytváranie webových stránok, zverejňovanie softvéru alebo premenu textových súborov na komplexnejšie dokumenty, ako sú prezentácie či diagramy.

Hoci platformy forge využívali najmä vývojári softvéru, veľký prínos môžu mať aj pre oblasť vzdelávania a odbornej prípravy.
Príkladom je platforma https [Digital Education Commons](https://forge.aeif.fr/framaka/que-la-forge-soit-avec-toi#quest-ce-quune-forge-){:target="_blank"}, ktorú vytvoril Alexis Kauffmann a ktorú v súčasnosti podporuje aj [francúzske ministerstvo školstva](https://www.education.gouv.fr){:target="_blank"}.

## Riešenie, ktoré podporuje a uľahčuje viacjazyčnosť

Vzdelávacie laboratórium Inria Learning Lab pravidelne využíva platformy forge založené na systéme Git na spoločnú tvorbu a šírenie otvorených vzdelávacích materiálov. Toto riešenie sme už využili pri tvorbe dvojjazyčných materiálov pre online kurz [Environmental impact of digital technologies](https://learninglab.gitlabpages.inria.fr/mooc-impacts-num/mooc-impacts-num-ressources/en/index.html){:target="_blank"}.

V rámci projektu AI4T sme následne tento postup prispôsobili tak, aby umožňoval vytvárať **viacjazyčný vzdelávací obsah**. 

## **Vytvorte si vlastný kurz v troch krokoch**

**Krok 1 - Vytvorenie kópie kurzu (fork)**
Vytvorte si vlastnú kópiu repozitára AI4T na GitHube.

**Krok 2 - Preklad materiálov MOOC**
Postupujte podľa jednoduchého návodu na preklad textov a ďalšieho obsahu kurzu a kontrolu výsledkov.

**Krok 3 - Zobrazenie a zdieľanie**
Zobrazte si svoje vzdelávacie materiály na statickej webovej stránke a upravte viacjazyčnú navigáciu.

Teraz si môžete vytvoriť vlastný kurz!

**Dôležité upozornenie**: Hoci sme sa snažili jednotlivé kroky pri vytváraní stránok kurzu MOOC v novom jazyku opísať čo najpodrobnejšie, odporúčame, aby sa na technickej časti podieľal vývojár alebo osoba s pokročilejšími IT zručnosťami.

Ide najmä o vytvorenie vlastnej kópie repozitára (fork), generovanie textov v cieľovom jazyku, úpravu súborov .py alebo .yml a generovanie statických webových stránok.

[^forgedef]: Opis Alexisa Kauffmanna vo francúzskej kovárni [La Forge des Communs Numériques Éducatifs](https://forge.aeif.fr/framaka/que-la-forge-soit-avec-toi#quest-ce-quune-forge-){:target="_blank"}
