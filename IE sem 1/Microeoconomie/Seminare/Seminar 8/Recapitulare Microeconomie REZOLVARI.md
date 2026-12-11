---
tags:
  - microeconomie
  - recapitulare
  - probleme-rezolvate
aliases:
  - Rezolvări recapitulare microeconomie
---

# Rezolvări COMPLETE — Exerciții recapitulative de microeconomie

## Convenții utile

- Indicele `0` înseamnă **inițial**, indicele `1` înseamnă **final**.
- `u.m.` înseamnă **unități monetare**.
- Pentru variații procentuale folosim ca bază **valoarea inițială**.
- În exercițiile cu elasticitatea în funcție de preț folosim convenția din seminar: **minus în fața formulei**.
- În problemele de utilitate cu un tabel, $UT_0=0$ și $Umg_q=UT_q-UT_{q-1}$.
- În reprezentările grafice cu Mermaid, liniile dintre punctele măsurate sunt doar **reprezentări grafice**; nu înseamnă automat că avem o funcție exactă a întregii curbe, dacă enunțul nu o dă.

---

# 1. INDICI, VARIAȚII, PROCENTE

## Exercițiul 1 — Evoluția numărului de angajați

**Enunț, pe scurt:** O companie avea 2.456 angajați. Renunță la 491. Determinați variația absolută, variația relativă și de câte ori s-a modificat numărul angajaților.

### Date

$$
N_0=2456,\qquad \text{angajați pierduți}=491
$$

**Pasul 1.** Numărul final de angajați:

$$
N_1=2456-491=\boxed{1965\text{ angajați}}
$$

**Pasul 2.** Variația absolută este valoarea finală minus cea inițială:

$$
\Delta N=N_1-N_0=1965-2456=\boxed{-491\text{ angajați}}
$$

**Pasul 3.** Variația relativă se raportează la numărul *inițial* de angajați:

$$
\Delta N\%=\frac{N_1-N_0}{N_0}\cdot100
$$

$$
\Delta N\%=\frac{-491}{2456}\cdot100
=\boxed{-19{,}9919\%\approx-19{,}99\%}
$$

**Pasul 4.** Indicele de variație:

$$
I_N=\frac{N_1}{N_0}=\frac{1965}{2456}
=\boxed{0{,}800081\approx0{,}8001}
$$

În procente, indicele este de aproximativ $80{,}01\%$.

**Răspuns final:** Numărul angajaților **a scăzut cu 491**, adică **cu aproximativ 19,99%**. Numărul final este de **aproximativ 0,8001 ori numărul inițial** (80,01% din cel inițial). Expresia „a scăzut de 0,8001 ori” ar fi neclară; formularea corectă este „a ajuns la 0,8001 din valoarea inițială”.

---

## Exercițiul 2 — Procente și puncte procentuale

**Enunț:** În 2019, rata anuală a dobânzii era 20%. Determinați rata după o creștere cu **a) 4%** și **b) 4 puncte procentuale**.

$$
r_0=20\%
$$

### a) Creștere **cu 4%**

Patru procente din rata inițială sunt:

$$
4\%\cdot20\%=0{,}04\cdot20\%=0{,}8\text{ puncte procentuale}
$$

Adăugăm creșterea:

$$
r_1=20\%\cdot(1+0{,}04)=20\%\cdot1{,}04
$$

$$
\boxed{r_1=20{,}8\%}
$$

### b) Creștere **cu 4 puncte procentuale**

Aici **adunăm direct** cele 4 puncte la rata inițială:

$$
r_1=20\%+4\text{ p.p.}=\boxed{24\%}
$$

**Răspuns:** a) **20,8%**; b) **24%**.

> [!warning] Diferență esențială
> „Crește **cu 4%**” = înmulțești cu **1,04**. „Crește **cu 4 puncte procentuale**” = adaugi **4** la valoarea exprimată procentual.

---

## Exercițiul 3 — Scădere de 25%, apoi creștere de 25%

**Enunț:** Producția scade în primul semestru cu 25% și crește în semestrul următor cu 25%. Cum a evoluat producția pe întregul an?

Nu cunoaștem producția inițială în bucăți, dar putem calcula exact variația procentuală totală.

**Pasul 1.** Indicele scăderii:

$$
I_1=1-0{,}25=0{,}75
$$

**Pasul 2.** Indicele creșterii:

$$
I_2=1+0{,}25=1{,}25
$$

**Pasul 3.** Indicele variației totale:

$$
I_{\text{total}}=I_1\cdot I_2=0{,}75\cdot1{,}25=0{,}9375
$$

**Pasul 4.** Transformăm indicele în variație procentuală:

$$
\Delta Q\%=(0{,}9375-1)\cdot100=\boxed{-6{,}25\%}
$$

**Răspuns:** producția **a scăzut în total cu 6,25%**. Producția finală reprezintă **93,75%** din producția inițială.

**Verificare simplă:** dacă inițial ar fi fost 100 de bucăți, după prima modificare ar fi rămas 75, apoi ar fi devenit $75\cdot1{,}25=93{,}75$. Exemplul cu 100 servește doar pentru a verifica procentul; enunțul nu fixează producția inițială.

---

## Exercițiul 4 — Valoarea inițială, când valoarea finală este cu 25% mai mare

**Enunț:** Venitul în 2020 este 3.000 u.m. și este cu **25% mai mare decât în 2019**. Determinați venitul din 2019.

