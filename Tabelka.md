

Polecenie | reStructuredText | Markdown
-- | -- | --
Nagłówek poziomu I | ============= (podkreślenie) | # tekst
Nagłówek poziomu II | ------------- (podkreślenie) | ## tekst
Nagłówek poziomu III | Nagłówek poziomu III + ~~~~~~~~~~~~~ | ### tekst
Nagłówek poziomu IV | Nagłówek poziomu IV + ^^^^^^^^^^^^^ | #### tekst
Akapit tekstowy | Tekst rozdzielony pustą linią | Tekst rozdzielony pustą linią
Akapit informacyjny - Note | .. note:: Treść | > **Note:** Treść
Akapit informacyjny - Tip | .. tip:: Treść | > **Tip:** Treść
Fragment kodu - liniowy | `Kod` znak ` na początku i końcu kodu | `Kod` znak ` na początku i końcu kodu
Fragment kodu - blokowy | .. code-block:: python \n   print("Hello") | ```python \n print("Hello") ```
Odnośnik wewnętrzny | :ref:`Sekcja | [Sekcja](#sekcja)
Odnośnik zewnętrzny | "`Tekst <https://adres>`"_ | "[Tekst] (https://adres)"
Lista numerowana | 1. Element | 1. Element
Lista wypunktowana | - Element | - Element lub * Element
Lista definicji | Termin \n   Definicja | **Termin** \n : Definicja
Obraz | .. image:: sciezka.jpg \n   :width: 300px \n   :align: center \n   :alt: Opis \n   :figcaption: Podpis | ![Opis](sciezka.jpg)
Tabela z danymi | ```+------+-------+ \n | Kol1
Lista zadań | Brak | - [x] Zadanie wykonane \n - [ ] Zadanie niewykonane