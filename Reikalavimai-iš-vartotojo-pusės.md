### Įkelti privatumo politiką
**Jeigu įkelta privatumo politika buvo sėkmingai apdorota, sistema praneša apie sėkminga privatumo politikos įkėlimą.** <br/>
**Jeigu įkelta privatumo politika nebuvo sėkmingai apdorota, sistema praneša apie nesėkminga privatumo politikos įkėlimą ir prašo patikrinti įkeliamus duomenys ir bandyti dar kartą.**<br/><br/>
Užduotys:<br/>
1. Vartotojas gali įkelti privatumo politiką įklijuojant tekstą arba įkeliant .pdf
2. Jei įkeltas .pdf dokumentas, sistema konvertuos .pdf į paprastą tekstą, pašalinant netekstinius elementus.
3. Jei įkeltas tekstas, sistema naudos įkeltą tekstą.
***
### Gauti informaciją apie privatumo politiką
**Vartotojas gali peržiūrėti rezultatą**<br/><br/>
Užduotys:<br/>
1. Suskaidytas teksto dalis sistema pateikia dirbtiniam intelektui.
2. Sistema apdoroja dirbtinio intelekto atsakymą.
3. Sistema atitinkamai pažymi kokius duomenys ir kokią prieiga turi pateiktos privatumo politikos sistema.
4. Vartotojas gali peržiūrėti struktūrizuota informaciją apie privatumo politiką tiesiogiai sistemoje.
5. Pateikta informacija išsaugoma duomenų bazėje, tam, kad kitam vartotojui pateikus tą pačią privatumo politiką, gauti atsakymą greičiau.

***
### Eksportuoti analizės rezultatus
**Aš kaip vartotojas noriu turėti galimybę atsisiųsti privatumo politikos analizės rezultatus į savo įrenginį, kad galėčiau juos išsaugoti arba bendrinti su kitais.**<br/><br/>
Priėmimo kriterijai:<br/>
1. Vartotojas gali pasirinkti analizės rezultatų atsisiuntimo formatą (PDF, TXT, JSON).
2. Sistema sugeneruoja atsisiuntimo failą realiuoju laiku arba paima jau esamą rezultatą iš duomenų bazės (jei toks yra).
3. Atsisiuntimo mygtukas tampa aktyvus tik tada, kai analizė yra pilnai sugeneruota.
4. Jei atsisiuntimo procesas nepavyksta, sistema informuoja vartotoją apie klaidą ir pateikia galimus sprendimus.
5. Sugeneruotas failas turi aiškią struktūrą ir tiksliai atvaizduoja analizės rezultatus.
***
### Interaktyvūs perspėjimai dėl privatumo politikos rizikos
**Sistema informuoja vartotoją apie rizikingus punktus privatumo politikoje.**<br/><br/>
Priėmimo kriterijai:<br/>
1. Teisingai nustatomi rizikingi punktai.
2. Perspėjimai aiškūs ir suprantami.
3. Pakeitimai ir perspėjimai saugomi sistemoje.<br/>

Užduotys:<br/>
1. Sukurti algoritmą, kuris analizuoja įkeltą tekstą arba konvertuotą PDF į tekstą ir išskiria svarbius duomenis.
2. Sukurti žodyną arba naudoti algoritmus, kad aptiktų rizikingas frazes (pvz., „dalijimasis duomenimis su trečiosiomis šalimis“).
3. Sukurti vartotojo sąsają, kuri, aptikus riziką, parodo aiškų pranešimą apie riziką.
***
### Galimybė palikti atsiliepimą
**Vartotojas turi turėti galimybę palikti savo atsiliepimą apie produktą, jo funkcionalumą bei bendrą naudotojo patirtį.**<br/><br/>
Priėmimo kriterijai:<br/>
1. Atsiliepimų forma yra pasiekiama iš pagrindinio meniu arba asmeninio skydelio.
2. Vartotojas gali įvesti tekstinį atsiliepimą ir pasirinkti reitingą (pvz., 1-5 žvaigždutės).
3. Sėkmingai pateiktas atsiliepimas rodomas atsiliepimų sąraše.<br/>

Užduotys:<br/>
1. GUI: Sukurti intuityvią atsiliepimų formą su teksto įvedimo lauku ir reitingo pasirinkimo galimybėmis.
2. Verslo logika: Implementuoti duomenų validaciją ir atsiliepimų įrašymą į duomenų bazę.
3. Duomenų lygmuo: Integruoti atsiliepimų saugojimą bei peržiūros funkcionalumą, užtikrinant, kad visi atsiliepimai būtų teisingai išsaugoti ir rodomi.
***