# Maandag 13 mei
## Analyseren
### Planning

Op maandag zijn we begonnen met het analyseren van de leertaak en een planning te maken, ook hebben we een projectboard gemaakt. Verder hebben we ook afspraken gemaakt hoe we te werk gaan.

**Taken week 1:**
Responsive design + fetch
Playlist toevoegen + redesign
Homepage redesign

**Maandag 13.05**
planning + taakvaerdeling

**Dinsdag 14.05**
practicum + fectch klaar

**Woensdag 15.05**
begin homepage

**Donderdag 16.05**
Verder aan persoonlijke taken

**Vrijdag 17.05**
Pull request  + branches - homepage af

### Code afspraken

#### Inpringen
Bij het inspringen hebben we afgesproken dat we het laten inspringen per element.

```
        <div class="header-allstories">
            <div class="header-title"><h3>All stories</h3>
            <a href="/allstories"><p>Show all stories</p></a></div>

            <form action="/" method="get">

                <% language.forEach(language => { %>
                <button title="language" type="button">
                  <img src="https://fdnd-agency.directus.app/assets/<%= language.flag %>" width="25" height="10"
                  onerror="this.onerror=null;this.src='Placeholder-2.png';" alt="language flag">
                  <%- language.language %>
                </button>
                <% }) %>

            </form>
        </div>
```
#### Comments

#### Annotatie css
##### generieke css
##### nesting css

Naamgeving
Classnames

```
    <section class="sug-playlist">
```

Javascript annotatie
Server annotatie