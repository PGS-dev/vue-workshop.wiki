## Tworzenie i rejestrowanie komponentów.
	

### Zadanie 1:

* 	Utwórz komponent **MyButton** jako funkcjonalny komponent. Wykorzystując poznane opcje w komponentach funkcjonalnych, przekaż listenery, atrybuty i klasy do root elementu tego komponentu jakim powinien być <button>. Dodaj **props** np. label i przekaż mu z poziomu **parenta** value: "Zapisz". Wykorzystaj swój komponenty na widoku dodawania nowego pracownika. Utwórz **computed properties**, który będzie walidował zawartość formularza (wszystkie pola) i zwracał typ Boolean. Następnie za pomocą tego **computed properties**, dodawaj bądź usuwaj atrybut **disabled** z komponentu **MyButton**

### Zadanie 1:

* 	Utwórz komponent **ClearButton**, jako normalny komponent SFC (*.vue). Wewnątrz komponenty na natywny listener @click (v-on:click) na tym przycisku, wyemituj do parenta event np. onClick, nastepnie na poziomie parenta (w formularzu), nasłuchując na customowy event onClick, wyczyść dane całego formularza.