Valoarea de referință este **venitul din 2019**, pe care îl notăm $V_{2019}$.

$$
3000=V_{2019}(1+0{,}25)
$$

$$
3000=1{,}25V_{2019}
$$

$$
V_{2019}=\frac{3000}{1{,}25}=\boxed{2400\text{ u.m.}}
$$

**Verificare:** $25\%$ din 2.400 este 600; $2400+600=3000$.

**Răspuns:** în 2019 venitul a fost **2.400 u.m.**

---

## Exercițiul 5 — Venitul anului 2019 este cu 25% mai mic decât cel din 2020

**Enunț:** În 2020 venitul este 3.000 u.m. În 2019 venitul era **cu 25% mai mic decât cel din 2020**. Calculați venitul din 2019.

Aici valoarea de referință este **2020**, fiindcă enunțul compară direct anul 2019 cu venitul din 2020.

$$
V_{2019}=V_{2020}(1-0{,}25)
$$

$$
V_{2019}=3000\cdot0{,}75=\boxed{2250\text{ u.m.}}
$$

**Verificare:** 25% din 3.000 este 750; $3000-750=2250$.

**Răspuns:** **2.250 u.m.**

> [!important] Nu confunda exercițiile 4 și 5
> În exercițiul **4**, valoarea finală este cu 25% mai mare *față de anul inițial*: **3000 / 1,25 = 2400**.
>
> În exercițiul **5**, valoarea inițială este cu 25% mai mică *față de anul final*: **3000 × 0,75 = 2250**.
>
> Pare aproape aceeași formulare, dar **baza de comparație este diferită**.

---

# 2. ACTIVITATEA DE PRODUCȚIE

## Exercițiul 1 — FPP cu 1.500 de ore de muncă

**Enunț:** Economia dispune de 1.500 de ore de muncă. Pentru o pereche de pantofi sunt necesare 3 ore, iar pentru o pâine 0,75 ore. a) Trasați FPP. b) Refaceți FPP dacă pentru pantofi sunt necesare doar 2 ore.

Notăm:

- $X$ = perechi de pantofi.
- $Y$ = pâini.
- $T=1500$ = totalul orelor de muncă.

### a) FPP inițială

**Pasul 1.** Ore consumate pentru pantofi:

$$
3X
$$

Ore consumate pentru pâine:

$$
0{,}75Y
$$

Folosind integral cele 1.500 de ore, frontiera este:

$$
\boxed{3X+0{,}75Y=1500}
$$

**Pasul 2.** Cantitatea maximă de pantofi: presupunem că nu producem pâine, deci $Y=0$.

$$
3X=1500\quad\Rightarrow\quad\boxed{X_{\max}=500}
$$

**Pasul 3.** Cantitatea maximă de pâine: presupunem că nu producem pantofi, deci $X=0$.

$$
0{,}75Y=1500\quad\Rightarrow\quad\boxed{Y_{\max}=2000}
$$

**Pasul 4.** Izolăm $Y$ pentru ecuația dreptei:

$$
0{,}75Y=1500-3X
$$

$$
\boxed{Y=2000-4X}
$$

FPP este segmentul dintre $(X,Y)=(0,2000)$ și $(500,0)$, pentru $X\geq0$ și $Y\geq0$.

| Pantofi $X$ | Pâini maxime $Y=2000-4X$ |
|---:|---:|
| 0 | 2000 |
| 100 | 1600 |
| 200 | 1200 |
| 300 | 800 |
| 400 | 400 |
| 500 | 0 |

**Grafic — FPP inițială (axa X: pantofi, axa Y: pâini):**

```mermaid
xychart-beta
    title "FPP initiala: 3 ore / pantofi"
    x-axis "Pantofi X" [0, 100, 200, 300, 400, 500]
    y-axis "Paini Y" 0 --> 2000
    line [2000, 1600, 1200, 800, 400, 0]
```

**Costul de oportunitate al unei perechi de pantofi:** coeficientul lui $X$ din ecuația $Y=2000-4X$ arată că o pereche suplimentară de pantofi costă producerea a 4 pâini:

$$
\boxed{CO_X=4\text{ pâini/pereche de pantofi}}
$$

### b) Progres tehnologic: numai 2 ore pentru pantofi

Acum restricția resurselor este:

$$
\boxed{2X+0{,}75Y=1500}
$$

**Pantofi maxim:**

$$
2X=1500\quad\Rightarrow\quad\boxed{X_{\max}=750}
$$

**Pâine maxim:**

$$
0{,}75Y=1500\quad\Rightarrow\quad\boxed{Y_{\max}=2000}
$$

**Noua ecuație a FPP:**

$$
0{,}75Y=1500-2X
$$

$$
\boxed{Y=2000-\frac{8}{3}X}
$$

| Pantofi $X$ | Pâini maxime $Y=2000-\frac{8}{3}X$ |
|---:|---:|
| 0 | 2000 |
| 150 | 1600 |
| 300 | 1200 |
| 450 | 800 |
| 600 | 400 |
| 750 | 0 |

**Grafic — FPP după îmbunătățirea productivității:**

```mermaid
xychart-beta
    title "FPP noua: 2 ore / pantofi"
    x-axis "Pantofi X" [0, 150, 300, 450, 600, 750]
    y-axis "Paini Y" 0 --> 2000
    line [2000, 1600, 1200, 800, 400, 0]
```

