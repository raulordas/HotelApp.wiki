# Hotel APP
### Proyecto que simula una aplicación de reservas de un hotel. El objetivo de la aplicación es poder seleccionar fechas disponibles para un total de 7 habitaciones. Posteriormente dicha selección muestra el valor económico de la reserva y almacena dicha información en la base de datos en caso de confirmarse como positiva. La aplicación además gestiona el alta de socios y posee un panel para el administrador donde se pueden consultar algunos datos globales como la facturación en un periodo, porcentaje de ocupación y número de reservas.
![](https://user-images.githubusercontent.com/35290259/41490988-dc1a01a2-70f6-11e8-8f20-e8028cae311c.png)

### Flujo de Utilizacion
* Seleccionamos Fecha de Entrada y de Salida a través de los JDateChooser.
Se controla que los campos no queden vacíos o que se seleccionen periodos incoherentes como fechas de salida anteriores a la fecha de entrada.

* Escogemos una habitación. El sistema consulta en la base de datos las reservas existentes y discrimina las habitaciones ocupadas respecto a las que se encuentran disponibles. Muestra al usuario las opciones disponibles entre las habitaciones Dobles, indivudales o Suite. Del mismo modo, muestra el precio en temporada alta y temporada baja. Estos precios no serán necesariamente los definitivos, ya que el sistema evaluará las fechas elegidas posterioremente y mostrará el precio definitivo aplicando un coeficiente corrector que varía el precio no solo en función de la temporada sino de la ocupación del hotel en dicho periodo.
La temporada alta se considera: Fines de Semana, Julio y Agosto.
El coeficiente corrector aplicado para cada tipología de habitación encarece el precio o lo abarata en función de si la ocupación en dicho periodo sobrepasa el 60%.

