# Hotel APP
### Proyecto que simula una aplicación de reservas de un hotel. El objetivo de la aplicación es poder seleccionar fechas disponibles para un total de 7 habitaciones. Posteriormente dicha selección muestra el valor económico de la reserva y almacena dicha información en la base de datos en caso de confirmarse como positiva. La aplicación además gestiona el alta de socios y posee un panel para el administrador donde se pueden consultar algunos datos globales como la facturación en un periodo, porcentaje de ocupación y número de reservas.
![](https://user-images.githubusercontent.com/35290259/41490988-dc1a01a2-70f6-11e8-8f20-e8028cae311c.png)

### Flujo de Utilizacion
* Seleccionamos Fecha de Entrada y de Salida a través de los JDateChooser.
Se controla que los campos no queden vacíos o que se seleccionen periodos incoherentes como fechas de salida anteriores a la fecha de entrada.

* Escogemos una habitación. El sistema consulta en la base de datos las reservas existentes y discrimina las habitaciones ocupadas respecto a las que se encuentran disponibles. Muestra al usuario las opciones disponibles entre las habitaciones Dobles, indivudales o Suite. Del mismo modo, muestra el precio en temporada alta y temporada baja. Estos precios no serán necesariamente los definitivos, ya que el sistema evaluará las fechas elegidas posterioremente y mostrará el precio definitivo aplicando un coeficiente corrector que varía el precio no solo en función de la temporada sino de la ocupación del hotel en dicho periodo.
La temporada alta se considera: Fines de Semana, Julio y Agosto.
El coeficiente corrector aplicado para cada tipología de habitación encarece el precio o lo abarata en función de si la ocupación en dicho periodo sobrepasa el 60%.

* La aplicación muestra los precios para cada día especificando si se aplica la temporada alta o baja y el coeficiente corrector. Nos muestra también la suma final. El usuario puede continuar la reserva rellenando los datos del formulario y pulsando el botón de confirmar reserva.

* Si el sistema acepta la reserva, el sistema confirma que se ha realizado satisfactoriamente.

* Los usuarios pueden visitar la sección Hotel que dispone de un carrusel de imagenes del hotel.

* Los usuarios pueden hacerse socios del hotel en la ventana Hazte Socio. Tras rellenar el formulario, la aplicación genera automáticamente un nombre de usuario y contraseña y la almacena en la base de datos. Si el alta se realiza satisfactoriamente, envía un correo electrónico al usuario con el nombre de usuario y la contraseña generada. En caso de que no se pueda enviar el correo, una ventana emergente avisará al usuario de que el alta se ha realizado correctamente, pero que necesitará contactar con el hotel para que se le remitan los datos de acceso al sistema.

* Los usuarios pueden hacer Login y Log-Out en el sistema. Al hacerlo, el sistema no solicitará los datos de nuevo para realizar la reserva de una habitación, ya que los mostrará automáticamente.

* Los usuarios pueden ver sus reservas realizadas a través del histórico en el panel Mis Reservas.

* Existe un panel de administración accesible a través del icono de una llave. Se accede a este mediante la contraseña ADMIN, 1234. Dentro de este panel se pueden realizar consultas en periodos concretos. La información que se mostrará para ese periodo corresponde a la facturación estimada, número de reservas, porcentaje de ocupación durante el periodo. Además se muestra cada reserva con su identificador y datos propios de esta. Un esquema visual nos muestra las habitaciones que han sido ocupadas y las que no en dicho periodo. Las ocupadas se muestran en color rojo y las no ocupadas en verde.