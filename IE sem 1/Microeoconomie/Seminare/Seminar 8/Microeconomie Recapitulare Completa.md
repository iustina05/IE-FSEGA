
# PARTEA I — SEMINARUL 1: INDICI, PROCENTE ȘI VARIAȚII

Acesta este fundamentul aproape tuturor calculelor de microeconomie. Dacă înțelegi procentele, elasticitatea devine mult mai ușoară.

## 1. Ce înseamnă o variație?

==🔴O variație arată **cum s-a modificat ceva între două momente**.==

În seminar se folosesc notațiile:

|Notație|Semnificație|
|---|---|
|$t_0$|Momentul inițial, de referință|
|$t_1$|Momentul final|
|$X_0$|Valoarea inițială|
|$X_1$|Valoarea finală|
|$\Delta X$|Modificarea absolută|
|$\Delta X\%$|Modificarea procentuală|
|$I_X$|Indicele de variație|

În Seminarul 1 apare exemplul unui salariu care crește de la 5.000 RON la 5.500 RON.

Aceeași modificare poate fi exprimată în trei moduri.

## 2. Variația absolută

Formula:

$$
\boxed{\Delta X=X_1-X_0}
$$

Adică:

**Valoarea finală minus valoarea inițială.**

Exemplu:

$$
\Delta X=5.500-5.000=500
$$

Salariul a crescut cu **500 RON**.

Interpretarea semnului:

- Dacă $\Delta X>0$, avem creștere.
    
- Dacă $\Delta X<0$, avem scădere.
    
- Dacă $\Delta X=0$, valoarea nu s-a modificat.
    

### Problemă rezolvată — Numărul angajaților

_Sursa: recapitulare micro.pdf, exercițiul 1._

O companie avea 2.456 de angajați și renunță la 491.

Numărul final:

$$
X_1=2.456-491=1.965
$$

Variația absolută:

$$
\Delta X=1.965-2.456=\boxed{-491}
$$

**Interpretare:** compania are cu 491 de angajați mai puțin.

## 3. Variația relativă sau procentuală

Această formulă îți spune cât de mare este modificarea **raportată la valoarea de la care ai plecat**.

$$
\boxed{\Delta X\%=\frac{X_1-X_0}{X_0}\times100}
$$

Sau, mai ușor de memorat:

$$
\boxed{\frac{\text{Final}-\text{Inițial}}{\text{Inițial}}\times100}
$$

### Exemplu — Salariul

$$
\Delta X\%=\frac{5.500-5.000}{5.000}\times100
$$

$$
=\frac{500}{5.000}\times100
$$

$$
=\boxed{10\%}
$$

Deci salariul a crescut cu 10%.

### Continuăm problema cu angajații

$$
\Delta X\%=\frac{-491}{2.456}\times100
$$

$$
\boxed{\Delta X\%\approx-19,99\%}
$$

Interpretare: numărul angajaților a scăzut cu aproximativ 19,99%.

**Greșeală frecventă:** să împarți la valoarea finală.

La variația procentuală obișnuită, **numitorul este valoarea inițială**.

## 4. Indicele de variație

Indicele arată de câte ori reprezintă valoarea finală valoarea inițială.

$$
\boxed{I_X=\frac{X_1}{X_0}}
$$

Dacă vrei indicele exprimat procentual:

$$
I_X\%=I_X\times100
$$

Exemplu:

$$
I_X=\frac{5.500}{5.000}=1,1
$$

Înseamnă că valoarea finală este **1,1 ori valoarea inițială**.

Sau:

$$
I_X=110\%
$$

Atenție la diferență:

**„A crescut la 110%” nu înseamnă „a crescut cu 110%”.**

Înseamnă că valoarea finală reprezintă 110% din cea inițială, deci creșterea este de 10%.

Relația este:

$$
\boxed{\Delta X\%=(I_X-1)\times100}
$$

Invers:

$$
\boxed{I_X=1+\frac{\Delta X\%}{100}}
$$

Pentru problema cu angajații:

$$
I_X=\frac{1.965}{2.456}\approx0,8001
$$

Numărul final reprezintă aproximativ 80,01% din cel inițial.

## 5. Cum aflăm valoarea finală dacă știm procentul?

Aceasta este una dintre cele mai importante metode.

$$
\boxed{X_1=X_0\left(1+\frac{r}{100}\right)}
$$

Unde $r$ este variația cu semn: pozitivă pentru creștere, negativă pentru scădere.

Dacă ceva crește cu 20%:

$$
X_1=X_0\times1,20
$$

Dacă scade cu 20%:

$$
X_1=X_0\times0,80
$$

### Exemplu din tema facultativă — Producția de telefoane

Producția inițială: 10.000 de bucăți.

În primul an crește cu 20%:

$$
Q_1=10.000\times1,20=12.000
$$

În anul următor scade cu 20%:

$$
Q_2=12.000\times0,80
$$

$$
\boxed{Q_2=9.600}
$$

Observă că nu am revenit la 10.000.

**De ce?** Pentru că prima modificare de 20% s-a aplicat la 10.000, iar a doua la 12.000.

## 6. Variații succesive

Nu adunăm procentele atunci când modificările au loc una după alta.

Formula:

$$
\boxed{I_{\text{total}}=I_1\times I_2\times\cdots\times I_n}
$$

După ce obținem indicele total:

$$
\Delta X_{\text{total}}\%=(I_{\text{total}}-1)\times100
$$

### Problemă din Seminarul 1 — Indexarea salariilor

Guvernul majorează salariile:

- Cu 8% de la 1 ianuarie.
    
- Cu încă 12% de la 1 octombrie.
    

Calculăm indicii:

$$
I_1=1,08,\qquad I_2=1,12
$$

$$
I_{\text{total}}=1,08\times1,12=1,2096
$$

$$
\Delta X\%=(1,2096-1)\times100
$$

$$
\boxed{\Delta X\%=20,96\%}
$$

**Răspuns:** salariile au crescut în total cu 20,96%, nu cu 20%.

### Problemă — Creștere de 60%, urmată de scădere de 40%

$$
I_{\text{total}}=1,60\times0,60=0,96
$$

$$
\Delta X\%=(0,96-1)\times100
$$

$$
\boxed{\Delta X\%=-4\%}
$$

Așadar, rezultatul final este o scădere cu 4%.

### Problemă — Șase variații consecutive

_Sursa: Seminarul 1, exercițiul 8/pag. 14._

Avem: +10%, −10%, +10%, +20%, +15%, −10%.

$$
I=1,10\times0,90\times1,10\times1,20\times1,15\times0,90
$$

$$
I=1,352538
$$

$$
\boxed{\Delta X\%=35,2538\%}
$$

Valoarea finală este mai mare cu aproximativ 35,25% decât cea inițială.

## 7. Procente versus puncte procentuale

Acestea sunt două lucruri diferite.

În Seminarul 1 apare o rată a dobânzii de 20%.

### Situația A: rata crește cu 3%

$$
r_1=20\%\times1,03
$$

$$
\boxed{r_1=20,6\%}
$$

### Situația B: rata crește cu 3 puncte procentuale

$$
r_1=20\%+3\text{ p.p.}
$$

$$
\boxed{r_1=23\%}
$$

|Formulare|Operație|Rezultat|
|---|---|---|
|Crește cu 3%|20% × 1,03|20,6%|
|Crește cu 3 p.p.|20% + 3 p.p.|23%|

### Problemă din recapitulare

Rata inițială este 20%.

a) Crește cu 4%:

$$
20\%\times1,04=\boxed{20,8\%}
$$

b) Crește cu 4 puncte procentuale:

$$
20\%+4\text{ p.p.}=\boxed{24\%}
$$

## 8. Cum aflăm valoarea inițială dacă o cunoaștem pe cea finală?

Rearanjăm formula:

$$
X_1=X_0\left(1+\frac{r}{100}\right)
$$

Rezultă:

$$
\boxed{X_0=\frac{X_1}{1+r/100}}
$$

### Două enunțuri asemănătoare, dar cu rezultate diferite

_Sursa: recapitulare micro.pdf, exercițiile 4 și 5._

**Cazul A:** în 2020 venitul era 3.000 u.m., cu 25% mai mare decât în 2019.

$$
3.000=V_{2019}\times1,25
$$

$$
V_{2019}=\frac{3.000}{1,25}
$$

$$
\boxed{V_{2019}=2.400}
$$

**Cazul B:** în 2019 venitul era cu 25% mai mic decât în 2020, când era 3.000 u.m.

Aici procentul se raportează la valoarea din 2020.

$$
V_{2019}=3.000\times0,75
$$

$$
\boxed{V_{2019}=2.250}
$$

**Diferența esențială:** trebuie să identifici întotdeauna la ce valoare se aplică procentul.

## 9. De ce contează valoarea de referință?

_Sursa: Seminarul 1 — comparația vânzărilor Altex și Flanco._

Vânzări:

- Altex: 120.000 RON.
    
- Flanco: 78.000 RON.
    

### Cu cât sunt vânzările Altex mai mari decât cele Flanco?

Flanco este baza de comparație:

$$
\frac{120.000-78.000}{78.000}\times100 =\boxed{53,85\%}
$$

### Cu cât sunt vânzările Flanco mai mici decât cele Altex?

Altex este baza:

$$
\frac{78.000-120.000}{120.000}\times100 =\boxed{-35\%}
$$

Aceeași diferență absolută, 42.000 RON, dar două variații procentuale diferite.

## 10. Alte probleme importante din Seminarul 1

### Inflație de 1% în fiecare dintre trei luni

$$
I=1,01^3=1,030301
$$

Creșterea totală:

$$
\boxed{3,0301\%}
$$

Nu este exact 3%, deoarece prețurile cresc succesiv.

### Producția scade cu 25%, apoi crește cu 25%

$$
I=0,75\times1,25=0,9375
$$

$$
\boxed{\Delta Q\%=-6,25\%}
$$

### Media unei grupe de 32 de studenți

În Seminarul 1 sunt date următoarele rezultate:

|Nota|Nr. studenți|
|---|---|
|4|2|
|5|5|
|6|10|
|7|6|
|8|2|
|9|3|
|10|4|

Media nu este media simplă a notelor distincte. Trebuie să ținem cont de câți studenți au fiecare notă.

$$
\bar{x}=\frac{4\cdot2+5\cdot5+6\cdot10+7\cdot6+8\cdot2+9\cdot3+10\cdot4}{32}
$$

$$
\bar{x}=\frac{218}{32}=\boxed{6,8125}
$$

Dacă trebuie calculată media întregului an, trebuie cunoscute și efectivele celorlalte grupe. În enunț apar doar mediile lor, nu și numărul de studenți, deci media exactă a întregului an nu poate fi determinată fără o presupunere suplimentară.

### Reține din Seminarul 1

|Ce ți se cere|Formula|
|---|---|
|Variație absolută|$\Delta X=X_1-X_0$|
|Variație procentuală|$\Delta X\%=\frac{X_1-X_0}{X_0}\times100$|
|Indice|$I_X=\frac{X_1}{X_0}$|
|Valoare finală|$X_1=X_0(1+r/100)$|
|Valoare inițială|$X_0=X_1/(1+r/100)$|
|Variații succesive|$I_{\text{total}}=I_1I_2\cdots I_n$|
|Medie ponderată|$\bar{x}=\frac{\sum n_ix_i}{\sum n_i}$|

# PARTEA II — ACTIVITATEA ECONOMICĂ, TREBUINȚE ȘI RESURSE

Aceasta este teoria de bază care explică de ce există economia.
## 11. Ce este economia?

Economia reprezintă ansamblul activităților prin care oamenii produc și consumă bunuri pentru satisfacerea trebuințelor.

Pe scurt:

**Oamenii au nevoi → folosesc resurse → produc bunuri → le consumă pentru satisfacerea nevoilor.**

Activitatea economică reprezintă procesul prin care oamenii utilizează rațional resursele pentru a obține bunurile necesare traiului.

În curs sunt analizate producția, repartiția, schimbul și consumul.

- **Producție:** obținerea bunurilor.
    
- **Repartiție:** distribuirea rezultatelor activității economice.
    
- **Schimb:** transferul bunurilor între participanți.
    
- **Consum:** folosirea bunurilor pentru satisfacerea trebuințelor.

Aceste activități sunt legate între ele și se repetă permanent.

## 12. Motivație, scopuri și mijloace

Cursul explică activitatea umană pornind de la trei componente:

-**Motivația** este ceea ce declanșează, orientează și întreține activitatea.

-**Scopul** este ceea ce vrem să obținem.

**Mijloacele** sunt instrumentele, procedeele și resursele pe care le folosim ca să atingem scopul.

Un lanț important prezentat în curs este:

**Trebuință** ->Simți o nevoie 

**Dorință**->Identifici bunul

**Acțiune**->Încerci să îl obții

De exemplu, nevoia de hrană determină căutarea unor bunuri alimentare și desfășurarea unei activități pentru obținerea lor.

## 13. Principiul raționalității economice

Acest principiu este esențial.

Înseamnă că încercăm:

- Să obținem **rezultatul maxim cu resursele disponibile**.
    
- Sau să obținem **un anumit rezultat cu consumul minim de resurse**.

Nu înseamnă neapărat să obții cel mai mare profit posibil, indiferent de circumstanțe.

Înseamnă să compari scopul urmărit cu resursele limitate și să alegi metoda cea mai eficientă.

Cursul îl numește și _principiul minimului de efort_ sau _principiul economic_.

### Trăsăturile activității economice

Cursul prezintă patru trăsături esențiale:

1. **Finalitate economico-socială:** urmărește satisfacerea unor trebuințe.
    
2. **Raportul resurse–trebuințe:** resursele sunt limitate, iar trebuințele se dezvoltă continuu.
    
3. **Raționalitate:** obținerea unor rezultate cât mai bune folosind eficient resursele.
    
4. **Repetabilitate:** producția, repartiția, schimbul și consumul se reiau în mod continuu.

## 14. Ce sunt trebuințele?

Trebuințele sunt nevoile care determină oamenii să acționeze pentru satisfacerea lor.

Cursul evidențiază cinci caracteristici:

**Caracter obiectiv:** trebuințele sunt legate de existența și dezvoltarea omului.

**Caracter social:** sunt manifestate de oameni în calitate de consumatori și producători.

**Caracter nelimitat:** ansamblul trebuințelor se diversifică permanent, chiar dacă o nevoie particulară poate fi satisfăcută.

**Caracter istoric:** nevoile se modifică odată cu dezvoltarea societății.

**Natura și munca** sunt principalele izvoare ale satisfacerii trebuințelor.

### Cele cinci legi privind trebuințele

|Legea|Explicația simplă|
|---|---|
|1. Creșterea și diversificarea trebuințelor|Apar nevoi noi, iar cele existente devin mai complexe|
|2. Interacțiunea trebuințelor|Satisfacerea unei nevoi poate genera alte nevoi|
|3. Elasticitatea trebuințelor|Intensitatea unei nevoi diferă în timp, spațiu și între persoane|
|4. Substituirea trebuințelor și mijloacelor|Unele nevoi sau bunuri care le satisfac pot fi înlocuite|
|5. Saturația|Intensitatea unei nevoi scade pe măsură ce este satisfăcută|

### Exemple din curs

Pentru substituire, materialul menționează pâinea de secară și pâinea de grâu, zahărul și îndulcitorii, pielea naturală și cea artificială.

Pentru interacțiunea trebuințelor, nevoia de alimente generează și nevoi de transport, conservare și pregătire.

Pentru saturație, pe măsură ce consumăm mai multe unități dintr-un bun, satisfacția adusă de unitățile suplimentare scade. Acesta este fundamentul utilității marginale descrescătoare din Seminarul 4.

### Clasificarea trebuințelor

Cursul folosește mai multe criterii, nu doar unul.

|Criteriu|Tipuri|
|---|---|
|Natura|Naturale, sociale, spirituale|
|Cine le manifestă|Individuale, de grup, societale|
|Origine|Primare, dobândite|
|Modul de satisfacere|Directe, indirecte|
|Periodicitate|Curente, intermitente; ordinare, extraordinare|
|Legătura cu economia|Trebuințe ale populației, ale producției|
|Intensitate|Mică, medie, mare; de primă necesitate, secundare etc.|
|Posibilitatea de satisfacere|Solvabile, parțial solvabile, insolvabile|

O nevoie solvabilă poate fi susținută prin mijloacele necesare satisfacerii sale. O nevoie poate exista și fără ca persoana să aibă posibilitatea să o satisfacă.

## 15. Resursele economice

