## Tailwind

Versionen är byggd med Tailwind CSS 4 via webbläsarskriptet, utan byggsteg. Egna färger och typsnitt definieras med `@theme` i `<head>`.

- Layouten använder flexbox och grid med utility-klasser.
- Dialogen är HTML-elementet `<dialog>`, som öppnas med `showModal()`.
- Webbläsarskriptet är avsett för utveckling. I produktion bör CSS:en byggas med Tailwind CLI eller Vite.

Öppna HTML-filen i en webbläsare för att köra sidan.

### Mobil
![Mobilvy](images/image-mobile.png)
![Mobilvy, fortsättning](images/image-mobile-2.png)

### Platta
![Plattvy](images/image-ipad.png)

### Desktop
![Desktopvy](images/image-desktop.png)
![Desktopvy, fortsättning](image.png)
![Bekräftelsedialog på desktop](images/image-desktop-modal.png)

### Tillgänglighet
![Resultat av tillgänglighetstest](images/image.png)