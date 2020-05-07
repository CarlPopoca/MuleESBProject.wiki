Proyecto que permite establece la comunicación entre un web service SOAP, una clase Java y un web service REST.

Flujo.

La url que inicia el flujo envia dos parametros al web service SOAP, este proporciona una valor en Xml y que luego es transformado a un Dato de tipo String y enviado como parametro a la función estatica de la clase Java y el resultado que devuelve la función se pasa como parametro al web service REST.