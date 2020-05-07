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

Configuración de elemento Transform message.

Trasnformaremos el monto del response del webservice a un String.

Debe ir a la Mule Palete y en el buscador escribir transform message, luego con un clic sostenido arrastrelo y acomodelo después del Web Service Consumer.

Vaya a la pestaña de Transform message, y realice lo siguiente:

	* En el lado derecho haga un clic en Define Metadata, luego en la ventana que se despliega realice lo siguiente:
		Pulse en Add, después escriba monto en Type Id y pulse en Create type.
		En Type seleccione Simple type y pulse en select.
	* En el lado izquierdo haga clic en PayLoad y descienda hasta el elemento que devuelve el resultado, con un clic sostenido arrastrelo hacia la derecha 
	a la Metada monto que creo en el paso anterior.

Configuración de elemento Logger.

Este Logger lo utilizaremos para ver el monto.

Debe ir a la Mule Palete y en el buscador escribir Logger, luego con un clic sostenido arrastrelo y acomodelo después del Transform Message del monto.

Vaya a la pestaña del Logger y en Message coloque Monto #[message:payload].

Creación de Clase Java.

En esta Clase se implementara un método que devuelva Si en caso de que el monto sea mayor a 1000000, de lo contrario devolvera No.

Vaya a src/main/java, luego agregue una clase publica con el nombre ValidacionMonto y agregue en la clase el siguiente código:

	package muleesbproject;

	public class ValidacionMonto {
		public static String getInformation(String monto)
		{
			System.out.println(monto);
			double cantidad = Double.parseDouble(monto);
			String output = "No";
		
			if (cantidad>=1000000)
				output = "Si";
		
			return output;
		}	
	}

Configuración de elemento Invoke static.

Se recibira el monto que proporciona el payload y se pasara como parametro a la clase java creada en el paso anterior para que se devuleva Si en caso de que el monto sea mayor o igual a 1000000,
de lo contrario devolvera No.

Debe ir a la Mule Palete y en el buscador escribir Invoke static, luego con un clic sostenido arrastrelo y acomodelo después del Logger que muestra el monto.

Vaya a la pestaña del Invoke static, realice los siguientes pasos:

	* Pulse en la lupa, luego escriba el nombre de la clase ValidacionMonto en Select entries, seleccionela y pulse en Ok.
	* Pulse en las flechas de Method y seleccione el método getInformation.
	* En Args escriba monto:payload.
	Nota: El parametro monto del método getInformation recibira el monto que proporciona el payload.

Configuración de elemento Request.

Este elemento tendra configurado el Mock del servicio REST y recibira del Invoke static Si en caso de que el monto sea mayor a 1000000, de lo sontrario recibira No.

Vaya a la pestaña de Request y realice lo siguiente:

	* Pulse en el botón de la cruz verde y realice lo siguiente:

		Base path: /getInformation.
		Host: localhost
		Port: 8067

	* En Method capture POST.
	* En Path: Success
	* Pulse en la pestaña Query Parameters, luego pulse en la cruz verde para añadir un parametro, después escriba data como Name y escriba payload como Value.		

Configuración de elemento Logger.

Este Logger lo utilizaremos para ver en el Log el dato que se le envia al elemento Request.

Debe ir a la Mule Palete y en el buscador escribir Logger, luego con un clic sostenido arrastrelo y acomodelo entre el elemento Invoke static y Request.

Vaya a la pestaña del Logger y en Message coloque Dato enviado al servicio REST #[payload].
