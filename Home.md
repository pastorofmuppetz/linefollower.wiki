# Dokumentacja robota budowanego na zajęcia z przedmiotu „Wstęp do robotyki” – semestr zimowy 2015/2016

**Konstruktorzy:**
* Piotr Kuc
* Jakub Pankiewicz

**Nazwa robota:**
**KAPSELEK**

##Konstrukcja mechaniczna

Robot zbudowany jest w sposób prosty, w jego skład wchodzi kostka z mikroprocesorem Lego MINDSTORMS w wersji EV3, dwa serwomechanizmy niezależnie napędzające dwa koła, a także trzy czujniki (koloru EV3 , światła NXT oraz podczerwieni EV3). Czujniki światła i koloru umieszczone są ciasno obok siebie, w przedniej części robota, zaś  Ponadto składa się on także z dwóch kół kulistych, umieszczonych z tyłu, przymocowanych do wertykalnie ustawionej kostki. Jego wadą jest umieszczenie środka ciężkości, za osią kół napędzanych, co niewątpliwie sprawia iż może wpadać w większe oscylacje niż jego konkurenci. 

###Koła

Zastosowano koła o dużym promieniu, aby zwiększyć prędkość liniową z jaką robot się porusza przy jeździe na wprost. Jedyne dostępne koła o dużym promieniu miały bardzo wąskie ogumienie, co powodowało znaczny uślizg robota w przypadku natychmiastowego zatrzymania obu silników. Podwojenie ilości kół znacznie zmniejszyło ten efekt (mimo że zwiększono w ogólności moment bezwładności robota).

###Umiejscowienie sterownika

Sterownik wraz z akumulatorami jest najcięższą częścią całego robota, więc konstrukcja zakładała, aby znajdował się on jak najbliżej osi napędzanych przez silniki kół.

###Zastosowane czujniki

Dwa pierwsze czujniki kontrolowały pozycję robota względem namalowanej lini na planszy. Przy zastosowaniu jednego czujnika, pisząc program, musielibyśmy wziąć pod uwagę fakt, że jeśli odczyt z tego jednego czujnika wskazuje na wartość równą średniej wartości koloru białego i czarnego, to nie mamy pewności czy koła robota znajdują się równolegle to toru jazdy czy na przykład pod kątem 60 stopni czy nawet 90 stopni w stosunku do toru. Dlatego zastosowane zostały podwójne czujniki eliminującą tę niepewność. Znajdują się one blisko osi napędzanych przez silniki kół, ponieważ narażone były wtedy na mniejsze różnice w odczycie poziomu natężenia światła, co skutkowało tym, że łatwiej było dobrać współczynniki regulatora PID oraz cały robot był mniej podatny na zakłócenia związane ze zmianami poziomu natężenia światła (wysunięcie czujników do przodu zmniejszyłby zakres stabilności robota oraz cały mechanizm reagowałby na przykład na chwilowy rzucony cień na planszę, przez któregoś uczestnika zawodów).

Poniżej zamieszczamy zdjęcia:


