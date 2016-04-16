Retorna dados JSON para contabilizar usuários.
**Para obter a sua Key use a Api de geração de key!**

URL

/api.php?key=key

Metodo:

GET

Parametros URL

Required:

`apikey=[integer]`

Success Response:

Code: `200`
Content:  `{ "id": "12", "username": "admin", "balance": "1.72", "address": "1EpoYVs32ojtgENUsDr3fwGm8QLch8ux1b", "supportpin": "16672" "twofactor_enabled": "1" "admin": "1" } `
Error Response:

Code: `401 UNAUTHORIZED `
Content: `{ error : "API Key invalid" }`