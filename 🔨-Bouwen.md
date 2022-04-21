### Coding strategy:
1. Core functionality `HTML`
2. Layout as an enhancement  `CSS`
3. Enhance!  `JavaScript` `Gekke shit!`

### wat gaan we doen:
- Data from API node-fetch
- Server side HTML  ejs(views)
- Routes.../search express
- *Clientside JS enhance

### NPM Packages
```json
"dependencies": {
    "ejs": "^3.1.6",
    "express": "^4.17.3",
    "node-fetch": "^3.2.3"
},
"devDependencies": {
    "nodemon": "^2.0.15"
}
```
Gebruik van ejs (template engine) en  het aanmaken van de /render route
```javascript
app.set('view engine', 'ejs')
app.set('views', './views')

app.listen(port, () => {
    console.log(`the server has been sterted @port: ${port}`)
})

app.get('/render', (req, res) => {
    fetchJson(url).then(function (jsonData) {
      res.render('render', {
        smartzones: jsonData.data,
      })
    })
  })
```

Template met API data
```html
<% smartzones.forEach(function(smartzone) { %>
<section class="card">
        <img src="<%- smartzone.image %>" alt="">
        <section class="card-discription">
                    <div class="title">
                        <h3 id="naam"><%- smartzone.name %></h3>
                        <span>
                            <p id="stad">smartzone.town %></p>
                            <p id="locatie"><%- smartzone.location %></p>
                        </span>
                    </div>

                    <p id="omschrijving"><%- smartzone.description %></p>

                    <div class="card-information">
                        <ul class="flex">
                            <li>
                                <h4>Grootte:</h4>
                                <span id="grootte"><%- smartzone.size %></span>
                            </li>
                            <li>
                                <h4>Gebruik:</h4>
                                <span id="gebruik"><%- smartzone.usage %></span>
                            </li>
                            <li>
                                <h4>Tijdstip:</h4>
                                <span id="tijdstip"><%- smartzone.time %></span>
                            </li>
                        </ul>
                    </div>
                    
                    <div class="card-footer">
                        <h4>Functie:</h4>
                        <span id="functie"><%- smartzone.function %></span>
                    </div>
                </section>
            </section>
<% }) %>
```
