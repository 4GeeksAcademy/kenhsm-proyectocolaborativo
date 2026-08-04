# 📝 Especificaciones del Proyecto (SPECS)

⚠️ **IMPORTANTE:** En este proyecto solo usaremos **HTML y Tailwind CSS**. No debes incluir tecnologías más avanzadas (por ejemplo, React).

## 1) Página de inicio (Home)
* **Barra superior (navbar):**
  * Logo
  * Barra de búsqueda
  * Menú de cuenta de usuario
* **Sección Hero:** Destacando productos especiales o campañas de la marca.
* **Listados horizontales (cards de producto):** Dos secciones principales:
  * Nuevos lanzamientos
  * Más vendidos
* **Footer:**
  * Categorías: calzado, camisas, pantalones, accesorios
  * Legal: términos y condiciones, política de privacidad, sobre la marca
  * Contacto

*(Nota: La navbar y el footer se reutilizan en todas las demás vistas).*

## 2) Catálogo
* Mantiene navbar y footer.
* **Barra de filtros** (antes del listado):
  * Filtro por categoría
  * Filtro por talla
* **Listado de productos:** Rejilla (grid) 4×5 (20 productos visibles como referencia).

## 3) Vista de producto
* Mantiene navbar y footer.
* **Diseño en dos columnas:**
  * **Izquierda:** Foto del producto ocupando aproximadamente la mitad del ancho.
  * **Derecha (Información principal):**
    * Nombre
    * Código o referencia
    * Talla
    * Precio
    * Selector de cantidad
    * Botón "Agregar al carrito"
* **Descripción detallada** (debajo de las columnas):
  * Materiales
  * Uso recomendado / escenarios donde se puede usar la prenda

## 4) Carrito
* Mantiene navbar y footer.
* **Vista completa:** Vista completa del carrito (no un panel lateral).
* **Listado de productos añadidos** (añadir 3 productos de ejemplo para mostrar el comportamiento visual), incluyendo:
  * Miniatura
  * Precio unitario
  * Cantidad
  * Total por producto
* **Cuadro de totalización:**
  * Subtotal
  * Impuestos
  * Total
  * Botón "Comprar"

## 5) Formulario de pago (Checkout)
* Mantiene navbar y footer.
* **Flujo en 3 pasos:**
  1. Datos personales
  2. Dirección de entrega
  3. Pago con tarjeta (datos de tarjeta)
"""