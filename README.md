# Dyżury EKOS na telefonie z Androidem

*Instrukcja dla uczniów – aktualna wersja aplikacji*

## Co to jest

**Dyżury EKOS** to aplikacja na Androida do obsługi dyżurów szkolnych. Przygotował ją **Paweł Szuszczyński**, uczeń szkoły, w ramach zajęć dodatkowych z informatyki. Aplikacja korzysta z tego samego systemu co strona dyżurowa, więc **loguje się tym samym loginem i hasłem**. W aplikacji możesz:

- zobaczyć swój najbliższy dyżur i historię dyżurów,
- zaakceptować dyżur i oznaczyć go jako wykonany,
- ustawić **godziny zakończenia zajęć** na kolejne dni tygodnia,
- **przekazać dyżur** koledze lub koleżance i odpowiadać na prośby o zastępstwo,
- włączyć **własne przypomnienia** o dyżurze.

Aplikacja jest dla Androida. Na iPhonie korzystaj ze strony dyżurowej w przeglądarce.

## Instalacja

Aplikacji nie ma w Google Play, więc instaluje się ją z plików udostępnionych w serwisie GitHub.

1. Na telefonie otwórz stronę najnowszego wydania:  
   https://github.com/MrPabloooo/DyzuryEkosVersionControl/releases/latest  
   (albo zeskanuj kod poniżej).
2. Przewiń do części **Assets** i pobierz plik z rozszerzeniem `.apk`.
3. Otwórz pobrany plik. Android zapyta, czy zezwolić przeglądarce lub menedżerowi plików na instalowanie aplikacji z nieznanych źródeł – zezwól **tylko na tę jedną instalację**. Jeśli pojawi się ostrzeżenie systemu zabezpieczeń, wybierz instalację mimo to.
4. Po instalacji uruchom aplikację **Dyżury EKOS**.

<p align="center">
  <img src="docs/img/qr_github.png" alt="Kod QR do strony z najnowszą wersją aplikacji" width="160">
</p>

