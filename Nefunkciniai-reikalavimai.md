### Išsaugoti atsakymą į duomenų bazę.
**Atsakymas sėkmingai išsaugotas duomenų bazėje** <br/><br/>
Užduotys:<br/>
1. Sistema patikrina, ar nėra tokio paties atsakymo duomenų bazėje
2. Jeigu yra, patikrina kada paskutini kartą buvo įkeltas
3. Jeigu paskutini kartą buvo įkeltas ne anksčiau nei prieš 90 dienų vykdo saugojimą
4. Sugeneruotas atsakymas pertvarkomas į JSON formatą, tinkamą saugojimui MongoDB
5. Sistema išsaugo naują dokumentą arba atnaujina esamą
***
### Daugiakalbystė
**Sistema turi palaikyti bent 3 kalbas: anglų, lietuvių, rusų.** <br/><br/>
Priėmimo kriterijai:<br/>
1. Vartotojas gali pasirinkti norimą kalbą nustatymuose.
2. Sistemos vartotojo sąsaja (mygtukai, pranešimai, tekstai) rodoma pasirinkta kalba.
3. Analizės rezultatai pateikiami vartotojo pasirinkta kalba.
4. Kalbos nustatymai išsaugomi ir pritaikomi kiekvienam sesijos metu atliktam veiksmui..
***
### Vartotojo Patirtis ir Sąsajos Intuityvumas
**Sistema turi būti kuriama atsižvelgiant į aukštą vartotojo patirtį, užtikrinant intuityvią, lengvai naudojamą ir prieinamą sąsają tiek staliniams, tiek mobiliesiems įrenginiams** <br/><br/>
Priėmimo kriterijai:<br/>
1. Sukurti reaguojančią vartotojo sąsają, optimizuotą įvairiems įrenginiams ir naršyklėms
2. Įgyvendinti aiškius navigacijos sprendimus bei meniu struktūrą, kad vartotojas lengvai rastų reikiamą informaciją
3. Atlikti vartotojų testavimus ir rinkti grįžtamąjį ryšį siekiant tobulinti sąsajos intuityvumą
***
### Sistemos patikimumas ir klaidų valdymas
**Sistema turi būti patikima ir atspari klaidoms, kad užtikrintų nenutrūkstamą veikimą, net esant nenumatytoms situacijoms, pvz., netinkamam failo įkėlimui arba vidinėms klaidoms.** <br/><br/>
Priėmimo kriterijai:<br/>
1.	Sistema turi pranešti vartotojui apie klaidas ir suteikti galimybę pabandyti vėl įkelti failą...
2.	Jei failas neapdorojamas, turi būti pateikiamos klaidos priežastys.
3.	Sistema turi turėti atsarginių kopijų kūrimo mechanizmą.

Užduotys:<br/>
1.	Implementuoti klaidų pranešimą vartotojui.
2.	Sukurti atsarginių kopijų kūrimo funkciją.
3.	Išbandyti sistemą su klaidų scenarijais.
