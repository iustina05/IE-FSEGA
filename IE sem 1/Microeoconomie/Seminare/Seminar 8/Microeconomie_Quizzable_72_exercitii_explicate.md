# Microeconomie — 72 de exerciții interactive cu rezolvări

> [!NOTE] Cum folosești fișierul
> Fiecare exercițiu este un mini-quiz independent. Scrie rezultatul numeric, apoi apasă **Submit** pentru a verifica răspunsul și a afișa explicația. În Settings → Quizzable, activează **Show explanations after submission**. Dacă explicația nu apare în plugin, deschide caseta pliabilă „Rezolvare pas cu pas” de sub exercițiu.
> Pentru răspunsuri procentuale introdu doar numărul, cu semnul cerut.

## 01 — Procente și indici

```playable-quiz
quiz:
  id: micro-explicatii-c-001
  title: Exercițiul 01
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-001
      type: numeric
      prompt: O valoare crește de la 240 la 300. Cât este variația procentuală (cu semn)?
      correctAnswer: 25
      tolerance: 0.01
      explanation: 'Scădem valoarea inițială din cea finală: 300 − 240 = 60. Raportăm la valoarea inițială: 60 / 240 = 0,25. Înmulțim cu 100: +25%.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 01
> Scădem valoarea inițială din cea finală: 300 − 240 = 60. Raportăm la valoarea inițială: 60 / 240 = 0,25. Înmulțim cu 100: +25%.


```playable-quiz
quiz:
  id: micro-explicatii-c-002
  title: Exercițiul 02
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-002
      type: numeric
      prompt: După o scădere de 20%, o valoare devine 640. Care a fost valoarea inițială?
      correctAnswer: 800
      tolerance: 0
      explanation: 'După scăderea cu 20%, rămân 80% din valoarea inițială. Deci 640 = X₀ × 0,80. Împărțim la 0,80: X₀ = 800.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 02
> După scăderea cu 20%, rămân 80% din valoarea inițială. Deci 640 = X₀ × 0,80. Împărțim la 0,80: X₀ = 800.


```playable-quiz
quiz:
  id: micro-explicatii-c-003
  title: Exercițiul 03
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-003
      type: numeric
      prompt: Prețul crește succesiv cu 20% și cu 30%. Care este creșterea totală, în procente?
      correctAnswer: 56
      tolerance: 0.01
      explanation: 'Nu adunăm procentele succesive. Înmulțim indicii: 1,20 × 1,30 = 1,56. Scădem 1 și înmulțim cu 100: (1,56 − 1) × 100 = 56%.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 03
> Nu adunăm procentele succesive. Înmulțim indicii: 1,20 × 1,30 = 1,56. Scădem 1 și înmulțim cu 100: (1,56 − 1) × 100 = 56%.


```playable-quiz
quiz:
  id: micro-explicatii-c-004
  title: Exercițiul 04
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-004
      type: numeric
      prompt: Un indicator scade cu 50%, apoi crește cu 50%. Ce procent din valoarea inițială rămâne?
      correctAnswer: 75
      tolerance: 0.01
      explanation: 'După scădere rămâne jumătate: 0,50. Creșterea ulterioară are indicele 1,50. Înmulțim: 0,50 × 1,50 = 0,75. Rămân 75% din valoarea inițială, adică o scădere totală de 25%.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 04
> După scădere rămâne jumătate: 0,50. Creșterea ulterioară are indicele 1,50. Înmulțim: 0,50 × 1,50 = 0,75. Rămân 75% din valoarea inițială, adică o scădere totală de 25%.


```playable-quiz
quiz:
  id: micro-explicatii-c-005
  title: Exercițiul 05
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-005
      type: numeric
      prompt: O rată crește de la 20% la 23%. Cu câte puncte procentuale a crescut?
      correctAnswer: 3
      tolerance: 0
      explanation: 'La puncte procentuale scădem direct ratele: 23 − 20 = 3 p.p. Nu împărțim la rata inițială, deoarece nu se cere variația relativă.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 05
> La puncte procentuale scădem direct ratele: 23 − 20 = 3 p.p. Nu împărțim la rata inițială, deoarece nu se cere variația relativă.


```playable-quiz
quiz:
  id: micro-explicatii-c-006
  title: Exercițiul 06
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-006
      type: numeric
      prompt: Grupa A are media 8 (20 de studenți), grupa B media 6 (30 de studenți). Care este media ponderată?
      correctAnswer: 6.8
      tolerance: 0.01
      explanation: 'Înmulțim fiecare medie cu efectivul grupei: 8 × 20 = 160; 6 × 30 = 180. Adunăm 340 și împărțim la numărul total de studenți, 50: 340 / 50 = 6,8.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 06
> Înmulțim fiecare medie cu efectivul grupei: 8 × 20 = 160; 6 × 30 = 180. Adunăm 340 și împărțim la numărul total de studenți, 50: 340 / 50 = 6,8.


## 02 — FPP și cost de oportunitate

```playable-quiz
quiz:
  id: micro-explicatii-c-007
  title: Exercițiul 07
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-007
      type: numeric
      prompt: O economie renunță la 12 unități Y ca să obțină 4 unități X. Cât este costul de oportunitate per unitate X?
      correctAnswer: 3
      tolerance: 0
      explanation: Costul de oportunitate al unei unități X este cantitatea Y sacrificată împărțită la cantitatea X câștigată. CO = 12 / 4 = 3 unități Y.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 07
> Costul de oportunitate al unei unități X este cantitatea Y sacrificată împărțită la cantitatea X câștigată. CO = 12 / 4 = 3 unități Y.


```playable-quiz
quiz:
  id: micro-explicatii-c-008
  title: Exercițiul 08
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-008
      type: numeric
      prompt: FPP este Y=24−3X. Cât este Y când X=5?
      correctAnswer: 9
      tolerance: 0
      explanation: 'Înlocuim X cu 5 în FPP: Y = 24 − 3 × 5 = 24 − 15 = 9.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 08
