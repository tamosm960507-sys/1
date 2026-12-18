# Tamana – IT Operations Portfolio

En statisk, tvåspråkig portfolio byggd med HTML, CSS och JavaScript. Den är avsedd för GitHub Pages och innehåller separata sidor.

## Innehåll

- `index.html` – startsida
- `about.html` – om mig
- `skills.html` – kompetensområden
- `projects.html` – projektmallar
- `education.html` – utbildning
- `contact.html` – kontakt
- `project-details/` – tre separata projektdetaljsidor
- `css/style.css` – gemensam design
- `js/language.js` – svenska och engelska texter
- `js/main.js` – navigation, språkval och animationer
- `js/theme.js` – mörkt/ljust tema

## Anpassa innan publicering

1. Kontrollera namn, telefonnummer och e-post i `contact.html`.
2. Lägg till din riktiga utbildningsanordnare, kurser och datum i `education.html`.
3. På `skills.html`: ta bort teknikområden du inte har studerat och skriv din verkliga nivå. Lägg inte till påhittade nivåer.
4. På `projects.html` och sidorna i `project-details/`: ersätt malltext med laborationer du själv har genomfört. Lägg inte upp mallarna som om de vore genomförda projekt.
5. Uppdatera LinkedIn- och GitHub-länkar i `contact.html`.
6. Lägg din profilbild i `assets/images/` om du vill. Startsidan använder initialen T som neutral platshållare.
7. Ändra färger och typsnitt överst i `css/style.css`.

## Språk och tema

Språkvalet sparas i `localStorage` och gäller mellan sidorna. Klicka på `SV / EN` i menyn. Tema sparas också lokalt. Webbplatsen fungerar utan backend.

## Testa lokalt

Öppna `index.html` i en webbläsare. För lokal testning kan du även använda en enkel lokal webbserver, exempelvis VS Code-tillägget Live Server.

## Publicera på GitHub Pages

1. Logga in eller skapa ett konto på https://github.com/.
2. Skapa ett nytt repository, exempelvis `tamana-portfolio`.
3. Ladda upp innehållet i den här mappen till repositoryts rot (så att `index.html` ligger direkt i roten).
4. Öppna repositoryts **Settings → Pages**.
5. Under **Build and deployment**, välj **Deploy from a branch**.
6. Välj `main` och `/ (root)`, klicka **Save**.
7. Vänta någon minut. GitHub visar publiceringsadressen i samma Pages-inställning.
8. Testa startsidan och samtliga undersidor. Testa även språkknappen, tema-knappen och mobilmenyn.

Projektbaserade GitHub Pages-adresser brukar ha formatet `https://DITT-ANVÄNDARNAMN.github.io/REPOSITORYNAMN/`. Eftersom interna länkar är relativa fungerar de även när webbplatsen ligger i en repository-undermapp.

## Tillgänglighet och integritet

- Menyn fungerar på små skärmar.
- Animationer respekterar `prefers-reduced-motion`.
- E-post och telefon använder `mailto:` respektive `tel:`.
- Publicera aldrig lösenord, privata IP-uppgifter, personuppgifter från labbkonton eller skärmbilder med känslig information.

## Externa resurser

Google Fonts används för typografi. Om externa fontanrop inte är tillgängliga används systemets reservtypsnitt. Ingen betald tjänst eller backend krävs.
