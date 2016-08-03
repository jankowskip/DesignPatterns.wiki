###Rules
1. Zidentyfikuj fragmenty aplikacji które się zmieniają i oddziel je od tych które pozostają stale.
2. Poddawaj hermetyzacji to, co się zmienia
3. Skoncentruj się na tworzeniu interfejsów, a nie na implementacji.
4. Przekładaj kompozycje nad dziedziczenie.
5. Staraj się tworzyć projekty, w których obiekty są ze sobą luźno powiązane i, o ile to możliwe, nie oddziałują na siebie wzajemnie.
6. Klasy powinny być otwarte na rozbudowe, ale zamknięte na modyfikacje.
7. Uzależniaj kod od abstrakcji, a nie od klas rzeczywistych. (DIP Dependency Inversion Principle)
8. Ograniczenia interakcji / Prawo Demeter - rozmawiaj tylko z najbliższymi przyjaciółmi.
 Dla dowolnego obiektu wywołujemy metody które należą do:
 - samego obiektu.
 - obiektów przekazywanych jako argument metody.
 - dowolnego obiektu, który tworzy dana metoda.
 - dowolnego składnika danego obiektu.
9. Reguła Hollywood Nie dzwon do nas my zadzwonimy do ciebie (318) składniki wysokiego poziomu decydują o tym, kiedy i w jaki sposób skorzystają ze składników niższego poziomu.
10. Klasa powinna mieć tylko jeden powód do zmian