> Înlocuim X cu 5 în FPP: Y = 24 − 3 × 5 = 24 − 15 = 9.


```playable-quiz
quiz:
  id: micro-explicatii-c-009
  title: Exercițiul 09
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-009
      type: numeric
      prompt: FPP este Y=24−3X. Cât este producția maximă X dacă Y=0?
      correctAnswer: 8
      tolerance: 0
      explanation: 'Pentru producția maximă X punem Y = 0. Atunci 0 = 24 − 3X, deci 3X = 24. Împărțim la 3: X = 8.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 09
> Pentru producția maximă X punem Y = 0. Atunci 0 = 24 − 3X, deci 3X = 24. Împărțim la 3: X = 8.


## 04 — Utilitate marginală și totală

```playable-quiz
quiz:
  id: micro-explicatii-c-010
  title: Exercițiul 10
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-010
      type: numeric
      prompt: Utilitățile individuale ale primelor 4 unități sunt 40, 20, 0, −5. Cât este UT după 4 unități?
      correctAnswer: 55
      tolerance: 0
      explanation: 'UT este suma utilităților individuale: 40 + 20 + 0 − 5 = 55 utili. Utilitatea negativă a ultimei doze reduce totalul.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 10
> UT este suma utilităților individuale: 40 + 20 + 0 − 5 = 55 utili. Utilitatea negativă a ultimei doze reduce totalul.


```playable-quiz
quiz:
  id: micro-explicatii-c-011
  title: Exercițiul 11
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-011
      type: numeric
      prompt: UT la q=2 este 90 și UT la q=3 este 110. Cât este Uma a treia unitate?
      correctAnswer: 20
      tolerance: 0
      explanation: Utilitatea marginală este sporul de UT adus de următoarea unitate. Uma₃ = UT₃ − UT₂ = 110 − 90 = 20 utili.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 11
> Utilitatea marginală este sporul de UT adus de următoarea unitate. Uma₃ = UT₃ − UT₂ = 110 − 90 = 20 utili.


```playable-quiz
quiz:
  id: micro-explicatii-c-012
  title: Exercițiul 12
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-012
      type: numeric
      prompt: UT(q)=80q−10q². Cât este Uma instantanee pentru q=2, calculată prin derivată?
      correctAnswer: 40
      tolerance: 0
      explanation: 'Derivăm funcția UT: derivata lui 80q este 80, iar a lui −10q² este −20q. Uma = 80 − 20q. Înlocuim q = 2: 80 − 40 = 40.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 12
> Derivăm funcția UT: derivata lui 80q este 80, iar a lui −10q² este −20q. Uma = 80 − 20q. Înlocuim q = 2: 80 − 40 = 40.


```playable-quiz
quiz:
  id: micro-explicatii-c-013
  title: Exercițiul 13
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-013
      type: numeric
      prompt: UT(q)=80q−10q². Care este cantitatea q la care UT este maximă?
      correctAnswer: 4
      tolerance: 0
      explanation: 'Derivăm UT și obținem Uma = 80 − 20q. La maxim egalăm derivata cu zero: 80 − 20q = 0. Rezultă 20q = 80, deci q = 4. Derivata a doua este negativă, −20.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 13
> Derivăm UT și obținem Uma = 80 − 20q. La maxim egalăm derivata cu zero: 80 − 20q = 0. Rezultă 20q = 80, deci q = 4. Derivata a doua este negativă, −20.


```playable-quiz
quiz:
  id: micro-explicatii-c-014
  title: Exercițiul 14
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-014
      type: numeric
      prompt: UT(q)=80q−10q². Care este valoarea UT maximă?
      correctAnswer: 160
      tolerance: 0
      explanation: 'Cantitatea optimă se găsește din 80 − 20q = 0, deci q = 4. O introducem în UT, nu în derivată: UT(4) = 80 × 4 − 10 × 16 = 320 − 160 = 160.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 14
> Cantitatea optimă se găsește din 80 − 20q = 0, deci q = 4. O introducem în UT, nu în derivată: UT(4) = 80 × 4 − 10 × 16 = 320 − 160 = 160.


```playable-quiz
quiz:
  id: micro-explicatii-c-015
  title: Exercițiul 15
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-015
      type: numeric
      prompt: Ui(q)=60−10q pentru dozele numerotate de la 1. Cât este UT după 5 unități?
      correctAnswer: 150
      tolerance: 0
      explanation: 'Calculăm Ui pentru dozele 1–5: 50, 40, 30, 20, 10. Apoi le adunăm: UT₅ = 50 + 40 + 30 + 20 + 10 = 150.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 15
> Calculăm Ui pentru dozele 1–5: 50, 40, 30, 20, 10. Apoi le adunăm: UT₅ = 50 + 40 + 30 + 20 + 10 = 150.


```playable-quiz
quiz:
  id: micro-explicatii-c-016
  title: Exercițiul 16
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-016
      type: numeric
      prompt: Uma pe 6 doze este 320,160,80,40,20,10. Cât este UT după 6 doze?
      correctAnswer: 630
      tolerance: 0
      explanation: 'Pornind de la UT₀ = 0, adunăm utilitățile marginale ale celor 6 doze: 320 + 160 + 80 + 40 + 20 + 10 = 630 utili.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 16
> Pornind de la UT₀ = 0, adunăm utilitățile marginale ale celor 6 doze: 320 + 160 + 80 + 40 + 20 + 10 = 630 utili.


## 05 — Buget și echilibru

