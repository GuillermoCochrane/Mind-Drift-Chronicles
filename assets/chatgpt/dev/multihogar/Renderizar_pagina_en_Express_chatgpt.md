## Usuario · 2/5/24, 7:47:36 p. m.

Cómo hago para renderizadar con Express una página que se encuentra en una subcarpeta de views, por ejemplo views/users

## Usuario · 2/5/24, 7:47:36 p. m.

Cómo hago para renderizadar con Express una página que se encuentra en una subcarpeta de views, por ejemplo views/users

## Asistente · 2/5/24, 7:47:40 p. m.

Para renderizar una página que se encuentra en una subcarpeta dentro del directorio "views" en Express, simplemente necesitas especificar la ruta relativa al directorio "views" cuando uses la función `render`. Por ejemplo, si tienes una página llamada "profile.ejs" dentro de la subcarpeta "users", puedes hacerlo así:
```javascript
app.get('/profile', function(req, res) {
    res.render('users/profile');
});
```
Esto buscará el archivo "profile.ejs" dentro de la carpeta "views/users" y lo renderizará como la respuesta a la solicitud. Asegúrate de haber configurado correctamente Express para usar EJS u otro motor de plantillas que estés utilizando.

## Asistente · 2/5/24, 7:47:40 p. m.

Para renderizar una página que se encuentra en una subcarpeta dentro del directorio "views" en Express, simplemente necesitas especificar la ruta relativa al directorio "views" cuando uses la función `render`. Por ejemplo, si tienes una página llamada "profile.ejs" dentro de la subcarpeta "users", puedes hacerlo así:
```javascript
app.get('/profile', function(req, res) {
    res.render('users/profile');
});
```
Esto buscará el archivo "profile.ejs" dentro de la carpeta "views/users" y lo renderizará como la respuesta a la solicitud. Asegúrate de haber configurado correctamente Express para usar EJS u otro motor de plantillas que estés utilizando.