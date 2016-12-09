## GET una solicitud de oferta

* `GET /v1/requests/:identificador_solicitud.json` 

####Ejemplos

* `GET /v1/requests/2.json`
* `GET /v1/requests/5.json`
* `GET /v1/requests/87.json`


####Respuesta
```json
{
  "href": "http://factoring-api.bsale.cl/v1/requests/2.json",
  "id": 2,
  "generationDate": 1471351775,
  "expirationDate": 1472601600,
  "deleted": true,
  "client": {
    "href": "http://factoring-api.bsale.cl/v1/requests/2/clients/4.json",
    "id": 4
  },
  "documents": [
    {
      "href": "http://factoring-api.bsale.cl/v1/requests/2/documents/31931.json",
      "id": 31931
    },
    {
      "href": "http://factoring-api.bsale.cl/v1/requests/2/documents/31932.json",
      "id": 31932
    },
    {
      "href": "http://factoring-api.bsale.cl/v1/requests/2/documents/31933.json",
      "id": 31933
    }
  ],
  "files": [
    {
      "url": "https://bsale.s3.amazonaws.com/4/factoring/files/bsync.png"
    }
  ]
}
```
####Explicación estructura

- **href**, url de la solicitud (String).
- **id**, identificador único de la solicitud (Integer).
- **generationDate**, fecha y hora en que se genero la solicitud (Integer).
- **expirationDate**, fecha y hora en que va a vencer la solicitud (Integer).
- **deleted**, indica si la solicitud fue eliminada (Boolean).
- **client**, nodo que indica el cliente que solicito recibir ofertas de cesión.
- **documents**, nodo que indica los documentos que el cliente quiere ceder.
- **files**, nodo que indica archivos adicionales que adjunto el cliente.

## GET el cliente de una solicitud

* `GET /v1/requests/:identificador_solicitud/clients/:identificador_cliente.json` 

####Ejemplos

* `GET /v1/requests/2/clients/4.json`
* `GET /v1/requests/5/clients/281.json`
* `GET /v1/requests/87/clients/2.json`

####Respuesta
```json
{
  "href": "http://factoring-api.bsale.cl/v1/requests/2/clients/4.json",
  "id": 4,
  "code": "1-9",
  "companyName": "Comercializadora de salmones",
  "activity": "Venta de manjar",
  "municipality": "Puerto Natales.",
  "city": "Puerto Natales.",
  "address": "perez rosales 123",
  "email": "csalmones@gmail.com",
  "phone": "(56)-65- xxxxxxxx"
}
```
####Explicación estructura

- **href**, url del cliente (String).
- **id**, identificador único del cliente (Integer).
- **code**, RUT del cliente (String).
- **companyName**, razón social del cliente (String).
- **activity**, giro del cliente (String).
- **municipality**, comuna del cliente (String).
- **city**, ciudad del cliente (String).
- **address**, dirección del cliente (String).
- **email**, correo electrónico del cliente (String).
- **phone**, teléfonos del cliente(String)

## GET una documento de una solicitud

* `GET /v1/requests/:identificador_solicitud/documents/:identificador_documento.json` 

####Ejemplos

* `GET /v1/requests/2/documents/31931.json`
* `GET /v1/requests/2/documents/31932.json`
* `GET /v1/requests/2/documents/31933.json`

####Respuesta
```json
{
  "href": "http://factoring-api.bsale.cl/v1/requests/2/documents/31931.json",
  "id": 31931,
  "number": 15594,
  "codeSii": "33",
  "emissionDate": 1462071600,
  "expirationDate": 1463371200,
  "receiverCode": "2-7",
  "netAmount": 233190,
  "taxAmount": 44306,
  "exemptAmount": 0,
  "totalAmount": 277496,
  "urlXml": "http://s3.amazonaws.com/bsale/4/dte/123.xml",
  "informedSii": 0,
  "technicalAcknowledge": 1,
  "merchandiseAcknowledge": 1,
  "merchandiseAcknowledgeDate": 1350604800,
  "commercialAcknowledge": 1,
  "details": [
    {
      "id": 48921,
      "productName": "Salmon trucha",
      "quantity": 5,
      "netAmount": 129550,
      "taxAmount": 24614,
      "totalAmount": 154164,
      "netDiscount": 0,
      "totalDiscount": 0
    },
    {
      "id": 48922,
      "productName": "Merluza",
      "quantity": 4,
      "netAmount": 103640,
      "taxAmount": 19692,
      "totalAmount": 123332,
      "netDiscount": 0,
      "totalDiscount": 0
    }
  ]
}
```
####Explicación estructura