-[zdjęcie 1](https://drive.google.com/file/d/0BwejoKXvKDwBeDhFRGU5M2tCQ3M/view?usp=sharing)   
-[zdjęcie 2](https://drive.google.com/file/d/0BwejoKXvKDwBYU1YUXZiLTRhekE/view?usp=sharing)     
-[zdjęcie 3](https://drive.google.com/file/d/0BwejoKXvKDwBcFFfV3FFRlc0Vjg/view?usp=sharing)  
-[zdjęcie 4](https://drive.google.com/file/d/0BwejoKXvKDwBeThDSlEzTHR4UUU/view?usp=sharing)

##Program

Programujemy w Pythonie. Głównym algorytmem wykorzystywanym w programie jest regulacja jazdy robota po linii, za pomocą regulatora PID. Nie będziemy się rozpisywać na temat właściwości wyżej wymienionego regulatora. Po włączeniu programu na kostce, wymagany jest odczyt kolorów z planszy. Na jego podstawie algorytm dostosowuje sposób swojego działania, a także wykonywanie ewentuanych warunków, w sytuacjach granicznych.  

Każdy silnik jest sterowany oddzielnie na podstawie odczytów z czujników. Na podstawie odczytów z czujnika NXT (który znajduje się po prawej stronie) sterowany jest silnik prawy. Lewy silnik – na podstawie odczytów z czujnika EV3. 

Regulator PID wylicza nam poprawkę podawaną do wartości domyślnej silnika. Jeżeli różnica pomiędzy aktualnym odczytem z czujnika,a średnią arytmetyczną odczytanych na początku wartości białej części planszy i czarnej linii, wynosi mniej niż ustalona ilość jednostek, to poprawka jest odejmowana od domyślnej wartości silnika powiększona 1,5-krotnie. Jeżeli układ wpada w przedział pomiędzy, dla naszego algorytmu 8 a 20 jednostkami (sytuacja odpowiadająca delikatnemu skrętowi lub łukowi), wówczas poprawka jest podawana z 3-krotnym powiększeniem. Jeżeli natomiast, różnica między chwilowym odczytem, a przytaczaną już średnią, jest większa od 20 jednostek, poprawka zwiększana jest 6 razy i wówczas odejmowana. W naszym algorytmie ważne jest to, że odczyt z czujnika światła NXT jest normalizowany do wartości podobnych do tych, przyjmowanych przez czujnik koloru EV3. Dzięki temu regulacja na obu silnikach jest proporcjonalna względem siebie. W sytuacjach awaryjnych, jak jednorazowy, niepoprawny odczyt z czujników,nierównomierne rozłożenie światła na planszy albo zmiana warunków oświetlenia w zależności od pory dnia, stosujemy algorytmy awaryjne, umożliwiające robotowi powrót na trasę.

Interesującą kwestią w programie napisanym, przez nas, jest zastosowanie 2 oddzielnych regulatorów PID, dla poszczególnych silników. Taki sposób wykonania, wynika z chęci ustalenia jak najdokładniejszego toru jazdy, jaki powinien przyjąć linefollower. Wpływ na to ma również niedoskonałość normalizacji odczytu czujnika NXT względem czujnika koloru EV3 oraz uniezależnienie prędkości obrotowej silników względem siebie.

Oddzielne sterowanie zastosowano z dwóch powodów. Jednym z nich był fakt, że czujniki nie znajdowały się idealnie na środku osi robota. Problem polega na tym, że podczas obrotu robota o pewien kąt przez t milisekund, czujniki powinny zmienić swój kąt w stosunku do toru o pewien kąt α, natomiast przy obrocie w drugą stronę przy takich samych parametrach, kąt obrotu czujników mógłby być większy lub mniejszy. Oddzielne sterowanie każdego z kół eliminuje w znaczny sposób to zjawisko.

Drugim powodem był fakt, iż wartości z czujnika EV3 i NXT różniły się w znaczny sposób (przy odczycie koloru białego: EV3 – ok. 55, NXT – ok. 578; koloru czarnego: EV3 – ok. 6, NXT – ok. 320). Normalizowanie odczytów z NXT funkcją liniową, nie rozwiązało całkowicie problemu (działanie algorytmu było wrażliwe na pobrane przed rozpoczęciem jazdy wartości koloru białego i czarnego oraz na poziom oświetlenia planszy). Dlatego w algorytmie ograniczyliśmy w znaczny sposób mieszanie i porównywanie odczytów z obu czujników jednocześnie.

##Szczegółowy algorytm

Wynik obliczenia regulatora PID jest mnożony przez pewną stałą, a następnie odejmowany od maksymalnej prędkości silnika (300 jednostek tj. ok. 56% maksymalnej prędkości kątowej silników). Wartość stałej zależy od tego jak bardzo trzeba skorygować tor jazdy robota – jeśli wymagana jest duża zmiana– stała ta jest duża, jeśli niewielka – wartość współczynnika maleje.

Oprócz tego zastosowano funkcje awaryjne, w przypadku zgubienia przez robota toru. Sprawdzają one, który czujnik był jako ostatni w pełni na czarnej linii i w tę właśnie stronę obraca robota, aby odnalazł linię, po której ma jechać.

Algorytm przewiduje także specjalne działanie w przypadku odnalezienia jakieś przeszkody na torze. Kiedy wartość z czujnika podczerwieni zmniejszy się do odpowiedniej wartości (tj. ok. 14 jednostek), robot obraca się w jedną stronę o 90 stopni, następnie jedzie przez ok. 1 sekundy z pełną szybkością, obraca się w drugą stronę o 90 stopniu, jedzie z pełną szybkością przez ok. 3 sekund, obraca się jeszcze raz w tę samą stronę co poprzednio i jedzie już z prędkością nieco mniejszą, aż do momentu odnalezienia z powrotem czarnej lini. Dalej realizowany jest standardowy algorytm zakładający regulację regulatorami PID.

#Rezultaty i przejazdy

Robot pokonuje łuki i zakręty pod kątem ostrym stopni z bardzo dobrą precyzją, idealnie się trzyma toru, oscylacje po wyjściu z zakrętu są niewielkie i szybko tłumione przez regulator. W przypadku, kiedy regulator nie zdąży nakierować robota na tor (na przykład przy konieczności obrócenia robota o bardzo duży kąt - powyżej 90 stopni) i czujniki stracą kontakt z czarną linią, wykonywane są odpowiednie polecenia, w celu skorygowania toru jazdy. Brak możliwości obrotu czujnika podczerwieni powoduje, że robot pokonuje przeszkodę tylko o założonych rozmiarach. Można byłoby to zmienić w bardzo łatwy sposób, stosując czujnik ultradźwiękowy umieszony z boku robota lub zastosować trzeci silnik i odpowiednią przekładnię do obrotu. Ze względu na znane rozmiary przeszkody, nie zastosowano tych metod, w celu ograniczenia masy całego robota. Z innych ulepszeń, można byłoby skorygować nieco samą budowę jednostki, w celu przesunięcia środka ciężkości bliżej osi kół napędzanych, dzięki czemu jeszcze wyraźniej zostałyby ograniczone oscylacje robota.

A [tutaj](https://www.youtube.com/playlist?list=PLX5ue2SLsHSyDhuSfKje97lOrbXwd7Tsc) zamieszczamy filmy z przejazdu



