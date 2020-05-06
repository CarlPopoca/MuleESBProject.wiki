Configuración de elemento HTTP listener.

Debe ir a la Mule Palete y en el buscador escribir HTTP y con un clic sostenido arrastrar la opción Listener hacia la vista Message Flow.

Posteriormente debe ir a la pestaña Listener y configurar los siguiente:

	* Display name: escribir HTTP
	* Connection configuration: dar clic en el combo y seleccionar crear nueva configuración, luego pulse el botón de la cruz verde y configure los siguiente:
		* Protocol: HTTP
		* Host: localhost
		* Port: 8065
                * Base path: mypath
		Pulsar ok y continuar.
	* Path: /request

Configuración de elemento Logger.

Este elemento se ocupa para ver en el Log parametros o información que se transmite de un elemento a otro.

Configuraremos dos Logger para ver dos formas de como enviar la información al Log, para hacerlo debe ir a la Mule Palete, luego en el buscador escribir Logger y con un clic sostenido arrastrar la oción Listener hacia la vista Message Flow, realice este paso dos veces.

Posteriormente vaya a la pestaña Configuration XML y realice los siguiente:
 
	* En el primer Logger agregue message="parametros #[attributes.queryParams]"
	* En el segundo Logger agregue message="otra forma de ver los parametros #[message]" />

Configuración de elemento Web Service Consumer.

En este elemento estableceremos la configuración del web service SOAP, puede provenir la url de un Mock Service Web o de una url desplegada ya sea de manera local o remota.

Debe ir a la Mule Palete y en el buscador escribir web service Consumer, luego con un clic sostenido arrastrelo y acomodelo después del último Loger.

En la pestaña de Web Service Consumer configure lo siguiente:

	* Haga un clic en la cruz verde y capture lo siguiente:
		Wsdl Location: http://localhost:8069/mockpaqueteImplPortBinding?wsdl
		Pulsar en Ok después de que se seleccionen en automático los combos.
		Nota: Esta Url proviene de un Mock service Web.

Configuración de elemento Transform message.

Permitira transformar los parametros que se envian al web service SOPA en formato XML para que pueda recibirlos satisfactoriamente.

Debe ir a la Mule Palete y en el buscador escribir transform message, luego con un clic sostenido arrastrelo y acomodelo entre el último Logger y el Web Service Consumer.

Vaya a la pestaña de Transform message, luego en el buscador escriba queryParams, selecccionelo y con un clic sostenido arrastrelo a la derecha debajo del método XML que se especifica (en mi caso es Xml<registrar>) por cada parametro.

Vaya a la pestaña Configuration XML y especifique cada parametro en queryParams, la configuración quedara de la siguiente forma:

	ns0#registrar: {
		arg0: attributes.queryParams.arg0 as Number,
		arg1: attributes.queryParams.arg1 as String
	}

Realice una prueba ejecutando en el navegador la url que configuro en el elemento HTTP, en mi caso es http://localhost:8065/mypath/request?arg0=1234&arg1=hola, el envio de parametros debe pasar por 
los Logger, después ser transformados en XML y visualizados en el navegador.

	<web:registrarResponse xmlns:web="http://webserviceexample.webservice.com/">
         	<return>1000000</return>
      	</web:registrarResponse>

Configuración de elemento Logger.

Este Logger lo utilizaremos para ver los parametros ya transformados a XML que se envian al Web Service Consumer.

Debe ir a la Mule Palete y en el buscador escribir Logger, luego con un clic sostenido arrastrelo y acomodelo entre el Transform Message y el Web Service Consumer.

Vaya a la estaña del Logger y en Message coloque Datos del Payload #[message:payload].