Resursele economice sunt elementele disponibile societății care pot fi utilizate efectiv pentru obținerea bunurilor.

**Atenție la diferența dintre resurse și rezerve.**

Rezervele includ elemente naturale cunoscute și estimate, indiferent dacă pot fi exploatate.

Resursele naturale economice reprezintă partea care poate fi utilizată efectiv și rentabil în condițiile existente.

### Clasificarea resurselor din curs

**Resurse primare / originare**

**Naturale:** sol, subsol, apă, atmosferă și alte elemente ale naturii.

**Umane:** populația și capacitatea sa de muncă, influențate de factori demografici și socio-economici.

**Resurse derivate**

**Manufacturate:** echipamente, utilaje, instalații, clădiri și infrastructură rezultate din activitatea economică.

**Informaționale:** cunoștințe, informații, experiență, tehnologie și rezultatele activității intelectuale.

### Alte clasificări importante

După posibilitatea refacerii, resursele naturale pot fi:

- **Regenerabile:** în material sunt menționate pământul, apa și aerul.
    
- **Neregenerabile:** majoritatea resurselor minerale.

După posibilitatea recuperării, acestea pot fi nerecuperabile și nerefolosibile sau parțial recuperabile și refolosibile.

O altă clasificare separă resursele **materiale** de cele **umane**.

Calitatea resurselor umane depinde inclusiv de pregătirea profesională, educație și condițiile de muncă.

## 16. Legea rarității resurselor

Aceasta este una dintre cele mai importante idei ale întregii discipline.

**Resursele sunt relativ limitate în comparație cu trebuințele.**

Conform cursului, volumul, structura și calitatea resurselor se modifică mai încet decât volumul, structura și intensitatea trebuințelor.

### Consecințele rarității

Nu putem satisface toate trebuințele în totalitate.

Aceeași resursă poate fi folosită pentru scopuri diferite.

Prin urmare, trebuie să alegem între alternative și să utilizăm resursele eficient.

### Cauzele rarității, potrivit cursului

|Cauză|Ce înseamnă|
|---|---|
|Naturală|Resursa există în cantitate limitată în natură|
|Tehnologică|Nu există tehnologia necesară exploatării|
|Economică|Exploatarea costă prea mult pentru a fi rentabilă|
|Instituțională|Există restricții administrative|
|Religioasă|Există interdicții privind anumite utilizări|

**Bunurile libere** reprezintă excepția prezentată în curs: bunuri disponibile în abundență în raport cu nevoile, precum aerul sau lumina solară în condițiile obișnuite descrise în material.

## 17. Economia naturală și economia de schimb

_Sursa:_ `_01Act-ec.pdf_`_, secțiunea 1.4._

### Economia naturală

Este economia în care producătorul realizează pentru sine majoritatea bunurilor necesare.

Caracteristici:

- Producătorul este, în general, și consumator.
    
- Scopul principal este autoconsumul.
    
- Schimbul este redus sau ocazional.
    
- Producția este de dimensiuni mici.
    
- Predomină agricultura și activitățile conexe.
    
- Mijloacele tehnice sunt mai puțin dezvoltate.
    
- Există diviziunea naturală a muncii.

### Economia de schimb

Este economia în care producătorii se specializează în anumite bunuri și le schimbă pentru a obține alte bunuri necesare.

Caracteristici:

- Producția este orientată către piață.
    
- Schimbul este generalizat.
    
- Producătorul și consumatorul sunt, de regulă, persoane diferite.
    
- Bunurile destinate schimbului devin mărfuri.
    
- Se dezvoltă producția de serie și de masă.
    
- Se dezvoltă industria, serviciile, transporturile și comunicațiile.
    
- Crește specializarea și diviziunea socială a muncii.
    
- Nivelul tehnologic și eficiența producției cresc.

### Cele trei premise ale economiei de schimb

**Diviziunea socială a muncii:** producătorii se specializează.

**Independența producătorilor:** aceștia au libertate de decizie economică.

**Monetizarea economiei:** folosirea banilor facilitează schimburile, comparativ cu trocul.

Cursul distinge și între producția simplă de mărfuri, bazată pe munca producătorului, și producția dezvoltată de mărfuri, care utilizează în principal muncă salariată și capital.

### Exemplu rezolvat din curs — Avantajul specializării

Cursul prezintă doi producători, A și B, fiecare având zece ore de muncă pe zi.

Inițial, fiecare alocă cinci ore pentru bunul X și cinci ore pentru bunul Y.

|Situație inițială|Bunul X|Bunul Y|
|---|---|---|
|Producătorul A|5|2,5|
|Producătorul B|4|3|
|**Total**|**9**|**5,5**|

Apoi se specializează:

A produce numai X, iar B produce numai Y.

|După specializare|Bunul X|Bunul Y|
|---|---|---|
|Producătorul A|10|0|
|Producătorul B|0|6|
|**Total**|**10**|**6**|

Producția totală a crescut la ambele bunuri.

Prin schimbul a 5 unități X pentru 3 unități Y, fiecare ajunge să consume 5 unități X și 3 unități Y.

Rezultatul este un consum mai mare decât înainte pentru ambii producători.

**Concluzie:** specializarea și schimbul voluntar permit o utilizare mai eficientă a resurselor și pot aduce avantaje ambelor părți.

## 18. Cele trei întrebări fundamentale ale economiei

Potrivit cursului, orice economie trebuie să răspundă la:

1. **Ce și cât să producă?** — Ce bunuri sunt necesare și în ce cantități?
    
2. **Cum să producă?** — Cu ce resurse, tehnologie și organizare?
    
3. **Pentru cine să producă?** — Cum sunt distribuite bunurile?
    

Microeconomia studiază fenomenele economice la nivelul agenților economici, precum consumatorii și producătorii.

Macroeconomia studiază fenomenele agregate, la nivelul economiei în ansamblu.

# PARTEA III — SEMINARUL 2: COSTUL DE OPORTUNITATE ȘI FPP

_Sursa:_ `_seminar Microeconomie 2.pdf_`_, completată de exercițiile din recapitulare._

## 19. Costul de oportunitate

Dacă alegi o variantă, renunți la o alta.

**Costul de oportunitate este valoarea celei mai bune alternative la care renunți.**

Dacă avem două bunuri, putem exprima costul de oportunitate al producerii unei unități suplimentare din X prin cantitatea din Y sacrificată:

$$
\boxed{CO_X=\left|\frac{\Delta Y}{\Delta X}\right|}
$$

Barele verticale înseamnă că exprimăm costul ca mărime pozitivă a sacrificiului.

### Problemă rezolvată — Avion sau autobuz?

_Sursa: Seminarul 2, problema 1/pag. 26._

O persoană poate face aceeași călătorie:

|Transport|Durată|Preț bilet|
|---|---|---|
|Avion|1 oră|30 u.m.|
|Autobuz|5 ore|10 u.m.|

Avionul este cu 20 u.m. mai scump, dar economisește patru ore.

### Persoană care poate câștiga 2 u.m. pe oră

Cost total al călătoriei cu avionul, incluzând valoarea timpului:

$$
C_A=30+1\times2=32
$$

Cost total cu autobuzul:

$$
C_B=10+5\times2=20
$$

**Varianta avantajoasă: autobuzul**, deoarece costul economic este mai mic.

### Persoană care poate câștiga 10 u.m. pe oră

$$
C_A=30+1\times10=40
$$

$$
C_B=10+5\times10=60
$$

**Varianta avantajoasă: avionul.**

Timpul economisit este suficient de valoros pentru a justifica biletul mai scump.

### Persoană care poate câștiga 5 u.m. pe oră

$$
C_A=30+5=35
$$

$$
C_B=10+25=35
$$

$$
\boxed{C_A=C_B}
$$

Din punctul de vedere al costului economic calculat, persoana este indiferentă între cele două variante.

**Ce trebuie să înțelegi:** uneori un produs sau serviciu mai ieftin în bani poate fi mai scump din punct de vedere economic, pentru că presupune sacrificarea altor resurse, precum timpul.

## 20. Frontiera posibilităților de producție (FPP)

FPP arată **cantitățile maxime din două bunuri care pot fi produse folosind resursele și tehnologia disponibile**.

Ea există pentru că resursele sunt limitate.

Cum interpretăm punctele față de FPP?

Diagramă schematică: M este în interiorul frontierei, N pe frontieră, iar Q în exterior.

### Ce înseamnă fiecare zonă?

**Pe FPP:** producție eficientă. Resursele sunt utilizate pentru obținerea combinațiilor maxime posibile.

**Sub FPP:** producție posibilă, dar ineficientă. Unele resurse nu sunt utilizate sau sunt utilizate ineficient.

**Deasupra / în exteriorul FPP:** producție imposibilă în condițiile resurselor și tehnologiei actuale.

### Deplasarea FPP

O frontieră se poate deplasa atunci când se modifică:

- Volumul resurselor disponibile.
    
- Tehnologia de fabricație.

Dacă cresc resursele sau se perfecționează tehnologia, posibilitățile maxime de producție pot crește.

Dacă tehnologia se îmbunătățește doar pentru unul dintre bunuri, frontiera se poate modifica mai mult în direcția acelui bun.

**Atenție:** deplasarea dintr-un punct în altul _pe aceeași FPP_ nu este același lucru cu deplasarea întregii frontiere.

Când ne deplasăm pe aceeași frontieră, schimbăm combinația bunurilor produse și apare costul de oportunitate.

## 21. Probleme FPP cu ecuații

### Problemă din recapitulare

Se dă:

$$
\boxed{Y=-2X+8}
$$

Trebuie să reprezentăm FPP și să identificăm punctele realizabile.

### Pasul 1 — Aflăm intersecția cu axa Y

Punem $X=0$:

$$
Y=-2\times0+8=\boxed{8}
$$

Primul punct este $(0,8)$.

### Pasul 2 — Aflăm intersecția cu axa X

Punem $Y=0$:

$$
0=-2X+8
$$

$$
2X=8
$$

$$
\boxed{X=4}
$$

Al doilea punct este $(4,0)$.

### Pasul 3 — Desenăm dreapta

Pe axa orizontală este X, iar pe axa verticală Y.

Legăm punctele $(0,8)$ și $(4,0)$.

### Pasul 4 — Verificăm punctul (3,2)

Înlocuim $X=3$:

$$
Y=-2\times3+8=2
$$

Exact valoarea din punct!

**Deci (3,2) este pe frontieră.**

### Pasul 5 — Verificăm alte combinații

Dacă producem 3 unități X și 1 unitate Y:

$$
1<2
$$

Combinația este posibilă, dar ineficientă.

Dacă vrem 3 unități X și 3 unități Y:

$$
3>2
$$

Combinația este imposibilă cu resursele actuale.

### Costul de oportunitate

Din ecuație:

$$
Y=8-2X
$$

Observăm că pentru fiecare unitate suplimentară X, Y trebuie să scadă cu 2 unități.

$$
\boxed{CO_X=2\text{ unități Y}}
$$

## 22. Problemă FPP cu resurse de muncă

_Sursa: recapitulare micro.pdf — Activitatea de producție, problema 1._

Avem 1.500 de ore de muncă.

Pentru producție sunt necesare:

- 3 ore pentru o pereche de pantofi.
    
- 0,75 ore pentru o pâine.
    

Notăm:

$X$ = numărul perechilor de pantofi.

$Y$ = numărul pâinilor.

### Pasul 1 — Scriem restricția resurselor

$$
3X+0,75Y=1.500
$$

Fiecare pereche de pantofi consumă trei ore, fiecare pâine consumă 0,75 ore, iar în total avem numai 1.500.

### Pasul 2 — Producem numai pantofi

$$
Y=0
$$

$$
3X=1.500
$$

$$
\boxed{X_{\max}=500}
$$

### Pasul 3 — Producem numai pâine

$$
X=0
$$

$$
0,75Y=1.500
$$

$$
\boxed{Y_{\max}=2.000}
$$

FPP leagă punctele $(500,0)$ și $(0,2000)$.

### Pasul 4 — Ecuația FPP

Pornim de la:

$$
3X+0,75Y=1.500
$$

Scădem $3X$:

$$
0,75Y=1.500-3X
$$

Împărțim totul la 0,75:

$$
\boxed{Y=2.000-4X}
$$

Pentru fiecare pereche suplimentară de pantofi renunțăm la patru pâini.

### Pasul 5 — Apare progresul tehnologic

În enunț, timpul necesar pentru pantofi scade de la trei ore la două ore.

Noua ecuație:

$$
2X+0,75Y=1.500
$$

Cantitatea maximă de pantofi:

$$
X_{\max}=\frac{1.500}{2}=\boxed{750}
$$

Cantitatea maximă de pâine rămâne 2.000.

Noua frontieră:

$$
\boxed{Y=2.000-\frac{8}{3}X}
$$

**Interpretare:** producția maximă de pantofi a crescut datorită progresului tehnic, dar producția maximă de pâine nu s-a modificat.

## 23. FPP dintr-un tabel

_Sursa: Seminarul 2, problema 4/pag. 42._

|Bunul A|Bunul B|
|---|---|
|0|20|
|1|18|
|2|15|
|3|11|
|4|6|
|5|0|

Punctele din tabel se află pe FPP.

### Este posibil să producem 3 unități A și 10 unități B?

La $A=3$, frontiera permite $B=11$.

Deoarece:

$$
10<11
$$

**Da, combinația este posibilă, dar ineficientă.**

### Dar 3 unități A și 12 unități B?

$$
12>11
$$

**Nu, este imposibilă cu resursele existente.**

### Costul de oportunitate pe intervale

|Creșterea lui A|Reducerea lui B|Costul pentru 1 A suplimentar|
|---|---|---|
|0 → 1|20 → 18|2 B|
|1 → 2|18 → 15|3 B|
|2 → 3|15 → 11|4 B|
|3 → 4|11 → 6|5 B|
|4 → 5|6 → 0|6 B|

Aici costul de oportunitate este crescător.

**Observația importantă:** la o FPP liniară, costul de oportunitate este constant. În acest tabel, sacrificiul din B crește pe măsură ce producem mai mult A.

## 24. Problema brutăriei

_Sursa: Seminarul 2, problema 3/pag. 28._

Brutăria poate realiza următoarele combinații:

|Varianta|Pâine A|Pâine B|
|---|---|---|
|1|0|20|
|2|4|18|
|3|8|16|
|4|15|10|
|5|20|8|
|6|26|6|
|7|34|4|
|8|40|0|

### Ce observăm?

Dacă brutăria produce mai mult din A, de regulă trebuie să producă mai puțin din B.

De exemplu, trecând de la varianta 2 la varianta 3:

$$
\Delta A=8-4=4
$$

$$
\Delta B=16-18=-2
$$

Costul unei unități suplimentare din A este:

$$
CO_A=\frac{2}{4}=\boxed{0,5\text{ unități B}}
$$

**Ce variantă alege brutăria?**

Tabelul singur nu stabilește varianta optimă. Ar trebui să știm, de exemplu, ce obiectiv urmărește producătorul și cum sunt evaluate cele două sortimente.

Nu putem inventa o variantă corectă doar din cantitățile date.

## 25. Cum rezolvi orice problemă cu FPP?

Ordinea de lucru este:

1. Identifici cele două bunuri.
    
2. Identifici resursele și consumul de resurse pentru fiecare bun.
    
3. Dacă ai o ecuație, găsești intersecțiile cu axele.
    
4. Dacă ai un tabel, reprezinți combinațiile date.
    
5. Pentru verificarea unui punct, compari cantitatea propusă cu maximul permis de FPP.
    
6. Pentru costul de oportunitate, calculezi cantitatea sacrificată dintr-un bun pentru a produce mai mult din celălalt.
    
7. Dacă se schimbă tehnologia sau volumul resurselor, construiești noua frontieră.

# PARTEA IV — SEMINARUL 4: MARFA, VALOAREA ȘI UTILITATEA

_Sursa:_ `_seminar Microeconomie 4.pdf_` _și problemele de utilitate din_ `_recapitulare micro.pdf_`_._

Acesta este capitolul în care apar tabelele cu $U_i$, $UT$ și $U_{ma}$, dar și derivatele.

## 26. Ce este utilitatea?

**Utilitatea** reprezintă satisfacția resimțită de o persoană în urma consumării unui bun sau a unei cantități dintr-un bun.

În material, utilitatea este apreciată în unități numite _utili_.

Nu reprezintă bani sau cantități fizice; în probleme, este o măsură numerică a satisfacției.

