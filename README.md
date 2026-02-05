# Coaching Companion - Installatie Instructies

## 📱 Wat heb je gemaakt?

Een **Progressive Web App (PWA)** voor executive coaching die:
- ✅ Werkt als volwaardige app op telefoons
- ✅ Offline werkt (na eerste gebruik)
- ✅ Installeerbaar is (geen app store nodig)
- ✅ Data lokaal opslaat (100% privé voor je coachee)
- ✅ Gratis te hosten is

## 🚀 Hoe deel je dit met je coachees?

### Optie 1: GitHub Pages (MAKKELIJKST & GRATIS)

1. **Maak een GitHub account** (gratis):
   - Ga naar https://github.com
   - Klik "Sign up"

2. **Maak een nieuwe repository**:
   - Klik op het "+" icoon rechtsboven
   - Klik "New repository"
   - Naam: `coaching-companion`
   - Maak het **Public**
   - Klik "Create repository"

3. **Upload de bestanden**:
   - Klik "uploading an existing file"
   - Sleep deze bestanden erin:
     * index.html
     * manifest.json
     * sw.js
     * icon-192.png
     * icon-512.png
   - Klik "Commit changes"

4. **Activeer GitHub Pages**:
   - Ga naar Settings (tandwiel icoon)
   - Klik "Pages" in het linker menu
   - Bij "Source": selecteer "main" branch
   - Klik "Save"
   
5. **Klaar!**
   - Na 1-2 minuten is je app live op:
   - `https://jouwnaam.github.io/coaching-companion/`
   - **Deel deze link met je coachees!**

### Optie 2: Netlify (OOK GRATIS)

1. Ga naar https://www.netlify.com
2. Sign up (gratis)
3. Sleep de hele map in de "Drag & Drop" zone
4. Klaar! Je krijgt een link zoals `https://random-naam.netlify.app`

### Optie 3: Vercel (SNEL & PROFESSIONEEL)

1. Ga naar https://vercel.com
2. Sign up met GitHub
3. Importeer je repository
4. Deploy! (1 klik)

## 📲 Hoe installeren je coachees de app?

### iPhone/iPad:
1. Open de link in **Safari** (niet Chrome!)
2. Klik op het "Deel" icoon (vierkantje met pijl omhoog)
3. Scroll naar beneden
4. Klik "Zet op beginscherm"
5. Klaar! De app staat nu op hun beginscherm

### Android:
1. Open de link in **Chrome**
2. Een popup verschijnt: "App installeren?"
3. Klik "Installeren"
4. Of: Menu (3 puntjes) → "App installeren"
5. Klaar!

### Computer:
1. Open de link in Chrome
2. Rechtsboven verschijnt een "Installeren" icoon (+)
3. Klik erop
4. De app opent in een eigen venster

## 🎯 Hoe gebruik je dit als coach?

### Eerste sessie:
1. Stuur je coachee de link via email/WhatsApp
2. Loop samen door hoe ze de app installeren
3. Laat ze hun eerste reflectie schrijven
4. **Belangrijk**: Leg uit dat data lokaal wordt opgeslagen

### Tussen sessies:
- Coachee gebruikt de app zelfstandig
- Daily check-ins
- Reflecties na gebeurtenissen
- Actielijst bijhouden

### Volgende sessie:
- Vraag hen patronen/groei te bekijken
- Bespreek inzichten uit reflecties
- Stel nieuwe acties in

## ⚠️ Belangrijke tips voor je coachees:

1. **Backup maken regelmatig!**
   - Klik op download-icoon rechtsboven
   - Bewaar het bestand veilig

2. **Altijd dezelfde browser gebruiken**
   - Data zit in de browser
   - Andere browser = andere data

3. **Privé modus vermijden**
   - In privé modus wordt niks opgeslagen

4. **Bij telefoonwissel**:
   - Eerst backup maken
   - Op nieuwe telefoon: Upload icoon → backup importeren

## 🔒 Privacy & Veiligheid

- **Alle data blijft op het apparaat van je coachee**
- Jij als coach ziet hun data NIET
- Geen servers, geen databases
- Geen accounts nodig
- 100% privé

## 🎨 Wil je iets aanpassen?

### Andere kleuren:
- Open `index.html`
- Zoek naar `#4f46e5` (de paarse kleur)
- Vervang door een andere hex kleur

### Andere teksten:
- Open `index.html`
- Zoek de tekst die je wilt veranderen
- Vervang en upload opnieuw

### Eigen logo:
- Vervang `icon-192.png` en `icon-512.png`
- Gebruik vierkante afbeeldingen (192x192 en 512x512 pixels)

## 📊 Analytics toevoegen (optioneel)

Als je wilt zien hoeveel mensen de app gebruiken:

1. Maak een Google Analytics account
2. Voeg deze code toe voor `</head>` in index.html:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-JOUW-ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-JOUW-ID');
</script>
```

**Let op**: Dit ziet alleen dat iemand de app opent, NIET wat ze typen!

## 🆘 Problemen oplossen

### "App laadt niet"
- Check of alle bestanden zijn geüpload
- Wacht 2-3 minuten na deployen
- Clear browser cache

### "Kan niet installeren op iPhone"
- Moet in Safari (niet Chrome)
- iOS 11.3 of nieuwer nodig

### "Data is weg"
- Browser cache gewist?
- Andere browser gebruikt?
- Privé modus gebruikt?
- → Daarom altijd backups maken!

### "Service worker error"
- Normaal, app werkt nog steeds
- Betekent alleen dat offline mode niet werkt

## 💡 Extra mogelijkheden

Wil je uitbreiden? Je kunt toevoegen:
- Herinneringen (via browser notificaties)
- Doelen met mijlpalen
- Gespreksverslagen uploaden
- Audio notities (via browser API)
- Grafieken van voortgang

## 📞 Support

Voor technische vragen kun je:
1. Google: "PWA deployment help"
2. GitHub Discussions in je repository
3. Of: vraag een developer kennis om hulp

## 🎉 Klaar om te delen!

Je app is professioneel, veilig en gemakkelijk te gebruiken. 
Veel succes met je coaching praktijk! 🚀

---

**Gemaakt met React + Tailwind CSS**
**Geen frameworks, geen complexiteit, gewoon HTML**
