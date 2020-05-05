Configuración de elemento HTTP listener.

Debe ir a la Mule Palete y en el buscador escribir HTTP y con un clic sostenido arrastrar la oción Listener hacia la vista Message Flow.

Posteriormente debe ir a la pestaña Listener y configurar los siguiente:

	* Display name: escribir HTTP
	* Connection configuration: dar clic en el combo y seleccionar crear nueva configuración, luego pulse el botón de la cruz verde y configure los siguiente:
		* Protocol: HTTP
		* Host: localhost
		* Port: 8081
                * Base path: mypath
		Pulsar ok y continuar.
	* Path: /request

Configuración de elemento Logger.

Este elemento se ocupa para ver en el Log parametros o información que se transmite de un elemento a otro.

Configuraremos dos Logger para ver dos formas de como enviar la información al Log, para hacerlo debe ir a la Mule Palete, luego en el buscador escribir Logger y con un clic sostenido arrastrar la oción Listener hacia la vista Message Flow, realice este paso dos veces.

Posteriormente vaya a la pestaña Configuration XML y realice los siguiente:
 
	* En el primer Logger agregue message="parametros #[message.inboundProperties.'http.query.params']"
	* En el segundo Logger agregue message="otra forma de ver los parametros #[message.toString()]" />
