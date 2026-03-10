# CookSafe AI - AI Safety Assistant

CookSafe AI este un instrument inteligent de suport bazat pe web, conceput pentru persoanele aflate in situatii de risc sau victime ale abuzului domestic. Sistemul utilizeaza o interfata duala pentru a oferi asistenta intr-un mod discret si securizat.

## Prezentare Generala

Aplicatia este proiectata sa functioneze in doua moduri principale pentru a proteja utilizatorul:
**Modul de Camuflaj**: O interfata de asistenta culinara care permite interactiuni aparent inofensive despre retete.
**Modul de Siguranta**: Activata automat la detectarea unor cuvinte cheie specifice asociate cu situatii de pericol sau distres.

## Functionalitati Principale

* **Detectie prin Cuvinte Cheie**: Sistemul monitorizeaza mesajele pentru indicatori de pericol prin scanare de termeni specifici, evitand predictiile subiective bazate pe sentimente.
* **Retrieval-Augmented Generation (RAG)**: Integreaza informatii factuale din surse oficiale (WHO, NCBI, The Hotline) pentru a oferi raspunsuri fundamentate pe protocoale de siguranta autoritare.
* **Servicii de Localizare Live**: Utilizarea functiei watchPosition permite actualizarea coordonatelor GPS in timp real pentru a identifica cele mai apropiate resurse verificate.
* **Actiuni de Urgenta Discrete**:
    * Generarea unui e-mail catre autoritati cu locatia GPS atasata.
    * Crearea unui mesaj WhatsApp cu cerere de ajutor si link de localizare.
    * Generarea unei liste de cumparaturi care ascunde un plan de siguranta complet.
    * Redirectionare instanta catre un site inofensiv prin functia de panica.



## Arhitectura Tehnica

Sistemul este construit pe o structura modulara:

| Componenta | Tehnologie | Rol |
| :--- | :--- | :--- |
| **Backend** | Python Flask | Rutarea mesajelor, procesarea AI si interogari SQL. |
| **Frontend** | HTML/JavaScript | Gestionarea interfetei, urmarirea GPS si actiuni vizuale. |
| **Baza de date** | SQLite | Stocarea resurselor verificate (ONG, Politie, Avocati). |
| **Modul AI** | OpenAI GPT-4o-mini | Evaluarea urgentei si generarea raspunsurilor contextuale. |
| **Modul Scraping** | Python | Colectarea datelor oficiale din surse guvernamentale. |



## Instalare si Configurare

1. **Instalarea Bibliotecilor**:
   Rulati urmatoarea comanda pentru a instala dependentele Python:
   `pip install flask flask-cors openai requests beautifulsoup4`

2. **Configurarea API**:
   Adaugati cheia dumneavoastra OpenAI in variabila dedicata din `app.py`.

3. **Pregatirea Datelor**:
   * Executati `scraper.py` pentru a genera baza de cunostinte `scraped_knowledge.txt`.
   * [Asigurati-va ca `safety_resources.db` este initializata prin rularea `app.py`.

4. **Pornirea Serverului**:
   Executati `python app.py` pentru a lansa aplicatia local.

## Note de Siguranta si Confidentialitate

Interfata este conceputa sa mimeze un asistent de gatit pentru a minimiza riscul ca un agresor sa identifice scopul real al instrumentului. Mesajele sensibile pot fi sterse imediat prin activarea modului de curatare de urgenta. Designul prioritizeaza siguranta, intimitatea si realismul.

---

Acest proiect este un prototip tehnic. In situatii de urgenta reala, contactati intotdeauna autoritatile locale.
