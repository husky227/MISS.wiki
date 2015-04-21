== Cel projektu

Celem projektu jest stworzenie symulacji robotów poruszających się po pewnym ograniczonym świecie, których zachowanie będzie oparte na wybranych zasadach społecznych i/lub kulturowych. Aktualnie planowane jest wdrożenie dwóch reguł: tzw: „zasady prawej ręki” oraz przepuszczenie wyjeżdżających robotów przed wjazdem do pomieszczenia.


== Opis projektu

Spośród licznych symulatorów ruchu dostępnych w sieci zawęziliśmy listę do kilku (wymienione na końcu dokumentu), które spełniały nasze podstawowe wymagania tj. : 
 * możliwość podpięcia kontrolera
 * robot musi widzieć ściany w zakresie jego 'wzroku'
 * robot musi widzieć inne roboty w zakresie jego 'wzroku'
 * możliwość zamodelowania robota - 4, ewentualnie 2 koła (nieskrętne)
 * możliwość ustawienia dynamiki, kolizji
 * możliwość ustawienia mapy 2D
 * wykrywanie kolizji

Spośród tej listy po dyskusji całego zespołu zdecydowaliśmy się na zaproponowanie prowadzącemu wykonania tej symulacji przy pomocy Unreal Engine 4. Alternatywnym rozwiązaniem jest skorzystanie z gotowego środowiska do symulacji RoBOSS które zostało nam udostępnione i zaproponowane na pierwszym spotkaniu.

== Plan prac

 a) wykonanie przykładowego modelu robota, który posłuży nam do testów i późniejszej symulacji   
 b) wykonanie mapy ze ścianami oraz pomieszczeniami które umożliwią stosowanie się do wyżej wymienionej reguły   
 c) stworzenie pierwszej poglądowej symulacji z wykorzystaniem wcześniej stworzonych elementów która będzie nam służyła do testów w następnej części projektu   
 d) stworzenie algorytmu pozwalającego na implementację docelowych reguł robotom, oraz umożliwiającego analizę sytuacji i podejmowanie właściwych decyzji   
 e) ew. dodanie kolejnych funkcjonalności, ulepszenie algorytmów podejmowania decyzji itp   

== Podsumowanie

W związku z brakiem doświadczenia w podobnych projektach istnieje prawdopodobieństwo opóźnień, w szczególności na początku projektu, kiedy dużo czasu pochłania wdrożenie się w nowe technologie i zapoznanie z nieznanymi narzędziami. Jednakże projekt zapowiada się jako niezwykle satysfakcjonujący i ciekawy.



== Lista symulatorów:

 * Player Stage, 
 * Gatsebo, 
 * Microsoft Robotic Studio, 
 * googleit! robotic simulator, 
 * Simio, 
 * Mobs (http://robotics.ee.uwa.edu.au/mobs/), 
 * Webots 8, 
 * własna implementacja z wykorzystaniem Unreal Engine 4,
 * RoBOSS