```playable-quiz
quiz:
  id: micro-explicatii-c-017
  title: Exercițiul 17
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-017
      type: numeric
      prompt: Venitul este 500 u.m., PX=2, PY=1. Cât este cantitatea maximă X dacă se cumpără doar X?
      correctAnswer: 250
      tolerance: 0
      explanation: Dreapta bugetului este 2X + Y = 500. Pentru cantitatea maximă X, Y = 0. Deci 2X = 500 și X = 250.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 17
> Dreapta bugetului este 2X + Y = 500. Pentru cantitatea maximă X, Y = 0. Deci 2X = 500 și X = 250.


```playable-quiz
quiz:
  id: micro-explicatii-c-018
  title: Exercițiul 18
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-018
      type: numeric
      prompt: Venitul este 500 u.m., PX=2, PY=1. Dacă X=100 și se cheltuie tot bugetul, cât este Y?
      correctAnswer: 300
      tolerance: 0
      explanation: Bugetul este 2X + Y = 500. Pentru X = 100, cheltuim 200 u.m. și rămân 300 u.m. pentru Y. Prețul lui Y este 1, deci Y = 300.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 18
> Bugetul este 2X + Y = 500. Pentru X = 100, cheltuim 200 u.m. și rămân 300 u.m. pentru Y. Prețul lui Y este 1, deci Y = 300.


```playable-quiz
quiz:
  id: micro-explicatii-c-019
  title: Exercițiul 19
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-019
      type: numeric
      prompt: UT(x,y)=2xy+10x. Cât este Uma_X când y=5?
      correctAnswer: 20
      tolerance: 0
      explanation: 'Derivăm UT în raport cu x, considerând y constant. Derivata lui 2xy este 2y, iar a lui 10x este 10. UmaX = 2y + 10. Pentru y = 5: 20.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 19
> Derivăm UT în raport cu x, considerând y constant. Derivata lui 2xy este 2y, iar a lui 10x este 10. UmaX = 2y + 10. Pentru y = 5: 20.


```playable-quiz
quiz:
  id: micro-explicatii-c-020
  title: Exercițiul 20
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-020
      type: numeric
      prompt: UT(x,y)=2xy+10x. Cât este Uma_Y când x=8?
      correctAnswer: 16
      tolerance: 0
      explanation: 'Derivăm UT în raport cu y, considerând x constant. Termenul 2xy devine 2x, iar 10x devine 0. UmaY = 2x. La x = 8: 16.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 20
> Derivăm UT în raport cu y, considerând x constant. Termenul 2xy devine 2x, iar 10x devine 0. UmaY = 2x. La x = 8: 16.


## 06 — Elasticitatea cererii

```playable-quiz
quiz:
  id: micro-explicatii-c-021
  title: Exercițiul 21
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-021
      type: numeric
      prompt: Prețul crește de la 200 la 220 u.m. Cu câte procente se modifică prețul?
      correctAnswer: 10
      tolerance: 0.01
      explanation: Formula este (P₁ − P₀) / P₀ × 100. Diferența este 20, deci 20 / 200 × 100 = +10%.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 21
> Formula este (P₁ − P₀) / P₀ × 100. Diferența este 20, deci 20 / 200 × 100 = +10%.


```playable-quiz
quiz:
  id: micro-explicatii-c-022
  title: Exercițiul 22
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-022
      type: numeric
      prompt: Cantitatea scade de la 100000 la 88000. Care este ΔQ%, cu semn?
      correctAnswer: -12
      tolerance: 0.01
      explanation: 'Formula este (Q₁ − Q₀) / Q₀ × 100. Diferența este −12 000. Împărțim la 100 000 și înmulțim cu 100: −12%.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 22
> Formula este (Q₁ − Q₀) / Q₀ × 100. Diferența este −12 000. Împărțim la 100 000 și înmulțim cu 100: −12%.


```playable-quiz
quiz:
  id: micro-explicatii-c-023
  title: Exercițiul 23
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-023
      type: numeric
      prompt: ΔP%=+10% și ΔQ%=−12%. Care este Ecp conform seminarului?
      correctAnswer: 1.2
      tolerance: 0.001
      explanation: 'În convenția seminarului, Ecp = −ΔQ% / ΔP%. Introducem valorile: −(−12) / 10 = 1,2. Coeficientul supraunitar indică cerere elastică.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 23
> În convenția seminarului, Ecp = −ΔQ% / ΔP%. Introducem valorile: −(−12) / 10 = 1,2. Coeficientul supraunitar indică cerere elastică.


```playable-quiz
quiz:
  id: micro-explicatii-c-024
  title: Exercițiul 24
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-024
      type: numeric
      prompt: Ecp=0,8; prețul crește cu 10%. Care este ΔQ%, cu semn?
      correctAnswer: -8
      tolerance: 0.01
      explanation: Din Ecp = −ΔQ% / ΔP% rezultă ΔQ% = −Ecp × ΔP%. Calculăm −0,8 × 10% = −8%. Cererea scade.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 24
> Din Ecp = −ΔQ% / ΔP% rezultă ΔQ% = −Ecp × ΔP%. Calculăm −0,8 × 10% = −8%. Cererea scade.


```playable-quiz
quiz:
  id: micro-explicatii-c-025
  title: Exercițiul 25
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-025
      type: numeric
      prompt: Cantitatea inițială este 4500 și scade cu 8%. Care este noua cantitate?
      correctAnswer: 4140
      tolerance: 0
      explanation: 'După scăderea de 8% rămân 92% din cantitate. Q₁ = 4 500 × 0,92 = 4 140. Echivalent: 4 500 − 360 = 4 140.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 25
> După scăderea de 8% rămân 92% din cantitate. Q₁ = 4 500 × 0,92 = 4 140. Echivalent: 4 500 − 360 = 4 140.


```playable-quiz
quiz:
  id: micro-explicatii-c-026
  title: Exercițiul 26
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-026
      type: numeric
      prompt: Prețul inițial este 2000 și crește cu 10%. Care este noul preț?
      correctAnswer: 2200
      tolerance: 0
      explanation: Creșterea de 10% are indicele 1,10. P₁ = 2 000 × 1,10 = 2 200.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 26
> Creșterea de 10% are indicele 1,10. P₁ = 2 000 × 1,10 = 2 200.


