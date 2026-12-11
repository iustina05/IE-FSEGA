
Rezolvă calculele pe foaie și introdu doar rezultatul cerut. Pentru zecimale, folosește punctul (de exemplu, `0.45`). Păstrează fracțiile în calcule și rotunjește la final.

## Aplicația 1 — Alegerea furnizorului de ambalaje

O fabrică vrea să aleagă un furnizor de ambalaje. Prețul, timpul de livrare și termenul de plată sunt garantate prin contract pentru fiecare ofertă.

| Furnizor | Preț (lei/1.000 de cutii) | Timp de livrare (zile) | Termen de plată după livrare (zile) |
|---|---:|---:|---:|
| A | 480 | 2 | 20 |
| B | 400 | 6 | 30 |
| C | 440 | 4 | 40 |

Pe foaie, construiește matricea decizională, marchează criteriile MIN/MAX și calculează toate cele nouă utilități. Compară apoi ofertele în două situații: cu criterii de importanță egală și cu ponderi de 55% pentru preț, 30% pentru livrare și 15% pentru termenul de plată.

```playable-quiz
quiz:
  id: mgmt-aplicatie-furnizor
  title: Alegerea furnizorului de ambalaje
  mode: one-at-a-time
  questions:
    - id: f1
      type: multiple-choice
      prompt: În ce condiții se adoptă decizia?
      options:
        - {id: a, text: În condiții de risc}
        - {id: b, text: În condiții de certitudine}
        - {id: c, text: În condiții de incertitudine}
      correctAnswer: b
      explanation: Pentru fiecare ofertă, valorile criteriilor sunt cunoscute dinainte și garantate prin contract.
    - id: f2
      type: multiple-choice
      prompt: Ce sens au criteriile, în ordinea preț, timp de livrare, termen de plată?
      options:
        - {id: a, text: MIN / MAX / MIN}
        - {id: b, text: MAX / MIN / MAX}
        - {id: c, text: MIN / MIN / MAX}
        - {id: d, text: MIN / MIN / MIN}
      correctAnswer: c
      explanation: Fabrica preferă un preț mai mic, o livrare mai rapidă și mai multe zile la dispoziție pentru plată.
    - id: f3
      type: numeric
      prompt: Care este utilitatea furnizorului C pentru prețul de 440 lei?
      correctAnswer: 0.5
      tolerance: 0
      explanation: (440 − 480) / (400 − 480) = 0,5.
    - id: f4
      type: numeric
      prompt: Care este utilitatea furnizorului B pentru termenul de plată de 30 de zile?
      correctAnswer: 0.5
      tolerance: 0
      explanation: (30 − 20) / (40 − 20) = 0,5.
    - id: f5
      type: numeric
      prompt: Cu criterii de importanță egală, cât este suma utilităților pentru C?
      correctAnswer: 2
      tolerance: 0
      explanation: Pentru C, utilitățile sunt 0,5 la preț, 0,5 la livrare și 1 la termenul de plată. Suma este 2.
    - id: f6
      type: multiple-choice
      prompt: Care este clasamentul când criteriile au aceeași importanță?
      options:
        - {id: a, text: A → C → B}
        - {id: b, text: B → C → A}
        - {id: c, text: C → A → B}
        - {id: d, text: C → B → A}
      correctAnswer: d
      explanation: Sumele sunt A = 1, B = 1,5 și C = 2. Se alege C.
    - id: f7
      type: numeric
      prompt: Cu ponderile de 55%, 30% și 15%, cât este utilitatea globală a lui B pe scara 0–1?
      correctAnswer: 0.625
      tolerance: 0
      explanation: B = 1 × 0,55 + 0 × 0,30 + 0,5 × 0,15 = 0,625.
    - id: f8
      type: multiple-choice
      prompt: Care este clasamentul cu ponderile de 55%, 30% și 15%?
      options:
        - {id: a, text: B → C → A}
        - {id: b, text: C → B → A}
        - {id: c, text: A → B → C}
        - {id: d, text: B → A → C}
      correctAnswer: a
      explanation: A = 0,300, B = 0,625 și C = 0,575. Cu aceste ponderi se alege B.
```

## Aplicația 2 — Premierea unei secții de producție