> [!note] Interpretare comparativă
> **Înainte:** maxim 500 de perechi de pantofi. **După:** maxim 750 de perechi. Creșterea maximului pentru pantofi este $250$ de perechi, adică $250/500\cdot100=50\%$.
>
> Maximul de pâine rămâne **2.000**, deoarece tehnologia pâinii nu s-a schimbat. Frontiera se **rotește spre exterior în direcția bunului X**, nu se deplasează proporțional pentru ambele bunuri. Noul cost de oportunitate este $CO_X=8/3\approx2{,}67$ pâini pentru o pereche de pantofi.

---

## Exercițiul 2 — FPP dată prin ecuația $y=-2x+8$

**Enunț:** a) Trasați FPP. b) Verificați dacă punctul $(3,2)$ este pe frontieră. c) Dați o combinație realizabilă, dar ineficientă, și una imposibilă.

$$
\boxed{y=-2x+8}
$$

### a) Reprezentarea grafică

**Intersecția cu axa Y:** punem $x=0$.

$$
y=-2\cdot0+8=\boxed{8}
$$

Deci obținem punctul $(0,8)$.

**Intersecția cu axa X:** punem $y=0$.

$$
0=-2x+8\Rightarrow 2x=8\Rightarrow\boxed{x=4}
$$

Al doilea punct este $(4,0)$.

| $x$ | $y=-2x+8$ |
|---:|---:|
| 0 | 8 |
| 1 | 6 |
| 2 | 4 |
| 3 | 2 |
| 4 | 0 |

```mermaid
xychart-beta
    title "FPP: y = -2x + 8"
    x-axis "Bunul X" [0, 1, 2, 3, 4]
    y-axis "Bunul Y" 0 --> 8
    line [8, 6, 4, 2, 0]
```

### b) Verificarea punctului $(3,2)$

Înlocuim $x=3$ în ecuația frontierei:

$$
y_{\max}(3)=-2\cdot3+8=2
$$

Valoarea calculată este **egală** cu $y$ din combinația dată.

$$
\boxed{(3,2)\text{ se află pe FPP}}
$$

Este o combinație **posibilă și eficientă** în model.

### c) Exemple de combinații

**Posibilă, dar ineficientă:** $(3,1)$.

La $x=3$ se pot produce maximum 2 unități Y. Pentru punctul propus:

$$
1<2
$$

Deci $(3,1)$ se află **sub** frontieră: combinația este realizabilă, dar ineficientă.

**Imposibilă:** $(3,3)$.

$$
3>2
$$

Aceasta se află **deasupra** frontierei: combinația nu poate fi produsă cu resursele actuale.

**Cost de oportunitate:** Din $y=8-2x$ rezultă că fiecare unitate suplimentară X necesită sacrificarea a două unități Y:

$$
\boxed{CO_X=2\text{ unități Y pentru 1 unitate X}}
$$

---

# 3. MARFA. UTILITATEA. COMPORTAMENTUL CONSUMATORULUI

## Exercițiul 1 — Completarea tabelului UT–Umg și reprezentarea grafică

**Enunț:** Completați tabelul utilității totale și marginale pentru cantitățile 1–8 și reprezentați grafic cele două serii.

Regulile folosite:

$$
\boxed{Umg_q=UT_q-UT_{q-1}}
$$

$$
\boxed{UT_q=UT_{q-1}+Umg_q}
$$

Considerăm $UT_0=0$.

### Tabelul din enunț (cu date lipsă)

| Q | UT | Umg |
|---:|---:|---:|
| 1 | 40 | ? |
| 2 | ? | ? |
| 3 | 90 | 20 |
| 4 | ? | 10 |
| 5 | 105 | ? |
| 6 | ? | 0 |
| 7 | 100 | ? |
| 8 | ? | -10 |

### Rezolvare, fiecare rând

**Q = 1:**

$$
Umg_1=UT_1-UT_0=40-0=\boxed{40}
$$

**Q = 2:** Pornim din rândul 3, unde $UT_3=90$ și $Umg_3=20$:

$$
Umg_3=UT_3-UT_2
$$

$$
20=90-UT_2\Rightarrow\boxed{UT_2=70}
$$

Apoi:

$$
Umg_2=UT_2-UT_1=70-40=\boxed{30}
$$

**Q = 3:** Datele din enunț sunt $UT_3=90$, $Umg_3=20$; sunt deja verificate prin $90-70=20$.

**Q = 4:**

$$
UT_4=UT_3+Umg_4=90+10=\boxed{100}
$$

**Q = 5:**

$$
Umg_5=UT_5-UT_4=105-100=\boxed{5}
$$

**Q = 6:**

$$
UT_6=UT_5+Umg_6=105+0=\boxed{105}
$$

**Q = 7:**

$$
Umg_7=UT_7-UT_6=100-105=\boxed{-5}
$$

**Q = 8:**

$$
UT_8=UT_7+Umg_8=100-10=\boxed{90}
$$

### Tabelul complet — RĂSPUNS

| Q | UT | Umg |
|---:|---:|---:|
| 1 | 40 | 40 |
| 2 | 70 | 30 |
| 3 | 90 | 20 |
| 4 | 100 | 10 |
| 5 | 105 | 5 |
| 6 | 105 | 0 |
| 7 | 100 | -5 |
| 8 | 90 | -10 |

### Graficul utilității totale

La $Q=0$, $UT=0$. Punctele de pe grafic sunt $(0,0),(1,40),(2,70),(3,90),(4,100),(5,105),(6,105),(7,100),(8,90)$.

