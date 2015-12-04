# Dokumentacja robota budowanego na zajęcia z przedmiotu „Wstęp do robotyki” – semestr zimowy 2015/2016

**Konstruktorzy:**
* Piotr Kuc
* Jakub Pankiewicz

**Nazwa robota:**
**KAPSELEK**

##Konstrukcja mechaniczna

Robot został zbudowany z klocków Lego, w jego skład wchodzi kostka z mikroprocesorem Lego MINDSTORMS w wersji EV3, dwa serwomechanizmy niezależnie od siebie napędzające koła, a także trzy czujniki (koloru EV3 , światła NXT oraz podczerwieni EV3). Czujniki światła i koloru umieszczone są ciasno obok siebie, w przedniej części robota. Ponadto składa się on także z dwóch kół kulistych, umieszczonych z tyłu, przymocowanych do wertykalnie ustawionej kostki. 

###Koła

Zastosowano koła o dużym promieniu, aby zwiększyć prędkość liniową z jaką robot się porusza przy jeździe na wprost. Jedyne dostępne koła o dużym promieniu miały bardzo wąskie ogumienie, co powodowało znaczny uślizg robota w przypadku natychmiastowego zatrzymania obu silników. Podwojenie ilości kół znacznie zmniejszyło ten efekt (mimo że zwiększono w ogólności moment bezwładności robota).

###Umiejscowienie sterownika

Sterownik wraz z akumulatorami jest najcięższą częścią całego robota, więc konstrukcja zakładała, aby znajdował się on jak najbliżej osi napędzanych przez silniki kół.

###Zastosowane czujniki

Czujniki światła i koloru kontrolowały pozycję robota względem namalowanej linii na planszy. Przy zastosowaniu jednego czujnika, pisząc program, musielibyśmy wziąć pod uwagę fakt, że jeśli odczyt z czujnika wskazywałby na wartość równą średniej wartości koloru białego i czarnego, to nie mielibyśmy pewności czy koła robota znajdują się równolegle to toru jazdy czy pod pewnym kątem. Dlatego zastosowane zostały podwójne czujniki eliminującą tę niepewność. Znajdują się one blisko osi napędzanych przez silniki kół, ponieważ narażone były wtedy na mniejsze różnice w odczycie poziomu natężenia światła, co skutkowało tym, że łatwiej było dobrać współczynniki regulatora PID oraz cały robot był mniej podatny na zakłócenia związane ze zmianami poziomu natężenia światła (wysunięcie czujników do przodu zmniejszyłoby zakres stabilności robota oraz cały mechanizm reagowałby na przykład na chwilowy rzucony cień na planszę, przez któregoś uczestnika zawodów).

Zastosowano czujnik podczerwieni, ponieważ charakteryzuje się on dobrą rozdzielczością i można odczytać wartości z bardzo dobrą precyzją. Jest to element użyty w celu wykrycia przeszkody.

Poniżej zamieszczamy zdjęcia:


