Se utilizara un servicio SOAP para comunicar el servicio REST con este.

Debe contar con Eclipse, Maven y el JDK 1.8 instalado.

Creación de web service.

En Eclipse vaya a File > New > Maven Project, en la ventana que se despliega pulse en Next, luego agregue el Group Id, Artifact Id de la aplicación y pulse en finish.

Establecer el jdk 1.8.

Realice los siguientes pasos para realizar esta configuración.

	* Realice un clic derecho sobre el nombre de la aplicación, luego en Properties y después en la pestaña Libraries
	* Seleccione JRE System Library y pulse el botón Edit
	* Seleccione la opción Workspace default si esta asociado al jdk 1.8, de lo contrario pulse en Installed JREs... para buscar y seleccionar el JDK 1.8

Creación de Interface web service.

Vaya al package donde se encuentra el archivo main App.java y agregue ahi mismo un archivo de interface, el código que agregue en este archivo es el siguiente:

	package com.webservice.webserviceexample;
	import javax.jws.WebMethod;
	import javax.jws.WebService;

	@WebService
	public interface paquete {
		@WebMethod
		public  double registrar(int id, String fecha);
	}


Implementación de la interface de web service.

En el mismo paquete agregue una clase de java e implemente la interface de web service que creo en el paso anterior, el código que agregue en este archivo es el siguiente:

	package com.webservice.webserviceexample;
	import javax.jws.WebService;

	@WebService(endpointInterface="com.webservice.webserviceexample.paquete")
	public class paqueteImpl implements paquete{
		public double registrar(int id, String fecha) {
			// TODO Auto-generated method stub
			return 1000000;
		}
	}

Publicación del webservice en metodo Main.

Edite el archivo App.java de la siguiente manera para publicar el web service al momento de ejecutar la aplicación.

	package com.webservice.webserviceexample;
	import javax.xml.ws.Endpoint;

	public class App 
	{
	    public static void main( String[] args )
	    {
	      Endpoint.publish ("http://localhost:8068/webserviceexample/paquete", new paqueteImpl());
	    }
	}

Configurar la ejecución.

Realice los siguientes pasos:

	* Haga un clic derecho sobre el nombre de la aplicación y vaya a Run As.. > Run Configurations... para abrir la ventana Run Configurations.
	* Luego seleccione la opción Maven Build y haga un clic en la configuración por defecto que tiene el nombre del proyecto.
	* En Goals agregue clean install.

Ejecución del web service.

	* Haga un clic derecho sobre el nombre del proyecto y luego en Run As> Maven build
	* Haga un clic derecho sobre el nombre del proyecto y luego en Run As> Java Application

Creación del archivo wsdl.


En un navegador coloque la url del servicio de la siguiente forma http://localhost:8068/webserviceexample/paquete?wsdl copie el contenido y guardelo en un archivo 
con extensión .wsdl.

Generar el cliente para poder acceder al web service.

Abra un cmd, luego vaya a la ruta ir a la ruta parecida a la siguiente C:\PROYECTOS\webserviceexample\src\main\java  y ejecute el comando:

	wsimport -s . http://localhost:8068/webserviceexample/paquete?wsdl

Se generaran los archivos necesarios para que pueda utilizar los métodos del web service.


Consumir el servicio con una clase cliente.

Agregue una clase PaqueteConsumer con el siguiente contenido:

	package com.webservice.webserviceexample;

	public class PaqueteConsumer {
		public static void main(String[] args) {
			// TODO Auto-generated method stub
			PaqueteImplService paqImp = new PaqueteImplService();
			Paquete consumerPaq = paqImp.getPaqueteImplPort();
		
			System.out.println("Primer prueba");
			System.out.println(consumerPaq.registrar(123, "prueba 1"));
		
			System.out.println("Segunda prueba");
			System.out.println(consumerPaq.registrar(456, "prueba 2"));
		}
	}