Cursul lucrează cu măsurarea cardinală a utilității, care permite compararea numerică a satisfacției asociate unor bunuri sau unități de consum.

## 27. Utilitatea individuală — Ui

Utilitatea individuală este satisfacția adusă de **o singură unitate** dintr-un bun.

De exemplu, într-un tabel din seminar, cele șapte doze succesive au utilitățile:

|Doza|Ui|
|---|---|
|1|50|
|2|40|
|3|30|
|4|20|
|5|10|
|6|0|
|7|−2|

Interpretare:

Prima unitate oferă 50 de utili.

A doua oferă numai 40.

A treia, 30.

Fiecare unitate suplimentară aduce mai puțină satisfacție.

La doza 6, utilitatea individuală este zero.

La doza 7, devine negativă.

## 28. Utilitatea totală — UT

Utilitatea totală este **satisfacția cumulată** din toate unitățile consumate.

Formula:

$$
\boxed{UT=\sum_{i=1}^{n}U_i}
$$

Simbolul $\sum$ înseamnă pur și simplu **adunare**.

Deci:

$$
UT_1=U_{i1}
$$

$$
UT_2=U_{i1}+U_{i2}
$$

$$
UT_3=U_{i1}+U_{i2}+U_{i3}
$$

Și tot așa.

### Exemplu rezolvat integral

Folosim valorile din Seminarul 4.

|Cantitate Q|Ui|Calcul UT|UT|
|---|---|---|---|
|1|50|50|50|
|2|40|50 + 40|90|
|3|30|90 + 30|120|
|4|20|120 + 20|140|
|5|10|140 + 10|150|
|6|0|150 + 0|150|
|7|−2|150 − 2|148|

**Ce observăm?**

UT crește cât timp unitățile suplimentare aduc utilitate pozitivă.

Când Ui este zero, UT nu mai crește.

Când Ui este negativă, UT scade.

## 29. Utilitatea marginală — Uma sau Umg

Utilitatea marginală este **modificarea utilității totale la consumarea unei unități suplimentare**.

Pentru un tabel cu unități succesive:

$$
\boxed{Uma=UT_Q-UT_{Q-1}}
$$

De exemplu:

$$
Uma_3=UT_3-UT_2
$$

Dacă:

$$
UT_3=120,\qquad UT_2=90
$$

Atunci:

$$
Uma_3=120-90=\boxed{30}
$$

### Legătura dintre Ui și Uma

Când fiecare rând reprezintă consumul unei unități suplimentare, utilitatea individuală a acelei unități este egală cu sporul adus utilității totale.

$$
\boxed{U_i=Uma_i=UT_i-UT_{i-1}}
$$

Considerăm $UT_0=0$.

Aceasta este relația care te ajută să completezi majoritatea tabelelor din seminar.

## 30. Legea utilității marginale descrescătoare — Gossen

Conform legii prezentate în seminar, satisfacția adusă de unitățile suplimentare ale aceluiași bun este descrescătoare.

$$
U_1>U_2>U_3>\cdots
$$

Consecințele sunt:

- Utilitatea individuală/marginală scade.
    
- Utilitatea totală poate continua să crească, dar cu sporuri tot mai mici.
    
- Când utilitatea marginală devine zero, utilitatea totală atinge pragul de saturație.
    
- Dacă utilitatea marginală devine negativă, consumul suplimentar reduce utilitatea totală.
### Ce este pragul de saturație?

Este nivelul la care consumul suplimentar nu mai aduce satisfacție în plus.

În exemplul cu 50, 40, 30, 20, 10, 0, −2:

$$
Uma_6=0
$$

Seminarul identifică **doza 6** drept doza corespunzătoare pragului de saturație.

UT are aceeași valoare maximă după cinci și după șase unități:

$$
UT_5=UT_6=150
$$

Doza a șaptea produce dezutilitate și reduce UT la 148.

## 31. Cum completezi un tabel UT–Uma?

_Sursa: Seminarul 4, problema 2/pag. 67._

Tabelul din enunț este incomplet. Îl reconstruim.

|Cantitate|UT|Uma|
|---|---|---|
|1|?|40|
|2|?|?|
|3|79|17|
|4|79|?|
|5|?|−8|
|6|56|?|

### Pasul 1 — Prima unitate

La prima unitate, UT este egală cu utilitatea marginală a primei unități:

$$
UT_1=40
$$

### Pasul 2 — Rândul 3

Știm că:

$$
UT_3=79,\qquad Uma_3=17
$$

Dar:

$$
Uma_3=UT_3-UT_2
$$

Deci:

$$
17=79-UT_2
$$

$$
\boxed{UT_2=62}
$$

### Pasul 3 — Calculăm Uma la rândul 2

$$
Uma_2=62-40=\boxed{22}
$$

### Pasul 4 — Rândul 4

$$
Uma_4=79-79=\boxed{0}
$$

### Pasul 5 — Rândul 5

$$
UT_5=79+(-8)
$$

$$
\boxed{UT_5=71}
$$

### Pasul 6 — Rândul 6

$$
Uma_6=56-71
$$

$$
\boxed{Uma_6=-15}
$$

### Tabel complet

|Cantitate|UT|Uma|
|---|---|---|
|1|40|40|
|2|62|22|
|3|79|17|
|4|79|0|
|5|71|−8|
|6|56|−15|

**Concluzie:** utilitatea totală maximă este 79, atinsă după trei și patru unități.

## 32. Alt tabel din Seminarul 4

_Sursa: tema 3/pag. 65._

Datele incomplete din problemă sunt:

|Cantitate|Uma|UT|
|---|---|---|
|1|320|?|
|2|160|?|
|3|?|560|
|4|40|?|
|5|?|620|
|6|10|?|

Rezolvăm cu aceleași două reguli:

$$
UT_Q=UT_{Q-1}+Uma_Q
$$

$$
Uma_Q=UT_Q-UT_{Q-1}
$$

La prima unitate:

$$
UT_1=320
$$

La a doua:

$$
UT_2=320+160=480
$$

La a treia:

$$
Uma_3=560-480=80
$$

La a patra:

$$
UT_4=560+40=600
$$

La a cincea:

$$
Uma_5=620-600=20
$$

La a șasea:

$$
UT_6=620+10=630
$$

### Rezultat

|Cantitate|Uma|UT|
|---|---|---|
|1|320|320|
|2|160|480|
|3|80|560|
|4|40|600|
|5|20|620|
|6|10|630|

Observă că UT încă crește la doza 6, deoarece Uma este pozitivă.

## 33. Problema cu Ui dată printr-o funcție

_Sursa: Seminarul 4, tema 4/pag. 65._

Se dă:

$$
\boxed{U_i=60-10q}
$$

Unde $q$ este numărul unității consumate.

### Pasul 1 — Calculăm Ui pentru fiecare doză

Pentru $q=1$:

$$
U_{i1}=60-10\times1=50
$$

Pentru $q=2$:

$$
U_{i2}=60-10\times2=40
$$

Continuăm până la $q=7$.

|q|Ui|UT|
|---|---|---|
|1|50|50|
|2|40|90|
|3|30|120|
|4|20|140|
|5|10|150|
|6|0|150|
|7|−10|140|

### Pasul 2 — Aflăm utilitatea maximă

Căutăm cea mai mare valoare din coloana UT.

$$
\boxed{UT_{\max}=150}
$$

Este atinsă după cinci și șase unități.
Saturatia se intampla cand Ui este 0 , nu cand se ajunge la satisfactia totala.
### Pasul 3 — Interpretare

Consumul unității 6 nu mai crește utilitatea totală.

Unitatea 7 produce dezutilitate și reduce satisfacția totală.

## 34. Un alt exercițiu din recapitulare — Tabel cu date lipsă

_Sursa:_ `_recapitulare micro.pdf_`_, problema 1 din secțiunea despre utilitate._

|Q|UT|Umg|
|---|---|---|
|1|40|?|
|2|?|?|
|3|90|20|
|4|?|10|
|5|105|?|
|6|?|0|
|7|100|?|
|8|?|−10|

Rezolvarea:

$$
UT_2=UT_3-Umg_3=90-20=70
$$

$$
Umg_2=70-40=30
$$

$$
UT_4=90+10=100
$$

$$
Umg_5=105-100=5
$$

$$
UT_6=105+0=105
$$

$$
Umg_7=100-105=-5
$$

$$
UT_8=100-10=90
$$

Tabel complet:

|Q|UT|Umg|
|---|---|---|
|1|40|40|
|2|70|30|
|3|90|20|
|4|100|10|
|5|105|5|
|6|105|0|
|7|100|−5|
|8|90|−10|

**UT maximă: 105**, la cantitățile 5 și 6.

## 35. Problema cu suma utilităților individuale

_Sursa:_ `_recapitulare micro.pdf_`_, problema 2 din secțiunea despre utilitate._

Enunțul spune:

Utilitatea totală a opt unități este 92 de utili.

Utilitatea individuală scade cu un util de la o doză la următoarea.

Trebuie să aflăm utilitatea fiecărei doze.

### Pasul 1 — Notăm prima utilitate cu a

Atunci cele opt utilități sunt:

$$
a,\ a-1,\ a-2,\ a-3,\ a-4,\ a-5,\ a-6,\ a-7
$$

### Pasul 2 — Le adunăm

$$
a+(a-1)+(a-2)+\cdots+(a-7)=92
$$

Avem opt termeni care conțin $a$, deci:

$$
8a-(1+2+3+4+5+6+7)=92
$$

$$
8a-28=92
$$

$$
8a=120
$$

$$
\boxed{a=15}
$$

### Răspunsul final

|Doza|Ui|
|---|---|
|1|15|
|2|14|
|3|13|
|4|12|
|5|11|
|6|10|
|7|9|
|8|8|

Verificare:

$$
15+14+13+12+11+10+9+8=\boxed{92}
$$

## 36. Problema cu funcția Ui = 100 − 20x

_Sursa: recapitulare micro.pdf, problema 3._

Avem:

$$
U_{ix}=100-20x
$$

Calculăm Ui și apoi însumăm.

|x|Ui|UT|
|---|---|---|
|1|80|80|
|2|60|140|
|3|40|180|
|4|20|200|
|5|0|200|
|6|−20|180|
|7|−40|140|

Rezultat:

$$
\boxed{UT_{\max}=200}
$$

Valoarea maximă este atinsă după patru și cinci unități.

## 37. Probleme cu funcția utilității totale și derivate

Aici nu mai avem un tabel, ci o funcție de forma:

$$
UT=f(q)
$$

În acest caz, utilitatea marginală instantanee se calculează prin derivare:

$$
\boxed{Uma(q)=UT'(q)}
$$

### Reguli de derivare din Seminarul 4

|Funcția|Derivata|
|---|---|
|$c$, constantă|$0$|
|$x$|$1$|
|$x^n$|$nx^{n-1}$|
|$\sqrt{x}$|$\frac{1}{2\sqrt{x}}$|
|$\ln x$|$\frac{1}{x}$|
|$e^x$|$e^x$|
|$a^x$|$a^x\ln a$|

În exercițiile lucrate până acum am folosit mai ales regula puterilor.

### Problemă integrală — UT = 80q − 10q²

_Sursa: Seminarul 4, problema 2/pag. 56._

$$
\boxed{UT=80q-10q^2}
$$

Profesorul cere:

a) Utilitatea marginală.

b) Utilitatea marginală la $q=2$.

c) Utilitatea totală maximă.

### a) Derivăm funcția

Derivata primului termen:

$$
(80q)'=80
$$

Derivata celui de-al doilea termen:

$$
(-10q^2)'=-20q
$$

Deci:

$$
\boxed{Uma=80-20q}
$$

### b) Calculăm Uma la q = 2

$$
Uma(2)=80-20\times2
$$

$$
\boxed{Uma(2)=40}
$$

Aici am folosit derivata, exact cum indică formula din seminar.

Există o diferență importantă între această utilitate marginală instantanee și sporul discret de utilitate dintre $q=1$ și $q=2$.

Dacă folosim diferența:

$$
UT(2)-UT(1)=120-70=50
$$

Rezultatul este 50, nu 40.

**De ce?** Pentru că derivata calculează variația instantanee la punctul $q=2$, în timp ce diferența calculează sporul pe întreg intervalul dintre 1 și 2. În problema cu funcție derivabilă, folosim formula cu derivata prezentată de seminar.

### c) Aflăm maximul UT

La maximul interior al acestei funcții, derivata este zero.

$$
Uma=0
$$

$$
80-20q=0
$$

Mutăm termenii:

$$
20q=80
$$

$$
\boxed{q^*=4}
$$

Acesta este nivelul de consum care maximizează UT.

### Calculăm utilitatea maximă

Înlocuim $q=4$ în funcția inițială:

$$
UT(4)=80\times4-10\times4^2
$$

$$
UT(4)=320-160
$$

$$
\boxed{UT_{\max}=160}
$$

Deoarece funcția este o parabolă cu termenul $q^2$ negativ, punctul găsit este un maxim.

### Regula pentru acest tip de problemă

**1.** Derivezi UT.
|
**2.** Egalezi derivata cu zero.
|
**3.** Afli cantitatea optimă $q^*$.
|
**4.** Introduci $q^*$ în UT.
|
**5.** Calculezi valoarea maximă.

## 38. Alt exercițiu cu utilități marginale

_Sursa: Seminarul 4, problema 4/pag. 67._

Utilitățile marginale sunt:

$$
5,\ 2,\ 0,\ -1,\ -3,\ -6
$$

Se cere satisfacția totală după patru unități.

Adunăm primele patru utilități:

$$
UT_4=5+2+0-1
$$

$$
\boxed{UT_4=6}
$$

Răspunsul din variantele exercițiului este **d) 6**.

### Sinteză Seminarul 4

|Concept|Cum îl calculezi|
|---|---|
|Ui|Satisfacția adusă de fiecare unitate|
|UT|Suma utilităților individuale|
|Uma din tabel|$UT_Q-UT_{Q-1}$|
|Uma din funcție|$UT'(q)$|
|Prag de saturație|Uma ajunge la 0|
|Dezutilitate|Uma este negativă|
|Maximizarea UT|Căutăm cantitatea la care UT este maximă|

# PARTEA V — SEMINARUL 5: COMPORTAMENTUL CONSUMATORULUI

*Sursa: `seminar Microeconomie 5.pdf`, paginile 1–3.*

## 1. Ce studiem în acest seminar?

În Seminarul 4 am învățat ce înseamnă utilitatea unui bun și cum calculăm utilitatea totală și marginală.

Acum trecem la o situație mai complicată: **consumatorul trebuie să aleagă între două bunuri, dar are bani limitați.**

Întrebarea principală este:

**Cum își cheltuie consumatorul venitul astfel încât să obțină satisfacția maximă posibilă?**

Pentru aceasta, seminarul studiază:

- Preferințele consumatorului.
    
- Utilitatea individuală a fiecărei doze.
    
- Utilitatea obținută pentru fiecare unitate monetară cheltuită.
    
- Constrângerea bugetară.
    
- Optimul consumatorului.
    
- Rata marginală de substituire între bunuri.

## 2. Ordonarea preferințelor fără să ținem cont de preț

_Sursa: Seminarul 5, Exemplul 1, pagina 1._

Avem două bunuri, A și B.

Fiecare doză oferă o anumită utilitate individuală.

|Doza|Bunul A — Ui|Bunul B — Ui|
|---|---|---|
|1|50|35|
|2|40|22|
|3|30|15|
|4|20|12|
|5|10|5|

### Ce ne cere exercițiul?

Să stabilim **ordinea preferințelor la cumpărare**, fără să ținem cont de prețurile bunurilor.

### Cum gândim?

Este foarte simplu.

Consumatorul preferă unitatea care îi oferă cea mai mare satisfacție.

Nu contează, în această problemă, dacă unitatea aparține bunului A sau B.

Ne uităm exclusiv la valoarea Ui.

### Pasul 1 — Alegem utilitatea cea mai mare

Cea mai mare valoare este 50.

Aceasta aparține primei doze din A.

Prin urmare:

$$
1A=50
$$

Aceasta va fi prima unitate preferată.

### Pasul 2 — Următoarea utilitate

A doua cea mai mare valoare este 40.

$$
2A=40
$$

Deci a doua doză din A este preferată primei doze din B.

### Pasul 3 — Continuăm descrescător

Următoarele valori sunt:

35, 30, 22, 20, 15, 12, 10 și 5.

### Ordinea completă din seminar

$$
\boxed{1A>2A>1B>3A>2B>4A>3B>4B>5A>5B}
$$

Deoarece:

$$
50>40>35>30>22>20>15>12>10>5
$$

### Ce trebuie să înțelegi?

Consumatorul compară satisfacția adusă de **următoarea unitate** din fiecare bun.

Practic ordonezi numerele descrescător .

Le comparăm individual, în ordinea utilității.

**Regula acestui exercițiu: dacă prețurile nu sunt luate în considerare, ordonăm utilitățile individuale de la cea mai mare la cea mai mică.**

## 3. Ordonarea preferințelor când bunurile au prețuri diferite

_Sursa: Seminarul 5, Exemplul 2, pagina 2._

Acum apare o problemă nouă.

Bunul A costă:

$$
P_A=10\text{ u.m.}
$$

Bunul B costă:

$$
P_B=5\text{ u.m.}
$$

Utilitățile individuale rămân aceleași.

### De ce nu mai putem compara doar Ui?

Pentru că o unitate din A costă de două ori mai mult decât o unitate din B.

Consumatorul vrea să afle **câtă satisfacție obține pentru fiecare unitate monetară cheltuită**.

Așadar, nu mai este suficient să comparăm 50 cu 35.

Trebuie să comparăm utilitatea în raport cu prețul.

### Formula din seminar

$$
\boxed{\frac{U_i}{P_i}}
$$

Sau, când folosim notația pentru utilitate marginală:

$$
\boxed{\frac{Uma_i}{P_i}}
$$

**Se citește:** utilitatea marginală împărțită la prețul bunului.

### Cum interpretăm?

Dacă obținem:

$$
\frac{Uma}{P}=5
$$

Înseamnă că o unitate monetară cheltuită oferă 5 utili de satisfacție marginală.

Dacă obținem:

$$
\frac{Uma}{P}=7
$$

Aceeași unitate monetară oferă 7 utili.

Prin urmare, a doua opțiune oferă o utilitate marginală mai mare pentru aceeași cheltuială.

## 4. Exemplul 2 — Rezolvare completă

### Bunul A

Prețul este:

$$
P_A=10
$$

Calculăm pentru fiecare doză:

$$
\frac{50}{10}=5
$$

$$
\frac{40}{10}=4
$$

$$
\frac{30}{10}=3
$$

$$
\frac{20}{10}=2
$$

$$
\frac{10}{10}=1
$$

### Bunul B

Prețul este:

$$
P_B=5
$$

Calculăm:

$$
\frac{35}{5}=7
$$

$$
\frac{22}{5}=4,4
$$

$$
\frac{15}{5}=3
$$

$$
\frac{12}{5}=2,4
$$

$$
\frac{5}{5}=1
$$

### Tabel complet

|Doza|Ui A|Ui A / PA|Ui B|Ui B / PB|
|---|---|---|---|---|
|1|50|5|35|7|
|2|40|4|22|4,4|
|3|30|3|15|3|
|4|20|2|12|2,4|
|5|10|1|5|1|

### Cum stabilim ordinea?

Acum comparăm valorile din coloanele **Ui/P**, nu utilitățile individuale simple.

Cea mai mare valoare este 7 — prima doză din B.

Urmează 5 — prima doză din A.

Apoi 4,4 — a doua doză din B.

Și tot așa.

### Ordinea corectă, exact ca în seminar

$$
\boxed{ 1B>1A>2B>2A>(3B\sim3A)>4B>4A>(5A\sim5B) }
$$

Unde simbolul $\sim$ indică aceeași prioritate, deoarece cele două doze oferă aceeași utilitate marginală pe unitate monetară.

Valorile sunt:

$$
7>5>4,4>4>3=3>2,4>2>1=1
$$

### Ce s-a schimbat față de Exemplul 1?

Fără prețuri, prima doză preferată era 1A.

Cu prețurile date, prima doză preferată devine 1B.

De ce?

Pentru că:

$$
\frac{35}{5}=7
$$

este mai mare decât:

$$
\frac{50}{10}=5
$$

Chiar dacă prima doză din A oferă mai multă utilitate în valoare absolută, prima doză din B oferă **mai multă utilitate pentru fiecare ban cheltuit**.

**Aceasta este ideea principală a Exemplului 2.**

## 5. Ce se întâmplă dacă avem și un buget limitat?

_Sursa: Seminarul 5, Exemplul 3, pagina 2._

Acum consumatorul are un venit de:

$$
\boxed{V=50\text{ u.m.}}
$$

Prețurile rămân:

$$
P_A=10,\qquad P_B=5
$$

Consumatorul va cumpăra dozele după ordinea utilității marginale pe unitate monetară, respectând bugetul disponibil.

### Pasul 1 — Prima doză preferată

Prima este 1B.

Costă 5 u.m.

Buget rămas:

$$
50-5=45
$$

### Pasul 2 — A doua doză

Urmează 1A.

Costă 10 u.m.

Buget rămas:

$$
45-10=35
$$

### Pasul 3 — Continuăm

Ordinea de cumpărare utilizată în seminar este:

$$
\boxed{1B,\ 1A,\ 2B,\ 2A,\ 3B,\ 3A,\ 4B}
$$

### Tabelul cheltuielilor

|Ordinea|Doza cumpărată|Preț|Buget rămas|
|---|---|---|---|
|1|1B|5|45|
|2|1A|10|35|
|3|2B|5|30|
|4|2A|10|20|
|5|3B|5|15|
|6|3A|10|5|
|7|4B|5|0|

Cheltuiala totală:

$$
5+10+5+10+5+10+5
$$

$$
\boxed{50\text{ u.m.}}
$$

### Câte unități din fiecare bun au fost cumpărate?

Din A:

$$
1A,\ 2A,\ 3A
$$

Deci **3 unități A**.

Din B:

$$
1B,\ 2B,\ 3B,\ 4B
$$

Deci **4 unități B**.

$$
\boxed{A=3,\qquad B=4}
$$

### Atenție — Există o greșeală în PDF!

Pe pagina 2, seminarul precizează la final că rezultatul ar fi „4 unități din bunul A și 3 din B”.

Dar această afirmație nu corespunde listei de cumpărături și nici bugetului.

Verificare pentru 4A și 3B:

$$
4\times10+3\times5=55
$$

$$
55>50
$$

Combinația ar depăși bugetul.

În schimb:

$$
3\times10+4\times5=50
$$

**Prin urmare, pentru ordinea de achiziție din seminar, rezultatul corect este 3A și 4B.**

Nu am schimbat datele problemei; doar am verificat aritmetic rezultatul tipărit.

### Regula de reținut

Când ai mai multe bunuri cu prețuri diferite și utilități individuale cunoscute:

1. Calculezi raportul Ui/P pentru fiecare doză.
    
2. Ordonezi dozele descrescător după Ui/P.
    
3. Urmărești cât costă fiecare doză.
    
4. Respecți bugetul disponibil.
    
5. Determini cantitățile finale din fiecare bun.

## 6. Optimul consumatorului în condițiile utilității cardinale

_Sursa: Seminarul 5, pagina 1._

Aceasta este partea cu funcții, formule și derivate.

Consumatorul are două obiective simultane:

**Să maximizeze utilitatea totală**, alegând combinația de bunuri care îi aduce cea mai mare satisfacție.

**Să respecte constrângerea bugetară**, adică să nu cheltuiască mai mult decât venitul disponibil.

În material sunt prezentate două condiții.

### Condiția 1 — Bugetul

$$
\boxed{xP_X+yP_Y=V_T}
$$

Unde:

- $x$ = cantitatea cumpărată din bunul X.
    
- $y$ = cantitatea cumpărată din bunul Y.
    
- $P_X$ = prețul unei unități X.
    
- $P_Y$ = prețul unei unități Y.
    
- $V_T$ = venitul total disponibil.

### Condiția 2 — Utilitatea marginală pe unitate monetară

$$
\boxed{\frac{Uma_X}{P_X}=\frac{Uma_Y}{P_Y}}
$$

Aceasta este condiția folosită în seminar pentru determinarea echilibrului interior al consumatorului.

**De ce egalăm aceste rapoarte?**

Pentru că la un optim interior consumatorul nu mai poate obține o utilitate totală mai mare prin mutarea unei mici părți a bugetului de la un bun la celălalt.

### Cum rezolvăm practic?

Scriem cele două ecuații și le rezolvăm împreună.

Asta îți dă cantitățile X și Y.

Important: simpla egalare a rapoartelor nu garantează întotdeauna un maxim. Acest lucru va conta la prima problemă din seminar, unde există o neconcordanță în enunț.

## 7. Rata marginală de substituire între bunuri — RMS

În Seminarul 5 apare formula:

$$
\boxed{RMS=\left|\frac{\Delta y}{\Delta x}\right|=\frac{Uma_X}{Uma_Y}}
$$

### Ce înseamnă?

RMS arată cantitatea din bunul Y la care consumatorul este dispus să renunțe pentru a consuma o unitate suplimentară din X, păstrând aceeași utilitate totală.

În graficul de la pagina 1, bunul X este pe axa orizontală, iar Y pe axa verticală.

Trecerea de la un punct la altul de pe aceeași curbă de indiferență presupune:

$$
+\Delta x
$$

și:

$$
-\Delta y
$$

Deci obținem mai mult din X și renunțăm la o anumită cantitate Y.

### De ce folosim valoarea absolută?

Pentru că schimbările au semne opuse.

$$
\Delta x>0,\qquad \Delta y<0
$$

Dar când vorbim despre cantitatea sacrificată, exprimăm RMS ca valoare pozitivă.

### RMS la optim

Din condiția echilibrului:

$$
\frac{Uma_X}{P_X}=\frac{Uma_Y}{P_Y}
$$

Rezultă:

$$
\boxed{\frac{Uma_X}{Uma_Y}=\frac{P_X}{P_Y}}
$$

Prin urmare:

$$
\boxed{RMS=\frac{P_X}{P_Y}}
$$

La optimul interior, raportul utilităților marginale este egal cu raportul prețurilor.

# PROBLEMELE DIN SEMINARUL 5

## 8. Problema 1 — Echilibrul consumatorului din utilități marginale

_Sursa: Seminarul 5, pagina 3, problema 1._

### Enunț

Bugetul consumatorului este:

$$
V=100\text{ u.m.}
$$

Utilitățile marginale sunt:

$$
\boxed{Uma_X=x+1}
$$

$$
\boxed{Uma_Y=y-1}
$$

Prețurile sunt:

$$
P_X=P_Y=5
$$

Variantele din PDF:

a) $x=10,\ y=10$

b) $x=11,\ y=9$

c) $x=5,\ y=15$

d) $x=9,\ y=11$

### Pasul 1 — Scriem restricția bugetară

$$
5x+5y=100
$$

Împărțim totul la 5:

$$
\boxed{x+y=20}
$$

### Pasul 2 — Scriem condiția marginală

$$
\frac{Uma_X}{P_X}=\frac{Uma_Y}{P_Y}
$$

Înlocuim:

$$
\frac{x+1}{5}=\frac{y-1}{5}
$$

### Pasul 3 — Simplificăm

Avem același numitor, 5.

Deci:

$$
x+1=y-1
$$

Mutăm termenii:

$$
\boxed{y=x+2}
$$

### Pasul 4 — Introducem în buget

$$
x+y=20
$$

Înlocuim y:

$$
x+(x+2)=20
$$

$$
2x+2=20
$$

$$
2x=18
$$

$$
\boxed{x=9}
$$

### Pasul 5 — Aflăm y

$$
y=x+2
$$

$$
y=9+2
$$

$$
\boxed{y=11}
$$

### Rezultat prin metoda cerută în seminar

$$
\boxed{x=9,\quad y=11}
$$

Varianta corespunzătoare este **d)**.

### Verificare

Buget:

$$
5\times9+5\times11=100
$$

$$
45+55=100
$$

Condiția marginală:

$$
Uma_X=9+1=10
$$

$$
Uma_Y=11-1=10
$$

$$
\frac{10}{5}=\frac{10}{5}=2
$$

Ambele condiții sunt îndeplinite.


## 9. Problema 2 — Funcția utilității totale cu două bunuri

_Sursa: Seminarul 5, pagina 3, problema 2._

### Enunț

Se dă funcția:

$$
\boxed{UT=2ab+100a}
$$

Venitul:

$$
V=1.000
$$

Prețurile:

$$
P_A=1,\qquad P_B=2
$$

Trebuie determinată combinația de bunuri A și B care maximizează utilitatea totală.

### Pasul 1 — Constrângerea bugetară

$$
aP_A+bP_B=V
$$

Înlocuim:

$$
a+2b=1.000
$$

$$
\boxed{a+2b=1.000}
$$

### Pasul 2 — Calculăm utilitățile marginale

Funcția este:

$$
UT=2ab+100a
$$

Derivăm în raport cu a, considerând b constant:

$$
Uma_A=2b+100
$$

Derivăm în raport cu b, considerând a constant:

$$
Uma_B=2a
$$

Deci:

$$
\boxed{Uma_A=2b+100}
$$

$$
\boxed{Uma_B=2a}
$$

### Pasul 3 — Condiția de echilibru

$$
\frac{Uma_A}{P_A}=\frac{Uma_B}{P_B}
$$

Înlocuim:

$$
\frac{2b+100}{1}=\frac{2a}{2}
$$

Simplificăm:

$$
2b+100=a
$$

$$
\boxed{a=2b+100}
$$

### Pasul 4 — Introducem în buget

Știm că:

$$
a+2b=1.000
$$

Înlocuim:

$$
(2b+100)+2b=1.000
$$

$$
4b+100=1.000
$$

$$
4b=900
$$

$$
\boxed{b=225}
$$

### Pasul 5 — Calculăm a

$$
a=2b+100
$$

$$
a=2\times225+100
$$

$$
\boxed{a=550}
$$

### Răspunsul final

$$
\boxed{a^*=550,\qquad b^*=225}
$$

### Pasul 6 — Verificăm bugetul

$$
550+2\times225=1.000
$$

$$
550+450=\boxed{1.000}
$$

### Pasul 7 — Verificăm condiția marginală

$$
Uma_A=2\times225+100=550
$$

$$
Uma_B=2\times550=1.100
$$

$$
\frac{Uma_A}{P_A}=\frac{550}{1}=550
$$

$$
\frac{Uma_B}{P_B}=\frac{1.100}{2}=550
$$

Rapoartele sunt egale.

### Pasul 8 — Calculăm utilitatea maximă

Înlocuim cantitățile în funcția inițială:

$$
UT=2ab+100a
$$

$$
UT=2\times550\times225+100\times550
$$

$$
UT=247.500+55.000
$$

$$
\boxed{UT_{\max}=302.500}
$$

### Verificăm că este maxim

Din restricția bugetară:

$$
b=\frac{1.000-a}{2}
$$

Înlocuim în UT:

$$
UT=2a\left(\frac{1.000-a}{2}\right)+100a
$$

$$
UT=1.000a-a^2+100a
$$

$$
\boxed{UT=1.100a-a^2}
$$

Este o parabolă cu termenul pătratic negativ, deci punctul staționar reprezintă un maxim.

**Aici metoda de optimizare funcționează complet**, spre deosebire de problema 1.

## 10. Problema 3 — Echilibrul consumatorului reprezentat grafic

_Sursa: Seminarul 5, pagina 3, problema 3._

În grafic sunt date următoarele informații:

$$
q_{A,\max}=60
$$

Punctul de optim corespunde:

$$
A=40,\qquad B=40
$$

Prețul bunului A:

$$
P_A=12
$$

Trebuie să determinăm venitul, prețul și cantitatea maximă pentru B, precum și sacrificiile dintre cele două bunuri.

### a) Care este venitul consumatorului?

Știm că, dacă ar cumpăra numai A, ar putea cumpăra maximum 60 de unități.

O unitate A costă 12 u.m.

Prin urmare:

$$
V=q_{A,\max}\times P_A
$$

$$
V=60\times12
$$

$$
\boxed{V=720\text{ u.m.}}
$$

### b) Care este cantitatea maximă din B și la ce preț?

Avem punctul de optim:

$$
A=40,\qquad B=40
$$

Bugetul:

$$
40P_A+40P_B=720
$$

Știm $P_A=12$.

$$
40\times12+40P_B=720
$$

$$
480+40P_B=720
$$

$$
40P_B=240
$$

$$
\boxed{P_B=6\text{ u.m.}}
$$

Acum calculăm cantitatea maximă B dacă întregul venit ar fi cheltuit numai pe B.

$$
B_{\max}=\frac{V}{P_B}
$$

$$
B_{\max}=\frac{720}{6}
$$

$$
\boxed{B_{\max}=120}
$$