> [!WARNING]
> **Aktualizacje**  
> Aplikacja nie aktualizuje się sama. Gdy pojawi się nowsza wersja, pobierz jej plik `.apk` z tej samej strony ([lista wydań](https://github.com/MrPabloooo/DyzuryEkosVersionControl/releases)) i zainstaluj go na starej. Jeśli instalacja się nie uda, odinstaluj starą wersję i zainstaluj nową od początku.

## Logowanie

Wpisz **login** i **hasło** do strony dyżurowej i dotknij **„Zaloguj się”**. Gdy nie pamiętasz hasła lub loginu, użyj odnośników **„Resetuj hasło”** i **„Nie pamiętam loginu”**. Po zalogowaniu aplikacja pamięta Cię na tym telefonie, dopóki sam się nie wylogujesz (w **Ustawieniach**).

| <img src="docs/img/a_logowanie.jpg" alt="Ekran logowania" width="220"> | <img src="docs/img/a_dyzur_utworzony.jpg" alt="Nowy dyżur do zaakceptowania" width="220"> | <img src="docs/img/a_dyzur_zaakceptowany.jpg" alt="Dyżur zaakceptowany" width="220"> |
| :---: | :---: | :---: |
| Logowanie | Nowy dyżur: do zaakceptowania | Dyżur zaakceptowany |

## Ekran „Dyżury”

Na górze widzisz swój **najbliższy dyżur**: w kółku numer sali, obok dzień tygodnia, godzina rozpoczęcia dyżuru (początek przerwy) oraz napis *Dzisiaj* lub *Jutro*. Po prawej jest **status** dyżuru.

- **Utworzony** – dyżur został Ci przydzielony. Dotknij **„Zaakceptuj”**, żeby go potwierdzić.
- **Zaakceptowany** – dostępne są dwa przyciski: **„Wykonano”**, gdy dyżur masz za sobą, oraz **„Przekaż”**, gdy nie możesz go pełnić (patrz niżej). Gdy dyżur jest dopiero w przyszłości, **„Wykonano”** jest szary i nieaktywny.

Pod dyżurem znajduje się skrót **Historia**, a niżej lista godzin zakończenia zajęć.

## Godziny zakończenia zajęć

**To ważne ustawienie.** Na jego podstawie system dopasowuje Twój dyżur do przerwy, w której kończysz lekcje. Dla każdego dnia (poniedziałek–piątek) ustaw godzinę, o której kończy się Twój ostatni lekcyjny blok:

1. Dotknij godziny przy wybranym dniu. Wysunie się lista.
2. Wybierz godzinę, przewijając listę. W dniach, w których nie możesz pełnić dyżuru (np. basen, nieobecność), wybierz **„Basen/Nieobecność”**.
3. Dotknij **„Zatwierdź”**, a po ustawieniu wszystkich dni **„Zapisz zmiany”** na dole ekranu.

**Zaktualizuj godziny na początku każdego trymestru i zawsze, gdy zmieni się Twój plan.** Nieaktualna godzina może oznaczać dyżur w nieodpowiednim czasie.

<p align="center">
  <img src="docs/img/a_godzina.jpg" alt="Wybór godziny zakończenia zajęć" width="260"><br>
  <sub>Wybór godziny zakończenia zajęć</sub>
</p>

## Przekazanie dyżuru

Gdy nie możesz pełnić dyżuru, możesz przekazać go innej osobie:

1. Przy zaakceptowanym dyżurze dotknij **„Przekaż”**.
2. Na liście widać uczniów, którzy zgłosili chęć zastępstw (**Status ochotnika**). Przy wybranej osobie dotknij **„Przekaż”**.
3. Ta osoba dostaje **prośbę o zastępstwo** i może ją przyjąć lub odrzucić. Dopóki jej nie przyjmie, dyżur nadal jest Twój.

Po przyjęciu dyżur przechodzi na osobę zastępującą.

Jeśli sam chcesz zastępować innych, włącz w **Ustawieniach** opcję **„Status Ochotnika”**. Pojawisz się wtedy na listach innych uczniów. Wyłączysz ją w każdej chwili.

<p align="center">
  <img src="docs/img/a_przekaz.jpg" alt="Lista osób do przekazania dyżuru" width="260"><br>
  <sub>Wybór osoby do przekazania</sub>
</p>

## Historia

Zakładka z ikoną listy pokazuje wszystkie Twoje dyżury, od najnowszych. Każdy wpis ma numer sali, dzień, godzinę, datę i status: **Wykonany**, **Niewykonany**, **Nieobecny** i inne. U góry są filtry (**„Wszystkie”**, **„Wykonane”**, **„Zaakceptowane”** i kolejne – listę filtrów można przewinąć w bok), a najbliższy dyżur ma tu te same przyciski co na ekranie głównym.

| <img src="docs/img/a_historia.jpg" alt="Historia dyżurów" width="240"> | <img src="docs/img/a_historia_wykonane.jpg" alt="Historia z filtrem Wykonane" width="240"> |
| :---: | :---: |
| Historia dyżurów | Filtr „Wykonane” |

## Ustawienia i powiadomienia

W zakładce z ikoną zębatki znajdziesz:

- swoje dane (imię, nazwisko, numer ID),
- **„Status Ochotnika”** – zgłaszanie chęci do zastępstw w dyżurach,
- **„Wyloguj się”** – wylogowanie z tego urządzenia,
- **Powiadomienia** z osobnymi przełącznikami:
  - **„Powiadomienia systemowe”** – włącza i wyłącza wszystkie,
  - **„Nowe dyżury”** – powiadomienie po przydzieleniu nowego dyżuru,
  - **„Dzień przed dyżurem”** – przypomnienie o 16:00 dzień wcześniej,
  - **„15 min przed dyżurem”**,
  - **„W momencie rozpoczęcia dyżuru”**,
- **„O Dyżury Ekos”** – informacje o aplikacji i jej wersji.

<p align="center">
  <img src="docs/img/a_ustawienia.jpg" alt="Ustawienia aplikacji" width="260"><br>
  <sub>Ustawienia</sub>
</p>

> [!NOTE]
> **Dwa rodzaje przypomnień – wybierz jedno**  
> Strona dyżurowa ma osobne przypomnienia przez aplikację **ntfy**. Jeśli włączysz zarówno przypomnienia w tej aplikacji, jak i ntfy, o tym samym dyżurze dostaniesz powiadomienie dwa razy. Wystarczy jedno z nich.

## Gdy coś nie działa

| Problem | Co zrobić |
| --- | --- |
| Nie da się zainstalować pliku | Zezwól na instalację z nieznanych źródeł dla przeglądarki lub menedżera plików, z którego otwierasz plik `.apk` (Ustawienia telefonu → Aplikacje lub Bezpieczeństwo). |
| Nie mogę się zalogować | Sprawdź, czy ten sam login i hasło działają na stronie. Jeśli nie, użyj **„Resetuj hasło”**. |
| Dyżur jest na stronie, a w aplikacji go nie ma | Aplikacja odświeża dane co jakiś czas. Zamknij ją i otwórz ponownie albo sprawdź połączenie z internetem. |
| Nie przychodzą przypomnienia | W ustawieniach Androida dla aplikacji **Dyżury EKOS**: zezwól na powiadomienia, wyłącz ograniczenia baterii (tryb *Bez ograniczeń*) i, jeśli telefon o to prosi, zezwól na *alarmy i przypomnienia*. Sprawdź też, czy przełączniki w ustawieniach aplikacji są włączone. |
| Dyżur jest o złej porze | Zaktualizuj **godziny zakończenia zajęć** na głównym ekranie i zapisz zmiany. |

---

*Błędy i pomysły zgłaszaj nauczycielowi informatyki lub autorowi aplikacji, Pawłowi Szuszczyńskiemu. Przy zgłoszeniu podaj wersję aplikacji (Ustawienia → „O Dyżury Ekos”) i opisz, co zrobiłeś(-aś) przed błędem.*
