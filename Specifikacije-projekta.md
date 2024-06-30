# 1. Specifikacije projekta

## 1.1 Namen projekta
Namen tega študentskega projekta je razviti spletno aplikacijo za spremljanje vremena in onesnaženosti zraka po Sloveniji.

## 1.2 Skupine uporabnikov in njihove potrebe
- **Splošna javnost:** Želi spremljati vremenske razmere in kakovost zraka v svojem kraju ali po celotni Sloveniji.
- **Ekologi in raziskovalci:** Potrebujejo natančne podatke za analizo okolja in napovedovanje okoljskih sprememb.
- **Vladne in nevladne organizacije:** Uporabljajo podatke za sprejemanje odločitev in obveščanje javnosti o trenutnem stanju okolja.

## 1.3 Opis rešitve
Rešitev omogoča uporabnikom dostop do ažurnih podatkov o vremenu in onesnaženosti zraka v različnih krajih po Sloveniji. Podatki se zbirajo vsako uro in vključujejo naslednje parametre:
- Temperatura
- Veter
- Padavine
- PM10
- PM2.5
- Ozon
- NO2

Uporabniki lahko preko interaktivnega zemljevida in iskalne vrstice iščejo specifične lokacije in si ogledajo podrobne podatke o vremenu in kakovosti zraka za izbrano lokacijo.

## 1.4 Funkcionalne zahteve in sistemske zahteve
- **Zbiranje podatkov:** Sistem mora vsako uro zbrati in osvežiti podatke o vremenu in kakovosti zraka.
- **Interaktivni zemljevid:** Prikaz zemljevida Slovenije z možnostjo filtriranja podatkov glede na vrsto (temperatura, veter, padavine, PM10, PM2.5, ozon, NO2).
- **Iskalna vrstica:** Omogoča iskanje specifičnih lokacij.
- **Prikaz podrobnosti:** Ob kliku na ikono na zemljevidu se prikaže stranska vrstica z vsemi podatki za izbrano lokacijo.
- **Statistika:** Zavihek s statistikami kakovosti zraka za večja mesta, najnovejši podatki o vremenu in lestvica krajev z najboljšo kakovostjo zraka.

#### Sistemske zahteve
- **Strežniška infrastruktura:** Strežnik za zbiranje in obdelavo podatkov ter gostovanje spletne aplikacije.
- **Podatkovna baza:** Shramba za zbiranje podatkov o vremenu in kakovosti zraka.
- **API:** Za pridobivanje podatkov iz zunanjih virov in za komunikacijo med strežnikom in odjemalcem.
