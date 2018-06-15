# Hotel APP
### Proyecto que simula una aplicación de reservas de un hotel. El objetivo de la aplicación es poder seleccionar fechas disponibles para un total de 7 habitaciones. Posteriormente dicha selección muestra el valor económico de la reserva y almacena dicha información en la base de datos en caso de confirmarse como positiva. La aplicación además gestiona el alta de socios y posee un panel para el administrador donde se pueden consultar algunos datos globales como la facturación en un periodo, porcentaje de ocupación y número de reservas.
![](https://user-images.githubusercontent.com/35290259/41490988-dc1a01a2-70f6-11e8-8f20-e8028cae311c.png)

### Flujo de Utilizacion
* Seleccionamos Fecha de Entrada y de Salida a través de los JDateChooser.
Se controla que los campos no queden vacíos o que se seleccionen periodos incoherentes como fechas de salida anteriores a la fecha de entrada.

