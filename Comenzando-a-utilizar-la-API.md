## Seguridad

Cada peticion necesita un token de acceso que se entrega a cada factoring, para solicitar uno escribir a gmontero@imaginex.cl o support@imaginex.cl

Es importante notar que este **token** es único para cada factoring.

## Enviar un Request

Las peticiones son HTTP REST por lo que se debe especificar el método que se va a utilizar, junto al método se debe enviar en la cabecera de la petición el token de acceso que permite la autentificación en la API.

* GET, para obtener información de un recurso.
* POST, para crear un recurso.
* PUT, para modificar un recurso.
* DELETE, para eliminar un recurso.

Un ejemplo de petición utilizando [cURL] seria:

```sh
curl -i -H "access_token: tutokendeacceso" -X GET https://factoring-api.bsale.cl/v1/requests/90.json
```
[cURL]:http://curl.haxx.se/