Conducerea unei fabrici vrea să premieze una dintre cele trei secții. Pentru decizie folosește **productivitatea lunară pe angajat**, **profitul lunar** și **întârzierea medie la livrare**.

| Secția | Angajați | Producție lunară (lei) | Profit lunar (lei) | Întârziere medie (zile) |
|---|---:|---:|---:|---:|
| A | 40 | 200.000 | 45.000 | 2 |
| B | 60 | 240.000 | 60.000 | 5 |
| C | 30 | 195.000 | 30.000 | 4 |

Pe foaie, calculează productivitatea **tuturor secțiilor** înainte să construiești matricea. Marchează MIN/MAX și calculează utilitățile. Fă două clasamente: unul cu criterii egale și unul cu **25% pentru productivitate, 60% pentru profit și 15% pentru întârziere**.

```playable-quiz
quiz:
  id: mgmt-aplicatie-premiere
  title: Premierea unei secții de producție
  mode: one-at-a-time
  questions:
    - id: p1
      type: numeric
      prompt: Care este productivitatea secției C în lei pe angajat pe lună?
      correctAnswer: 6500
      tolerance: 0
      explanation: 195.000 ÷ 30 = 6.500 lei/angajat/lună. Pentru A obții 5.000, iar pentru B obții 4.000.
    - id: p2
      type: multiple-choice
      prompt: Ce sens au criteriile, în ordinea productivitate, profit, întârziere?
      options:
        - {id: a, text: MAX / MIN / MIN}
        - {id: b, text: MIN / MAX / MIN}
        - {id: c, text: MAX / MAX / MAX}
        - {id: d, text: MAX / MAX / MIN}
      correctAnswer: d
      explanation: Conducerea preferă productivitate și profit mai mari și mai puține zile de întârziere.
    - id: p3
      type: numeric
      prompt: Care este utilitatea secției A pentru productivitate?
      correctAnswer: 0.4
      tolerance: 0
      explanation: (5.000 − 4.000) / (6.500 − 4.000) = 1.000 / 2.500 = 0,4.
    - id: p4
      type: numeric
      prompt: Care este utilitatea secției C pentru întârziere? Rotunjește la trei zecimale.
      correctAnswer: 0.333
      tolerance: 0.001
      explanation: Întârzierea este MIN. Calculul este (4 − 5) / (2 − 5) = 1/3, adică aproximativ 0,333.
    - id: p5
      type: numeric
      prompt: Cu criterii egale, cât este suma utilităților pentru secția A?
      correctAnswer: 1.9
      tolerance: 0
      explanation: A = 0,4 la productivitate + 0,5 la profit + 1 la întârziere = 1,9.
    - id: p6
      type: multiple-choice
      prompt: Care este clasamentul cu criterii de importanță egală?
      options:
        - {id: a, text: C → A → B}
        - {id: b, text: A → C → B}
        - {id: c, text: B → A → C}
        - {id: d, text: A → B → C}
      correctAnswer: b
      explanation: Sumele sunt A = 1,9, B = 1 și C = 1 + 1/3. Secția A primește premiul.
    - id: p7
      type: numeric
      prompt: Cu ponderile din enunț, cât este utilitatea globală a secției C pe scara 0–1?
      correctAnswer: 0.3
      tolerance: 0
      explanation: C = 1 × 0,25 + 0 × 0,60 + (1/3) × 0,15 = 0,25 + 0,05 = 0,30.
    - id: p8
      type: multiple-choice
      prompt: Care este clasamentul cu ponderile de 25%, 60% și 15%?
      options:
        - {id: a, text: A → C → B}
        - {id: b, text: A → B → C}
        - {id: c, text: B → A → C}
        - {id: d, text: B → C → A}
      correctAnswer: c
      explanation: A = 0,4 × 0,25 + 0,5 × 0,60 + 1 × 0,15 = 0,55. B = 0,60 și C = 0,30. Secția B primește premiul.
```
# Management — Încă două aplicații scrise, nivel mai greu

Rezolvă pe foaie matricea decizională și matricea utilităților. În Quizzable introdu doar rezultatul cerut, cu **punct pentru zecimale**. Explicațiile apar după **Submit**.

## Aplicația 3 — Alegerea furnizorului de etichete

O fabrică compară patru furnizori de etichete. Toate valorile din oferte sunt garantate prin contract. Un termen de plată mai lung avantajează fabrica.