### c) Câte unități din B sacrificăm pentru încă o unitate A?

O unitate A costă:

$$
P_A=12
$$

O unitate B costă:

$$
P_B=6
$$

Ca să cumpărăm încă o unitate A trebuie să eliberăm 12 u.m.

Câte unități B valorează 12 u.m.?

$$
\frac{12}{6}=2
$$

$$
\boxed{2\text{ unități B}}
$$

**Răspuns:** renunțăm la două unități B pentru o unitate suplimentară A.

### d) Câte unități din A sacrificăm pentru încă o unitate B?

O unitate B costă 6 u.m.

O unitate A costă 12 u.m.

$$
\frac{6}{12}=0,5
$$

$$
\boxed{0,5\text{ unități A}}
$$

**Răspuns:** renunțăm la 0,5 unități A pentru o unitate suplimentară B.

### Rezumatul problemei 3

|Ce calculăm|Rezultat|
|---|---|
|Venitul consumatorului|720 u.m.|
|Preț A|12 u.m.|
|Preț B|6 u.m.|
|Cantitatea maximă A|60|
|Cantitatea maximă B|120|
|Combinația optimă dată|40 A, 40 B|
|B sacrificat pentru 1 A|2 B|
|A sacrificat pentru 1 B|0,5 A|

### Ideea principală

Când ai graficul dreptei bugetului și prețul unui bun, poți afla venitul și prețul celuilalt bun folosind intersecțiile cu axele și punctul dat.

# TEMA SEMINARULUI 5

## 11. Problema de temă — Funcție de utilitate cu puteri

_Sursa: Seminarul 5, pagina 3, tema 1._

### Enunț

Se dă funcția:

$$
\boxed{UT(A,B)=q_A\times q_B^2}
$$

Prețurile sunt:

$$
P_A=10,\qquad P_B=20
$$

Venitul:

$$
V=480
$$

Se cere:

a) Combinația optimă.

b) Rata marginală de substituție la optim.

Aceasta este foarte importantă pentru că trebuie să știi să derivezi o funcție care conține **două variabile, iar una este la puterea a doua**.

### a) Determinăm combinația optimă

#### Pasul 1 — Scriem bugetul

$$
q_AP_A+q_BP_B=V
$$

$$
10q_A+20q_B=480
$$

Împărțim la 10:

$$
\boxed{q_A+2q_B=48}
$$

#### Pasul 2 — Derivăm UT în raport cu A

Avem:

$$
UT=q_Aq_B^2
$$

Când derivăm în raport cu $q_A$, considerăm $q_B^2$ constant.

Derivata lui $q_A$ este 1.

Prin urmare:

$$
\boxed{Uma_A=q_B^2}
$$

#### Pasul 3 — Derivăm UT în raport cu B

Acum considerăm $q_A$ constant.

Derivata lui $q_B^2$ este:

$$
2q_B
$$

Deci:

$$
\boxed{Uma_B=2q_Aq_B}
$$

#### Pasul 4 — Condiția de echilibru

$$
\frac{Uma_A}{P_A}=\frac{Uma_B}{P_B}
$$

Înlocuim:

$$
\frac{q_B^2}{10}=\frac{2q_Aq_B}{20}
$$

Simplificăm partea dreaptă:

$$
\frac{q_B^2}{10}=\frac{q_Aq_B}{10}
$$

Înmulțim cu 10:

$$
q_B^2=q_Aq_B
$$

Pentru soluția interioară, $q_B>0$, deci împărțim la $q_B$:

$$
\boxed{q_B=q_A}
$$

### Pasul 5 — Introducem în buget

Bugetul simplificat este:

$$
q_A+2q_B=48
$$

Dar:

$$
q_B=q_A
$$

Înlocuim:

$$
q_A+2q_A=48
$$

$$
3q_A=48
$$

$$
\boxed{q_A=16}
$$

Deci:

$$
\boxed{q_B=16}
$$

### Răspunsul pentru punctul a)

$$
\boxed{q_A^*=16,\qquad q_B^*=16}
$$

### Verificarea bugetului

$$
10\times16+20\times16=480
$$

$$
160+320=\boxed{480}
$$

Bugetul este respectat.

### Calculul utilității totale la optim

$$
UT=q_Aq_B^2
$$

$$
UT=16\times16^2
$$

$$
UT=16\times256
$$

$$
\boxed{UT_{\max}=4.096}
$$

### b) Rata marginală de substituție la optim

Formula:

$$
RMS=\frac{Uma_A}{Uma_B}
$$

Am calculat:

$$
Uma_A=q_B^2
$$

$$
Uma_B=2q_Aq_B
$$

La optim:

$$
q_A=16,\qquad q_B=16
$$

Calculăm:

$$
Uma_A=16^2=256
$$

$$
Uma_B=2\times16\times16=512
$$

Prin urmare:

$$
RMS=\frac{256}{512}
$$

$$
\boxed{RMS=0,5}
$$

### Verificare cu raportul prețurilor

$$
\frac{P_A}{P_B}=\frac{10}{20}
$$

$$
\boxed{\frac{P_A}{P_B}=0,5}
$$

Rezultatele sunt egale:

$$
\boxed{RMS=\frac{P_A}{P_B}=0,5}
$$

### Interpretare

La punctul de optim, consumatorul este dispus să renunțe la aproximativ 0,5 unități B pentru o unitate suplimentară A, menținând aceeași utilitate la nivel marginal.

# SINTEZĂ — TOT CE TREBUIE SĂ ȘTII DIN SEMINARUL 5

|Situația din exercițiu|Ce faci|
|---|---|
|Ai două bunuri și Ui, fără prețuri|Ordonezi dozele după Ui descrescător|
|Ai Ui și prețuri diferite|Calculezi Ui/P pentru fiecare doză|
|Ai Ui, prețuri și venit limitat|Compari Ui/P și respecți bugetul|
|Ai UT(x,y), prețuri și venit|Derivezi parțial, scrii condiția marginală și bugetul|
|Ai un grafic al bugetului|Folosești intersecțiile cu axele și prețurile|
|Trebuie să afli RMS|Împarți utilitățile marginale|
|Trebuie să afli sacrificiul unui bun pentru altul|Folosești raportul prețurilor pe dreapta bugetului|

### Formulele Seminarului 5

**Utilitate marginală pe unitate monetară:**

$$
\boxed{\frac{Uma_i}{P_i}}
$$

**Constrângerea bugetară:**

$$
\boxed{xP_X+yP_Y=V_T}
$$

**Utilități marginale:**

$$
\boxed{Uma_X=\frac{\partial UT}{\partial x}}
$$

$$
\boxed{Uma_Y=\frac{\partial UT}{\partial y}}
$$

**Condiția de echilibru interior:**

$$
\boxed{\frac{Uma_X}{P_X}=\frac{Uma_Y}{P_Y}}
$$

**Rata marginală de substituție:**

$$
\boxed{RMS=\frac{Uma_X}{Uma_Y}}
$$

**RMS la optim:**

$$
\boxed{RMS=\frac{P_X}{P_Y}}
$$

**Concluzie:** Seminarul 5 nu este doar problema cu derivate pe care am rezolvat-o anterior. Mai conține trei exemple despre preferințele consumatorului și cheltuirea bugetului, trei probleme de seminar și o problemă de temă. Le-am inclus pe toate aici, folosind datele din PDF și semnalând cele două neconcordanțe identificate.

# PARTEA V (CONTINUARE) — OPTIMIZAREA CONSUMATORULUI: PROBLEMA DIN RECAPITULARE



## 39. De ce avem nevoie de optimizarea consumatorului?

În Seminarul 4 am studiat consumul unui singur bun.

Acum consumatorul poate cumpăra **două bunuri**, X și Y.

Dar are un venit limitat.

Prin urmare, trebuie să decidă cât cumpără din X și cât din Y pentru a obține cea mai mare utilitate posibilă.

Acesta este scopul problemei.

## 40. Ce este restricția bugetară?

Este limita impusă de banii disponibili.

Dacă avem:

- Venit $V$.
    
- Preț pentru X: $P_X$.
    
- Preț pentru Y: $P_Y$.
    
- Cantități $x$ și $y$.
    

Atunci cheltuiala totală este:

$$
P_Xx+P_Yy = Venit/ Buget
$$

Această cheltuială nu poate depăși venitul:

$$
\boxed{P_Xx+P_Yy\leq V}
$$

Dacă se cheltuie întregul venit:

$$
\boxed{P_Xx+P_Yy=V}
$$

Aceasta este **dreapta bugetului**.

## 41. Problema completă din recapitulare

Se dau:

$$
\boxed{UT=2xy+10x}
$$

$$
V=500\text{ u.m.}
$$

$$
P_X=2\text{ u.m.}
$$

$$
P_Y=1\text{ u.m.}
$$

Trebuie să determinăm:

a) Ecuația dreptei bugetului.

b) Utilitățile marginale pentru X și Y.

c) Combinația optimă de X și Y.

d) Rata marginală de substituție la optim.

e) Rata marginală de substituție când nu suntem la optim.

f) Cantitatea de X sacrificată pentru o unitate suplimentară din Y.

g) Reprezentarea grafică.

Vom face fiecare subpunct.

### a) Ecuația dreptei bugetului

Formula generală:

$$
P_Xx+P_Yy=V
$$

Înlocuim:

$$
2x+1y=500
$$

Deci:

$$
\boxed{2x+y=500}
$$

Dacă vrem să îl exprimăm pe Y:

$$
\boxed{y=500-2x}
$$

Aceasta este dreapta bugetului.

### Cum o desenăm?

Dacă $x=0$:

$$
y=500
$$

Deci primul punct este:

$$
(0,500)
$$

Dacă $y=0$:

$$
2x=500
$$

$$
x=250
$$

Al doilea punct:

$$
(250,0)
$$

Legăm aceste puncte.

Dreapta bugetului: $2x+y=500$

Reprezentarea dreptei bugetului și a combinației optime calculate mai jos.

## 42. b) Utilitățile marginale pentru X și Y

Aici apare o diferență importantă față de Seminarul 4.

Avem o funcție cu **două variabile**:

$$
UT=2xy+10x
$$

Trebuie să derivăm separat în raport cu X și în raport cu Y.

Acestea se numesc **derivate parțiale**.

### Regula foarte simplă

Când derivez în raport cu X, îl consider pe Y constant.

Când derivez în raport cu Y, îl consider pe X constant.

### Derivăm în raport cu X

$$
UT=2xy+10x
$$

Primul termen:

$$
\frac{\partial(2xy)}{\partial x}=2y
$$

De ce? Pentru că $2y$ este tratat ca un număr constant care îl înmulțește pe x.

Al doilea termen:

$$
\frac{\partial(10x)}{\partial x}=10
$$

Deci:

$$
\boxed{Uma_X=2y+10}
$$

### Derivăm în raport cu Y

Din nou:

$$
UT=2xy+10x
$$

Primul termen:

$$
\frac{\partial(2xy)}{\partial y}=2x
$$

Al doilea termen:

$$
\frac{\partial(10x)}{\partial y}=0
$$

De ce zero?

Pentru că expresia $10x$ nu conține y. Când derivăm în raport cu y, x este constant.

Rezultatul:

$$
\boxed{Uma_Y=2x}
$$

**Aceste două rezultate trebuie să le știi să le obții singură.**

## 43. c) Echilibrul consumatorului

Acum avem două condiții:

**Prima:** consumatorul respectă bugetul.

$$
2x+y=500
$$

**A doua:** la un optim interior, utilitatea marginală pe unitatea monetară cheltuită este egală pentru cele două bunuri.

$$
\boxed{\frac{Uma_X}{P_X}=\frac{Uma_Y}{P_Y}}
$$

### Ce înseamnă această formulă?

Comparam câtă satisfacție suplimentară primim pentru o unitate monetară cheltuită pe X și pe Y.

Dacă un bun ar oferi mai multă utilitate marginală pentru aceeași cheltuială, consumatorul ar putea realoca bugetul pentru a crește utilitatea.

La echilibrul interior, această posibilitate de îmbunătățire dispare.

### Pasul 1 — Înlocuim utilitățile marginale

Știm că:

$$
Uma_X=2y+10
$$

$$
Uma_Y=2x
$$

Și:

$$
P_X=2,\qquad P_Y=1
$$

Formula devine:

$$
\frac{2y+10}{2}=\frac{2x}{1}
$$

### Pasul 2 — Simplificăm

$$
y+5=2x
$$

Deci:

$$
\boxed{y=2x-5}
$$

Aceasta este prima ecuație care descrie optimul.

### Pasul 3 — Combinăm cu bugetul

Din buget avem:

$$
y=500-2x
$$

Dar din condiția de optim avem:

$$
y=2x-5
$$

Cele două expresii ale lui y trebuie să fie egale:

$$
500-2x=2x-5
$$

Adunăm $2x$ de ambele părți:

$$
500=4x-5
$$

Adunăm 5:

$$
505=4x
$$

Împărțim la 4:

$$
\boxed{x^*=126,25}
$$

### Pasul 4 — Calculăm Y

$$
y=500-2x
$$

$$
y=500-2\times126,25
$$

$$
y=500-252,5
$$

$$
\boxed{y^*=247,5}
$$

### Răspunsul la punctul c)

$$
\boxed{(x^*,y^*)=(126,25;\ 247,5)}
$$

Aceasta este combinația optimă în modelul continuu din exercițiu.

### Verificăm bugetul

$$
2\times126,25+247,5=500
$$

$$
252,5+247,5=\boxed{500}
$$

Bugetul este respectat integral.

### Verificăm condiția marginală

$$
Uma_X=2\times247,5+10=505
$$

$$
Uma_Y=2\times126,25=252,5
$$

$$
\frac{Uma_X}{P_X}=\frac{505}{2}=252,5
$$

$$
\frac{Uma_Y}{P_Y}=\frac{252,5}{1}=252,5
$$

Cele două rapoarte sunt egale.

### Calculăm și utilitatea totală la optim

$$
UT=2xy+10x
$$

$$
UT=2\times126,25\times247,5+10\times126,25
$$

$$
\boxed{UT_{\max}=63.756,25}
$$

## 44. O metodă alternativă pentru aceeași problemă

Dacă uiți formula echilibrului, poți folosi direct restricția bugetară și derivarea pe care ai învățat-o la Seminarul 4.

Din buget:

$$
y=500-2x
$$

Înlocuim y în funcția UT:

$$
UT=2x(500-2x)+10x
$$

Desfacem paranteza:

$$
UT=1.000x-4x^2+10x
$$

$$
\boxed{UT=1.010x-4x^2}
$$

Acum avem o funcție de **o singură variabilă**.

Derivăm:

$$
UT'=1.010-8x
$$

La maxim:

$$
1.010-8x=0
$$

$$
x=\frac{1.010}{8}
$$

$$
\boxed{x=126,25}
$$

Apoi:

$$
y=500-2\times126,25=\boxed{247,5}
$$

**Am ajuns la același rezultat!**

Aceasta este a doua cale de rezolvare a problemei din recapitulare, folosind numai funcția dată, restricția bugetară și regula derivării.

## 45. d) Rata marginală de substituție la optim

Rata marginală de substituție (RMS) măsoară raportul în care consumatorul este dispus să înlocuiască un bun cu altul, menținând aceeași utilitate.

Pentru orientarea „X în loc de Y”:

$$
\boxed{RMS_{XY}=\frac{Uma_X}{Uma_Y}}
$$

În problema noastră:

$$
RMS_{XY}=\frac{2y+10}{2x}
$$

La optim:

$$
x=126,25,\qquad y=247,5
$$

Deci:

$$
RMS_{XY}=\frac{505}{252,5}
$$

$$
\boxed{RMS_{XY}=2}
$$

Interpretare:

La optim, rata de substituție este de două unități Y pentru o unitate X.

Rezultatul este egal cu raportul prețurilor:

$$
\frac{P_X}{P_Y}=\frac21=2
$$

Aceasta este condiția de optim interior exprimată prin RMS:

$$
\boxed{RMS_{XY}=\frac{P_X}{P_Y}}
$$

## 46. e) Rata marginală de substituție în afara optimului

Formula nu se schimbă:

$$
\boxed{RMS_{XY}=\frac{2y+10}{2x}}
$$

Dar când nu suntem la optim, raportul nu trebuie să fie egal cu raportul prețurilor.

**Important:** enunțul din recapitulare nu furnizează o combinație alternativă concretă de X și Y. Prin urmare, nu există un singur rezultat numeric pentru RMS în afara optimului.

