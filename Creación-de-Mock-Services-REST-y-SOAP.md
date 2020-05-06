
La creción de los siguientes Mocks nos serviran para contar con un servicio REST y uno en SOAP para establEcer una comunicación entre ambos por medio del ESB.

Creación de Mock de servicio REST.

Realice los siguientes pasos:

	* En SOAP UI pulse en el botón REST para crear un nuevo proyecto y luego en Ok.
	* Realice un clic derecho sobre en el nombre del proyecto y pulse en New REST MockService.
	* Haga un doble clic sobre el nombre del Mock Service y pulse en el botón con froma de engrane.
	* Escriba en Path: getInformation, Port: 8067, host: localhost y pulse en Ok.
	* Haga un clic sobre el botón REST, elija el method POST, escriba Success en Resource path y pulse en Ok.
	* Haga un doble clic en Success, pulse en el botón REST y luego en Ok en la ventana de Mockresponse.
	* Elija del combo Media type la opción application/json y dentro del editor coloque lo siguiente:

	{
	   "msisdn":"10001",
           "fechaAct":"04/05/2020 14:37",
           "sncodeOCC":"true",
           "monto":"130000",
           "suscriptionId":"A001"
	}

Probar Mock Sevice REST.

Abra una pestaña de navegador, luego pulse en el icono de Postman y realice los siguientes pasos:

	* Introduzca la url http://localhost:8067/getInformation/Success
        * Seleccione el método POST y pulse en el botón Send.

Debe ver como respuesta el Json que se introdujo.

Creación de Mock de servicio SOAP.

Realice los siguientes pasos:

	* En SOAP UI pulse en el botón SOAP para crear un nuevo proyecto y luego en Ok.   
	* Project Name: SOAP-Project-soapui-project.
	* En Initial WSDL pulse en Browse, luego busque el archivo con extensión WSDL o puede especificar una ruta como http://localhost:8068/webserviceexample/paquete?wsdl y puse en Ok.
	* Haga un clic derecho sobre el nombre del proyecto y luego en New SOAP MockService.
	* Escriba el nombre del Mock Service y pulse en Aceptar.
	* Haga un doble clic sobre el Mock Service, luego haga un clic en el botón de engrane y capture los siguiente:
		Path: /mockpaqueteImplPortBinding
		Port: 8069
		host: localhost
	* Haga un clic sobre las flechas o realice un clic derecho dentro del cuadro de la pestaña de Operations y seleccione New MockOperation, luego seleccione la operación y pulse
		en ok.