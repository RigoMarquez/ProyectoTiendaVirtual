# VirtualSport: tienda deportiva en Java

Aplicación de escritorio con interfaz gráfica (**Java Swing**) que simula una tienda virtual de ropa y calzado deportivo. El usuario consulta el catálogo, se registra, inicia sesión, arma su carrito y paga en efectivo o con tarjeta. Al final la aplicación genera la factura.

Proyecto académico de Programación, Ingeniería de Sistemas, Universidad Popular del Cesar.

![Pantalla de inicio](docs/capturas/inicio.png)

## Funcionalidades

- **Catálogo** de ropa y calzado con precio, referencia y selección de talla. Sin iniciar sesión se puede ver el catálogo, pero no comprar.
- **Registro e inicio de sesión** de usuarios.
- **Carrito de compras:** agregar productos, eliminarlos y calcular el total con IVA.
- **Pago** en efectivo o con tarjeta crédito/débito, con validación de los datos del comprador y de la tarjeta.
- **Factura** de la compra y registro de las ventas.

| Catálogo de calzado | Carrito y pago |
|---|---|
| ![Catálogo de calzado](docs/capturas/catalogo-calzado.png) | ![Carrito y pago](docs/capturas/carrito.png) |

## Arquitectura

El código sigue el patrón **MVC**:

```
src/
├── CONTROLADOR/   Punto de entrada (Inicial.java)
├── MODELO/        Clases de dominio (Productos, Usuario, Persona, Pago, Tarjeta)
│                  y acceso a archivos (ArchivoUsuario, ArchivoCarrito, ArchivoVentas)
├── VISTA/         Ventanas Swing (JFrame) diseñadas con el editor de NetBeans
└── images/        Imágenes de la interfaz y de los productos
```

**Persistencia:** los datos se guardan en archivos de texto que la aplicación crea en la carpeta desde donde se ejecuta: `UsuariosRegistrados.txt`, `Carrito.txt` y `Ventas.txt`.

**Conceptos aplicados:** programación orientada a objetos (herencia `Tarjeta extends Pago`, la interfaz `Registrable`, encapsulamiento), manejo de archivos con `FileReader`/`FileWriter`, validación con expresiones regulares y eventos de Swing.

## Requisitos

- **Java 22 o superior** (JDK o JRE).

## Cómo ejecutarlo

**Opción 1: el JAR ya compilado**

```bash
git clone https://github.com/RigoMarquez/ProyectoTiendaVirtual.git
cd ProyectoTiendaVirtual
java -jar dist/PROYECTO.jar
```

En Windows también puedes abrir `dist/PROYECTO.jar` con doble clic. La carpeta `dist/lib/` debe quedar junto al JAR, porque contiene `AbsoluteLayout.jar`, que usan las ventanas.

**Opción 2: desde NetBeans**

Abre la carpeta como proyecto (*File → Open Project*) y ejecútalo. La clase principal es `CONTROLADOR.Inicial`.

## Tecnologías

Java · Swing · NetBeans · Apache Ant

## Nota

Las imágenes de productos son de marcas comerciales y se usan solo con fines académicos.

## Autor

**Rigoberto Márquez Fernández**: [github.com/RigoMarquez](https://github.com/RigoMarquez)