```mermaid
xychart-beta
    title "Utilitatea totala UT"
    x-axis "Cantitate Q" [0, 1, 2, 3, 4, 5, 6, 7, 8]
    y-axis "UT" 0 --> 110
    line [0, 40, 70, 90, 100, 105, 105, 100, 90]
```

### Graficul utilității marginale

Umg se reprezintă pentru dozele $Q=1,\ldots,8$.

```mermaid
xychart-beta
    title "Utilitatea marginala Umg"
    x-axis "Cantitate Q" [1, 2, 3, 4, 5, 6, 7, 8]
    y-axis "Umg" -10 --> 40
    line [40, 30, 20, 10, 5, 0, -5, -10]
```

**Interpretare:** UT este maximă la **Q=5** și **Q=6**, când este 105. La a șasea unitate, $Umg_6=0$ (saturație). La unitățile 7 și 8, Umg devine negativă, așa că UT scade.

$$
\boxed{UT_{\max}=105\text{ utili, pentru }Q=5\text{ sau }Q=6}
$$

---

## Exercițiul 2 — Opt utilități individuale care însumează 92

**Enunț:** UT pentru opt unități este 92, iar utilitatea individuală descrește cu **un util** de la o doză la următoarea. Determinați fiecare utilitate individuală.

### Pasul 1. Notăm prima utilitate

Fie $a$ utilitatea primei doze. Atunci următoarele sunt cu câte 1 mai mici:

$$
U_1=a,\ U_2=a-1,\ U_3=a-2,\ldots,\ U_8=a-7
$$

### Pasul 2. Adunăm utilitățile

$$
UT_8=a+(a-1)+(a-2)+(a-3)+(a-4)+(a-5)+(a-6)+(a-7)
$$

Conform enunțului:

$$
8a-(1+2+3+4+5+6+7)=92
$$

Suma dintre 1 și 7 este 28:

$$
8a-28=92
$$

$$
8a=120\Rightarrow\boxed{a=15}
$$

### Pasul 3. Determinăm fiecare doză

| Doza | Ui |
|---:|---:|
| 1 | 15 |
| 2 | 14 |
| 3 | 13 |
| 4 | 12 |
| 5 | 11 |
| 6 | 10 |
| 7 | 9 |
| 8 | 8 |

**Verificare:**

$$
15+14+13+12+11+10+9+8=\boxed{92}
$$

**Răspuns:** utilitățile individuale sunt **15, 14, 13, 12, 11, 10, 9, 8 utili**.

---

## Exercițiul 3 — Funcția $U_{ix}=100-20x$: tabel, grafice și UT maximă

**Enunț:** Utilitatea individuală este $U_{ix}=100-20x$. Completați tabelul din PDF (coloanele **X=1...6**), reprezentați grafic Ui și UT și aflați maximul UT.

$$
\boxed{U_{ix}=100-20x}
$$

### Pasul 1 — Calculăm utilitatea individuală pentru fiecare doză

Pentru $x=1$:

$$
U_{i1}=100-20\cdot1=80
$$

Pentru $x=2$:

$$
U_{i2}=100-20\cdot2=60
$$

În mod asemănător:

$$
U_{i3}=40,\quad U_{i4}=20,\quad U_{i5}=0,\quad U_{i6}=-20
$$

### Pasul 2 — Calculăm UT prin însumare

$$
UT_1=80
$$

$$
UT_2=80+60=140
$$

$$
UT_3=140+40=180
$$

$$
UT_4=180+20=200
$$

$$
UT_5=200+0=200
$$

$$
UT_6=200-20=180
$$

### Tabel complet — exact coloanele din PDF

| X (doza) | Ui | UT |
|---:|---:|---:|
| 1 | 80 | 80 |
| 2 | 60 | 140 |
| 3 | 40 | 180 |
| 4 | 20 | 200 |
| 5 | 0 | 200 |
| 6 | -20 | 180 |

### Grafic Ui

```mermaid
xychart-beta
    title "Ui = 100 - 20x"
    x-axis "Doza X" [1, 2, 3, 4, 5, 6]
    y-axis "Ui" -20 --> 80
    line [80, 60, 40, 20, 0, -20]
```

### Grafic UT

Pentru grafic includem și punctul $(0,0)$, deoarece înainte de consum utilitatea totală este zero.

```mermaid
xychart-beta
    title "UT cumulat din Ui"
    x-axis "Doza X" [0, 1, 2, 3, 4, 5, 6]
    y-axis "UT" 0 --> 200
    line [0, 80, 140, 180, 200, 200, 180]
```

### Pasul 3 — Identificăm maximul

Cea mai mare valoare din coloana UT este 200. Ea apare la $x=4$ și la $x=5$.

$$
\boxed{UT_{\max}=200\text{ utili}}
$$

**Interpretare:** a cincea doză nu mai aduce utilitate suplimentară, fiindcă $Ui_5=0$. A șasea produce dezutilitate și reduce UT. Este important să nu aplici regula derivării unei funcții **Ui** ca și cum ar fi direct funcția **UT**: aici UT se formează prin **sumarea dozelor**.

---

## Exercițiul 4 — Optimizarea consumatorului cu două bunuri: a–g

**Enunț:**

$$
\boxed{UT(x,y)=2xy+10x}
$$

$$
\boxed{V=500,\quad P_X=2,\quad P_Y=1}
$$