Putem preciza formula generală, iar pentru un calcul numeric ar trebui ales sau indicat un alt punct.

## 47. f) La cât X renunțăm pentru o unitate suplimentară din Y?

Avem bugetul:

$$
2x+y=500
$$

O unitate suplimentară de Y costă 1 u.m.

O unitate de X costă 2 u.m.

Pentru a cumpăra încă o unitate Y, trebuie să eliberăm 1 u.m. din cheltuiala pentru X.

Asta înseamnă:

$$
2\times\Delta x+1\times1=0
$$

$$
2\Delta x=-1
$$

$$
\Delta x=-0,5
$$

Deci consumatorul renunță la:

$$
\boxed{0,5\text{ unități X}}
$$

Aceasta este substituția impusă de buget, pentru prețurile date.

Nu confunda cele două orientări:

|Întrebare|Răspuns la optim|
|---|---|
|Câte unități Y pentru încă o unitate X?|2 Y|
|Câte unități X pentru încă o unitate Y?|0,5 X|

## 48. g) Reprezentarea grafică

Pentru a reprezenta complet problema:

1. Desenezi dreapta bugetului între punctele $(0,500)$ și $(250,0)$.
    
2. Reprezinți o curbă de indiferență corespunzătoare funcției de utilitate.
    
3. Identifici punctul de tangență dintre curba de indiferență și dreapta bugetului.
    
4. Marchezi coordonatele $(126,25;\ 247,5)$.

La optimul interior, cele două curbe au aceeași pantă în valoare absolută: RMS este egală cu raportul prețurilor.

![[optim_consumator.excalidraw|478]]

### Reține din materia Seminarului 5

Acestea sunt formulele-cheie:

$$
\boxed{P_Xx+P_Yy=V}
$$

$$
\boxed{Uma_X=\frac{\partial UT}{\partial x}}
$$

$$
\boxed{Uma_Y=\frac{\partial UT}{\partial y}}
$$

$$
\boxed{\frac{Uma_X}{P_X}=\frac{Uma_Y}{P_Y}}
$$

$$
\boxed{RMS_{XY}=\frac{Uma_X}{Uma_Y}}
$$

**Nu sări peste acest capitol.** Este diferit de tabelele UT și poate constitui o problemă completă de examen, cu mai multe subpuncte.

# PARTEA VI — SEMINARUL 6: TEORIA CERERII

_Surse:_ `_seminar Microeconomie 6.pdf_` _și_ `_Cererea.pdf_`_._

Acesta este unul dintre cele mai importante capitole pentru probleme. În seminare apar trei forme de elasticitate:

1. Elasticitatea în funcție de preț.
    
2. Elasticitatea în funcție de venit.
    
3. Elasticitatea încrucișată, în funcție de prețul altui bun.
    

Le explicăm separat și rezolvăm problemele din documente.

## 49. Ce este cererea?

Cererea reprezintă cantitatea dintr-un bun pe care cumpărătorii **doresc și pot** să o cumpere, la un anumit preț, într-un anumit moment și pe o anumită piață.

Nu este suficient doar să îți dorești un produs; trebuie să ai și posibilitatea să îl cumperi.

În document, cererea este analizată în funcție de mai mulți factori, între care prețul propriu al bunului, venitul consumatorului și prețurile altor bunuri.

### Legea cererii

În condiții _caeteris paribus_, adică atunci când ceilalți factori nu se modifică, cererea obișnuită are o relație inversă cu prețul:

- Prețul crește → cantitatea cerută scade.
    
- Prețul scade → cantitatea cerută crește.

Aceasta este relația obișnuită, nu o regulă fără excepții: documentul include și cazul unei cereri atipice.

### Mișcarea pe curba cererii și deplasarea curbei

**Mișcarea pe aceeași curbă:** se schimbă prețul bunului, ceilalți factori rămân constanți.

**Deplasarea întregii curbe:** se modifică un alt factor determinant al cererii, precum venitul sau prețul unui alt bun.

Distincția este importantă deoarece nu trebuie să atribuim modificarea cererii unui factor care nu este cel analizat în problemă.

## 50. Cererea individuală și cererea totală

Cererea totală a pieței se obține prin însumarea cantităților cerute de fiecare gospodărie **la același preț**.

$$
\boxed{Q_T=Q_1+Q_2+\cdots+Q_n}
$$

### Problemă — Trei gospodării

_Sursa: Seminarul 6, problema 1._

| Preț | Gospodăria C1 | C2  | C3  | Cerere totală |
| ---- | ------------- | --- | --- | ------------- |
| 10   | 40            | 50  | 30  | 120           |
| 20   | 30            | 40  | 20  | 90            |
| 30   | 20            | 30  | 10  | 60            |
| 40   | 10            | 20  | 0   | 30            |
| 50   | 0             | 10  | 0   | 10            |
| 60   | 0             | 0   | 0   | 0             |

La prețul 10:

$$
Q_T=40+50+30=\boxed{120}
$$

La prețul 30:

$$
Q_T=20+30+10=\boxed{60}
$$

Așa completăm fiecare rând.

![[Cererea totala.excalidraw|649]]
### Aceeași problemă folosind funcții

În `Cererea.pdf` apare și următoarea variantă:

$$
C_1=50-P
$$

$$
C_2=60-P
$$

$$
C_3=40-P
$$

Pentru $P=20$:

$$
C_1=50-20=30
$$

$$
C_2=60-20=40
$$

$$
C_3=40-20=20
$$

$$
Q_T=30+40+20=\boxed{90}
$$

Atenție: dacă funcția unei gospodării ar da o cantitate negativă, în acest exercițiu cererea acelei gospodării se ia zero, nu negativă.

## 51. Ce este elasticitatea cererii?

Elasticitatea măsoară **cât de puternic reacționează cantitatea cerută atunci când se modifică un factor care o influențează**.

Formula generală din Seminarul 6 este:

$$
\boxed{E_c=\frac{\Delta Q\%}{\Delta F\%}}
$$

Unde:

- $\Delta Q\%$ este variația procentuală a cantității cerute.
    
- $\Delta F\%$ este variația procentuală a factorului analizat.
    

Factorul F poate fi prețul bunului, venitul sau prețul altui bun.

De aceea există mai multe tipuri de elasticitate.

# ELASTICITATEA CERERII ÎN FUNCȚIE DE PREȚ

## 52. Formula elasticității în funcție de preț

$$
\boxed{E_{cp}=-\frac{\Delta Q\%}{\Delta P\%}}
$$

Semnul minus din față este important.

Pentru cererea obișnuită, prețul și cantitatea se mișcă în direcții opuse, iar minusul permite obținerea unui coeficient pozitiv.

### De unde provin procentele?

Din Seminarul 1!

$$
\Delta Q\%=\frac{Q_1-Q_0}{Q_0}\times100
$$

$$
\Delta P\%=\frac{P_1-P_0}{P_0}\times100
$$

**Deci nu trebuie să înveți formule complet diferite.** Elasticitatea folosește aceleași variații procentuale pe care le-ai învățat la început.

### Ce înseamnă coeficientul?

Dacă:

$$
E_{cp}=1,5
$$

înseamnă că o variație de 1% a prețului determină, conform coeficientului din problemă, o variație de 1,5% a cantității cerute în sens opus.

## 53. Tipurile de elasticitate în funcție de preț

Tabelul din Seminarul 6:

|Valoare $E_{cp}$|Tipul cererii|Interpretare|
|---|---|---|
|$E_{cp}>1$|Elastică|Cererea reacționează procentual mai puternic decât prețul|
|$E_{cp}=1$|Unitară|Variațiile procentuale sunt egale ca mărime|
|$0<E_{cp}<1$|Inelastică|Cererea reacționează procentual mai puțin decât prețul|
|$E_{cp}=0$|Perfect inelastică|Cantitatea rămâne neschimbată când prețul se modifică|
|$E_{cp}\to+\infty$|Perfect elastică|O variație extrem de mică a prețului poate provoca o variație foarte mare a cererii|
|$E_{cp}<0$|Atipică|Prețul și cantitatea se modifică în același sens|

### Cerere elastică versus inelastică

Dacă prețul crește cu 10%, iar cantitatea scade cu 15%:

$$
E_{cp}=-\frac{-15\%}{10\%}=1,5
$$

Cererea este elastică.

Dacă prețul crește cu 10%, iar cantitatea scade cu 5%:

$$
E_{cp}=-\frac{-5\%}{10\%}=0,5
$$

Cererea este inelastică.

**Elasticitatea nu spune automat că prețul sau cantitatea sunt mari sau mici.** Spune doar cât de sensibilă este cantitatea față de modificarea prețului.

## 54. Problemă rezolvată — Calcularea elasticității din două valori

_Sursa: Seminarul 6, problema 2._

Prețul crește:

$$
P_0=200,\quad P_1=220
$$

Cantitatea scade:

$$
Q_0=100.000,\quad Q_1=88.000
$$

### Pasul 1 — Variația prețului

$$
\Delta P\%=\frac{220-200}{200}\times100
$$

$$
\boxed{\Delta P\%=10\%}
$$

### Pasul 2 — Variația cantității

$$
\Delta Q\%=\frac{88.000-100.000}{100.000}\times100
$$

$$
\boxed{\Delta Q\%=-12\%}
$$

### Pasul 3 — Elasticitatea

$$
E_{cp}=-\frac{-12\%}{10\%}
$$

$$
\boxed{E_{cp}=1,2}
$$

### Pasul 4 — Interpretarea

$$
1,2>1
$$

Deci avem **cerere elastică**.

### A doua situație din același enunț

Ce se întâmplă dacă cererea scade cu doar 5.000 de bucăți?

Noua cantitate:

$$
Q_1=100.000-5.000=95.000
$$

Variația:

$$
\Delta Q\%=\frac{95.000-100.000}{100.000}\times100=-5\%
$$

Elasticitatea:

$$
E_{cp}=-\frac{-5\%}{10\%}
$$

$$
\boxed{E_{cp}=0,5}
$$

Aici avem **cerere inelastică**.

## 55. Cum afli variația cantității dacă știi elasticitatea?

Plecăm de la:

$$
E_{cp}=-\frac{\Delta Q\%}{\Delta P\%}
$$

Rearanjăm:

$$
\boxed{\Delta Q\%=-E_{cp}\times\Delta P\%}
$$

Aceasta este formula folosită în problemele în care se cunoaște elasticitatea, dar nu se cunoaște cantitatea finală.

### De ce apare minusul?

Pentru că formula inițială a elasticității în funcție de preț conține minus.

Nu îl ștergem din greșeală.

## 56. Problemă completă — Elasticitate 1,5

_Sursa: Seminarul 6, problema 3._

Date:

$$
E_{cp}=1,5
$$

$$
P_0=2.000,\qquad Q_0=4.500
$$

Prețul scade cu 10%.

### a) Cu cât se modifică cererea?

$$
\Delta Q\%=-E_{cp}\times\Delta P\%
$$

$$
\Delta Q\%=-1,5\times(-10\%)
$$

$$
\boxed{\Delta Q\%=+15\%}
$$

**Interpretare:** cantitatea cerută crește cu 15%.

### b) Noua cantitate

$$
Q_1=Q_0(1+\Delta Q\%/100)
$$

$$
Q_1=4.500\times1,15
$$

$$
\boxed{Q_1=5.175}
$$

### c) Noul preț

$$
P_1=2.000\times0,90
$$

$$
\boxed{P_1=1.800}
$$

### d) Volumul valoric al tranzacțiilor

Volumul valoric înseamnă valoarea totală a tranzacțiilor:

$$
\boxed{VV=P\times Q}
$$

Inițial:

$$
VV_0=2.000\times4.500
$$

$$
\boxed{VV_0=9.000.000}
$$

Final:

$$
VV_1=1.800\times5.175
$$

$$
\boxed{VV_1=9.315.000}
$$

### e) Modificarea absolută a VV

$$
\Delta VV=VV_1-VV_0
$$

$$
\Delta VV=9.315.000-9.000.000
$$

$$
\boxed{\Delta VV=315.000}
$$

### f) Modificarea procentuală a VV

$$
\Delta VV\%=\frac{315.000}{9.000.000}\times100
$$

$$
\boxed{\Delta VV\%=3,5\%}
$$

### Concluzie economică

Prețul a scăzut cu 10%, dar cantitatea a crescut cu 15%.

Creșterea cantității a compensat reducerea prețului, astfel încât valoarea totală a tranzacțiilor **a crescut cu 3,5%**.

Acest rezultat corespunde unei cereri elastice.

## 57. Problemă completă — Elasticitate 0,8

_Sursa: Seminarul 6, tema 1._

Date:

$$
E_{cp}=0,8
$$

$$
P_0=2.000,\qquad Q_0=4.500
$$

Prețul crește cu 10%.

### a) Variația cantității

$$
\Delta Q\%=-0,8\times10\%
$$

$$
\boxed{\Delta Q\%=-8\%}
$$

### b) Noua cantitate

$$
Q_1=4.500\times0,92
$$

$$
\boxed{Q_1=4.140}
$$

### c) Noul preț

$$
P_1=2.000\times1,10
$$

$$
\boxed{P_1=2.200}
$$

### d) Volumul valoric inițial

$$
VV_0=2.000\times4.500
$$

$$
\boxed{VV_0=9.000.000}
$$

### e) Volumul valoric final

$$
VV_1=2.200\times4.140
$$

$$
\boxed{VV_1=9.108.000}
$$

### f) Variația absolută

$$
\Delta VV=9.108.000-9.000.000
$$

$$
\boxed{\Delta VV=108.000}
$$

### g) Variația procentuală

$$
\Delta VV\%=\frac{108.000}{9.000.000}\times100
$$

$$
\boxed{\Delta VV\%=1,2\%}
$$

### Concluzie

Prețul a crescut cu 10%, iar cantitatea a scăzut cu numai 8%.

Valoarea tranzacțiilor a crescut cu 1,2%.

Cererea este **inelastică**.

### Compararea celor două probleme

|Indicator|$E_{cp}=1,5$|$E_{cp}=0,8$|
|---|---|---|
|Variația prețului|−10%|+10%|
|Variația cantității|+15%|−8%|
|Variația VV|+3,5%|+1,2%|
|Tipul cererii|Elastică|Inelastică|

## 58. Problemă cu elasticitatea pe intervale

_Sursa:_ `_Cererea.pdf_`_, problema 4._

Avem:

|Preț|Cantitate|
|---|---|
|500|2.000|
|600|1.800|
|700|1.400|

Trebuie calculată elasticitatea când prețul crește și când scade.

### Prețul crește de la 500 la 600

$$
\Delta P\%=\frac{600-500}{500}\times100=20\%
$$

$$
\Delta Q\%=\frac{1.800-2.000}{2.000}\times100=-10\%
$$

$$
E_{cp}=-\frac{-10}{20}=\boxed{0,5}
$$

Cerere inelastică.

### Prețul crește de la 600 la 700

$$
\Delta P\%=\frac{100}{600}\times100\approx16,67\%
$$

$$
\Delta Q\%=\frac{-400}{1.800}\times100\approx-22,22\%
$$

$$
E_{cp}=\boxed{1,33}
$$

Cerere elastică.

### Prețul scade de la 600 la 500

Acum baza de calcul este prețul 600 și cantitatea 1.800.

$$
\Delta P\%=\frac{-100}{600}\times100\approx-16,67\%
$$

$$
\Delta Q\%=\frac{200}{1.800}\times100\approx11,11\%
$$

$$
\boxed{E_{cp}\approx0,67}
$$

Cerere inelastică.

### Prețul scade de la 700 la 600

$$
\Delta P\%=\frac{-100}{700}\times100\approx-14,29\%
$$

$$
\Delta Q\%=\frac{400}{1.400}\times100\approx28,57\%
$$

$$
\boxed{E_{cp}=2}
$$

Cerere elastică.

### Rezumat

|Modificarea prețului|Ecp|Tipul|
|---|---|---|
|500 → 600|0,50|Inelastică|
|600 → 700|1,33|Elastică|
|600 → 500|0,67|Inelastică|
|700 → 600|2,00|Elastică|

**De ce rezultatele înainte și înapoi diferă?**

Pentru că formula din seminar raportează modificarea la **valoarea inițială a fiecărui interval**.

Când inversezi direcția, se schimbă baza procentelor.

# ELASTICITATEA CERERII ÎN FUNCȚIE DE VENIT

## 59. Formula

Aici nu ne interesează prețul bunului, ci venitul consumatorului.

$$
\boxed{E_{cv}=\frac{\Delta Q\%}{\Delta V\%}}
$$

