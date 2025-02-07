Aquí está una wiki para GitHub basada en el código que proporcionaste, estructurada con secciones claras:

---

# **Wiki: Sistema de Gestión de Ventas de Zapatos**

## **Descripción del Proyecto**
Este proyecto es una aplicación de escritorio en C# para gestionar las ventas diarias de tres marcas de zapatos: Adidas, Nike y Puma. Permite registrar, visualizar y filtrar las ventas por marca en diferentes días de la semana, con una interfaz amigable basada en Windows Forms.

---

## **Estructura del Proyecto**
### **1. Clase `VentaDia`**
Representa una venta diaria para las marcas Adidas, Nike y Puma.
#### **Propiedades:**
- `Dia` (string): Día de la semana.
- `Adidas` (int): Cantidad de zapatos Adidas vendidos.
- `Nike` (int): Cantidad de zapatos Nike vendidos.
- `Puma` (int): Cantidad de zapatos Puma vendidos.
- `PrecioAdidas` (decimal): Precio unitario de los zapatos Adidas.
- `PrecioNike` (decimal): Precio unitario de los zapatos Nike.
- `PrecioPuma` (decimal): Precio unitario de los zapatos Puma.

#### **Métodos:**
- `CalcularTotalVentas()`: Calcula el total de las ventas del día.
- `ToString()`: Devuelve una representación en texto de la venta.

---

### **2. Clase `ListZapatos`**
Gestiona una lista de ventas diarias.
#### **Propiedades:**
- `ventasSemana` (List<VentaDia>): Lista que almacena las ventas.

#### **Métodos:**
- `AgregarVenta(VentaDia venta)`: Agrega una venta a la lista.
- `ObtenerVentas()`: Devuelve todas las ventas registradas.
- `FiltrarVentasPorMarca(string marca)`: Filtra las ventas por la marca especificada (`"adidas"`, `"nike"`, `"puma"`).

---

### **3. Formulario Principal (`Form1`)**
Permite ingresar y registrar las ventas de cada día.
#### **Características:**
- Selección del día de la semana.
- Ingreso de la cantidad y precio de zapatos vendidos para cada marca.
- Validación de datos ingresados.
- Botón para guardar la venta.
- Redirección a un segundo formulario para ver las ventas registradas.

---

### **4. Formulario de Visualización (`Form2`)**
Muestra las ventas registradas en un `DataGridView`.
#### **Características:**
- Botones para filtrar ventas por marca (`Adidas`, `Nike`, `Puma`).
- Visualización del total de ventas por día.
- Opción para regresar al formulario principal o salir de la aplicación.

---

## **Interfaz de Usuario**
1. **Formulario Principal (`Form1`)**  
   Permite registrar ventas diarias de forma rápida y sencilla.
   
2. **Formulario de Visualización (`Form2`)**  
   Muestra las ventas en un formato de tabla con opciones de filtro.

---

## **Cómo Ejecutar el Proyecto**
1. Clona este repositorio en tu máquina local.
2. Abre el proyecto en Visual Studio.
3. Compila y ejecuta la aplicación.
4. Registra las ventas en el formulario principal y utiliza el formulario secundario para visualizarlas.

---

## **Ejemplos de Uso**
### Registro de una venta:  
- Día: Lunes  
- Adidas: 5 unidades a $50 cada uno  
- Nike: 3 unidades a $70 cada uno  
- Puma: 4 unidades a $60 cada uno  

El total calculado será:  
`(5 * 50) + (3 * 70) + (4 * 60) = $770`

---