Se cere: a) dreapta bugetului; b) utilitățile marginale; c) combinația optimă; d) RMS la optim; e) RMS în afara optimului; f) cât X se sacrifică pentru o unitate Y în plus; g) reprezentarea grafică.

### a) Ecuația dreptei bugetului

Formula generală:

$$
P_Xx+P_Yy=V
$$

Înlocuim:

$$
2x+1y=500
$$

$$
\boxed{2x+y=500}
$$

Izolăm $y$:

$$
\boxed{y=500-2x}
$$

**Intersecții cu axele:**

- Pentru $x=0$, rezultă $y=500$, deci punctul $(0,500)$.
- Pentru $y=0$, rezultă $2x=500$, deci $x=250$, punctul $(250,0)$.

Combinațiile **accesibile** satisfac $2x+y\leq500$, iar cele de pe dreapta bugetului satisfac egalitatea.

### b) Utilitățile marginale ale celor două bunuri

Folosim derivate parțiale: când derivăm în raport cu $x$, îl considerăm pe $y$ constant; când derivăm în raport cu $y$, îl considerăm pe $x$ constant.

$$
UT(x,y)=2xy+10x
$$

Față de $x$:

$$
Uma_X=\frac{\partial UT}{\partial x}=\frac{\partial(2xy+10x)}{\partial x}=\boxed{2y+10}
$$

Față de $y$:

$$
Uma_Y=\frac{\partial UT}{\partial y}=\frac{\partial(2xy+10x)}{\partial y}=\boxed{2x}
$$

**De ce $10x$ se transformă în zero când derivăm după $y$?** Pentru că termenul $10x$ nu conține $y$: este constant față de $y$.

### c) Combinația optimă

**Metoda 1 — egalitatea utilităților marginale pe unitate monetară**

La optimul interior:

$$
\frac{Uma_X}{P_X}=\frac{Uma_Y}{P_Y}
$$

Înlocuim:

$$
\frac{2y+10}{2}=\frac{2x}{1}
$$

Simplificăm:

$$
y+5=2x\Rightarrow\boxed{y=2x-5}
$$

Din buget avem și:

$$
y=500-2x
$$

Egalăm cele două expresii:

$$
500-2x=2x-5
$$

$$
505=4x\Rightarrow\boxed{x^*=126{,}25}
$$

Calculăm $y$:

$$
y^*=500-2\cdot126{,}25=\boxed{247{,}5}
$$

**Metoda 2 — introducerea bugetului direct în UT** (verifică și dacă este maxim)

$$
y=500-2x
$$

$$
UT(x)=2x(500-2x)+10x
$$

$$
UT(x)=1000x-4x^2+10x=\boxed{1010x-4x^2}
$$

Derivăm:

$$
UT'(x)=1010-8x
$$

La punctul staționar:

$$
1010-8x=0\Rightarrow\boxed{x=126{,}25}
$$

Derivata a doua este $UT''(x)=-8<0$, deci este într-adevăr un **maxim**, nu un minim. $x$ este și în domeniul admis $0\leq x\leq250$.

**Combinația optimă:**

$$
\boxed{(x^*,y^*)=(126{,}25;\ 247{,}5)}
$$

**Verificare buget:**

$$
2\cdot126{,}25+247{,}5=252{,}5+247{,}5=500
$$

**Utilitatea totală maximă:**

$$
UT_{\max}=2\cdot126{,}25\cdot247{,}5+10\cdot126{,}25
$$

$$
UT_{\max}=62493{,}75+1262{,}5=\boxed{63756{,}25}
$$

### d) Rata marginală de substituție la optim

În orientarea „câte unități de **Y** pentru încă o unitate **X**”, rata marginală de substituție este:

$$
RMS_{XY}=\frac{Uma_X}{Uma_Y}=\frac{2y+10}{2x}
$$

La optim:

$$
Uma_X=2\cdot247{,}5+10=505
$$

$$
Uma_Y=2\cdot126{,}25=252{,}5
$$

$$
RMS_{XY}=\frac{505}{252{,}5}=\boxed{2}
$$

Verificăm raportul prețurilor:

$$
\frac{P_X}{P_Y}=\frac21=2
$$

**Interpretare:** la optim, rata marginală este de **2 unități Y pentru 1 unitate X**.

### e) RMS dacă NU suntem la optim

Formula generală este aceeași:

$$
\boxed{RMS_{XY}(x,y)=\frac{2y+10}{2x}}
$$

**Dar enunțul NU indică un alt punct $(x,y)$**. Așadar, pentru un punct din afara optimului **nu se poate determina o singură valoare numerică**, fără să alegem suplimentar acel punct.

Dacă rămânem **pe dreapta bugetului**, putem exprima RMS numai în funcție de $x$, folosind $y=500-2x$:

$$
RMS_{XY}(x)=\frac{2(500-2x)+10}{2x}
$$

$$
\boxed{RMS_{XY}(x)=\frac{1010-4x}{2x}=\frac{505}{x}-2},\qquad 0<x\leq250
$$

La $x=126{,}25$ este 2; în alte puncte poate avea alte valori. **Fără coordonate în enunț, acesta este răspunsul complet posibil la punctul e).**

### f) Cât X sacrificăm pentru încă o unitate Y?

Pe aceeași dreaptă bugetară, banii sunt fixați:

$$
2x+y=500
$$

Dacă mărim Y cu $\Delta y=+1$, ca să păstrăm bugetul trebuie:

$$
2\Delta x+\Delta y=0
$$