```playable-quiz
quiz:
  id: micro-explicatii-c-027
  title: Exercițiul 27
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-027
      type: numeric
      prompt: Prețul final este 2200 și cantitatea finală 4140. Care este volumul valoric final?
      correctAnswer: 9108000
      tolerance: 0
      explanation: 'Volumul valoric este prețul înmulțit cu cantitatea: VV₁ = 2 200 × 4 140 = 9 108 000 u.m.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 27
> Volumul valoric este prețul înmulțit cu cantitatea: VV₁ = 2 200 × 4 140 = 9 108 000 u.m.


```playable-quiz
quiz:
  id: micro-explicatii-c-028
  title: Exercițiul 28
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-028
      type: numeric
      prompt: Volumul valoric crește de la 9000000 la 9108000. Care este variația procentuală?
      correctAnswer: 1.2
      tolerance: 0.001
      explanation: 'Scădem volumul inițial: ΔVV = 108 000. Împărțim la 9 000 000: 0,012. Înmulțim cu 100: +1,2%, nu 12%.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 28
> Scădem volumul inițial: ΔVV = 108 000. Împărțim la 9 000 000: 0,012. Înmulțim cu 100: +1,2%, nu 12%.


```playable-quiz
quiz:
  id: micro-explicatii-c-029
  title: Exercițiul 29
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-029
      type: numeric
      prompt: Ecp=1,5, iar prețul scade cu 10%. Cu câte procente variază cererea (cu semn)?
      correctAnswer: 15
      tolerance: 0.001
      explanation: Folosim ΔQ% = −Ecp × ΔP%. Prețul scade, deci ΔP% = −10%. Calculăm −1,5 × (−10%) = +15%.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 29
> Folosim ΔQ% = −Ecp × ΔP%. Prețul scade, deci ΔP% = −10%. Calculăm −1,5 × (−10%) = +15%.


```playable-quiz
quiz:
  id: micro-explicatii-c-030
  title: Exercițiul 30
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-030
      type: numeric
      prompt: Cantitatea cerută crește de la 4500 cu 15%. Cât devine cantitatea?
      correctAnswer: 5175
      tolerance: 0
      explanation: 'Creșterea de 15% are indicele 1,15. Înmulțim cantitatea inițială: 4 500 × 1,15 = 5 175.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 30
> Creșterea de 15% are indicele 1,15. Înmulțim cantitatea inițială: 4 500 × 1,15 = 5 175.


```playable-quiz
quiz:
  id: micro-explicatii-c-031
  title: Exercițiul 31
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-031
      type: numeric
      prompt: Venitul crește cu 25%, ajungând la 1500 u.m. Cât a fost venitul inițial?
      correctAnswer: 1200
      tolerance: 0
      explanation: 'Venitul final reprezintă 125% din cel inițial. Scriem 1 500 = V₀ × 1,25. Împărțim la 1,25: V₀ = 1 200.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 31
> Venitul final reprezintă 125% din cel inițial. Scriem 1 500 = V₀ × 1,25. Împărțim la 1,25: V₀ = 1 200.


```playable-quiz
quiz:
  id: micro-explicatii-c-032
  title: Exercițiul 32
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-032
      type: numeric
      prompt: Cererea scade de la 9 kg la 6 kg, în timp ce venitul crește cu 25%. Cât este Ecv? Rotunjește la două zecimale.
      correctAnswer: -1.33
      tolerance: 0.01
      explanation: 'ΔQ% = (6 − 9) / 9 × 100 ≈ −33,33%. Formula Ecv nu are minus suplimentar: Ecv = −33,333… / 25 ≈ −1,33. Coeficientul negativ indică bun inferior.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 32
> ΔQ% = (6 − 9) / 9 × 100 ≈ −33,33%. Formula Ecv nu are minus suplimentar: Ecv = −33,333… / 25 ≈ −1,33. Coeficientul negativ indică bun inferior.


```playable-quiz
quiz:
  id: micro-explicatii-c-033
  title: Exercițiul 33
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-033
      type: numeric
      prompt: Cererea pentru produsul A este Q=2/P. La P=2, cât este coeficientul Ecp punctual?
      correctAnswer: 1
      tolerance: 0.001
      explanation: 'La P = 2 avem Q = 1. Derivăm Q = 2P⁻¹: Q′ = −2/P². La P = 2, Q′ = −0,5. Aplicăm formula punctuală Ecp = −Q′ × P/Q = −(−0,5) × 2/1 = 1. Elasticitate unitară.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 33
> La P = 2 avem Q = 1. Derivăm Q = 2P⁻¹: Q′ = −2/P². La P = 2, Q′ = −0,5. Aplicăm formula punctuală Ecp = −Q′ × P/Q = −(−0,5) × 2/1 = 1. Elasticitate unitară.


```playable-quiz
quiz:
  id: micro-explicatii-c-034
  title: Exercițiul 34
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-034
      type: numeric
      prompt: Funcția QA=10000−350PA+200PB+0,1VD. La PA=20, PB=10, VD=10000, care este QA?
      correctAnswer: 6000
      tolerance: 0
      explanation: 'Înlocuim în funcție: 10 000 − 350 × 20 + 200 × 10 + 0,1 × 10 000 = 10 000 − 7 000 + 2 000 + 1 000 = 6 000.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 34
> Înlocuim în funcție: 10 000 − 350 × 20 + 200 × 10 + 0,1 × 10 000 = 10 000 − 7 000 + 2 000 + 1 000 = 6 000.