-[zdjęcie 1](https://drive.google.com/file/d/0BwejoKXvKDwBeDhFRGU5M2tCQ3M/view?usp=sharing)   
-[zdjęcie 2](https://drive.google.com/file/d/0BwejoKXvKDwBYU1YUXZiLTRhekE/view?usp=sharing)     
-[zdjęcie 3](https://drive.google.com/file/d/0BwejoKXvKDwBcFFfV3FFRlc0Vjg/view?usp=sharing)  
-[zdjęcie 4](https://drive.google.com/file/d/0BwejoKXvKDwBeThDSlEzTHR4UUU/view?usp=sharing)

##Program

Program został napisany w Pythonie. Głównym elementem algorytmu wykorzystywanym w programie jest regulacja jazdy robota po linii, za pomocą regulatora PID. Właściwości wyżej wymienionego regulatora są oczywiste. Po włączeniu programu na kostce, wymagany jest odczyt z planszy koloru czarnego i białego, wykorzystywany w dalszych obliczeniach. 

Każdy silnik jest sterowany oddzielnie na podstawie odczytów z czujników. Na podstawie odczytów z czujnika NXT (który znajduje się po prawej stronie) sterowany jest silnik prawy. Lewy silnik – na podstawie odczytów z czujnika EV3. Każdy z silników jest sterowany poprzez oddzielny regulator PID, którego wartości współczynników były dobierane metodą prób i błędów. 

Regulator PID oblicza poprawkę, która jest odejmowana od wartości domyślnej silnika. Jeżeli różnica pomiędzy aktualnymi odczytami z obu czujników, wynosi mniej niż ustalona ilość jednostek, to poprawka jest tylko odejmowana od domyślnej wartości silnika. Jeżeli odczyty znajdują się w przedziale 8 - 20 jednostek (sytuacja odpowiadająca łagodnemu skrętowi lub łukowi), wówczas poprawka jest podawana z 1,5-krotnym powiększeniem. Jeżeli natomiast, różnica ta jest większa od 20 jednostek, poprawka zwiększana jest 3 razy.

Interesującą kwestią jest zastosowanie 2 oddzielnych regulatorów PID dla poszczególnych silników. Taki sposób wykonania, wynika z chęci ustalenia jak najdokładniejszego toru jazdy, jaki powinien przyjąć linefollower. Jedną z głównych przyczyn zastosowania oddzielnego sterowania był fakt, iż wartości z czujników EV3 i NXT różniły się w znaczny sposób. Normalizowanie odczytów z NXT funkcją liniową, nie rozwiązało całkowicie problemu. Dlatego w algorytmie ograniczyliśmy w znaczny sposób mieszanie i porównywanie ze sobą odczytów z obu czujników jednocześnie. Korzystnym efektem było także uniezależnienie prędkości obrotowej silników względem siebie. 

W sytuacjach awaryjnych, jak jednorazowy, niepoprawny odczyt z czujników, nierównomierne rozłożenie światła na planszy albo zmiana warunków oświetlenia w zależności od pory dnia, stosujemy algorytmy awaryjne, umożliwiające robotowi odnalezienie czarnej linii oraz powrót na trasę.

Algorytm przewiduje także specjalne działanie w przypadku odnalezienia jakieś przeszkody na torze. Kiedy wartość z czujnika podczerwieni zmniejszy się do odpowiedniej wartości (tj. ok. 14 jednostek), robot wykonuje procedurę omijania przeszkody. Kiedy znajdzie z powrotem czarną linię, powraca do realizowania standardowego algorytmu zakładającego regulację PID.

[Schemat blokowy](https://drive.google.com/file/d/0B4YfUIpOEYJcX3o5NE95NHNWUTQ/view?usp=sharing)

[Kod źródłowy programu](https://drive.google.com/file/d/0B4YfUIpOEYJcT1BrMTVUU1BjY1k/view?usp=sharing)


#Rezultaty i przejazdy

Robot pokonuje łuki i zakręty pod kątem 45 stopni z bardzo dobrą precyzją, idealnie się trzyma toru, oscylacje po wyjściu z zakrętu są niewielkie i szybko tłumione przez regulator. W przypadku, kiedy regulator nie zdąży nakierować robota na tor (na przykład przy konieczności obrócenia robota o bardzo duży kąt - powyżej 90 stopni) i czujniki stracą kontakt z czarną linią, wykonywane są odpowiednie polecenia, w celu skorygowania toru jazdy. Brak możliwości obrotu czujnika podczerwieni powoduje, że robot pokonuje przeszkodę tylko o założonych rozmiarach. Można byłoby to zmienić w bardzo łatwy sposób, stosując czujnik ultradźwiękowy umieszczony z boku robota lub zastosować trzeci silnik i odpowiednią przekładnię do obrotu czujnika. Ze względu na znane rozmiary przeszkody, nie zastosowano tych metod, w celu ograniczenia masy całego robota. Z innych ulepszeń, można byłoby skorygować nieco samą budowę jednostki, w celu przesunięcia jeszcze bardziej środka ciężkości bliżej osi kół napędzanych, dzięki czemu jeszcze wyraźniej zostałyby ograniczone oscylacje robota.

A [tutaj](https://www.youtube.com/playlist?list=PLX5ue2SLsHSyDhuSfKje97lOrbXwd7Tsc) zamieszczamy filmy z przejazdu.
