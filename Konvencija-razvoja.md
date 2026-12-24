# Konvencije razvoja

## 1. Poimenovanje

Imena pišemo v angleščini ter naj bodo razumljiva, opisna in konsistentna.

| Element | Konvencija | Primer |
|---|---|---|
| Spremenljivke | camelCase | `userName` |
| Funkcije | camelCase | `getUserData` |
| Razredi | PascalCase | `UserManager` |
| Konstante | UPPER_SNAKE_CASE | `MAX_CONNECTIONS` |
| Datoteke | snake_case | `user_manager.cpp` |
| Direktoriji | snake_case | `user_management` |

## 2. Komentarji

- Komentarje pišemo v slovenščini.
- Komentarji morajo biti smiselni, kratki in jedrnati.
- Pojasnjujemo namen ali zahtevnejše dele implementacije.
- Izogibamo se komentarjem, ki zgolj ponavljajo kodo.
- Ob spremembi kode posodobimo tudi pripadajoče komentarje.

## 3. Formatiranje kode

- Uporabljamo zamik štirih presledkov.
- Skrbimo za pregledno in konsistentno strukturo kode.
- Odstranimo neuporabljeno kodo.
- Funkcije naj imajo jasno določeno odgovornost.
- Izogibamo se podvajanju kode.

## 4. Git branchi

Imena branchev pišemo v angleščini, z malimi črkami in vezaji.

Primeri:

- `feature/user-authentication`
- `fix/database-connection`
- `docs/update-readme`
- `refactor/user-service`

## 5. Commit sporočila

Uporabljamo Conventional Commits. Sporočila pišemo v slovenščini ter naj bodo kratka in opisna.

Primeri:

- `feat: add user authentication`
- `fix: resolve database connection error`
- `refactor: simplify user validation`
- `docs: update documentation`
- `test: add authentication tests`
- `chore: update dependencies`

## 6. Pull Requesti

- Vsako nalogo razvijamo na ločenem branchu.
- Spremembe združujemo v `main` izključno prek Pull Requestov.
- Uporabljamo pripravljen PR template.
- Pull Request povežemo z ustreznim issue-jem (`Closes #12`).
- Pred združitvijo mora spremembe pregledati vsaj en drug član ekipe.

## 7. GitHub Projects

Vse razvojne naloge vodimo prek GitHub Issues in GitHub Projects.

Uporabljamo naslednje statuse:

- **Todo** – naloga čaka na izvedbo.
- **In Progress** – naloga je v izvajanju.
- **In Review** – spremembe čakajo na pregled.
- **Done** – naloga je zaključena.

Vsaka naloga mora imeti jasen opis in dodeljenega odgovornega člana ekipe. Člani ekipe redno posodabljajo statuse svojih nalog.