```playable-quiz
quiz:
  id: micro-explicatii-c-035
  title: Exercițiul 35
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-035
      type: numeric
      prompt: Pentru QA=10000−350PA+200PB+0,1VD, la PA=20, PB=10, VD=10000, cât este Ecp în funcție de PA? Rotunjește la 2 zecimale.
      correctAnswer: 1.17
      tolerance: 0.01
      explanation: Calculăm QA = 6 000. Derivata parțială după PA este −350. Ecp = −(−350) × 20 / 6 000 = 7 000 / 6 000 ≈ 1,17. Cerere elastică.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 35
> Calculăm QA = 6 000. Derivata parțială după PA este −350. Ecp = −(−350) × 20 / 6 000 = 7 000 / 6 000 ≈ 1,17. Cerere elastică.


```playable-quiz
quiz:
  id: micro-explicatii-c-036
  title: Exercițiul 36
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-036
      type: numeric
      prompt: Pentru QA=10000−350PA+200PB+0,1VD, la PA=20, PB=10, VD=10000, cât este elasticitatea încrucișată față de PB? Rotunjește la 2 zecimale.
      correctAnswer: 0.33
      tolerance: 0.01
      explanation: QA = 6 000. Derivata parțială după PB este 200. Elasticitatea încrucișată = 200 × 10 / 6 000 ≈ 0,33. Semnul pozitiv indică bunuri substituibile.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 36
> QA = 6 000. Derivata parțială după PB este 200. Elasticitatea încrucișată = 200 × 10 / 6 000 ≈ 0,33. Semnul pozitiv indică bunuri substituibile.


```playable-quiz
quiz:
  id: micro-explicatii-c-037
  title: Exercițiul 37
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: c-037
      type: numeric
      prompt: Pentru QA=10000−350PA+200PB+0,1VD, la PA=20, PB=10, VD=10000, cât este Ecv? Rotunjește la 2 zecimale.
      correctAnswer: 0.17
      tolerance: 0.01
      explanation: QA = 6 000. Derivata parțială după VD este 0,1. Ecv = 0,1 × 10 000 / 6 000 ≈ 0,17. Bun normal.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 37
> QA = 6 000. Derivata parțială după VD este 0,1. Ecv = 0,1 × 10 000 / 6 000 ≈ 0,17. Bun normal.

## Procente și indici — Exerciții suplimentare (ex-038..ex-044)

```playable-quiz
quiz:
  id: micro-explicatii-ex-038
  title: Exercițiul 38
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-038
      type: numeric
      prompt: Un produs se scumpește de la 150 lei la 180 lei. Cu câte procente crește prețul?
      correctAnswer: 20
      tolerance: 0.01
      explanation: 'Diferența de preț este 180 − 150 = 30. Raportăm la prețul inițial: 30 / 150 × 100 = 20%.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 38
> Diferența de preț este 180 − 150 = 30. Raportăm la prețul inițial: 30 / 150 × 100 = 20%.


```playable-quiz
quiz:
  id: micro-explicatii-ex-039
  title: Exercițiul 39
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-039
      type: numeric
      prompt: Un produs costă 500 lei și se ieftinește cu 16%. Care este noul preț?
      correctAnswer: 420
      tolerance: 0
      explanation: După reducere rămân 84% din preț. P₁ = 500 × 0,84 = 420 lei. Sau calculăm reducerea de 80 lei și o scădem din 500.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 39
> După reducere rămân 84% din preț. P₁ = 500 × 0,84 = 420 lei. Sau calculăm reducerea de 80 lei și o scădem din 500.


```playable-quiz
quiz:
  id: micro-explicatii-ex-040
  title: Exercițiul 40
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-040
      type: numeric
      prompt: Un salariu crește cu 25%, ajungând la 3000 lei. Care era salariul inițial?
      correctAnswer: 2400
      tolerance: 0
      explanation: Salariul final este 125% din salariul inițial. 3 000 = S₀ × 1,25. Împărțim la 1,25 și obținem 2 400 lei.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 40
> Salariul final este 125% din salariul inițial. 3 000 = S₀ × 1,25. Împărțim la 1,25 și obținem 2 400 lei.


```playable-quiz
quiz:
  id: micro-explicatii-ex-041
  title: Exercițiul 41
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-041
      type: numeric
      prompt: Un preț crește cu 10%, apoi scade cu 20%. Care este variația procentuală totală? Scrie rezultatul cu semn.
      correctAnswer: -12
      tolerance: 0.01
      explanation: 'Înmulțim indicii variațiilor succesive: 1,10 × 0,80 = 0,88. Variația totală este (0,88 − 1) × 100 = −12%.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 41
> Înmulțim indicii variațiilor succesive: 1,10 × 0,80 = 0,88. Variația totală este (0,88 − 1) × 100 = −12%.


```playable-quiz
quiz:
  id: micro-explicatii-ex-042
  title: Exercițiul 42
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-042
      type: numeric
      prompt: O rată crește de la 12% la 18%. Cu câte puncte procentuale a crescut?
      correctAnswer: 6
      tolerance: 0
      explanation: 'Punctele procentuale se calculează prin diferența directă între rate: 18 − 12 = 6 p.p.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 42
> Punctele procentuale se calculează prin diferența directă între rate: 18 − 12 = 6 p.p.


```playable-quiz
quiz:
  id: micro-explicatii-ex-043
  title: Exercițiul 43
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-043
      type: numeric
      prompt: O valoare inițială de 800 crește cu 15%. Care este valoarea finală?
      correctAnswer: 920
      tolerance: 0
      explanation: 'Sporul este 800 × 0,15 = 120. Adunăm la valoarea inițială: 800 + 120 = 920. Echivalent: 800 × 1,15.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 43
> Sporul este 800 × 0,15 = 120. Adunăm la valoarea inițială: 800 + 120 = 920. Echivalent: 800 × 1,15.


```playable-quiz
quiz:
  id: micro-explicatii-ex-044
  title: Exercițiul 44
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-044
      type: numeric
      prompt: Un indice de creștere este 1.35. Cu câte procente a crescut variabila?
      correctAnswer: 35
      tolerance: 0
      explanation: Indicele 1,35 înseamnă că valoarea finală este 135% din cea inițială. Creșterea = (1,35 − 1) × 100 = 35%.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 44
> Indicele 1,35 înseamnă că valoarea finală este 135% din cea inițială. Creșterea = (1,35 − 1) × 100 = 35%.


## FPP și costul de oportunitate — Exerciții suplimentare (ex-045..ex-050)