Unde:

- $E_{cv}$ este coeficientul elasticității în funcție de venit.
    
- $\Delta Q\%$ este modificarea procentuală a cantității.
    
- $\Delta V\%$ este modificarea procentuală a venitului.

**Aici nu punem minus în fața fracției.**

Este una dintre diferențele importante față de $E_{cp}$.

## 60. Tipurile bunurilor după elasticitatea față de venit

| Ecv          | Tipul bunului                   | Ce înseamnă                                               |
| ------------ | ------------------------------- | --------------------------------------------------------- |
| $E_{cv}>1$   | Superior                        | Cantitatea crește procentual mai mult decât venitul       |
| $0<E_{cv}<1$ | Normal                          | Cantitatea crește procentual mai puțin decât venitul      |
| $E_{cv}=1$   | Normal, cu elasticitate unitară | Cantitatea se modifică în aceeași proporție ca venitul    |
| $E_{cv}<0$   | Inferior                        | Venitul și cantitatea cerută se modifică în sensuri opuse |

Distincția importantă este:

**Inelastic** descrie sensibilitatea cererii, în timp ce **inferior** este o clasificare a bunului în raport cu venitul.

De exemplu, pentru $E_{cv}=-1,33$, bunul este inferior, nu „inelastic” în sensul elasticității față de preț.

## 61. Problemă — Venitul crește, cererea scade

_Sursa: Seminarul 6, problema 4._

Date:

Venitul crește cu 25%, ajungând la 1.500 u.m.

Cantitatea cerută scade de la 9 kg la 6 kg.

### Pasul 1 — Venitul inițial

$$
V_0=\frac{1.500}{1,25}
$$

$$
\boxed{V_0=1.200}
$$

### Pasul 2 — Variația cantității

$$
\Delta Q\%=\frac{6-9}{9}\times100
$$

$$
\Delta Q\%=\frac{-3}{9}\times100
$$

$$
\boxed{\Delta Q\%\approx-33,33\%}
$$

### Pasul 3 — Ecv

$$
E_{cv}=\frac{-33,333\ldots\%}{25\%}
$$

$$
\boxed{E_{cv}\approx-1,33}
$$

### Pasul 4 — Tipul bunului

$$
E_{cv}<0
$$

Deci bunul este **inferior**.

### Interpretare pentru examen

La creșterea venitului cu 25%, cantitatea cerută din bunul X a scăzut cu aproximativ 33,33%.

Coeficientul negativ arată o relație inversă între venit și cantitatea cerută.

## 62. Problemă — Ecv = 1

_Sursa: Seminarul 6, problema 5._

Se dau:

$$
E_{cv}=1
$$

$$
V_0=100,\qquad Q_0=15.000
$$

Venitul scade cu 10%.

### a) Cu cât se modifică cererea?

Pornim de la:

$$
E_{cv}=\frac{\Delta Q\%}{\Delta V\%}
$$

Rezultă:

$$
\boxed{\Delta Q\%=E_{cv}\times\Delta V\%}
$$

Înlocuim:

$$
\Delta Q\%=1\times(-10\%)
$$

$$
\boxed{\Delta Q\%=-10\%}
$$

### b) Noua cantitate

$$
Q_1=15.000\times0,90
$$

$$
\boxed{Q_1=13.500}
$$

### c) Noul venit

$$
V_1=100\times0,90
$$

$$
\boxed{V_1=90}
$$

**Interpretare:** o scădere a venitului cu 10% este asociată, în acest exercițiu, cu o scădere a cererii cu 10%.

## 63. Variantă din Cererea.pdf — Ecv = 1,25

În material apare și o variantă a exercițiului pentru un coeficient de 1,25.

Păstrăm cantitatea inițială de 15.000 și scăderea venitului cu 10%.

$$
\Delta Q\%=1,25\times(-10\%)
$$

$$
\boxed{\Delta Q\%=-12,5\%}
$$

$$
Q_1=15.000\times0,875
$$

$$
\boxed{Q_1=13.125}
$$

Bunul este **superior**, deoarece $E_{cv}>1$.

# ELASTICITATEA ÎNCRUCIȘATĂ

## 64. Ce este elasticitatea încrucișată?

Aceasta arată cum se modifică cererea pentru bunul X atunci când se modifică **prețul bunului Y**.

$$
\boxed{E_{cxy}=\frac{\Delta Q_X\%}{\Delta P_Y\%}}
$$

Observă că:

- La numărător avem cantitatea bunului X.
    
- La numitor avem prețul bunului Y.
    

Nu există semnul minus suplimentar.

### Tipuri de bunuri

|Coeficient|Relația dintre bunuri|
|---|---|
|$E_{cxy}>0$|Substituibile|
|$E_{cxy}<0$|Complementare|

**Bunuri substituibile:** unul îl poate înlocui pe celălalt.

**Bunuri complementare:** sunt consumate împreună sau folosirea unuia este asociată cu folosirea celuilalt.

Cursul `01Act-ec.pdf` oferă exemple de substituire, precum pâinea de grâu și pâinea de secară.

În grilele tale de examen apar ca exemple de complementaritate automobilul și benzina, respectiv stiloul și cerneala.

## 65. Problemă cu trei bunuri — Elasticitate proprie și încrucișată

_Sursa:_ `_Cererea.pdf_`_, problema 7._

Prețul bunului A se dublează.

| Indicator          | Inițial | Final |
| ------------------ | ------- | ----- |
| Preț A             | 100     | 200   |
| Cantitate cerută A | 90      | 70    |
| Cantitate cerută B | 60      | 120   |
| Cantitate cerută C | 180     | 140   |

### Pasul 1 — Variația prețului A

$$
\Delta P_A\%=\frac{200-100}{100}\times100
$$

$$
\boxed{\Delta P_A\%=100\%}
$$

### Pasul 2 — Elasticitatea proprie pentru bunul A

$$
\Delta Q_A\%=\frac{70-90}{90}\times100
$$

$$
\Delta Q_A\%\approx-22,22\%
$$

$$
E_{cp,A}=-\frac{-22,22}{100}
$$

$$
\boxed{E_{cp,A}\approx0,22}
$$

Cererea bunului A este inelastică în funcție de propriul preț.

### Pasul 3 — Elasticitatea încrucișată a lui B față de prețul lui A

$$
\Delta Q_B\%=\frac{120-60}{60}\times100
$$

$$
\Delta Q_B\%=100\%
$$

$$
E_{cBA}=\frac{100\%}{100\%}
$$

$$
\boxed{E_{cBA}=1}
$$

Coeficientul este pozitiv.

Prin urmare, **A și B sunt substituibile**.

### Pasul 4 — Elasticitatea încrucișată a lui C față de prețul lui A

$$
\Delta Q_C\%=\frac{140-180}{180}\times100
$$

$$
\Delta Q_C\%\approx-22,22\%
$$

$$
E_{cCA}=\frac{-22,22\%}{100\%}
$$

$$
\boxed{E_{cCA}\approx-0,22}
$$

Coeficientul este negativ.

Prin urmare, **A și C sunt complementare**.

### Rezumat

|Coeficient|Rezultat|Interpretare|
|---|---|---|
|$E_{cp,A}$|0,22|Cererea A este inelastică|
|$E_{cBA}$|+1|A și B sunt substituibile|
|$E_{cCA}$|−0,22|A și C sunt complementare|

# ELASTICITATEA CALCULATĂ CU DERIVATE

## 66. De ce apare o altă formulă?

Până acum am avut două valori:

$$
P_0,\ P_1,\ Q_0,\ Q_1
$$

Puteam calcula modificările procentuale.

Dar unele probleme îți dau direct o **funcție a cererii**, de exemplu:

$$
Q=\frac{2}{P}
$$

În acest caz, pentru elasticitatea într-un punct, folosim derivata.

### Pornim de la formula obișnuită

$$
E_{cp}=-\frac{\Delta Q\%}{\Delta P\%}
$$

Știm că:

$$
\Delta Q\%=\frac{\Delta Q}{Q_0}\times100
$$

$$
\Delta P\%=\frac{\Delta P}{P_0}\times100
$$

Le înlocuim:

$$
E_{cp}=-\frac{\frac{\Delta Q}{Q_0}\times100}{\frac{\Delta P}{P_0}\times100}
$$

Procentele de la numărător și numitor se simplifică.

Rămâne:

$$
E_{cp}=-\frac{\Delta Q}{\Delta P}\times\frac{P_0}{Q_0}
$$

Când calculăm modificarea instantanee, raportul $\frac{\Delta Q}{\Delta P}$ este înlocuit de derivata funcției cererii în raport cu prețul.

De aceea obținem formula din seminar:

