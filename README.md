# Kanban Pro

link de la pagina (https://ianlopezz.github.io/Kanban-old-archive-/)

Aplicació Kanban d'una sola pàgina amb estètica retro. Permet crear tasques, canviar-les de columna, reordenar-les i veure-les en un calendari.

## Com fer-la servir

Obre [`index.html`](index.html) en un navegador o visita la pàgina publicada amb GitHub Pages. Cal connexió a internet per carregar les llibreries externes.

- Crea una tasca amb un títol i una data.
- Arrossega les targetes entre «Per fer», «En curs» i «Fet», o canvia'n l'estat amb el selector.
- Fes servir «Vista Calendari» per consultar i moure les tasques al calendari.
- Prem «Ajuda» per veure el tutorial.
- Activa «Confeti» per celebrar les tasques completades. «Prova confeti» permet veure l'efecte en qualsevol moment.

## Tecnologies

HTML, CSS i JavaScript, amb les llibreries [Dragula](https://github.com/bevacqua/dragula), [Driver.js](https://driverjs.com/), [FullCalendar](https://fullcalendar.io/) i [canvas-confetti](https://github.com/catdad/canvas-confetti), carregades des de CDN.

## Dades

Les tasques només es conserven mentre la pàgina està oberta. El navegador desa localment la preferència del confeti i el comptador de visites. No hi ha servidor ni base de dades.

Els sons i les imatges de la pàgina són dins la carpeta [`img/`](img/).