```playable-quiz
quiz:
  id: micro-explicatii-ex-045
  title: Exercițiul 45
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-045
      type: numeric
      prompt: O economie renunță la 24 de unități Y pentru a produce 8 unități X suplimentare. Care este costul de oportunitate pentru o unitate X?
      correctAnswer: 3
      tolerance: 0
      explanation: 'Împărțim cantitatea sacrificată Y la cantitatea suplimentară X: 24 / 8 = 3 unități Y pentru o unitate X.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 45
> Împărțim cantitatea sacrificată Y la cantitatea suplimentară X: 24 / 8 = 3 unități Y pentru o unitate X.


```playable-quiz
quiz:
  id: micro-explicatii-ex-046
  title: Exercițiul 46
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-046
      type: numeric
      prompt: FPP este Y = 50 - 5X. Cât este Y dacă X = 6?
      correctAnswer: 20
      tolerance: 0
      explanation: 'Înlocuim X = 6 în ecuație: Y = 50 − 5 × 6 = 50 − 30 = 20.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 46
> Înlocuim X = 6 în ecuație: Y = 50 − 5 × 6 = 50 − 30 = 20.


```playable-quiz
quiz:
  id: micro-explicatii-ex-047
  title: Exercițiul 47
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-047
      type: numeric
      prompt: FPP este Y = 50 - 5X. Care este cantitatea maximă X dacă Y = 0?
      correctAnswer: 10
      tolerance: 0
      explanation: 'Pentru X maxim punem Y = 0. Rezultă 0 = 50 − 5X, adică 5X = 50. Împărțim la 5: X = 10.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 47
> Pentru X maxim punem Y = 0. Rezultă 0 = 50 − 5X, adică 5X = 50. Împărțim la 5: X = 10.


```playable-quiz
quiz:
  id: micro-explicatii-ex-048
  title: Exercițiul 48
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-048
      type: numeric
      prompt: FPP este Y = 36 - 4X. Cât este X dacă Y = 12?
      correctAnswer: 6
      tolerance: 0
      explanation: 'Introducem Y = 12: 12 = 36 − 4X. Mutăm termenii: 4X = 36 − 12 = 24. Împărțim la 4: X = 6.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 48
> Introducem Y = 12: 12 = 36 − 4X. Mutăm termenii: 4X = 36 − 12 = 24. Împărțim la 4: X = 6.


```playable-quiz
quiz:
  id: micro-explicatii-ex-049
  title: Exercițiul 49
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-049
      type: numeric
      prompt: O economie poate produce maximum 60 de unități X sau 120 de unități Y, cu o FPP liniară. Câte unități Y se sacrifică pentru o unitate X?
      correctAnswer: 2
      tolerance: 0
      explanation: 'FPP este liniară, deci costul de oportunitate este constant. Sacrificăm 120 Y pentru 60 X. Pentru o unitate X: 120 / 60 = 2 Y.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 49
> FPP este liniară, deci costul de oportunitate este constant. Sacrificăm 120 Y pentru 60 X. Pentru o unitate X: 120 / 60 = 2 Y.


```playable-quiz
quiz:
  id: micro-explicatii-ex-050
  title: Exercițiul 50
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-050
      type: numeric
      prompt: FPP este Y = 80 - 2X. Dacă economia produce 25 de unități X, câte unități Y poate produce maximum?
      correctAnswer: 30
      tolerance: 0
      explanation: 'Punem X = 25: Y = 80 − 2 × 25 = 80 − 50 = 30. Aceasta este cantitatea maximă Y pentru X dat.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 50
> Punem X = 25: Y = 80 − 2 × 25 = 80 − 50 = 30. Aceasta este cantitatea maximă Y pentru X dat.


## Utilitate totală și marginală — Exerciții suplimentare (ex-051..ex-058)

```playable-quiz
quiz:
  id: micro-explicatii-ex-051
  title: Exercițiul 51
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-051
      type: numeric
      prompt: Utilitățile individuale ale primelor 5 unități sunt 45, 30, 20, 10 și 0. Care este utilitatea totală după 5 unități?
      correctAnswer: 105
      tolerance: 0
      explanation: 'UT este suma Ui: 45 + 30 + 20 + 10 + 0 = 105. Ultima doză nu crește satisfacția totală.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 51
> UT este suma Ui: 45 + 30 + 20 + 10 + 0 = 105. Ultima doză nu crește satisfacția totală.


```playable-quiz
quiz:
  id: micro-explicatii-ex-052
  title: Exercițiul 52
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-052
      type: numeric
      prompt: UT la q = 3 este 95, iar utilitatea marginală a unității 4 este 15. Cât este UT la q = 4?
      correctAnswer: 110
      tolerance: 0
      explanation: Utilitatea marginală este diferența dintre UT succesive. Astfel UT₄ = UT₃ + Uma₄ = 95 + 15 = 110.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 52
> Utilitatea marginală este diferența dintre UT succesive. Astfel UT₄ = UT₃ + Uma₄ = 95 + 15 = 110.


```playable-quiz
quiz:
  id: micro-explicatii-ex-053
  title: Exercițiul 53
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-053
      type: numeric
      prompt: UT la q = 4 este 140, iar UT la q = 5 este 130. Care este utilitatea marginală a unității 5?
      correctAnswer: -10
      tolerance: 0
      explanation: 'Scădem UT anterioară din cea nouă: Uma₅ = UT₅ − UT₄ = 130 − 140 = −10. Doza reduce satisfacția.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 53
> Scădem UT anterioară din cea nouă: Uma₅ = UT₅ − UT₄ = 130 − 140 = −10. Doza reduce satisfacția.


```playable-quiz
quiz:
  id: micro-explicatii-ex-054
  title: Exercițiul 54
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-054
      type: numeric
      prompt: Funcția utilității individuale este Ui = 70 - 10q. Care este Ui pentru a patra unitate?
      correctAnswer: 30
      tolerance: 0
      explanation: 'Înlocuim q = 4 în funcția Ui: 70 − 10 × 4 = 70 − 40 = 30. Nu adunăm dozele, pentru că se cere doar utilitatea individuală.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 54