$$
2\Delta x+1=0\Rightarrow\Delta x=-\frac12
$$

$$
\boxed{\text{Renunțăm la }0{,}5\text{ unități X pentru 1 unitate Y în plus.}}
$$

Verificarea rapidă este prin raportul prețurilor:

$$
\frac{P_Y}{P_X}=\frac12=0{,}5
$$

**Atenție:** la d) raportul este „Y sacrificate pentru 1 X”, iar la f) este **invers**: „X sacrificate pentru 1 Y”.

### g) Reprezentarea grafică

**Dreapta bugetului:** $y=500-2x$, cu punctele $(0,500)$ și $(250,0)$.

**Punctul optim:** $T=(126{,}25;247{,}5)$.

**Curba de indiferență care trece prin optim:** obținem ecuația din $UT(x,y)=UT_{\max}$:

$$
2xy+10x=63756{,}25
$$

$$
2x(y+5)=63756{,}25
$$

$$
\boxed{y=\frac{31878{,}125}{x}-5},\quad x>0
$$

Pentru trasare manuală:

| $x$ | $y$ pe buget | $y$ pe curba de indiferență $UT=63756,25$ |
|---:|---:|---:|
| 100 | 300 | 313,7813 |
| 125 | 250 | 250,0250 |
| **126,25** | **247,5** | **247,5** |
| 150 | 200 | 207,5208 |
| 175 | 150 | 177,1607 |
| 200 | 100 | 154,3906 |
| 225 | 50 | 136,6806 |
| 250 | 0 | 122,5125 |

Graficul Mermaid de mai jos arată dreapta bugetului și curba de indiferență pe intervalul $x=100,125,\ldots,250$, în pași egali de 25. Punctul exact $x=126{,}25$ se află între 125 și 150, foarte aproape de 125.

```mermaid
xychart-beta
    title "Buget si curba de indiferenta la optim"
    x-axis "Cantitate X" [100, 125, 150, 175, 200, 225, 250]
    y-axis "Cantitate Y" 0 --> 325
    line [300, 250, 200, 150, 100, 50, 0]
    line [313.7813, 250.025, 207.5208, 177.1607, 154.3906, 136.6806, 122.5125]
```

> [!important] Ce trebuie să se vadă pe desen
> Axa orizontală: **X**. Axa verticală: **Y**. Dreapta bugetului este descrescătoare. Curba de indiferență este descrescătoare și convexă. Ele sunt **tangente** în $T=(126{,}25;247{,}5)$. În acel punct $RMS=P_X/P_Y=2$.

---

# 4. CEREREA DE MĂRFURI

## Exercițiul 1 — Elasticitatea-preț, cantitatea finală și volumul valoric

**Enunț:** $E_{cp}=1{,}25$, $P_0=100$ u.m., $Q_0=50$ bucăți. Prețul crește cu 25%. Determinați a) noua cantitate cerută; b) cum evoluează volumul valoric în mărime absolută și relativă; c) reprezentați grafic problema.

### Date

$$
E_{cp}=1{,}25,\quad P_0=100,\quad Q_0=50,\quad \Delta P\%=+25\%
$$

### a) Noua cantitate cerută

**Pasul 1 — Formula elasticității față de preț:**

$$
E_{cp}=-\frac{\Delta Q\%}{\Delta P\%}
$$

De aici izolăm variația cantității:

$$
\boxed{\Delta Q\%=-E_{cp}\cdot\Delta P\%}
$$

Înlocuim:

$$
\Delta Q\%=-1{,}25\cdot25\%=\boxed{-31{,}25\%}
$$

Cererea scade cu 31,25%.

**Pasul 2 — Cantitatea finală:**

$$
Q_1=Q_0\left(1+\frac{\Delta Q\%}{100}\right)
$$

$$
Q_1=50(1-0{,}3125)=50\cdot0{,}6875
$$

$$
\boxed{Q_1=34{,}375\text{ bucăți}}
$$

**Observație despre bucățile fracționare:** enunțul nu dă o regulă de rotunjire. În calculele modelului păstrăm **34,375**, pentru a nu modifica rezultatele volumului valoric printr-o rotunjire presupusă.

### b) Evoluția volumului valoric

**Pasul 1 — Noul preț:**

$$
P_1=P_0(1+0{,}25)=100\cdot1{,}25=\boxed{125\text{ u.m.}}
$$

**Pasul 2 — Formula volumului valoric:**

$$
\boxed{VV=P\cdot Q}
$$

**Inițial:**

$$
VV_0=P_0Q_0=100\cdot50=\boxed{5000\text{ u.m.}}
$$

**Final:**

$$
VV_1=P_1Q_1=125\cdot34{,}375=\boxed{4296{,}875\text{ u.m.}}
$$

**Pasul 3 — Variația absolută:**

$$
\Delta VV=VV_1-VV_0
$$

$$
\Delta VV=4296{,}875-5000=\boxed{-703{,}125\text{ u.m.}}
$$

**Pasul 4 — Variația relativă:**

$$
\Delta VV\%=\frac{VV_1-VV_0}{VV_0}\cdot100
$$

$$
\Delta VV\%=\frac{-703{,}125}{5000}\cdot100
$$

$$
\boxed{\Delta VV\%=-14{,}0625\%}
$$

### Interpretarea economică

Prețul a crescut **cu 25%**, iar cantitatea cerută a scăzut **cu 31,25%**. Cum $E_{cp}=1{,}25>1$, cererea este **elastică**. Volumul valoric al tranzacțiilor **scade** cu 703,125 u.m., adică cu **14,0625%**.