- **href**, url del documento (String).
- **id**, identificador único del documento (Integer).
- **number**, folio del documento (Integer).
- **codeSii**, código del documento tributario (String).
- **emissionDate**, fecha de emisión del documento (Integer).
- **expirationDate**, fecha de vencimiento del documento (Integer).
- **receiverCode**, RUT del receptor del documento (String.
- **netAmount**, monto neto del documento (Float).
- **taxAmount**, monto de impuestos del documento (Float).
- **exemptAmount**, monto exento del documento (Float).
- **totalAmount**, monto total del documento (Float).
- **urlXml**, respaldo del documento electrónico (String).
- **informedSii**, indica si el documento fue informado al SII, 0 es correcto, 1 es enviado, 2 es rechazado (Integer).
- **technicalAcknowledge**, indica si el documento tiene acuse técnico, 0 es NO, 1 es Si (Integer).
- **merchandiseAcknowledge**, indica si el documento tiene acuse de mercadería, 0 es NO, 1 es Si (Integer).
- **merchandiseAcknowledgeDate**, fecha del acuse de mercadería (Integer).
- **commercialAcknowledge**, indica si el documento tiene acuse comercial, 0 es NO, 1 es Si (Integer).
- **details**, nodo que indica los detalles de un documento.
- **details - id**, identificador único del detalle (Integer).
- **details - productName**, nombre del producto (String).
- **details - quantity**, cantidad del producto (Integer).
- **details - netAmount**, monto neto del producto (Float).
- **details - taxAmount**, monto de impuestos del producto (Float).
- **details - netDiscount**, descuento neto del producto (Float).
- **details - totalDiscount**, total de descuento del producto (Float).

## GET una oferta de una solicitud

* `GET /v1/requests/:identificador_solicitud/offers/:identificador_oferta.json` 

####Ejemplos

* `GET /v1/requests/2/offers/8.json`
* `GET /v1/requests/5/offers/9.json`
* `GET /v1/requests/90/offers/14.json`


####Respuesta
```json
{
  "href": "http://factoring-api.bsale.cl/v1/requests/90/offers/14.json",
  "id": 14,
  "number": "12345678",
  "amount": 12345,
  "urlConditions": "https://miscondiciones.cl",
  "textConditions": "oferta sujeta a condiciones",
  "subjectToConditions": true,
  "generationDate": 1481049803,
  "expirationDate": 1480982400,
  "approved": false,
  "contactInfo": "Juan Sandoval",
  "rejectedByClient": false,
  "rejectedClientMotive": null,
  "rejectedByFactoring": false,
  "rejectedFactoringMotive": null,
  "paid": false,
  "deleted": false,
  "documents": [
    {
      "href": "http://factoring-api.bsale.cl/v1/requests/90/documents/45863.json",
      "id": 45863
    }
  ]
}
```
####Explicación estructura

- **href**, url de la oferta (String).
- **id**, identificador único de la oferta (Integer).
- **number**, numero de la oferta (String).
- **amount**, monto de la oferta (Float).
- **urlConditions**, url donde el cliente puede ver las condiciones de la oferta en caso de tener (String).
- **textConditions**, descripción general de las condiciones de la oferta (String).
- **subjectToConditions**, indica si la oferta esta sujeta a condiciones (Boolean).
- **generationDate**, fecha y hora en que se genero la oferta (Integer).
- **expirationDate**, fecha y hora en que va a vencer la oferta (Integer).
- **approved**, indica si la oferta fue aceptada (Boolean).
- **contactInfo**, información de contacto (String).
- **rejectedByClient**, indica si la oferta fue rechazada por el cliente (Boolean).
- **rejectedClientMotive**, motivo del rechazo del cliente (String).
- **rejectedByFactoring**, indica si el factoring rechazo hacer una oferta (Boolean).
- **rejectedFactoringMotive**, motivo del rechazo del factoring (String).
- **paid**, indica si la oferta ya fue pagada por el factoring (Boolean).
- **deleted**, indica si la oferta fue eliminada (Boolean).
- **documents**, nodo que indica los documentos por los que se hace la oferta.

## GET ventas de un cliente

* `GET /v1/requests/:identificador_solicitud/clients/:identificador_cliente/sales.json` 

####Parametros

- *receivercode*, filtra las ventas entre un cliente y un receptor por su rut (String)
- *permonth*, filtra las ventas agrupadas por mes (Integer).

####Ejemplos

* `GET /v1/requests/2/clients/2/sales.json`
* `GET /v1/requests/5/clients/281/sales?receivercode=1-9.json`
* `GET /v1/requests/90/clients/25/sales?permonth=1.json`
* `GET /v1/requests/5/clients/281/sales?receivercode=1-9&permonth=1.json`

####Respuesta

Ventas por cliente los últimos 12 meses según la fecha de la solicitud.
```json
{
  "fromDate": 1448743942,
  "toDate": 1480366342,
  "totalSalesAmount": 1335352739,
  "totalRefundsAmount": 78001877
}
```

Ventas entre un emisor y receptor los últimos 12 meses (receivercode=1-9)
```json
{
  "fromDate": 1448743942,
  "toDate": 1480366342,
  "totalSalesAmount": 123456,
  "totalRefundsAmount": 0,
  "receiverCode":1-9
}
```

Ventas por cliente los últimos 12 meses agrupado por mes (permonth=1).
```json
{
  "fromDate": 1448743942,
  "toDate": 1480366342,
  "sales": [
    {
      "month": 1,
      "year": 2016,
      "amount": 74441857
    },
    {
      "month": 2,
      "year": 2016,
      "amount": 84704453
    },
    {
      "month": 3,
      "year": 2016,
      "amount": 98751575
    },
    {
      "month": 4,
      "year": 2016,
      "amount": 106646967
    },
    {
      "month": 5,
      "year": 2016,
      "amount": 109949395
    },
    {
      "month": 6,
      "year": 2016,
      "amount": 126740600
    },
    {
      "month": 7,
      "year": 2016,
      "amount": 132821383
    },
    {
      "month": 8,
      "year": 2016,
      "amount": 136242668
    },
    {
      "month": 9,
      "year": 2016,
      "amount": 132789489
    },
    {
      "month": 10,
      "year": 2016,
      "amount": 144507512
    },
    {
      "month": 11,
      "year": 2015,
      "amount": 5977987
    },
    {
      "month": 11,
      "year": 2016,
      "amount": 108942521
    },
    {
      "month": 12,
      "year": 2015,
      "amount": 72836332
    }
  ],
  "refunds": [
    {
      "month": 1,
      "year": 2016,
      "amount": 102369
    },
    {
      "month": 2,
      "year": 2016,
      "amount": 1589
    },
    {
      "month": 3,
      "year": 2016,
      "amount": 1236
    },
    {
      "month": 4,
      "year": 2016,
      "amount": 1000
    },
    {
      "month": 5,
      "year": 2016,
      "amount": 8596
    },
    {
      "month": 6,
      "year": 2016,
      "amount": 12457
    },
    {
      "month": 7,
      "year": 2016,
      "amount": 78956
    },
    {
      "month": 8,
      "year": 2016,
      "amount": 98700
    },
    {
      "month": 9,
      "year": 2016,
      "amount": 78000
    },
    {
      "month": 10,
      "year": 2016,
      "amount": 3500
    },
    {
      "month": 11,
      "year": 2015,
      "amount": 1500
    },
    {
      "month": 11,
      "year": 2016,
      "amount": 12000
    },
    {
      "month": 12,
      "year": 2015,
      "amount": 150000
    }
  ]
}
```

####Explicación estructura

- **fromDate**, fecha de inicio de ventas (Integer).
- **toDate**, fecha fin de ventas (Integer).
- **totalSalesAmount**, monto total de ventas (Float).
- **totalRefundsAmount**, monto total de notas de credito (Float).
- **receiverCode**, rut del receptor (String).
- **sales**, nodo que indica las ventas por mes los ultimos 12 meses (Float).
- **refunds**, nodo que indica las notas de credito por mes de los ultimos 12 meses (Float).

## POST una oferta

* POST /v1/requests/:identificador_solicitud/offers.json` 

Se debe enviar un Json con la siguiente estructura.
```json
{
  "reqId": 90,
  "number": "123",
  "amount": 525000,
  "urlConditions": "http://factoring.cl/miscondiciones/oferta123.pdf",
  "textConditions": "revisar ofertas de condicion",
  "contactInfo": "Juan Sandoval fono: +56 65 2123456",
  "subjectToConditions": 1,
  "expirationDate": 1481296950 ,
  "documents": [
    {
      "id": 45863 
    },
    {
      "id": 45865
    }
  ]
}
```
####Explicación estructura

- **reqId**, identificador unico de la solicitud (Integer).
- **number**, numero de la oferta (String).
- **amount**, monto total de la oferta (Float).
- **urlConditions**, si la oferta es sujeta a condiciones se envia la url donde estan alojadas las condiciones OPCIONAL (String).
- **textConditions**, si la oferta es sujeta a condiciones se envia una descripcion general OPCIONAL (String).
- **contactInfo**, informacion de contacto de la oferta (String).
- **subjectToConditions**, indica si la oferta es sujeta a condiciones 0 es No 1 es Si (Integer).
- **expirationDate**, fecha en la que expira a la oferta (Integer).
- **documents**, nodo con los id de documentos por los cuales se oferta.

## PUT dar por pagada una oferta

* PUT `/v1/requests/:identificador_solicitud/offers/:identificador_oferta/paid.json` 