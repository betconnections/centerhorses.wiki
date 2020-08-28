### [Actualización de los límites del cliente]
#### Descripción
Actualiza los límites del cliente proporcionando los datos solicitados, para ello se realiza una petición del tipo POST donde se deben de enviar una serie de parámetros con la información solicitada a continuación.

#### Método
POST admin/limit/clientUpdateLimit

#### Resource URL
https://api-v3.centerhorses.online/admin/limit/clientUpdateLimit?client_id=e022fc29-d629-4e07-b3f4-2afa5ef6aded&currency_id=PEn&minimum_bet=1000&maximum_bet=100&maximum_bet_day=100&maximum_pay=1000
### Parámetros
|Nombre|	Tipo|	Descripción|
|:--|:--|:--|
|Client_id|	String|	Token del cliente|
|currency_id|	String|	Moneda|
|minimum_bet|	double|	Apuesta mínima|
|maximum_bet|	double|	Apuesta máxima por ticket|
|maximum_bet_day|	double|	Apuesta máxima por día|
|maximum_pay|	double|	Pago máximo|

#### Response de ejemplo
``` json
{
    "header": {
        "status": 200,
        "description": "Límites Actualizados",
        "timestamp": 1598580157
    },
    "content": []
}
```