### c) Reprezentare grafică

În reprezentarea obișnuită a cererii: axa orizontală = cantitate **Q**, axa verticală = preț **P**.

Cele **două puncte cunoscute** sunt:

| Moment | Q (axa orizontală) | P (axa verticală) |
|---|---:|---:|
| Inițial | 50 | 100 |
| Final | 34,375 | 125 |

```mermaid
xychart-beta
    title "Cerere: cele doua puncte cunoscute"
    x-axis "Cantitate Q" [34.375, 50]
    y-axis "Pret P" 0 --> 130
    line [125, 100]
```

> [!warning] Limită a graficului
> Enunțul dă un coeficient de elasticitate și două observații, **nu funcția completă a cererii**. Prin urmare, avem dreptul să marcăm cele două puncte și să le legăm **schematic**, dar nu putem afirma că întreaga curbă a cererii este în mod necesar o dreaptă. O funcție exactă ar necesita date suplimentare.

---

## Exercițiul 2 — Funcția $Q=60-2P$ și neconcordanța din enunț

**Enunț exact ca sens:** Funcția cererii este $Q=60-2P$. Prețul curent este 20 u.m., cu 25% mai mic decât prețul inițial. Se cere „coeficientul de elasticitate al cererii **în funcție de venit**”, identificarea „naturii bunului” și reprezentarea grafică.

> [!danger] Problema din sursă are o neconcordanță
> Enunțul oferă **doar prețuri** și o funcție de forma $Q(P)$. **Nu oferă nici venitul, nici o funcție $Q(V)$**, astfel încât **elasticitatea față de venit $E_{cv}$ și clasificarea bunului ca normal/inferior/superior nu pot fi determinate**. Aceasta este o problemă de date insuficiente din PDF, nu un calcul de omis. În schimb putem calcula exact **elasticitatea față de preț**, la cele două puncte și pe interval, precum și graficul funcției date.

### Pasul 1 — Prețul inițial

Dacă prețul curent este 20 u.m. și este cu 25% sub cel inițial, atunci:

$$
P_1=P_0(1-0{,}25)=0{,}75P_0
$$

$$
20=0{,}75P_0\quad\Rightarrow\quad P_0=\frac{20}{0{,}75}
$$

$$
\boxed{P_0=\frac{80}{3}\approx26{,}6667\text{ u.m.}}
$$

### Pasul 2 — Cantitatea inițială și cea finală

Funcția din PDF:

$$
\boxed{Q=60-2P}
$$

Inițial:

$$
Q_0=60-2\cdot\frac{80}{3}=60-\frac{160}{3}
$$

$$
\boxed{Q_0=\frac{20}{3}\approx6{,}6667}
$$

Final:

$$
Q_1=60-2\cdot20=60-40=\boxed{20}
$$

### Pasul 3 — Variația procentuală a cantității și a prețului

$$
\Delta P\%=\frac{20-80/3}{80/3}\cdot100=\boxed{-25\%}
$$

$$
\Delta Q\%=\frac{20-20/3}{20/3}\cdot100
$$

$$
\Delta Q\%=\frac{40/3}{20/3}\cdot100=\boxed{200\%}
$$

### Pasul 4 — Elasticitatea-preț calculată pe interval

Formula cu variațiile procentuale din seminar:

$$
E_{cp}^{\text{interval}}=-\frac{\Delta Q\%}{\Delta P\%}
$$

$$
E_{cp}^{\text{interval}}=-\frac{200\%}{-25\%}=\boxed{8}
$$

Aceasta este elasticitatea calculată cu bazele inițiale $P_0$ și $Q_0$ pe **întreg intervalul**.

### Pasul 5 — Elasticitatea-preț punctuală, folosind derivata

Fiindcă avem o funcție a cererii, putem folosi:

$$
\boxed{E_{cp}(P)=-\frac{dQ}{dP}\cdot\frac{P}{Q}}
$$

Derivata funcției $Q=60-2P$ este:

$$
\frac{dQ}{dP}=\boxed{-2}
$$

**La prețul curent $P_1=20$:**

$$
Q_1=20
$$

$$
E_{cp}(P_1)=-(-2)\cdot\frac{20}{20}=\boxed{2}
$$

**La prețul inițial $P_0=80/3$:**

$$
Q_0=20/3
$$

$$
E_{cp}(P_0)=-(-2)\cdot\frac{80/3}{20/3}=\boxed{8}
$$

### De ce avem 8 și 2?

Nu sunt două răspunsuri contradictorii:

- **$E_{cp}=8$** reprezintă elasticitatea calculată pe interval cu **baza inițială** și este egală aici cu elasticitatea punctuală în punctul inițial, deoarece funcția este liniară.
- **$E_{cp}=2$** reprezintă elasticitatea **punctuală la prețul curent**, $P=20$.

Ambele arată cerere **elastică** față de preț, dar la puncte/referințe diferite.

### Pasul 6 — Graficul cererii

Pornim de la:

$$
Q=60-2P
$$

Pentru a desena prețul pe axa verticală și cantitatea pe cea orizontală, izolăm $P$:

$$
2P=60-Q
$$

$$
\boxed{P=30-\frac{Q}{2}}
$$

**Intersecția cu axa P:** dacă $Q=0$, atunci $P=30$.

**Intersecția cu axa Q:** dacă $P=0$, atunci $Q=60$.