| Furnizor | Preț (lei/lot) | Timp de livrare (zile) | Termen de plată (zile) |
|---|---:|---:|---:|
| A | 600 | 2 | 30 |
| B | 480 | 6 | 20 |
| C | 510 | 4 | 40 |
| D | 540 | 3 | 35 |

Compară ofertele întâi cu **criterii de importanță egală**, apoi cu ponderile **80% preț, 15% livrare și 5% termen de plată**. La final, testează ce se întâmplă dacă firma elimină ofertele care depășesc termenul maxim admis înainte de calculul utilităților.

```playable-quiz
quiz:
  id: mgmt-aplicatie-3-etichete
  title: Aplicația 3 — Alegerea furnizorului
  mode: one-at-a-time
  questions:
    - id: f31
      type: multiple-choice
      prompt: Cum se încadrează decizia după condiții și după numărul de criterii?
      options:
        - {id: a, text: Risc și multicriterială}
        - {id: b, text: Certitudine și unicriterială}
        - {id: c, text: Incertitudine și multicriterială}
        - {id: d, text: Certitudine și multicriterială}
      correctAnswer: d
      explanation: Valorile ofertelor sunt cunoscute și garantate. Compari trei criterii distincte.
    - id: f32
      type: numeric
      prompt: Care este utilitatea lui D pentru timpul de livrare?
      correctAnswer: 0.75
      tolerance: 0
      explanation: Livrarea este MIN. Pentru D, (3 − 6) ÷ (2 − 6) = 0,75.
    - id: f33
      type: numeric
      prompt: Cu criterii de importanță egală, care este suma utilităților lui D?
      correctAnswer: 2
      tolerance: 0
      explanation: D obține 0,50 la preț, 0,75 la livrare și 0,75 la termenul de plată. Suma este 2.
    - id: f34
      type: multiple-choice
      prompt: Care este clasamentul cu criterii egale, de la cel mai avantajos la cel mai puțin avantajos?
      options:
        - {id: a, text: D → C → A → B}
        - {id: b, text: C → D → A → B}
        - {id: c, text: C → D → B → A}
        - {id: d, text: B → C → D → A}
      correctAnswer: b
      explanation: Sumele sunt A = 1,50, B = 1,00, C = 2,25 și D = 2,00.
    - id: f35
      type: numeric
      prompt: Cu ponderile de 80%, 15% și 5%, care este utilitatea globală a lui C pe scara 0–1?
      correctAnswer: 0.725
      tolerance: 0.000001
      explanation: C = 0,75 × 0,80 + 0,50 × 0,15 + 1 × 0,05 = 0,725.
    - id: f36
      type: multiple-choice
      prompt: Cine câștigă cu aceste ponderi, dacă toate ofertele rămân eligibile?
      options:
        - {id: a, text: A}
        - {id: b, text: B}
        - {id: c, text: C}
        - {id: d, text: D}
      correctAnswer: b
      explanation: A = 0,175, B = 0,800, C = 0,725 și D = 0,550. Prețul minim îi aduce lui B scorul cel mai mare.
    - id: f37
      type: numeric
      prompt: "Firma acceptă acum doar livrări în maximum 4 zile. Elimină ofertele neeligibile, recalculează utilitățile folosind doar ofertele rămase și păstrează ponderile 80%, 15% și 5%. Care este noul scor global al lui C pe scara 0–1?"
      correctAnswer: 0.85
      tolerance: 0.000001
      explanation: B este eliminat. Dintre ofertele rămase, C are cel mai bun preț, cea mai lentă livrare și cel mai lung termen de plată. Noul său scor este 1 × 0,80 + 0 × 0,15 + 1 × 0,05 = 0,85.
```

## Aplicația 4 — Premierea unei secții cu ponderi variabile

Conducerea premiază o secție pe baza **productivității lunare pe angajat**, a **profitului lunar** și a **întârzierii medii la livrare**.

| Secția | Angajați | Producție lunară (lei) | Profit lunar (lei) | Întârziere medie (zile) |
|---|---:|---:|---:|---:|
| A | 50 | 240.000 | 60.000 | 3 |
| B | 35 | 210.000 | 45.000 | 5 |
| C | 55 | 220.000 | 30.000 | 1 |
| D | 40 | 220.000 | 52.500 | 2 |