$$
\boxed{E_{cp}=-Q'(P)\times\frac{P}{Q}}
$$

**Aceasta nu este o regulă inventată separat:** este forma punctuală a elasticității prezentate în material.

## 67. Problemă cu funcția Q = 2/P

_Sursa: Seminarul 6, problema 6, și_ `_Cererea.pdf_`_, exercițiul rezolvat 1._

Se dă:

$$
\boxed{Q=\frac2P}
$$

### Pasul 1 — Rescriem pentru a deriva

$$
Q=2P^{-1}
$$

### Pasul 2 — Derivăm

Regula:

$$
(P^n)'=nP^{n-1}
$$

Deci:

$$
Q'=2\times(-1)P^{-2}
$$

$$
\boxed{Q'=-\frac2{P^2}}
$$

### Pasul 3 — Formula elasticității

$$
E_{cp}=-Q'\times\frac P Q
$$

Înlocuim:

$$
E_{cp}=-\left(-\frac2{P^2}\right)\times\frac P{2/P}
$$

### Pasul 4 — Rezolvăm semnele

Minus înmulțit cu minus dă plus:

$$
E_{cp}=\frac2{P^2}\times\frac P{2/P}
$$

### Pasul 5 — Împărțirea la fracție

$$
\frac P{2/P}=P\times\frac P2=\frac{P^2}{2}
$$

Deci:

$$
E_{cp}=\frac2{P^2}\times\frac{P^2}{2}
$$

### Pasul 6 — Simplificăm

$$
E_{cp}=\frac{2P^2}{2P^2}
$$

$$
\boxed{E_{cp}=1}
$$

### Interpretare

Cererea are **elasticitate unitară**.

Coeficientul este 1 indiferent de nivelul pozitiv al prețului din această funcție.

## 68. Problemă cu funcția Q = 1/P²

_Sursa: Seminarul 6, tema 2, și_ `_Cererea.pdf_`_, problema 11._

Se dă:

$$
Q=\frac1{P^2}
$$

Rescriem:

$$
Q=P^{-2}
$$

Derivăm:

$$
Q'=-2P^{-3}
$$

$$
Q'=-\frac2{P^3}
$$

Folosim formula:

$$
E_{cp}=-Q'\times\frac P Q
$$

Înlocuim:

$$
E_{cp}=-\left(-\frac2{P^3}\right)\times\frac P{1/P^2}
$$

Împărțirea la fracție:

$$
\frac P{1/P^2}=P^3
$$

Deci:

$$
E_{cp}=\frac2{P^3}\times P^3
$$

$$
\boxed{E_{cp}=2}
$$

**Tipul cererii: elastică.**

### Și pentru Q = 1/P?

În `Cererea.pdf` apare și această funcție.

$$
Q=P^{-1}
$$

$$
Q'=-P^{-2}
$$

$$
E_{cp}=-(-P^{-2})\times\frac P{P^{-1}}
$$

$$
\boxed{E_{cp}=1}
$$

Este tot cerere cu elasticitate unitară.

## 69. Elasticitatea în funcție de venit, calculată cu derivată

Formula punctuală din Seminarul 6:

$$
\boxed{E_{cv}=\frac{\partial Q}{\partial V}\times\frac VQ}
$$

Este asemănătoare formulei pentru preț, dar **fără minus**.

Aici derivăm cantitatea în raport cu venitul.

## 70. Elasticitatea încrucișată, calculată cu derivată

Formula:

$$
\boxed{E_{cxy}=\frac{\partial Q_X}{\partial P_Y}\times\frac{P_Y}{Q_X}}
$$

Derivăm cererea pentru X în raport cu prețul lui Y.

Aceasta devine foarte importantă când avem funcții cu mai multe variabile.

## 71. Problemă completă — Funcție cu preț și venit

_Sursa: Seminarul 6, problema 7. Aceeași funcție este rezolvată în_ `_Cererea.pdf_`_._

Se dă:

$$
\boxed{Q_A=15.000-500P_A+5V_D}
$$

Unde $V_D$ este venitul disponibil.

Știm că:

$$
P_A=30
$$

$$
V_D=15.000
$$

Trebuie să calculăm toți coeficienții de elasticitate posibili.

### Pasul 1 — Cantitatea cerută

$$
Q_A=15.000-500\times30+5\times15.000
$$

$$
Q_A=15.000-15.000+75.000
$$

$$
\boxed{Q_A=75.000}
$$

### Pasul 2 — Elasticitatea față de preț

Formula:

$$
E_{cp}=-\frac{\partial Q_A}{\partial P_A}\times\frac{P_A}{Q_A}
$$

Derivăm în raport cu $P_A$:

$$
\frac{\partial Q_A}{\partial P_A}=-500
$$

Termenul $15.000$ este constant.

Termenul $5V_D$ este constant față de $P_A$, deoarece acum derivăm numai în raport cu prețul.

Înlocuim:

$$
E_{cp}=-(-500)\times\frac{30}{75.000}
$$

$$
E_{cp}=\frac{15.000}{75.000}
$$

$$
\boxed{E_{cp}=0,2}
$$

Cererea este **inelastică în funcție de preț**.

### Pasul 3 — Elasticitatea față de venit

$$
E_{cv}=\frac{\partial Q_A}{\partial V_D}\times\frac{V_D}{Q_A}
$$

Derivăm în raport cu venitul.

În funcția:

$$
Q_A=15.000-500P_A+5V_D
$$

singurul termen care conține venitul este $5V_D$.

Deci:

$$
\frac{\partial Q_A}{\partial V_D}=5
$$

Înlocuim:

$$
E_{cv}=5\times\frac{15.000}{75.000}
$$

$$
\boxed{E_{cv}=1}
$$

Bunul este **normal, cu elasticitate unitară față de venit**.

### Ce coeficienți am obținut?

|Coeficient|Valoare|Interpretare|
|---|---|---|
|Ecp|0,2|Cerere inelastică|
|Ecv|1|Bun normal, elasticitate unitară față de venit|

Nu există în această funcție prețul unui alt bun, deci problema nu ne permite calcularea unei elasticități încrucișate distincte.

## 72. Cea mai complexă problemă — Funcție cu trei factori

_Sursa: Seminarul 6, tema 3, și_ `_Cererea.pdf_`_, problema 12._

Funcția:

$$
\boxed{Q_A=10.000-350P_A+200P_B+0,1V_D}
$$

Date:

$$
P_A=20,\qquad P_B=10,\qquad V_D=10.000
$$

Aici avem trei factori care influențează cantitatea:

- Prețul bunului A.
    
- Prețul bunului B.
    
- Venitul disponibil.
    

Deci putem calcula **trei elasticități**.

### Pasul 1 — Cantitatea A

$$
Q_A=10.000-350\times20+200\times10+0,1\times10.000
$$

Calculăm termenii:

$$
350\times20=7.000
$$

$$
200\times10=2.000
$$

$$
0,1\times10.000=1.000
$$

Deci:

$$
Q_A=10.000-7.000+2.000+1.000
$$

$$
\boxed{Q_A=6.000}
$$

### Pasul 2 — Elasticitatea față de prețul propriu

$$
E_{cp}=-\frac{\partial Q_A}{\partial P_A}\times\frac{P_A}{Q_A}
$$

Derivata față de $P_A$:

$$
\frac{\partial Q_A}{\partial P_A}=-350
$$

Înlocuim:

$$
E_{cp}=-(-350)\times\frac{20}{6.000}
$$

$$
E_{cp}=\frac{7.000}{6.000}
$$

$$
\boxed{E_{cp}\approx1,17}
$$

**Interpretare:** cererea bunului A este elastică în funcție de propriul preț.

### Pasul 3 — Elasticitatea încrucișată

Derivăm funcția față de $P_B$.

$$
\frac{\partial Q_A}{\partial P_B}=200
$$

Formula:

$$
E_{cAB}=\frac{\partial Q_A}{\partial P_B}\times\frac{P_B}{Q_A}
$$

$$
E_{cAB}=200\times\frac{10}{6.000}
$$

$$
\boxed{E_{cAB}\approx0,33}
$$

**Interpretare:** coeficientul este pozitiv, deci bunurile A și B sunt substituibile.

### Pasul 4 — Elasticitatea față de venit

Derivăm funcția în raport cu $V_D$:

$$
\frac{\partial Q_A}{\partial V_D}=0,1
$$

Formula:

$$
E_{cv}=0,1\times\frac{10.000}{6.000}
$$

$$
\boxed{E_{cv}\approx0,17}
$$

**Interpretare:** bunul A este normal, deoarece coeficientul este pozitiv și subunitar.

### Rezultatele inițiale

|Elasticitate|Valoare aproximativă|Interpretare|
|---|---|---|
|Preț propriu|1,17|Elastică|
|Încrucișată|+0,33|Bunuri substituibile|
|Venit|0,17|Bun normal|

## 73. Continuarea problemei — Venitul scade la 5.000 u.m.

Enunțul întreabă ce s-ar întâmpla dacă venitul disponibil ar scădea de la 10.000 la 5.000.

Prețurile rămân aceleași.

### Pasul 1 — Noua cantitate cerută

$$
Q_A=10.000-350\times20+200\times10+0,1\times5.000
$$

$$
Q_A=10.000-7.000+2.000+500
$$

$$
\boxed{Q_A=5.500}
$$

### Pasul 2 — Modificarea absolută

$$
\Delta Q=5.500-6.000
$$

$$
\boxed{\Delta Q=-500}
$$

### Pasul 3 — Modificarea procentuală

$$
\Delta Q\%=\frac{-500}{6.000}\times100
$$

$$
\boxed{\Delta Q\%\approx-8,33\%}
$$

Venitul a scăzut cu 50%, iar cererea a scăzut cu aproximativ 8,33%.

### Pasul 4 — Recalculăm elasticitățile punctuale la noul nivel

Cantitatea este acum 5.500.

Elasticitatea față de prețul propriu:

$$
E_{cp}=\frac{350\times20}{5.500}
$$

$$
\boxed{E_{cp}\approx1,27}
$$

Elasticitatea încrucișată:

$$
E_{cAB}=\frac{200\times10}{5.500}
$$

$$
\boxed{E_{cAB}\approx0,36}
$$

Elasticitatea față de venit:

$$
E_{cv}=\frac{0,1\times5.000}{5.500}
$$

$$
\boxed{E_{cv}\approx0,09}
$$

### Ce trebuie să observi?

Deși coeficienții funcției cererii au rămas aceiași, **elasticitățile punctuale s-au modificat**, fiindcă în formule apar venitul, prețurile și cantitatea cerută.

În această problemă, bunul rămâne normal, A și B rămân substituibile, iar cererea lui A rămâne elastică față de propriul preț.

## 74. Problemă suplimentară din recapitulare — Ecp = 1,25

_Sursa:_ `_recapitulare micro.pdf_`_, Cererea de mărfuri, problema 1._

Se dau:

$$
E_{cp}=1,25,\quad P_0=100,\quad Q_0=50
$$

Prețul crește cu 25%.

### a) Variația cantității

$$
\Delta Q\%=-1,25\times25\%
$$

$$
\boxed{\Delta Q\%=-31,25\%}
$$

Noua cantitate:

$$
Q_1=50\times0,6875
$$

$$
\boxed{Q_1=34,375}
$$

Acesta este rezultatul matematic al modelului. Enunțul nu precizează o regulă de rotunjire la bucăți întregi.

### b) Noul preț

$$
P_1=100\times1,25=\boxed{125}
$$

### c) Volumul valoric inițial

$$
VV_0=100\times50=\boxed{5.000}
$$

### d) Volumul valoric final

$$
VV_1=125\times34,375
$$

$$
\boxed{VV_1=4.296,875}
$$

### e) Variația absolută

$$
\Delta VV=4.296,875-5.000
$$

$$
\boxed{\Delta VV=-703,125}
$$

### f) Variația procentuală

$$
\Delta VV\%=\frac{-703,125}{5.000}\times100
$$

$$
\boxed{\Delta VV\%=-14,0625\%}
$$

### Concluzie

Cererea este elastică.

Prețul a crescut cu 25%, dar valoarea totală a tranzacțiilor a scăzut cu aproximativ 14,06%.

## 75. Atenție — Un enunț problematic din recapitulare

În ultima problemă din `recapitulare micro.pdf` apare funcția:

$$
Q=60-2P
$$

Se spune că prețul curent este 20 u.m., cu 25% mai mic decât cel inițial, însă se cere **elasticitatea cererii în funcție de venit și identificarea naturii bunului**.

Există aici o neconcordanță.

Funcția oferă relația dintre cantitate și **preț**, nu relația dintre cantitate și venit.

Prin urmare, din aceste date nu putem calcula $E_{cv}$ și nu putem clasifica bunul ca normal sau inferior.

Putem calcula elasticitatea **în funcție de preț**.

### Calculul posibil din funcția dată

$$
Q=60-2P
$$

La $P=20$:

$$
Q=60-40=20
$$

Derivata:

$$
Q'=-2
$$

Elasticitatea punctuală:

$$
E_{cp}=-(-2)\times\frac{20}{20}
$$

$$
\boxed{E_{cp}=2}
$$

Cererea este elastică în punctul corespunzător prețului de 20.

**Nu confundăm rezultatul cu elasticitatea față de venit.** Fără o relație cerere–venit, acea parte a enunțului nu poate fi rezolvată corect.

# PARTEA VII — PROBLEME ȘI DETALII SUPLIMENTARE DIN MATERIA TA

Am păstrat separat aici câteva exerciții și detalii din PDF-uri care nu trebuie pierdute doar pentru că seamănă cu problemele deja explicate.

## 76. Alt exercițiu din Cererea.pdf — Elasticitate la fiecare nivel de preț

În `Cererea.pdf`, problema 9, apare tabelul:

|Preț|Cantitate cerută|
|---|---|
|10|1|
|9|2|
|8|3|
|7|4|
|6|5|

Ni se cere elasticitatea pentru modificările succesive ale prețului.

Folosim aceeași formulă:

$$
E_{cp}=-\frac{\Delta Q\%}{\Delta P\%}
$$

### Exemplu: prețul scade de la 10 la 9

$$
\Delta P\%=\frac{9-10}{10}\times100=-10\%
$$

$$
\Delta Q\%=\frac{2-1}{1}\times100=100\%
$$

$$
E_{cp}=-\frac{100}{-10}=\boxed{10}
$$

### Rezultatele pe fiecare interval

|Modificarea prețului|Ecp|
|---|---|
|10 → 9|10|
|9 → 8|4,5|
|8 → 7|2,67|
|7 → 6|1,75|
|9 → 10|4,5|
|8 → 9|2,67|
|7 → 8|1,75|
|6 → 7|1,2|

Toate valorile din acest tabel indică o cerere elastică.

Din nou, observă că elasticitatea calculată prin variații procentuale depinde de **direcția intervalului**, pentru că se schimbă valoarea de referință.

## 77. Evoluția inversă a unei creșteri procentuale

_Sursa: Seminarul 1, tema facultativă, exercițiul 5._

Problema cere ce reducere procentuală este necesară pentru a anula o creștere anterioară.

Dacă un bun crește de la 100 la 125, creșterea este de 25%.

Ca să revină la 100, trebuie să scadă cu 25 din noua valoare de 125:

$$
\frac{25}{125}\times100=20\%
$$

Deci o creștere de 25% se anulează printr-o reducere de 20%.

### Tabelul complet

|Creștere inițială|Scădere necesară pentru revenire|
|---|---|
|+1%|−0,99%|
|+10%|−9,09%|
|+25%|−20%|
|+50%|−33,33%|
|+100%|−50%|
|+200%|−66,67%|

Formula dedusă din relația dintre cele două valori:

$$
\boxed{\text{Scădere necesară (\%)}=\frac{r}{100+r}\times100}
$$

Unde $r$ este procentul creșterii inițiale.

## 78. Cererea și volumul valoric în problema Ecv = 1

În `Cererea.pdf` există o variantă a exercițiului cu $E_{cv}=1$ care menționează **prețul de 100 u.m.** și cere și evoluția volumului valoric.

Aceasta diferă puțin de formularea Seminarului 6, unde cei 100 u.m. reprezintă venitul inițial.

Dacă folosim varianta din `Cererea.pdf` și menținem prețul de 100 u.m., avem:

$$
Q_0=15.000,\qquad Q_1=13.500
$$

$$
VV_0=100\times15.000=1.500.000
$$

$$
VV_1=100\times13.500=1.350.000
$$

$$
\Delta VV=1.350.000-1.500.000
$$

$$
\boxed{\Delta VV=-150.000}
$$

$$
\boxed{\Delta VV\%=-10\%}
$$

Pentru varianta $E_{cv}=1,25$, noua cantitate este 13.125, iar la același preț:

$$
VV_1=100\times13.125=1.312.500
$$

$$
\boxed{\Delta VV\%=-12,5\%}
$$

Această diferență între enunțurile celor două materiale este motivul pentru care trebuie să verifici întotdeauna dacă 100 reprezintă **prețul sau venitul**.

## 79. Detalii suplimentare din cursul „Activitatea economică”

Pentru a nu omite partea teoretică din Capitolul 1, mai sunt câteva clasificări și noțiuni prezente în curs.

### Clasificarea activităților umane după origine

Cursul distinge:

|Categoria|Conținut|
|---|---|
|De origine biologică|Activități economice, ludice și matrimoniale|
|De origine societală|Administrative, juridice, organizaționale, politice|
|De origine spirituală|Artistice, filosofice, științifice etc.|
|Cu caracter mixt|Tehnologice, morale etc.|

Activitățile mai pot fi teoretice sau practice, materiale sau spirituale, fizice sau intelectuale, principale sau secundare, în funcție de criteriul folosit.

### Economia ca știință

În finalul cursului `01Act-ec.pdf`, obiectul științei economice este explicat prin relația dintre **scopuri și mijloace limitate care au utilizări alternative**.

Ideea simplă este că economia studiază alegerile făcute în condiții de raritate.

Materialul amintește și originea termenilor:

**Economie:** din grecescul _oikos_ (casă, gospodărie) și _nomos_ (regulă, lege).

**Economie politică:** termenul este asociat în curs cu Antoine de Montchrétien și lucrarea din 1615.

**1776:** anul publicării lucrării lui Adam Smith, _Avuția națiunilor_, folosit convențional ca reper pentru constituirea economiei politice ca știință.

Aceste informații apar în cursul tău, deși problemele numerice se concentrează pe alte capitole.

# PARTEA VIII — FORMULARUL GENERAL PENTRU EXAMEN

Am adunat formulele într-un singur loc. Este partea pe care o poți pune separat într-o notiță Obsidian pentru recapitularea dinaintea examenului.

## A. Indici și procente

|Ce trebuie să afli|Formula|
|---|---|
|Variație absolută|$\Delta X=X_1-X_0$|
|Variație relativă|$\Delta X\%=\frac{X_1-X_0}{X_0}\times100$|
|Indice|$I_X=\frac{X_1}{X_0}$|
|Variație din indice|$\Delta X\%=(I_X-1)\times100$|
|Valoare finală|$X_1=X_0(1+r/100)$|
|Valoare inițială|$X_0=\frac{X_1}{1+r/100}$|
|Variații succesive|$I=I_1I_2\cdots I_n$|

## B. Frontiera posibilităților de producție

$$
\boxed{CO_X=\left|\frac{\Delta Y}{\Delta X}\right|}
$$

Pentru a verifica un punct, înlocuiești coordonatele în ecuația FPP.

Dacă producția propusă este sub maximul posibil, punctul este realizabil, dar ineficient.

Dacă este pe FPP, este eficient.

Dacă depășește FPP, este imposibil în condițiile date.

## C. Utilitate

$$
\boxed{UT=\sum_{i=1}^{n}U_i}
$$

$$
\boxed{Uma_i=UT_i-UT_{i-1}}
$$

Pentru o funcție continuă a utilității totale:

$$
\boxed{Uma(q)=UT'(q)}
$$

La maximul interior din problemele cu funcții de tipul parabolelor studiate:

$$
\boxed{UT'(q)=0}
$$

Apoi înlocuiești cantitatea optimă în UT.

## D. Echilibrul consumatorului

Restricția bugetară:

$$
\boxed{P_Xx+P_Yy=V}
$$

Utilitățile marginale:

$$
\boxed{Uma_X=\frac{\partial UT}{\partial x}}
$$

$$
\boxed{Uma_Y=\frac{\partial UT}{\partial y}}
$$

Condiția de optim interior:

$$
\boxed{\frac{Uma_X}{P_X}=\frac{Uma_Y}{P_Y}}
$$

Rata marginală de substituție:

$$
\boxed{RMS_{XY}=\frac{Uma_X}{Uma_Y}}
$$

La optim:

$$
\boxed{RMS_{XY}=\frac{P_X}{P_Y}}
$$

## E. Elasticitatea cererii

### Elasticitatea în funcție de preț

$$
\boxed{E_{cp}=-\frac{\Delta Q\%}{\Delta P\%}}
$$

Când trebuie să calculezi variația cantității:

$$
\boxed{\Delta Q\%=-E_{cp}\times\Delta P\%}
$$

Dintr-o funcție:

$$
\boxed{E_{cp}=-Q'(P)\times\frac P Q}
$$

### Elasticitatea în funcție de venit

$$
\boxed{E_{cv}=\frac{\Delta Q\%}{\Delta V\%}}
$$

$$
\boxed{\Delta Q\%=E_{cv}\times\Delta V\%}
$$

Dintr-o funcție:

$$
\boxed{E_{cv}=\frac{\partial Q}{\partial V}\times\frac V Q}
$$

### Elasticitatea încrucișată

$$
\boxed{E_{cxy}=\frac{\Delta Q_X\%}{\Delta P_Y\%}}
$$

Dintr-o funcție:

$$
\boxed{E_{cxy}=\frac{\partial Q_X}{\partial P_Y}\times\frac{P_Y}{Q_X}}
$$

### Volumul valoric

$$
\boxed{VV=P\times Q}
$$

$$
\boxed{\Delta VV=VV_1-VV_0}
$$

$$
\boxed{\Delta VV\%=\frac{VV_1-VV_0}{VV_0}\times100}
$$

# PARTEA IX — CUM RECUNOȘTI TIPUL UNEI PROBLEME?

Aceasta este partea practică: cum decizi ce formulă folosești fără să te încurci.

Ce apare în enunțul exercițiului?

Valori inițiale, finale, procente

Două bunuri, resurse limitate, FPP

Ui, UT, Uma sau consum în doze

UT(x,y), venit și două prețuri

Prețul unui bun și cantitatea cerută

Venitul și cantitatea cerută

Prețul altui bun și cantitatea cerută

O funcție Q(P), Q(P,V) și derivate

**Elasticitatea în funcție de preț**

Seminarul 6

$$
E_{cp}=-\frac{\Delta Q\%}{\Delta P\%}
$$

Enunțul vorbește despre modificarea prețului propriului bun și a cantității cerute.

În formula din seminar ai semnul minus în față.

# PARTEA X — CE SĂ NU CONFUNZI LA EXAMEN

|Noțiunea 1|Noțiunea 2|Diferența|
|---|---|---|
|Variație absolută|Variație procentuală|Prima este în unități, a doua în %|
|Procente|Puncte procentuale|Procentele sunt relative, punctele procentuale reprezintă diferențe între rate|
|Indice 1,2|Creștere de 120%|Indicele 1,2 înseamnă creștere de 20%|
|FPP — interior|FPP — exterior|Interior = posibil/ineficient; exterior = imposibil|
|Ui|UT|Ui privește o unitate; UT privește toate unitățile consumate|
|Uma din tabel|Uma din funcție|Diferență discretă versus derivată|
|Uma = 0|Uma negativă|La zero nu mai crește UT; la negativ UT scade|
|UT maximă|Uma maximă|Nu sunt același lucru|
|Restricție bugetară|Echilibrul consumatorului|Prima arată ce este accesibil; al doilea arată combinația optimă|
|Ecp|Ecv|Preț propriu versus venit|
|Bun inferior|Cerere inelastică|Clasificarea după venit versus sensibilitatea la preț|
|Ecp = 1|Ecv = 1|Elasticitate unitară față de factori diferiți|
|Elasticitate încrucișată pozitivă|Negativă|Substituibile versus complementare|
|Variația cantității|Variația valorii tranzacțiilor|VV depinde deopotrivă de preț și cantitate|



