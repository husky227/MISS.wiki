Na następne zajęcia:
- Wykrywanie przyszłych kolizji z robotami 
- w przypadku kolizji pierwszeństwo ma robot po prawej (jedzie prosto lub się zatrzymuje, gdy nie ma innego wyjścia)
- robot ustępujący pierwszeństwa: losowanie jednego z uników z puli (pula: przyspieszenie, zwolnienie, cofanie, jazda po łuku w prawo, jazda po łuku w lewo (prędkość pozostaje normalna, losujemy prędkość kątową) oraz jeśli przed tym robotem już robiliśmy unik (bo liczymy to w każdym przebiegu pętli) to ostatni unik też jest w puli),
- sprawdzamy czy wylosowany unik nie prowadzi do kolizji - jeśli prowadzi, losujemy inny, jeśli żaden nie pomógł - zatrzymać robota.

- Zrobienie wizualizacji, co robot przewiduje (!!!!!)