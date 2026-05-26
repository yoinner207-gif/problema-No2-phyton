


    """
    def calcular_precio_final(categoria_producto, precio_base, categoria_objetivo, umbral_precio):
    Módulo para calcular el precio final de un producto.
    Aplica un 15% de descuento si cumple con la categoría objetivo y el umbral de precio.
    """
    if categoria_producto == categoria_objetivo and precio_base > umbral_precio:
        descuento = precio_base * 0.15
        return precio_base - descuento
    else:
        return precio_base




    def main():
    # 1. Matriz: [Nombre del Producto, Categoría, Precio Base] (Mínimo 6 productos)
    menu = [
        ["Hamburguesa Sencilla", "Plato Principal", 18000],
        ["Pizza Familiar", "Plato Principal", 45000],
        ["Gaseosa 400ml", "Bebida", 5000],
        ["Jugo de Mora", "Bebida", 8000],
        ["Brownie con Helado", "Postre", 15000],
        ["Cheesecake", "Postre", 12000]
    ] 
    Definimos las condiciones para la promoción
    categoria_promocion = "Plato Principal"
    umbral = 20000
     print("--- REPORTE DE PRECIOS CON PROMOCIÓN ---")
      # 2. Recorrer la matriz y generar la salida
    for producto in menu:
        nombre = producto[0]
        categoria = producto[1]
        precio_base = producto[2]
        # Llamado al módulo para calcular el precio
        precio_final = calcular_precio_final(categoria, precio_base, categoria_promocion, umbral)
        
 
        

  
      # 3. Salida por pantalla
        print(f"Producto: {nombre}")
        print(f"Precio Base: ${precio_base}")
        print(f"Precio Final: ${precio_final}")
        print("-" * 40)
        
        if __name__ == "__main__":
    main()

    



    

     