Tabel de puncte, incluzând cele două momente din enunț:

| Cantitate Q (orizontal) | Preț P (vertical) | Observație |
|---:|---:|---|
| 0 | 30 | Intersecție cu axa prețului |
| 6,6667 | 26,6667 | Moment inițial |
| 20 | 20 | Moment curent |
| 40 | 10 | Punct al dreptei |
| 60 | 0 | Intersecție cu axa cantității |

Pentru grafic Mermaid folosim valori egale ale axei Q (0, 10, 20, 30, 40, 50, 60), pentru o reprezentare corect proporționată:

```mermaid
xychart-beta
    title "Functia cererii: P = 30 - Q/2"
    x-axis "Cantitate Q" [0, 10, 20, 30, 40, 50, 60]
    y-axis "Pret P" 0 --> 30
    line [30, 25, 20, 15, 10, 5, 0]
```

Marchează separat punctele $(Q_0,P_0)=(6{,}6667;26{,}6667)$ și $(Q_1,P_1)=(20;20)$.

### Răspunsul corect la cerința tipărită în PDF

- **Elasticitate în funcție de venit $E_{cv}$:** **nu poate fi calculată**, pentru că lipsește venitul sau dependența cererii de venit.
- **Natura bunului în raport cu venitul (inferior/normal/superior):** **nu poate fi determinată**.
- **Dacă cerința intenționată era elasticitatea în funcție de preț:** $E_{cp}=8$ pe intervalul calculat cu bazele inițiale, respectiv $E_{cp}=2$ punctual la $P=20$; cererea este **elastică**.
- **Graficul:** dreapta $P=30-Q/2$, cu intersecțiile $(Q,P)=(0,30)$ și $(60,0)$.

---

# FIȘA FINALĂ — REZULTATE PE SCURT

| Secțiune | Exercițiu | Răspuns esențial |
|---|---|---|
| 1. Procente | 1 | $N_1=1965$; $\Delta N=-491$; $\Delta N\%\approx-19{,}99\%$; $I\approx0{,}8001$ |
| 1. Procente | 2 | a) **20,8%**; b) **24%** |
| 1. Procente | 3 | Scădere anuală **6,25%** |
| 1. Procente | 4 | Venit 2019: **2400 u.m.** |
| 1. Procente | 5 | Venit 2019: **2250 u.m.** |
| 2. Producție | 1 | FPP inițială $Y=2000-4X$; FPP nouă $Y=2000-\frac83 X$ |
| 2. Producție | 2 | $(3,2)$ pe FPP; $(3,1)$ posibil ineficient; $(3,3)$ imposibil |
| 3. Utilitate | 1 | $UT_{\max}=105$, la dozele **5 și 6**; tabel complet în rezolvare |
| 3. Utilitate | 2 | Ui: **15, 14, 13, 12, 11, 10, 9, 8** |
| 3. Utilitate | 3 | Ui: **80, 60, 40, 20, 0, −20**; $UT_{\max}=200$, dozele **4 și 5** |
| 3. Utilitate | 4 | $x^*=126{,}25$; $y^*=247{,}5$; $UT_{\max}=63756{,}25$; $RMS_{XY}=2$ |
| 4. Cerere | 1 | $Q_1=34{,}375$; $P_1=125$; $VV_1=4296{,}875$; $\Delta VV\%=-14{,}0625\%$ |
| 4. Cerere | 2 | $E_{cv}$ **nedeterminabil** din date; $E_{cp}^{\text{interval}}=8$, $E_{cp}(P=20)=2$; cerere elastică |

## Formule de memorat

**Procente:**

$$
\Delta X=X_1-X_0,\qquad \Delta X\%=\frac{X_1-X_0}{X_0}\cdot100
$$

**Indice:**

$$
I_X=\frac{X_1}{X_0},\qquad I_{\text{total}}=I_1I_2\cdots I_n
$$

**Frontieră și cost de oportunitate:**

$$
T=aX+bY,\qquad CO_X=\left|\frac{\Delta Y}{\Delta X}\right|
$$

**Utilitate marginală și totală:**

$$
UT_q=\sum_{i=1}^{q}Ui_i,\qquad Umg_q=UT_q-UT_{q-1}
$$

**Consumatorul cu două bunuri:**

$$
P_Xx+P_Yy=V,\qquad\frac{Uma_X}{P_X}=\frac{Uma_Y}{P_Y}
$$

$$
RMS_{XY}=\frac{Uma_X}{Uma_Y},\qquad\text{la optim: }RMS_{XY}=\frac{P_X}{P_Y}
$$

**Elasticitate față de preț:**

$$
E_{cp}=-\frac{\Delta Q\%}{\Delta P\%}
$$

$$
E_{cp}(P)=-\frac{dQ}{dP}\cdot\frac{P}{Q}
$$

**Volumul valoric al tranzacțiilor:**

$$
VV=P\cdot Q,\qquad\Delta VV\%=\frac{VV_1-VV_0}{VV_0}\cdot100
$$

---

> [!success] Verificare finală
> Sunt tratate toate cele **13 exerciții** din cele 3 pagini ale documentului **`recapitulare micro.pdf`**, inclusiv subpunctele a–g ale optimizării consumatorului, graficele cerute și situațiile cu date insuficiente. Pentru problema 4.2, cerința față de **venit** rămâne **imposibil de determinat** în forma din PDF; nu am înlocuit-o pe ascuns cu altă cerință.
