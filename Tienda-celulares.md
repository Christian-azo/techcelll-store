# TechCell Store
## Catalogo de celulares
### Ofertas del mes
- Samsung Galaxy S24 
- iPhone 15 Pro
- Xiaomi Redmi Note 13

1. Selecciona tu celular
2. Agregalo al carrito
3. Realiza tu pago

**Precio especial** solo por hoy

*Disponible en colores: negro, blanco, y azul*

[Visita nuestra tienda](https://techcellstore.com)

![Logo TechCell](https://via.placeholder.com/150)

````python
productos = ["Samsung S24", "iPhone 15", "Xiaomi Note 13"]
for producto in productos:
    print(f"Disponible: {producto})
````
---

# TechCell Store - Documentacion del sistema

## Descripcion 
**TechCell** es una tienda en linea de celulares que permite a los usuarios explorar, comparar y comprar dispositivos moviles

## Tecnologias utilizadas 
- Python 
- HTML5 y CSS3 
- Visual Studio Code

## Instrucciones de uso 
1. Clona el repositorio
2. Ejecuta el archivo principal 
3. Abre el navegador en localhost:3000

## Codigo principal - Carrito de compras 

```python
# Sistema de carrito de compras - TechCell Store

carrito = []

def agregar_producto(nombre, precio):
    carrito.append({"producto": nombre, "precio": precio})
    print(f"{nombre} agregado al carrito."

def mostrar_carrito():
    print("\n--- Tu carrito ---")
    total = 0
    for item in carrito:
        print(f"{item['producto']}: ${item['precio']}")
        total += item['precio']
    print(f"total: ${total}")

agregar_producto("Samsung Galaxy S24", 15999)
agregar_producto("iPhone 15 Pro", 24999)
mostrar_carrito()
```
## Resultado esperado
Al ejecutar el programa veras

```
Samsung Galaxy S24 agregado al carrito.
iPhone 15 Pro agregado al carrito.

--- Tu carrito  ---
Samsung Galaxy S24:$15999
iPhone 15 Pro:$24999
total:$40998
```

## Enlace al repositorio 

[Ver proyecto en GitHub](https://github.com/Christian-azo/techcell-store)