> Înlocuim q = 4 în funcția Ui: 70 − 10 × 4 = 70 − 40 = 30. Nu adunăm dozele, pentru că se cere doar utilitatea individuală.


```playable-quiz
quiz:
  id: micro-explicatii-ex-055
  title: Exercițiul 55
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-055
      type: numeric
      prompt: Funcția utilității individuale este Ui = 70 - 10q, pentru q = 1, 2, 3, ... Cât este UT după primele 4 unități?
      correctAnswer: 180
      tolerance: 0
      explanation: 'Calculăm Ui pentru fiecare doză: 60, 50, 40, 30. Adunăm: UT₄ = 60 + 50 + 40 + 30 = 180.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 55
> Calculăm Ui pentru fiecare doză: 60, 50, 40, 30. Adunăm: UT₄ = 60 + 50 + 40 + 30 = 180.


```playable-quiz
quiz:
  id: micro-explicatii-ex-056
  title: Exercițiul 56
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-056
      type: numeric
      prompt: Funcția UT = 120q - 15q². Care este cantitatea q la care UT este maximă?
      correctAnswer: 4
      tolerance: 0
      explanation: 'Derivăm UT: Uma = 120 − 30q. Egalăm cu zero: 30q = 120, deci q = 4. Derivata a doua este −30, deci avem maxim.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 56
> Derivăm UT: Uma = 120 − 30q. Egalăm cu zero: 30q = 120, deci q = 4. Derivata a doua este −30, deci avem maxim.


```playable-quiz
quiz:
  id: micro-explicatii-ex-057
  title: Exercițiul 57
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-057
      type: numeric
      prompt: Funcția UT = 120q - 15q². Care este valoarea maximă a utilității totale?
      correctAnswer: 240
      tolerance: 0
      explanation: 'Cantitatea optimă este q = 4, deoarece 120 − 30q = 0. O introducem în UT: 120 × 4 − 15 × 4² = 480 − 240 = 240.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 57
> Cantitatea optimă este q = 4, deoarece 120 − 30q = 0. O introducem în UT: 120 × 4 − 15 × 4² = 480 − 240 = 240.


```playable-quiz
quiz:
  id: micro-explicatii-ex-058
  title: Exercițiul 58
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-058
      type: numeric
      prompt: Funcția UT = 90q - 5q². Care este utilitatea marginală instantanee pentru q = 3?
      correctAnswer: 60
      tolerance: 0
      explanation: 'Derivăm UT = 90q − 5q²: Uma = 90 − 10q. La q = 3, Uma = 90 − 30 = 60.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 58
> Derivăm UT = 90q − 5q²: Uma = 90 − 10q. La q = 3, Uma = 90 − 30 = 60.


## Buget și echilibrul consumatorului — Exerciții suplimentare (ex-059..ex-064)

```playable-quiz
quiz:
  id: micro-explicatii-ex-059
  title: Exercițiul 59
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-059
      type: numeric
      prompt: Un consumator are venit de 600 u.m. Prețul bunului X este 3 u.m. Care este cantitatea maximă X pe care o poate cumpăra?
      correctAnswer: 200
      tolerance: 0
      explanation: Dacă tot venitul este cheltuit pentru X, cantitatea maximă este V / PX. Calculăm 600 / 3 = 200.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 59
> Dacă tot venitul este cheltuit pentru X, cantitatea maximă este V / PX. Calculăm 600 / 3 = 200.


```playable-quiz
quiz:
  id: micro-explicatii-ex-060
  title: Exercițiul 60
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-060
      type: numeric
      prompt: Venitul este 800 u.m., PX = 4 și PY = 2. Consumatorul cumpără 100 unități X și cheltuie tot venitul. Câte unități Y poate cumpăra?
      correctAnswer: 200
      tolerance: 0
      explanation: Bugetul este 4X + 2Y = 800. Cheltuiala pentru 100 de unități X este 400. Rămân 400 u.m. pentru Y, deci Y = 400 / 2 = 200.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 60
> Bugetul este 4X + 2Y = 800. Cheltuiala pentru 100 de unități X este 400. Rămân 400 u.m. pentru Y, deci Y = 400 / 2 = 200.


```playable-quiz
quiz:
  id: micro-explicatii-ex-061
  title: Exercițiul 61
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-061
      type: numeric
      prompt: Venitul este 900 u.m., PX = 3 și PY = 5. Consumatorul cumpără 100 unități X și 60 unități Y. Câți bani îi rămân?
      correctAnswer: 300
      tolerance: 0
      explanation: Cheltuiala pentru X = 3 × 100 = 300. Cheltuiala pentru Y = 5 × 60 = 300. În total 600 u.m. Din 900 rămân 300.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 61
> Cheltuiala pentru X = 3 × 100 = 300. Cheltuiala pentru Y = 5 × 60 = 300. În total 600 u.m. Din 900 rămân 300.


```playable-quiz
quiz:
  id: micro-explicatii-ex-062
  title: Exercițiul 62
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-062
      type: numeric
      prompt: Funcția UT(x,y) = 3xy + 12x. Care este utilitatea marginală a bunului X când y = 4?
      correctAnswer: 24
      tolerance: 0
      explanation: 'Derivăm UT după x, considerând y constant: UmaX = 3y + 12. Pentru y = 4 rezultă 12 + 12 = 24.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 62
> Derivăm UT după x, considerând y constant: UmaX = 3y + 12. Pentru y = 4 rezultă 12 + 12 = 24.


