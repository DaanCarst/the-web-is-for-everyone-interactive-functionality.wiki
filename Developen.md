## Post
``` js
async function postJson(url, body) {
  return await fetch(url, {
    method: 'post',
    body: JSON.stringify(body),
    headers: { 'Content-Type': 'application/json' },
  })
    .then((response) => response.json())
    .catch((error) => error)
}
```


Hierboven staat een stukje van de code die ik heb gebruikt om data te kunnen posten in mijn index.js. Als ik eerlijk ben snap ik er een groot stuk nogsteeds niet helemaal van maar toch snap ik nog wel een beetje wat er staat. Hier word eigenlijk een error message aangemaakt vor als er iets fout gaat in de post.

``` js
app.post('/form', function(req, res) {
  const formURL = baseURL + urlSlug
  postJson(formURL, req.body).then((data) => {
    let newURL = { ... req.body }
    console.log(JSON.stringify(data))
    if (data.data) {
      res.redirect('/') 
    } else {
      const errormessage = `${req.body.url}: URl bestaat al.`
      const newdata = { error: errormessage, values: newURL }
      
      res.render('form', {newdata, website_data, active: '/form' })
    }
  })
})
```
Wat hier gebeurd is dat de data die gepost word word opgehaald en als de data niet goed is komt er een error message.

## Form
``` html
<div class="form__container">
    <form method="post" action="/form">
        <h2>Partner formulier</h2>
        <p>Voeg een website toe van een partner om te checken.</p>
        <label for="name">Naam van partner <span>(verplicht)</span></label>
        <select id="name" name="websiteId">
            <% website_data.websites.forEach(website=> { %>
            <option value="<%= website.id  %>"><%= website.titel %></option>
            <%})%>
        </select>
    
        <label for="name">URL van website <span>(verplicht)</span></label>
        <input id="name" type="url" required name="url">
    
        <input type="submit" />
    </form>
</div>
```
Hierboven staat de code die ik gebruik om mijn formulier te maken die data stuurt naar de API. Het begin is redelijk standaar HTML, maar halverwege gebruik ik een stukje EJS om de naam van een partner op te kunnen halen uit de API zodat ik die niet zelf hoef te typen. Ook staat hier in welke velden verplicht zijn en dat de link een echte URL moet zijn.

## Partners 
``` html
<section class="partner-container">
      <% url_data.urls.forEach(url=> { %>
        <div class="card">
            <div>
                <h4><%= url.website.titel %></h4>
                <a href="<%= url.url %>" class="url" target="_blank"><%= url.url %></a>
            </div>
        </div>
        <%})%>
</section>
```

Hier staat de code die ik heb gebruikt om de geposten links van partners te kunnen tonen. Hij begint met een for each loop die ervoor zorgt dat er voor elke url een "card" word aangemaakt. In deze card komt dan de titel van de website te staan en de link die is opgestuurd via post.



