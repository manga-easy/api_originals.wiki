# Comic
## List comics
`GET`
[/v1/comic/list]()

Listar todas as obras
### Parameters
* id_author int
* name String
* type(novel ou mangá) string
* creatAt int
* year int
### response
```{
	"data": [
		{
			"id": "MentallyBroken",
			"title": "Mentally Broken",
			"href": "easy-scanMentallyBroken",
			"capa": "http://api.lucas-cm.com.br/mentally-broken/capa.png"
		},
		{
			"id": "in/habitants",
			"title": "in/habitants",
			"href": "easy-scanin/habitants",
			"capa": "http://api.lucas-cm.com.br/in-habitants/capa.jpg"
		}
	]
}
```
***
