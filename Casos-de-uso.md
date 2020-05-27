
Casos de uso breve:

-	Compra de artículo en un supermercado:
El cliente entra al supermercado, se dirige al producto que quiere comprar, lo coge, se dirige a la caja, el dependiente pasa el artículo por el lector de barras, el dependiente le dice el total del importe, el cliente le entrega el dinero, el dependiente le da el ticket de la compra y el cliente coge el producto junto al ticket y sale del supermercado.

-	Compra de artículo en una tienda informática:
El cliente entra en la tienda, se acerca al dependiente de la tienda y le pide el producto, el dependiente se acerca al producto demandado y lo coge, se lo lleva al cliente y le dice el valor de dicho producto. El cliente le paga el importe y el dependiente le da el producto junto al ticket de la compra. El cliente coge ambas cosas y sale de la tienda.

Casos de uso informal:
-	Compra de artículo en un supermercado:
El cliente entra al supermercado, se dirige a la sección donde se encuentra el producto, busca el producto que quiere comprar y lo compara con otro más barato. Finalmente se decanta por el más barato, se dirige a la caja, el dependiente pasa el producto por el lector de barras y le dice al cliente cuánto vale el producto. El cliente lo paga, coge el producto y sale.

El cliente entra al supermercado, se dirige a la sección donde se encuentra el producto que busca, busca dicho producto y ve que no quedan existencias en la tienda. El cliente sale de la tienda.

El cliente entra al supermercado, se dirige a la sección donde se encuentra el producto que quiere comprar, busca el producto y lo coge. Se dirige a la caja. El dependiente pasa el producto por el lector de barras y le dice al cliente cuánto vale. El cliente no puede pagar el producto así que lo deja y sale de la tienda.







-	Compra de un artículo en una tienda informática:
El cliente entra a la tienda, se acerca al dependiente de la tienda y le pide un producto. El dependiente le acerca varios y los compara. El cliente elige el que más le convence, el dependiente pasa el producto por el lector de barras y le dice el precio al cliente. El cliente paga el producto, lo coge y sale de la tienda.

El cliente entra a la tienda, se acerca al dependiente, le pide un producto y el dependiente va a buscarlo. El dependiente vuelve y le comunica al cliente que no tiene dicho producto en venta en ese momento. El cliente sale de la tienda.

El cliente entra a la tienda, se acerca al dependiente y le pide un producto. El dependiente va a buscarlo a la trastienda. El dependiente vuelve con el producto y le dice el precio al cliente. El cliente trata de pagar con la tarjeta pero no puede ya que en esos momentos el servicio de pagos con tarjeta está fuera de servicio. El cliente sale de la tienda sin el producto.

Casos de uso completos.

Nombre del caso de uso
Código del caso de uso	Comprar un artículo en un supermercado.
001
Actor(es)	Cliente, dependiente
Descripción	El cliente busca un artículo y lo compra en un supermercado
Precondición	Estar el producto en el supermercado, estar el cliente en este y tener dinero para pagar el producto.
Flujo principal	Acción actor	Acción sistema
	El cliente entra al supermercado	
	El cliente se dirige al producto	
	El cliente encuentra el producto	
	El cliente coge el producto y se dirige a la caja	
	El cliente espera en la cola y pone el producto en la cinta	
	El dependiente coge el producto y lo pasa por el escáner	El lector lee el código de barras del producto y se comunica con el sistema para comprobar el producto en la base de datos.
		El sistema le indica el precio del producto al empleado.
	El empleado le comunica el precio del producto al cliente	
	El empleado le indica al cliente cómo va a pagar el producto.	
	El cliente le indica que lo pagará en metálico y le da el dinero.	
	El empleado coge el dinero e introduce la cantidad en el cajero.	
		El cajero indica la cantidad a devolver.
	El empleado le da la vuelta al cliente	
	El empleado envía la confirmación de venta por el cajero	El sistema recibe la confirmación de la venta.
		El sistema actualiza la base de datos con la información de la venta.
	El cajero imprime el ticket de la compra y el empleado se lo da al cliente	
	El cliente coge el ticket junto a su compra y sale de la tienda.	
Flujos alternativos
Flujo alternativo 1	El cliente decide pagar con tarjeta.	El dependiente le pide la tarjeta.
	El cliente le da la tarjeta al dependiente	El dependiente coge la tarjeta y la inserta en el terminal.
	El cliente introduce el pin para realizar el pago de la compra	La tarjeta se comunica con la central bancaria para confirmar el pago.
	La central confirma la transferencia	La central envía el recibo al terminal.
