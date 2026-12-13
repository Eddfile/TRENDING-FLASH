TRENDING NOW — MAJOR EVENTS · ROMÂNIA & WORLD

DESCHIDERE LOCALĂ
1. Dezarhivează proiectul.
2. Deschide index.html în Chrome sau Safari, ori folosește Visual Studio Code + Live Server.
3. Este necesară conexiune la internet pentru încărcarea fluxurilor RSS și deschiderea surselor.

CE INCLUDE VERSIUNEA ACEASTA
- Două rubrici principale alăturate: TOP GLOBAL și TOP ROMÂNIA.
- Formatul cardurilor principale este păstrat: rezumat în stânga, indicatori și cifre în dreapta.
- Pentru România, tema principală este de perioadă (lună/an), nu o știre minoră a zilei.
- Minimum cinci evenimente inițiale pentru World și cinci pentru România.
- Cele mai noi actualizări sunt puse primele; articolele mai vechi rămân în listă/arhivă și pot fi afișate cu butonul „Arată evenimente mai vechi”.
- Actualizările despre un subiect pot urca acel eveniment din nou în listă.
- Verificare automată la fiecare 5 minute prin Google News RSS + rss2json; serviciile externe pot avea întreruperi sau limite.
- Link de căutare X.com pentru fiecare subiect. Postările X nu sunt importate automat în această versiune.

DESPRE X.COM
Importul automat necesită un cont X Developer, un proiect/aplicație și acces API. Documentația X indică Search Recent pentru postările din ultimele 7 zile; căutarea în arhiva completă are acces separat. Prețurile X sunt calculate în funcție de utilizare; pagina oficială consultată în decembrie 2026 afișa 0,005 USD pentru citirea unei postări. Verifică prețul actual înainte de activare.
Documentație: https://docs.x.com/x-api/posts/search/introduction
Prețuri: https://developer.x.com/en/products/x-api

IMPORTANT — SECURITATE
Nu introduce niciodată cheia Bearer X în index.html. Cheia trebuie păstrată pe un server/backend, iar pagina trebuie să apeleze un endpoint al serverului. În cod există variabila X_API_PROXY goală pentru conectarea ulterioară a unui astfel de endpoint.

NOTE EDITORIALE
- RSS-ul este un canal de descoperire, nu un sistem de confirmare absolută.
- Postările X sunt semnale pentru investigație; confirmarea trebuie să vină din surse independente sau autorități.
- Scorurile de impact din datele preîncărcate sunt orientative/editoriale, nu un clasament obiectiv ori un scor de viralitate oficial.
- Prognozele economice din cardul României sunt prognoze, nu rezultate finale. Comisia Europeană și OECD folosesc ipoteze și metodologii diferite.
