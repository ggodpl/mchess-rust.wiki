Po wykonaniu ruchu, generowane są tabele kontroli i tabele związań. 

### Tabele związań i kontroli

Tabele kontroli zawierają ataki (`ControlType::Attack`), obronę (`ControlType::Defend`) oraz zwykłą kontrolę pola (`CnotrolType::Control`). Do tego istnieją trzy rodzaje zagrożenia:
- `ControlThreat::All` - potencjalny ruch oraz zagrożenie, wykorzystywany przy wszystkich figurach poza pionem
- `ControlThreat::Threatning` - pola ataku pionów (na boki, po skosie)
- `ControlThreat::PotentialMove` - potencjalny ruch pionka (jeden lub dwa posunięcia do przodu)
Rozróżnienie rodzaju zagrożenia jest potrzebne podczas określania ruchów blokujących, o których będzie więcej informacji za chwilę.

Tabele związań są trójwymiarową tablicą, która posiada wszystkie związania dla danej pozycji. Związanie przechowuje informacje o kolorze figury wiążącej, o kierunku związania oraz o tym, czy związanie jest fantomowe. Związania są przechowywane w celu uniknięcia robienia ruchu jako sposobu sprawdzania szacha.

Podczas sprawdzania dostępnych ruchów, sprawdzana jest równoległość wektora związania do wektora ruchu.

#### Związanie fantomowe
Zwiazania fantomowe to związania, które nie są w istocie związaniem bezwarunkowym, ale przechodzą przez figurę, która może zostać zbita w przelocie. Pozwala to na sprawdzanie czy bicie w przelocie jest możliwe bez potrzeby sprawdzania tego ruchu.

Na poniższym zdjęciu strzałka symbolizuje związanie fantomowe, pozycja podobna do pozycji znalezionej podczas testowania `perft`

![image](https://github.com/user-attachments/assets/c9abb11e-3941-47af-9705-72906dac19c1)

### Ruchy blokujące
Ruchy blokujące to kolejny sposób na ominięcie wykonywania ruchu podczas sprawdzania jego prawidlowości. Kiedy figura kierunkowa (goniec, wieża lub hetman) znajdzie króla w swoich kontrolowanych polach (szach), oznacza wszystkie pola w tym kierunku jako pola blokujące (w tym swoją własną pozycję). Dowolny ruch (nie związaną) figurą, inną niż król, jest prawidłowym ruchem, podczas kiedy wszystkie inne nie są. 
Do tego jest wykorzystywany poziom zagrożenia. W celu uniknięcia generacji dostępnych ruchów dla figury, użyłem kontrolowanych pól. Dla wszystkich figur, poza pionem, wszystkie kontrolowane pola są przy okazji prawidłowym ruchem. Ponieważ nie jest tak w przypadku pionów, należy rozwiązać ten problem poprzez rozdzielanie na podstawie rodzaju ruchu: `ControlThreat::Threatning` w przypadku bicia lub en passant, w każdym innym przypadku `ControlThreat::PotentialMove`.

Na zielono: `ControlThreat::PotentialMove`, na czerwono `ControlThreat::Threatning`

![image](https://github.com/user-attachments/assets/5cd33ac7-ff44-42df-9c45-2d29843b953b)
