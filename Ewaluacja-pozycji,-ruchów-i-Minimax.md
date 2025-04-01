# Minimax
Ze względu na wymagania zadania silnik używa algorytmu Minimax z przycinaniem alfa-beta. Ponieważ ten algorytm sam w sobie nie jest zbyt szybki (chociaż przycinanie bardzo dużo pomaga), dodałem również kilka innych algorytmów, które są typowo stosowane w silnikach szachowych.

### Iterative Deepening
Szukanie z pogłębianiem (iterative deepening) polega na szukaniu w pętli i zwiększaniu głębi za każdym razem, pilnując czas (żeby nie wykroczyć poza maksymalny określony czas na przeszukanie ruchów). Nie mam pojęcia z jakiego powodu jest to szybsze niż zwykłe szukanie, ale poprawia to szybkość wykonywanego przeszukiwania, więc postanowiłem to dodać.

### Move ordering
Ruchy są sortowane od "najlepszych" do "najgorszych". Jakość ruchu jest jedynie szacowana (przez ewaluator ruchu, opisany w dalszej części tej strony), ponieważ faktyczna analiza ruchu wymagałaby analizy ruchów kolejnych, czyli dokładnie tego w czym sortowanie miałoby pomóc.

### Aspiration windows
Polega na tworzeniu mniejszych okien alfy i bety podczas wykonywania szukania. Ogranicza to dozwolony wynik ruchu, przez co słabsze ruchy mogą być szybciej usuwane.

### Late Move Reduction
Zmniejsza głębię jeśli nie ma potrzeby szukać pełnej głębi

### Quiescence search
Poprawia jakość ruchów wykonywanych przez silnik poprzez przedłużanie głębi w przypadku "głośnych" ruchów (zbicie i promocja piona). Pozwala to na usuwanie efektu horyzontu, kiedy silnik nie widzi jaki ruch nastąpi ponieważ jest to tuż za jego polem widzenia.

# Ewaluacja ruchu
Ruchy są ewaluowane na podstawie kilku standardowych algorytmów, opisanych poniżej.

### MVV LVA
MVV LVA (Most valuable victim, least valuable attacker) to sposób analizowania zbicia na podstawie rodzaju figury zbitej i zbijającej. W istocie - im słabsza figura zbije im lepszą figurę, tym lepiej.

### Transposition Table
Zbiera poprzednio dobre ruchy i dodaje im bonus, jeśli pojawiają się one znowu podczas szukania. Są trzy rodzaje ruchu:
- `NodeType::PV` - ruch najlepszej linii silnikowej
- `NodeType::Cut` - ruch odcięcia beta
- `NodeType::All` - pozostały ruch

### Bonusy
Przydzielane są bonusy za szacha, promocję piona, roszadę oraz wczesne rozwinięcie pionków.

### Position Table
Przydzielany jest bonus, który jest bazowany na pozycji figury (Piece-Square tables, opisane niżej).

### Killer-move heurtistic
Podobne do Transposition Table, najlepszy ruch który nie jest zbiciem.

# Ewaluacja pozycji
### Materiał
Zliczana jest suma materiału, który mają gracze.

### Pozycje pionków
Oceniana jest ogólna pozycja pionków poprzez nakładanie kar za puste kolumny oraz wiele pionków na jednej kolumnie.

### Mobilność figur
Sprawdzana jest mobilność (ilość legalnych ruchów) figur danego koloru. Do tego wykorzystywany jest mobility_cache oraz kontrola, opisana w innej części dokumentacji.

### Bezpieczeństwo figur
Zliczana jest ilość atakujących figur przeciwnika na każdą z figur, im więcej tym gorzej

### Pozycjonowanie figur
Na podstawie Piece-Square tables (tabel pozycji) przydzielane są bonusy lub kary, w zależności od pozycji figury. Dla przykładu pionki dostają bonus za kontrolę centrum lub bycie blisko promocji, lecz karę za bycie na pozycji startowej.

### Bezpieczeństwo króla
Bezpieczeństwo króla jest oceniane na podstawie kilku czynników:
- Zasłona pionowa - bonus za ilość pionków dookoła króla
- Burza pionów - kara za ilość wysuniętych pionów przeciwnika w okolicy króla
- Mobilność wirtualna - kara za ilość ruchów, które hetman mógłby zrobić na miejscu króla (im więcejm, tym bardziej otwarta jest pozycja króla)
- Ataki na króla - kara za ilość ataków na króla lub pola bezpośrednio dookoła niego
- Wartość pozycji - oceniania na podstawie następującego równania
```math
\text{value} = 5.0 \times \frac{\log_{10} \left( 64.0 - 0.5 \times \text{shift}^{1.15} \right)}{\log_{10}(64.0)} - 3.5
```
gdzie shift to przesunięcie pola względem początku pozycji (ilość zer końcowych podczas zapisu pozycji jako `u64`)

Ostatecznie wynik jest skalowany na potencjał ataku, czyli ilość figur (goniec, skoczek, wieża, hetman) przeciwnika. W ten sposób im mniej figur ma przeciwnik, tym mniejszy wpływ ma bezpieczeństwo króla