Serving static files vs dynamic files

Dynamic routing with EJS
``` Javascript
// Template setup, en static files ophalen middleware. Volgorde maakt uit!! Voor EJS
app.set('view engine', 'ejs');
app.set('views', 'view-ejs');

// pakt Static files op wanneer nodig.
app.use(express.static('static'));

// routing of pages
app.get('/', home);

// functions for routing
function home(req, res) {
    res.render('index');
};
```
Static routing
``` Javascript
// pakt Static files op wanneer nodig.
app.use(express.static('static'));

// routing of static files
app.get('/', function(req, res) {
    res.sendFile(__dirname + '/public/index.html');
});
```