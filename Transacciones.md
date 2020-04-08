* [Realizar transacciones](#realizar-transacciones)
  * [Importar librería](#importar-librería)
    * [Código completo](#código-completo) 
  * [Configurar API-KEY](#configurar-api-key)
    * [Código completo](#código-completo-api-key)
  * [Crear venta](#crear-venta)
    * [Código completo](#código-completo-de-la-venta)
  * [Código completo](#código-completo-del-ejemplo)

> Nota: El siguiente documento contiene la información minima necesaria para poder realizar transacciones utilizando la librería.

# Realizar transacciones

## Importar librería

Comenzamos importando la librería. En nuestro ejemplo creamos un archivo `index.php` en la raíz del proyecto desde donde mandaremos a llamar la librería de la siguiente forma:

``` php
require_once dirname(__FILE__).'/lib/Belugapay-ecommerce/BelugaPay.php';
```

Continuamos importando las clases necesarias que utilizaremos:
``` php
use \BelugaPay\User;
use \BelugaPay\Sales;
```

### Código completo
``` php
require_once dirname(__FILE__).'/lib/Belugapay-ecommerce/BelugaPay.php';

use \BelugaPay\User;
use \BelugaPay\Sales;
```

## Configurar API-KEY

### Código completo API-KEY
``` php
User::setApiKey('Tu API-KEY');
```

## Crear venta

Creamos una instancia de la clase `Sale`
``` php
$sale = new Sales();
```

Configuramos la información necesaria de la venta con el siguiente formato.

**Notas**
* El teléfono debe contener el código del país.
* El monto debe ser únicamente el número, no es necesario especificar los decimales.
  * Correcto `1.00` o `1` o `1.50`
  * Incorrecto `$ 1.00` o `MX 1` o `1.50 MX`
* El número de interior es opcional.
``` php
$cardHolder = array(
  'cardHolder' => array (
    'name' => '',
    'email' => '',
    'phone' => '+52...'
  )
);
$card = array(
  'card' => array (
    'card' => '',
    'expires' => '',
    'cvv' => '',
  )
);
$address = array(
  'address' => array (
    'country' => 'MX',
    'state' => '',
    'city' => '',
    'numberExt' => '',
    'numberInt' => '',
    'zipCode' => '',
    'street' => '',
  )
);
$transaction = array(
  'saleTransaction' => array (
    'amount' => ''
  )
);
```

Para realizar la venta se utiliza el siguiente código:
``` php
$sale->sale(self::$cardHolder, self::$card, self::$address, self::$transaction);
```

### Código completo de la venta
``` php
$sale = new Sales();

$cardHolder = array(
  'cardHolder' => array (
    'name' => '',
    'email' => '',
    'phone' => '+52...'
  )
);
$card = array(
  'card' => array (
    'card' => '',
    'expires' => '',
    'cvv' => '',
  )
);
$address = array(
  'address' => array (
    'country' => 'MX',
    'state' => '',
    'city' => '',
    'numberExt' => '',
    'numberInt' => '',
    'zipCode' => '',
    'street' => '',
  )
);
$transaction = array(
  'saleTransaction' => array (
    'amount' => ''
  )
);

$response = $sale->sale(self::$cardHolder, self::$card, self::$address, self::$transaction);
```

Respuesta:
``` json
{
  "codigo": 200,
  "mensaje": "Aprobada",
  "data": {
    "transaction": {
      "transactionId": "917",
      "authCode": "492507",
      "cardType": null,
      "autStatusResult": "A",
      "autResult": null,
      "cardBrand": null,
      "reference": "975471683465",
      "controlNumber": "LIPC77d071018363405aaa1a50bd20",
      "issuingBank": null,
      "custReqDate": "2020-01-05 18:11:11",
      "custRespDate": "2020-01-05 18:11:11",
      "autReqDate": null,
      "autRespDate": null,
      "pan": "4536"
    }
  }
}
```

## Código completo del ejemplo
``` php
require_once dirname(__FILE__).'/lib/Belugapay-ecommerce/BelugaPay.php';

use \BelugaPay\User;
use \BelugaPay\Sales;

User::setApiKey('Tu API-KEY');

$sale = new Sales();

$cardHolder = array(
  'cardHolder' => array (
    'name' => '',
    'email' => '',
    'phone' => '+52...'
  )
);
$card = array(
  'card' => array (
    'card' => '',
    'expires' => '',
    'cvv' => '',
  )
);
$address = array(
  'address' => array (
    'country' => 'MX',
    'state' => '',
    'city' => '',
    'numberExt' => '',
    'numberInt' => '',
    'zipCode' => '',
    'street' => '',
  )
);
$transaction = array(
  'saleTransaction' => array (
    'amount' => ''
  )
);

$response = $sale->sale(self::$cardHolder, self::$card, self::$address, self::$transaction);

```

Respuesta:
``` json
{
  "codigo": 200,
  "mensaje": "Aprobada",
  "data": {
    "transaction": {
      "transactionId": "917",
      "authCode": "492507",
      "cardType": null,
      "autStatusResult": "A",
      "autResult": null,
      "cardBrand": null,
      "reference": "975471683465",
      "controlNumber": "LIPC77d071018363405aaa1a50bd20",
      "issuingBank": null,
      "custReqDate": "2020-01-05 18:11:11",
      "custRespDate": "2020-01-05 18:11:11",
      "autReqDate": null,
      "autRespDate": null,
      "pan": "4536"
    }
  }
}
```