### Sistema leidžia atsisiųsti sugeneruota atsakymą
**Vartotojas turi tūrėti galimybę atsisiųsti privatumo politikos analizės rezultatus į savo įrenginį** <br/><br/>
Priėmimo kriterijai:<br/>
1. Sistema sukuria struktūrizuotą failą su sugeneruotu atsakymu
2. Failas sugeneruojamas realiuoju laiku arba paimamas iš duomenų bazės, jei atsakymas jau buvo sukurtas ankščiau
3. Sistema pateikia mygtuką, leidžianti atsisiųsti sugeneruotą atsakymą
4. Atsisiuntimo mygtukas tampa aktyvus tik tada, kai analizė yra pilnai sugeneruota.
5. Jei atsisiuntimo procesas nepavyksta, sistema informuoja vartotoją apie klaidą ir pateikia galimus sprendimus.<br/><br/>
Užduotys:
1. Sukurti API endpointą, kuris sugeneruoja arba paima jau egzistuojantį atsakymą iš duomenų bazės.
2. Pridėti atsisiuntimo mygtuką vartotojo sąsajoje, kuris tampa aktyvus tik tada, kai analizės rezultatai yra paruošti.
3. Implementuoti mygtuko funkcionalumą, kuris užklausia serverį ir inicijuoja failo atsisiuntimą.
***
### PDF konvertavimas į tekstą
**Sistema turi konvertuoti PDF dokumentą į tekstinį formatą.** <br/><br/>
Priėmimo kriterijai:<br/>
1. Vartotojas gali įkelti PDF dokumentą.
2. Sistema konvertuoja PDF turinį į paprastą tekstą.
3. Konvertuotas tekstas neturi papildomų formatavimo elementų (pvz., vaizdų, lentelių, specialių simbolių, jei jie nėra būtini).
4. Jei konvertavimas nepavyksta, sistema pateikia vartotojui informacinį pranešimą su klaidos aprašymu.<br/>

Užduotys:<br/>
1. Sukurti PDF į tekstą konvertavimo modulį
2. Integruoti PDF konvertavimo funkciją į sistemą
3. Sukurti vartotojo sąsają PDF įkėlimui
***
### Analizės rezultatų pateikimas
**Sistema turi pateikti privatumo politikos analizės rezultatus aiškiai struktūrizuota sąrašo forma.**<br/><br/>
Priėmimo kriterijai:<br/>
1. Sistema analizuoja įkeltą privatumo politiką dirbtinio intelekto pagalba.
2. Sistema pateikia analizės rezultatus aiškia ir suprantama struktūra.
3. Sąraše išskiriami pagrindiniai privatumo politikos aspektai su antraštėmis: renkami duomenys, duomenų saugojimas, dalijimas su trečiosiomis šalimis.
4. Rezultatai rodomi vartotojui iš karto po analizės atlikimo.<br/>

Užduotys:<br/>
1. Sukurti API endpointą analizės rezultatams gauti (Back-end)
2. Sukurti duomenų struktūrą analizei saugoti (Back-end)
3. Apdoroti gautus AI analizės rezultatus į struktūrizuotą formatą (Back-end)
4. Sukurti vartotojo sąsają rezultatų atvaizdavimui sąrašo forma (Front-end)
***
###  Istorijos Sekimo Funkcionalumas
**Vartotojas turi galimybę peržiūrėti savo istoriją, kurioje rodomi anksčiau įkelti dokumentai ir jų analizės rezultatai.** <br/><br/>
Priėmimo kriterijai:<br/>
1. Sistema turi rodyti visų anksčiau įkeltų dokumentų sąrašą su susijusiais metaduomenimis (data, dokumento pavadinimas, analizės santrauka).
2. Vartotojas gali pasirinkti konkretų istorijos įrašą ir peržiūrėti detalius analizės rezultatus.
3. Istorijos įrašai išlieka pasiekiami net ir perkrovus puslapį (naudoja local storage ar kitą saugyklą).<br/>

