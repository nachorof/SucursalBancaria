<img width="251" height="151" alt="image" src="https://github.com/user-attachments/assets/b0708f5e-aad7-4db2-9a81-6d9c8aadadc6" />

# Apertura de una nueva sucursal
Una sucursal bancaria perteneciente a Maze Bank requiere disponer de una BD para gestionar las cuentas de los clientes.

## 🧑‍🦱 Condiciones
Para ser cliente del banco se requiere su nif, nombre, primer apellido y segundo apellido en caso de que lo tenga. También se recogerá una calificación de cliente que irá desde la A (excelente) a la F (cliente con solvencia financiera comprometida) sabiendo que el ranking otorgado en el alta es C. 

Un cliente puede tener una o más cuentas. Las cuentas pueden tener más de un titular. 

## 💰 Condiciones de las cuentas 
Las cuentas permiten un descubierto de hasta 1500€.

Las cuentas se identifican por su IBAN:
* Código de país (ES para España)
* Dos dígitos de control
* Cuatro dígitos para la entidad bancaria (0976)
* Cuatro dígitos para el código de la oficina (1212 es el código de la sucursal)
* Dos dígitos de control del número de cuenta
* Diez dígitos para el número de cuenta (de asignación automática según alta de cuentas)

Aunque los dígitos de control se pueden calcular a partir de un algoritmo, por el momento se consideran como datos no calculados.

## 🏢 Necesidades de la oficina
El personal para poner en marcha la oficina consta de:
* Gestor de caja:
  * Necesita poder buscar a sus clientes por NIF.
  * Necesita visualizar  nombre y primer apellido únicamente del cliente.
  * Bajo ningún concepto puede tener acceso a la clasificación del cliente.
* Director:
  * Desde las oficinas centrales le pedirán un reporte semanal de los clientes con descubiertos.  

## 🗺️ Proyectos futuros
Los siguientes proyectos tendrán lugar próximamente y, por ese motivo, no requieren implementación inmediata pero sí un **plan de acción**.

* Se plantea el uso de 2 réplicas de la base de datos:
  * Una réplica con tiempos de acceso bajo y cuya finalidad sea para que los clientes consulten sus saldos.
  * Otra réplica independiente donde se irán dando de alta los nuevos clientes y/o las nuevas cuentas que se replicarán regularmente (en menos de 24 horas) a la réplica de consultas.
  * El SGBD es MySQL; es necesario planificar el detalle que diferencia a cada réplica y dejar preparada la consulta para modificar las tablas de la réplica de lectura. 

* La entidad bancaria está trabajando en un programa de clientes VIP:
  * Los detalles de estos clientes están en la BD de las oficinas centrales de MAZE BANK: intranet.maze.bank/basedatos/vips .
  * El usuario de acceso es **suc1212** y la contraseña es el usuario en orden invertido.
  * Hay que dejar preparada la consulta sabiendo que los datos de los clientes VIP tienen exactamente la misma información que los clientes de la sucursal.
 
* Propón un plan de back-up.
  
* Prepara entornos de prueba. 