```playable-quiz
quiz:
  id: micro-explicatii-ex-063
  title: Exercițiul 63
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-063
      type: numeric
      prompt: Funcția UT(x,y) = 3xy + 12x. Care este utilitatea marginală a bunului Y când x = 7?
      correctAnswer: 21
      tolerance: 0
      explanation: 'Derivăm UT după y, considerând x constant: 3xy devine 3x, iar 12x devine 0. UmaY = 3x. La x = 7 rezultă 21.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 63
> Derivăm UT după y, considerând x constant: 3xy devine 3x, iar 12x devine 0. UmaY = 3x. La x = 7 rezultă 21.


```playable-quiz
quiz:
  id: micro-explicatii-ex-064
  title: Exercițiul 64
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-064
      type: numeric
      prompt: La un optim interior, UmaX = 40, PX = 5 și PY = 2. Cât trebuie să fie UmaY pentru echilibrul consumatorului?
      correctAnswer: 16
      tolerance: 0
      explanation: Condiția optimului interior este UmaX/PX = UmaY/PY. Înlocuim 40/5 = UmaY/2. Rezultă 8 = UmaY/2, deci UmaY = 16.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 64
> Condiția optimului interior este UmaX/PX = UmaY/PY. Înlocuim 40/5 = UmaY/2. Rezultă 8 = UmaY/2, deci UmaY = 16.


## Elasticitatea cererii — Exerciții suplimentare (ex-065..ex-072)

```playable-quiz
quiz:
  id: micro-explicatii-ex-065
  title: Exercițiul 65
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-065
      type: numeric
      prompt: Prețul crește de la 100 la 125 u.m. Care este variația procentuală a prețului?
      correctAnswer: 25
      tolerance: 0.01
      explanation: 'Diferența dintre prețuri este 25. Împărțim la prețul inițial: (125 − 100) / 100 × 100 = 25%.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 65
> Diferența dintre prețuri este 25. Împărțim la prețul inițial: (125 − 100) / 100 × 100 = 25%.


```playable-quiz
quiz:
  id: micro-explicatii-ex-066
  title: Exercițiul 66
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-066
      type: numeric
      prompt: Cantitatea cerută scade de la 500 la 400. Care este variația procentuală, cu semn?
      correctAnswer: -20
      tolerance: 0.01
      explanation: 'Diferența cantității este 400 − 500 = −100. Raportăm la cantitatea inițială: −100 / 500 × 100 = −20%.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 66
> Diferența cantității este 400 − 500 = −100. Raportăm la cantitatea inițială: −100 / 500 × 100 = −20%.


```playable-quiz
quiz:
  id: micro-explicatii-ex-067
  title: Exercițiul 67
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-067
      type: numeric
      prompt: Prețul crește cu 25%, iar cererea scade cu 20%. Calculează Ecp folosind convenția cu minus din seminar.
      correctAnswer: 0.8
      tolerance: 0.001
      explanation: 'Ecp = −ΔQ%/ΔP%. Introducem valorile cu semne: −(−20)/25 = 0,8. Coeficientul subunitar indică cerere inelastică.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 67
> Ecp = −ΔQ%/ΔP%. Introducem valorile cu semne: −(−20)/25 = 0,8. Coeficientul subunitar indică cerere inelastică.


```playable-quiz
quiz:
  id: micro-explicatii-ex-068
  title: Exercițiul 68
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-068
      type: numeric
      prompt: Ecp = 1.4, iar prețul scade cu 5%. Cu câte procente se modifică cererea? Scrie rezultatul cu semn.
      correctAnswer: 7
      tolerance: 0.001
      explanation: 'Rearanjăm formula: ΔQ% = −Ecp × ΔP%. Înlocuim −1,4 × (−5%) = +7%. Cererea crește.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 68
> Rearanjăm formula: ΔQ% = −Ecp × ΔP%. Înlocuim −1,4 × (−5%) = +7%. Cererea crește.


```playable-quiz
quiz:
  id: micro-explicatii-ex-069
  title: Exercițiul 69
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-069
      type: numeric
      prompt: Cererea inițială este 8000 de bucăți și crește cu 7%. Care este cantitatea finală?
      correctAnswer: 8560
      tolerance: 0
      explanation: Creșterea cu 7% înseamnă înmulțire cu 1,07. Q₁ = 8 000 × 1,07 = 8 560.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 69
> Creșterea cu 7% înseamnă înmulțire cu 1,07. Q₁ = 8 000 × 1,07 = 8 560.


```playable-quiz
quiz:
  id: micro-explicatii-ex-070
  title: Exercițiul 70
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-070
      type: numeric
      prompt: Prețul inițial este 500 u.m. și scade cu 5%. Care este noul preț?
      correctAnswer: 475
      tolerance: 0
      explanation: Reducerea de 5% înseamnă că rămân 95% din preț. P₁ = 500 × 0,95 = 475.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 70
> Reducerea de 5% înseamnă că rămân 95% din preț. P₁ = 500 × 0,95 = 475.


```playable-quiz
quiz:
  id: micro-explicatii-ex-071
  title: Exercițiul 71
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-071
      type: numeric
      prompt: Prețul final este 475 u.m. și cantitatea finală este 8560 bucăți. Care este volumul valoric final?
      correctAnswer: 4066000
      tolerance: 0
      explanation: VV₁ = P₁ × Q₁. Înmulțim 475 × 8 560 = 4 066 000 u.m.
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 71
> VV₁ = P₁ × Q₁. Înmulțim 475 × 8 560 = 4 066 000 u.m.


```playable-quiz
quiz:
  id: micro-explicatii-ex-072
  title: Exercițiul 72
  mode: one-at-a-time
  passingScore: 70
  questions:
    - id: ex-072
      type: numeric
      prompt: Volumul valoric inițial este 4000000 u.m., iar cel final este 4066000 u.m. Cu câte procente s-a modificat volumul valoric?
      correctAnswer: 1.65
      tolerance: 0.001
      explanation: 'ΔVV = 4 066 000 − 4 000 000 = 66 000. Împărțim la valoarea inițială și înmulțim cu 100: 66 000 / 4 000 000 × 100 = +1,65%.'
```

> [!TIP]- Rezolvare pas cu pas — exercițiul 72
> ΔVV = 4 066 000 − 4 000 000 = 66 000. Împărțim la valoarea inițială și înmulțim cu 100: 66 000 / 4 000 000 × 100 = +1,65%.