Užduotys:<br/>
1. Sistema įrašo kiekvieno įkeltų dokumentų analizės rezultatus į local storage su susijusiais metaduomenimis.
2. Sistema sukuria vartotojo sąsajos modulį, skirtą istorijos peržiūrai, kuriame pateikiami visi anksčiau įkeltų dokumentų analizės įrašai.
3. Vartotojas gali pasirinkti konkretų istorijos įrašą ir peržiūrėti detalius analizės rezultatus.
4. Sistema užtikrina, kad istorijos įrašai būtų atnaujinami realiu laiku ir išliktų prieinami net ir perkrovus puslapį.
***
###  Istorijos Ištrynimo Funkcija
**Sistema leidžia vartotojui ištrinti pasirinktą istorijos įrašą arba, jei reikia, visą istoriją, taip išvalant senus ar nebereikalingus duomenis.** <br/><br/>
Priėmimo kriterijai:<br/>
1. Vartotojas turi matyti ištrynimo mygtuką šalia kiekvieno istorijos įrašo.
2. Gavus ištrynimo užklausą, atitinkami duomenys pašalinami iš saugyklos (local storage ar kt.).
3. Po ištrynimo istorijos sąrašas atnaujinamas realiu laiku, o vartotojas informuojamas apie sėkmingą operaciją.<br/>

Užduotys:<br/>
1. Vartotojo sąsajoje šalia kiekvieno istorijos įrašo pateikiamas ištrynimo mygtukas.
2. Vartotojas gali pasirinkti ištrinti konkretų įrašą arba, jei reikia, visą istoriją.
3. Gavus ištrynimo užklausą, sistema pašalina atitinkamus duomenis.
4. Sistema realiu laiku atnaujina istorijos peržiūros modulį ir praneša vartotojui apie sėkmingą ištrynimo operaciją.
***
### Privatumo politikos analizės gavimas pagal pavadinimą
**Sistema turi patikrinti, ar privatumo politikos analizė, kurios pavadinimas sutampa su įkelta politika, jau egzistuoja duomenų bazėje. Jei analizė su tokiu pavadinimu jau yra, sistema turi pateikti šiuos rezultatus vartotojui.** <br/><br/>
Priėmimo kriterijai:<br/>
1. Kai vartotojas įkelia dokumentą, sistema patikrina, ar jo analizės rezultatai jau yra duomenų bazėje.
2. Dokumentų unikalumas nustatomas pagal pavadinimą ir (arba) turinio parašą (angl. hash).
3. Jei rezultatai egzistuoja, sistema pateikia išsaugotus duomenis be pakartotinio analizavimo.
4. Jei rezultatai neegzistuoja, sistema atlieka naują analizę ir išsaugo gautus duomenis.
5. Jei paieškos metu įvyksta klaida, vartotojui pateikiamas aiškus klaidos pranešimas.<br/>

Užduotys:<br/>
1. Implementuoti dokumento paieškos mechanizmą duomenų bazėje, naudojant pavadinimą ir turinio parašą.(Back-end)
2. Užtikrinti, kad sistema tinkamai išsaugo naujai atliktos analizės rezultatus, jei jų dar nėra duomenų bazėje.(Back-end)
3. Pridėti logiką vartotojo sąsajoje, kad būtų parodyta, jei analizės rezultatai jau egzistuoja.(Front-end)
4. Užtikrinti, kad vartotojas gautų aiškų pranešimą, kai rezultatai pateikiami iš duomenų bazės, o ne iš naujos analizės.(Front-end)
***
### Didelių failų apdorojimas
**Sistema turi gebėti apdoroti didelio dydžio privatumo politikos failus, juos automatiškai skaidydama į mažesnes dalis, jei reikia.** <br/><br/>
Priėmimo kriterijai:<br/>
1. Failas, viršijantis dydžio limitą, automatiškai padalijamas.
2. Sistemos našumas neturi sumažėti apdorojant suskaidytus failus.
3. Skaidymo procesas turi išlaikyti dokumento struktūrą ir vientisumą.
4. Sistema turi būti testuojama su įvairaus dydžio failais.

Užduotys:<br/>
1. Sukurti mechanizmą, tikrinantį failo dydį ir nusprendžiantį dėl skaidymo.
2. Sukurti algoritmą, padalijantį failus ir išlaikantį struktūrą.
3. Patikrinti, kad po skaidymo informacija išliktų nepakitusi.
***