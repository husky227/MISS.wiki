Taski na kolejne spotkanie - 31.03.2015:
- poszukać innych symulatorów
- zrobić przykładowy model w RoBOSS
- zrobić przykładową symulacje w RoBOSS
- zrobić wizję
- zrobić narzędzie do testowania/debugowania - mazemaker z jsonem do xmla

Jakiego symulatora potrzebujemy:
- możliwość podpięcia kontrolera
- robot musi widzieć ściany w zakresie jego 'wzroku'
- robot musi widzieć inne roboty w zakresie jego 'wzroku'
- możliwość zamodelowania robota - 4, ewentualnie 2 koła (nieskrętne)
- możliwość ustawienia dynamiki, kolizji
- możliwość ustawienia mapy 2d 
- wykrywanie kolizji

Przykładowe reguły które będziemy implementować:
- reguła prawej dłoni
- kto pierwszy ma przejść przez drzwi

Symulacja robota Capo

Jak to wygląda:
- robot ma cel - jakiś punkt (x, y)
- robot ma pozycje i kąt (x, y, alfa)
- wie gdzie są inne roboty [(x1, y1, alfa1), (x2, y2, alfa2)...]
- wie gdzie są ściany [(x, y), .....]

Przykładowe symulatory do sprawdzenia: Player Stage, Gatsebo, Microsoft Robotic Studio, googleit! robotic simulator