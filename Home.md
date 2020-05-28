Welcome to the twQ103_1920-twq103-we-think-center wiki!

Bienvenido al servicio de compra de entradas del We-Think-Center, lugar emblemático de Madrid donde podrá disfrutar de los mejores eventos de la Comunidad.

En primer lugar, observamos un menú de inicio en el que el cliente ha de registrarse en el fichero "REGISTRO.txt" para poder realizar la compra de las entradas. Distinguiremos dos casos:

* El cliente dispone de una cuenta realizada con anterioridad en la que introduciendo su PIN podrá acceder al servicio. Donde tenemos guardados datos personales como su DNI.

* El cliente no dispone de una cuenta, por ello, ha de crear una. La nueva cuenta no debe tener el mismo nombre de usuario que alguna registrada con anterioridad, en el caso de que introdujese un usuario existente, le volvería a pedir otro nombre de usuario. Para el caso contrario, el cliente  se registra con el usuario que ha introducido donde el programa le pedirá datos personales como un código PIN con el que podrá acceder a su cuenta y el NIF para finalizar de manera legal con el servicio.

Acabamos de recorrer el Registro del usuario, tras registrarse, se encuentra con un menú que gestiona los eventos:

* Si selecciona la opción 1, el cliente tiene a su disposición el calendario con los eventos que tiene cada día el We-Think-Center en el que se creó un fichero "CALENDARIO.txt" con el día, mes y año, con el respectivo nombre del evento con su precio.

* Si selecciona la opción 2, se efectúa el pago de la entrada donde le aparecerá el precio de la entrada en función del nombre del evento que ha introducido. El programa lo leerá a través de la librería string.h que comprobará evento a evento si coincide el nombre introducido con un evento existente, si no encuentra dicho evento solicitará el nombre del evento teniendo la posibilidad de volver a ver el calendario de nuevo o salir del sistema. Una vez coincida el nombre, se imprimirá en pantalla el precio de la entrada.

           1.  El cliente puede disponer de un código de descuento donde se rebajará el precio de la entrada un 15%, según: si el cliente dispone de un carnet joven, si dispone de un carnet universitario o introduciendo un código de descuento creado en un fichero "DESCUENTOS.txt" que mediante la librería string.h comprobaremos si es o no válido. Para los casos del carnet se solicitará a la entrada del evento el carnet para verificar.

           2.  El cliente no dispone de código de descuento y se dispone a efectuar el pago de la entrada.

El programa se cierra con un mensaje de "Vuelva pronto".