Calculează **productivitatea pe angajat** înainte să construiești matricea. Compară secțiile cu criterii egale, apoi cu ponderile **65% productivitate, 25% profit și 10% întârziere**. La final, află la ce pondere a productivității se schimbă câștigătoarea.

```playable-quiz
quiz:
  id: mgmt-aplicatie-4-sectii
  title: Aplicația 4 — Premierea unei secții
  mode: one-at-a-time
  questions:
    - id: p41
      type: numeric
      prompt: Care este productivitatea secției D, în lei pe angajat pe lună?
      correctAnswer: 5500
      tolerance: 0
      explanation: D produce 220.000 ÷ 40 = 5.500 lei pe angajat pe lună. Pentru A obții 4.800, pentru B 6.000 și pentru C 4.000.
    - id: p42
      type: numeric
      prompt: Care este utilitatea secției A pentru productivitate?
      correctAnswer: 0.4
      tolerance: 0.000001
      explanation: Productivitatea este MAX. Pentru A, (4.800 − 4.000) ÷ (6.000 − 4.000) = 0,40.
    - id: p43
      type: numeric
      prompt: Cu criterii de importanță egală, care este suma utilităților secției D?
      correctAnswer: 2.25
      tolerance: 0
      explanation: D obține 0,75 la productivitate, 0,75 la profit și 0,75 la întârziere. Suma este 2,25.
    - id: p44
      type: multiple-choice
      prompt: Care este clasamentul cu criterii egale, de la prima la ultima secție?
      options:
        - {id: a, text: D → A → B → C}
        - {id: b, text: A → D → C → B}
        - {id: c, text: B → D → A → C}
        - {id: d, text: D → B → A → C}
      correctAnswer: a
      explanation: Sumele sunt A = 1,90, B = 1,50, C = 1,00 și D = 2,25. Secția D primește premiul.
    - id: p45
      type: numeric
      prompt: Cu ponderile de 65%, 25% și 10%, cât obține B pe scara 0–1?
      correctAnswer: 0.775
      tolerance: 0.000001
      explanation: B = 1 × 0,65 + 0,50 × 0,25 + 0 × 0,10 = 0,775.
    - id: p46
      type: multiple-choice
      prompt: Care este clasamentul cu ponderile de 65%, 25% și 10%?
      options:
        - {id: a, text: D → B → A → C}
        - {id: b, text: B → A → D → C}
        - {id: c, text: A → B → D → C}
        - {id: d, text: B → D → A → C}
      correctAnswer: d
      explanation: B = 0,775, D = 0,750, A = 0,560 și C = 0,100. B o depășește pe D cu 0,025.
    - id: p47
      type: numeric
      prompt: "Ponderea întârzierii rămâne 10%. Restul de 90% se împarte între productivitate și profit. La ce pondere a productivității au B și D același scor? Scrie procentul ca număr întreg, de exemplu 45 pentru 45%."
      correctAnswer: 60
      tolerance: 0
      explanation: Dacă x este ponderea productivității pe scara 0–1, profitul are ponderea 0,90 − x. Scorul lui B este x + 0,50 × (0,90 − x) = 0,45 + 0,50x. D are mereu 0,75 pentru că toate utilitățile sale sunt 0,75. Egalând scorurile, obții x = 0,60, adică 60%.
    - id: p48
      type: multiple-choice
      prompt: Dacă productivitatea contează 58%, profitul 32% și întârzierea 10%, cine primește premiul?
      options:
        - {id: a, text: A}
        - {id: b, text: B}
        - {id: c, text: C}
        - {id: d, text: D}
      correctAnswer: d
      explanation: D obține 0,750, față de 0,740 pentru B. A obține 0,602, iar C obține 0,100.
```

```playable-quiz
quiz:
  id: management-simulare-examen-20
  title: Management — Simulare de examen
  description: 20 de întrebări din capitolele 1 și 2. Un singur răspuns corect la fiecare.
  mode: all-at-once
  questions:
    - id: q01
      type: multiple-choice
      prompt: "1. O echipă obține exact rezultatul stabilit, la calitatea cerută, dar consumă mai multe materiale decât era necesar. Cum a lucrat?"
      options:
        - {id: a, text: "Eficace și eficient."}
        - {id: b, text: "Eficace, dar ineficient."}
        - {id: c, text: "Ineficace, dar eficient."}
        - {id: d, text: "Ineficace și ineficient."}
      correctAnswer: b
      explanation: "Echipa a atins obiectivul, deci a fost eficace. Risipa de materiale indică ineficiență."

    - id: q02
      type: multiple-choice
      prompt: "2. O firmă își detaliază planul de producție și repartizează cantitățile de materii prime pe fiecare schimb al săptămânii următoare. Ce activitate desfășoară?"
      options:
        - {id: a, text: "Prognozare."}
        - {id: b, text: "Planificare strategică."}
        - {id: c, text: "Evaluarea rezultatelor."}
        - {id: d, text: "Programare."}
      correctAnswer: d
      explanation: "Programarea detaliază planurile pe perioade scurte, până la nivel de zi sau de schimb."

    - id: q03
      type: multiple-choice
      prompt: "3. Directorul explică presei poziția oficială a firmei privind retragerea unui produs. Ce rol exercită, potrivit lui Mintzberg?"
      options:
        - {id: a, text: "Purtător de cuvânt."}
        - {id: b, text: "Reprezentare."}
        - {id: c, text: "Diseminator."}
        - {id: d, text: "Negociator."}
      correctAnswer: a
      explanation: "Purtătorul de cuvânt comunică în numele firmei. Diseminatorul transmite informații în interiorul organizației."

    - id: q04
      type: multiple-choice
      prompt: "4. O firmă stabilește că venitul unei investiții poate fi de 120.000 lei cu o probabilitate de 60% sau de 70.000 lei cu o probabilitate de 40%. În ce condiții decide?"
      options:
        - {id: a, text: "În condiții de certitudine, deoarece cunoaște cele două valori."}
        - {id: b, text: "În condiții de incertitudine, deoarece rezultatul final este necunoscut."}
        - {id: c, text: "În condiții de risc, deoarece probabilitățile scenariilor sunt estimate."}
        - {id: d, text: "În condiții de certitudine, deoarece probabilitățile însumează 100%."}
      correctAnswer: c
      explanation: "Când sunt posibile mai multe scenarii și le poți atribui probabilități, decizia se ia în condiții de risc."

    - id: q05
      type: multiple-choice
      prompt: "5. Două echipe desfășoară activități pentru același obiectiv, dar au planuri separate și conducători diferiți. Ce principiu al lui Fayol este încălcat direct?"
      options:
        - {id: a, text: "Unitatea de direcție."}
        - {id: b, text: "Unitatea de comandă."}
        - {id: c, text: "Diviziunea muncii."}
        - {id: d, text: "Stabilitatea personalului."}
      correctAnswer: a
      explanation: "Unitatea de direcție cere un singur plan și un singur conducător pentru activitățile cu același obiectiv. Unitatea de comandă privește șeful de la care primește ordine angajatul."

    - id: q06
      type: multiple-choice
      prompt: "6. O firmă își propune să reducă rata retururilor de la 9% la 6% până la 30 iunie. Tinta este clară și relevantă. Ce verifică managerul când se uită la bugetul și personalul disponibil?"
      options:
        - {id: a, text: "Dacă obiectivul este specific."}
        - {id: b, text: "Dacă obiectivul este măsurabil."}
        - {id: c, text: "Dacă obiectivul este încadrat în timp."}
        - {id: d, text: "Dacă obiectivul este realizabil."}
      correctAnswer: d
      explanation: "Caracterul realizabil depinde de resursele, competențele și timpul pe care firma le are la dispoziție."

    - id: q07
      type: multiple-choice
      prompt: "7. Firma îmbunătățește condițiile de lucru și, separat, oferă angajaților mai multă responsabilitate. Cum clasifică Herzberg cele două măsuri, în această ordine?"
      options:
        - {id: a, text: "Factor motivator și factor igienic."}
        - {id: b, text: "Factor igienic și factor motivator."}
        - {id: c, text: "Doi factori motivatori."}
        - {id: d, text: "Doi factori igienici."}
      correctAnswer: b
      explanation: "Condițiile de lucru țin de factorii igienici. Responsabilitatea privește conținutul muncii și poate crea satisfacție."

    - id: q08
      type: multiple-choice
      prompt: "8. Directorul comercial stabilește pentru departamentul său ținta de a încheia șase contracte noi în acest an, ca parte a strategiei de extindere a firmei. Ce tip de obiectiv este, după nivelul managerial?"
      options:
        - {id: a, text: "Strategic."}
        - {id: b, text: "Operațional."}
        - {id: c, text: "Tactic."}
        - {id: d, text: "Individual."}
      correctAnswer: c
      explanation: "Obiectivele tactice transpun strategia în ținte la nivel de departament și sunt stabilite de managementul de mijloc."

    - id: q09
      type: multiple-choice
      prompt: "9. Care dintre următoarele perechi conține, în ordine, o resursă internă a firmei și un factor economic general din mediul extern?"
      options:
        - {id: a, text: "Concurenții și echipamentele firmei."}
        - {id: b, text: "Inflația și depozitul firmei."}
        - {id: c, text: "Furnizorii și rata șomajului."}
        - {id: d, text: "Utilajele firmei și rata dobânzii din economie."}
      correctAnswer: d
      explanation: "Utilajele sunt resurse materiale interne. Rata dobânzii ține de mediul economic extern."

    - id: q10
      type: multiple-choice
      prompt: "10. O firmă vinde echipamente doar clinicilor stomatologice mici și le oferă servicii adaptate nevoilor lor. Ce strategie competitivă descrie cel mai precis alegerea acestui segment restrâns?"
      options:
        - {id: a, text: "Focalizare."}
        - {id: b, text: "Dominare prin costuri la nivelul întregii piețe."}
        - {id: c, text: "Diferențiere pentru întreaga piață."}
        - {id: d, text: "Diversificarea activității în mai multe domenii."}
      correctAnswer: a
      explanation: "Focalizarea înseamnă concentrarea asupra unui segment restrâns. În segmentul ales, firma poate urmări diferențierea sau costuri mai mici."

    - id: q11
      type: multiple-choice
      prompt: "11. O fabrică respectă limitele de zgomot prevăzute de lege și schimbă voluntar traseul camioanelor ca să reducă zgomotul propriilor livrări. Ce nivel de implicare ilustrează măsura voluntară?"
      options:
        - {id: a, text: "Obligație socială."}
        - {id: b, text: "Sensibilitate socială."}
        - {id: c, text: "Responsabilitate socială."}
        - {id: d, text: "Obligație contractuală."}
      correctAnswer: c
      explanation: "Firma intervine voluntar asupra unei probleme care rezultă direct din activitatea ei. Respectarea limitei legale, luată separat, este obligație socială."

    - id: q12
      type: multiple-choice
      prompt: "12. În ordinea etapelor din suport, ce urmează după stabilirea variantelor decizionale posibile?"
      options:
        - {id: a, text: "Evaluarea rezultatelor."}
        - {id: b, text: "Stabilirea criteriilor și a obiectivelor decizionale."}
        - {id: c, text: "Implementarea variantei optime."}
        - {id: d, text: "Alegerea directă a variantei optime."}
      correctAnswer: b
      explanation: "După identificarea variantelor se stabilesc criteriile și obiectivele. Ele oferă baza pentru alegerea variantei optime."

    - id: q13
      type: multiple-choice
      prompt: "13. Ce caracteristică a modelului birocratic al lui Weber explică aplicarea aceleiași proceduri pentru toate persoanele aflate în situații similare?"
      options:
        - {id: a, text: "Unitatea de direcție."}
        - {id: b, text: "Separarea planificării de execuție."}
        - {id: c, text: "Evaluarea pe baza obiectivelor individuale."}
        - {id: d, text: "Caracterul impersonal al regulilor."}
      correctAnswer: d
      explanation: "Regulile impersonale se aplică în funcție de situație, indiferent de persoana vizată."

    - id: q14
      type: multiple-choice
      prompt: "14. O decizie identifică acțiunea, responsabilul și termenul, dar este luată după ce firma a pierdut contractul pe care încerca să îl salveze. Care cerință a fost încălcată direct?"
      options:
        - {id: a, text: "Oportunitatea deciziei."}
        - {id: b, text: "Autoritatea decidentului."}
        - {id: c, text: "Coordonarea cu alte decizii."}
        - {id: d, text: "Fundamentarea științifică."}
      correctAnswer: a
      explanation: "Oportunitatea înseamnă adoptarea deciziei la momentul potrivit, cât timp ea mai poate produce efectul urmărit."

    - id: q15
      type: multiple-choice
      prompt: "15. Un manager tratează munca drept o posibilă sursă de satisfacție și consideră că angajații pot învăța să-și asume responsabilități în condiții potrivite. Ce teorie ilustrează?"
      options:
        - {id: a, text: "Teoria X a lui McGregor."}
        - {id: b, text: "Teoria Z a lui Ouchi."}
        - {id: c, text: "Teoria Y a lui McGregor."}
        - {id: d, text: "Teoria ierarhiei nevoilor a lui Maslow."}
      correctAnswer: c
      explanation: "Teoria Y admite că oamenii se pot autocontrola și își pot asuma responsabilități dacă mediul de lucru permite asta."

    - id: q16
      type: multiple-choice
      prompt: "16. Într-o matrice decizională, la intersecția rândului «Furnizor B» cu coloana «Preț» apare 450 lei. Ce reprezintă suma?"
      options:
        - {id: a, text: "Varianta decizională."}
        - {id: b, text: "Consecința variantei B pentru criteriul preț."}
        - {id: c, text: "Ponderea criteriului preț."}
        - {id: d, text: "Utilitatea variantei B pentru criteriul preț."}
      correctAnswer: b
      explanation: "Furnizorul B este varianta, prețul este criteriul, iar 450 lei este valoarea concretă. Utilitatea este punctajul calculat ulterior."

    - id: q17
      type: multiple-choice
      prompt: "17. În ierarhia nevoilor lui Maslow, care categorie se află imediat înaintea nevoilor de stimă?"
      options:
        - {id: a, text: "Nevoile fiziologice."}
        - {id: b, text: "Nevoile de siguranță."}
        - {id: c, text: "Nevoile de autorealizare."}
        - {id: d, text: "Nevoile de apartenență."}
      correctAnswer: d
      explanation: "Ordinea de la bază spre vârf este fiziologice, siguranță, apartenență, stimă și autorealizare."

    - id: q18
      type: multiple-choice
      prompt: "18. Care situație ilustrează caracterul ciclic al managementului prin obiective?"
      options:
        - {id: a, text: "Rezultatele perioadei încheiate sunt analizate și folosite la stabilirea obiectivelor următoare."}
        - {id: b, text: "Obiectivele sunt fixate o singură dată pentru fiecare post."}
        - {id: c, text: "Se stabilesc țintele următoare înainte de analiza perioadei încheiate."}
        - {id: d, text: "Fiecare compartiment își stabilește obiectivele independent de obiectivele firmei."}
      correctAnswer: a
      explanation: "Evaluarea rezultatelor încheie un ciclu MPO și oferă informațiile de la care pornește ciclul următor."

    - id: q19
      type: multiple-choice
      prompt: "19. Care asociere între autor și viziunea asupra responsabilității sociale este corectă?"
      options:
        - {id: a, text: "Samuelson — maximizarea profitului ca singură responsabilitate a managementului."}
        - {id: b, text: "Friedman — abordarea socioeconomică."}
        - {id: c, text: "Keith Davis — responsabilitatea socială este legată de puterea socială a firmei."}
        - {id: d, text: "Friedman — firma trebuie să anticipeze problemele sociale care o afectează indirect."}
      correctAnswer: c
      explanation: "Davis leagă responsabilitatea de puterea socială. Friedman reprezintă abordarea clasică, iar Samuelson abordarea socioeconomică."

    - id: q20
      type: multiple-choice
      prompt: "20. Moderatorul cere participanților să propună cât mai multe soluții, le notează și amână evaluarea până după încheierea discuției. Ce regulă a tehnicii este ilustrată?"
      options:
        - {id: a, text: "La Philips 66, fiecare reprezentant prezintă punctul de vedere al grupului."}
        - {id: b, text: "În brainstorming, generarea ideilor se separă de evaluarea lor."}
        - {id: c, text: "La cutia cu idei, sugestiile se depun individual în scris."}
        - {id: d, text: "În brainstorming, moderatorul selectează cea mai bună idee pe măsură ce apar propunerile."}
      correctAnswer: b
      explanation: "În brainstorming, amânarea evaluării reduce inhibiția și permite ca o idee să declanșeze alte idei."
```
