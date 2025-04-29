# Especificación de Requerimientos (DERCAS)
## REQUISITOS DE PROYECTO FLORICEL

**Nombre** | **Puesto**
--- | ---
Andrés Felipe Castellanos Alvarado | Project Manager
Angel Daniel Chalí Cajbón | Scrum Master
Eddy Adán Botzoc Mérida | Developer

**Fecha de entrega:** 25/05/2025

---

## Acerca de FLORYCELL

### MISIÓN
Ofrecer soluciones tecnológicas de alta calidad a través de la venta de teléfonos y servicios de reparación, brindando confianza, eficiencia y atención personalizada para satisfacer las necesidades de nuestros clientes.

### VISIÓN
Ser reconocidos como líderes en el mercado local por nuestro compromiso con la innovación, el excelente servicio al cliente y la contribución al desarrollo tecnológico de la comunidad.

### OBJETIVO
Garantizar la satisfacción del cliente a través de servicios de venta y reparación de teléfonos de alta calidad, estableciendo relaciones duraderas y fomentando la confianza en cada interacción.

---

## Objetivo del sistema
Brindar al usuario un espacio para conocer los productos que el cliente tiene a disposición

### Usuarios clave
- Cliente
- Usuario
- Vendedor

### Alcance y restricciones
**Alcances:**
- Actualizar los productos disponibles (imágenes y descripciones) y su precio
- Sitio en su mayoría de carácter informativo

**Restricciones:**
- Realizar cobros, pedidos en línea, control de inventario y flujo de efectivo

**Incluye:**
- Cliente (administrador)
- Usuario (visitante)
- Vendedor (Asesor de ventas)

### Requisitos no funcionales
- Tiempos de carga óptimos
- Soportar concurrencia de usuarios
- Diseño responsive adaptándose a dispositivos móviles, tablets y computadoras
- Compatibilidad con distintos navegadores (Edge, chrome, brave, safari, etc)

---

## Personas

| Persona | Como | quiero | para |
|---------|------|--------|------|
| Cliente | Administrador | Actualizar imágenes, precios, nombres, detalles del producto y añadir nuevos productos. | Dar a conocer los productos disponibles y mantener actualizada la oferta para los usuarios. |
| Usuario | Comprador / visitante | Visualizar fácilmente los productos y servicios de reparación disponibles, conocer las ubicaciones de las tiendas y los métodos de pago aceptados. | Tener información clara para planificar mi compra, calcular costos y elegir la tienda que mejor me convenga. |
| Vendedor | Asesor de Ventas | que el usuario tenga la opción de poder dirigirse al whatsapp de la tienda presionando un botón | Brindar atención personalizada, validar el inventario y concretar la venta de forma rápida y eficiente. |

---

## Casos de uso

---

## Criterios de Aceptación:

**El administrador debe poder:**
- Subir y cambiar imágenes de los productos en formatos estándar (como JPG o PNG).
- Editar precios, nombres y descripciones de los productos de forma sencilla.
- Agregar nuevos productos con todos los campos necesarios (nombre, precio, descripción e imagen).
- Cambios realizados en el panel de administración deben reflejarse en tiempo real en la landing page del catálogo.
- La interfaz del panel debe ser intuitiva, con instrucciones claras y validación de datos.
- El sistema debe mostrar un mensaje de confirmación al guardar los cambios (como "Producto actualizado exitosamente").
- Los usuarios no administradores (clientes) no deben tener acceso al panel ni a las funciones de edición.

**El usuario debe poder:**
- Visualizar claramente los productos y servicios disponibles con descripciones completas y precios.
- Identificar las ubicaciones físicas para recoger o consultar más detalles de los productos.
- Acceder a información detallada sobre los métodos de pago ofrecidos (efectivo, tarjeta, transferencia, etc.).
- El diseño de la página debe ser intuitivo, con elementos visuales organizados (como categorías o filtros para productos y servicios).
- La página debe cargar en menos de 3 segundos para garantizar una experiencia de usuario fluida.
- Toda la información debe ser accesible en menos de 3 clics.
- En caso de que algún producto o servicio no esté disponible, debe mostrarse un mensaje claro: "Producto/servicio no disponible actualmente".
- Los botones de acción (como "Más información" o "Contactar") deben funcionar correctamente, llevando al usuario al siguiente paso sin errores.

**El asesor debe poder:**
- Identificar la ubicación del cliente y redirigir automáticamente a la tienda más cercana.
- Acceder a la información del producto de interés, incluyendo características y disponibilidad, desde la plataforma.
- Brindar una experiencia fluida de comunicación mediante WhatsApp, con respuestas rápidas y precisas.
- La redirección al WhatsApp debe ser inmediata y funcional en dispositivos móviles y de escritorio.
- La plataforma debe garantizar la seguridad de los datos del cliente y cumplir con las normativas de protección de datos.
- El sistema debe incluir un mensaje claro al cliente que confirme la redirección (ej., "Te estamos conectando con el asesor de ventas más cercano").
- En caso de que el producto no esté disponible, el asesor debe poder sugerir alternativas o informar sobre plazos de reposición.

---

## Roles

| Rol | Acción | Frecuencia de uso | Plataforma |
|-----|--------|--------------------|------------|
| Cliente | Gestión de elementos del catálogo, incluyendo actualización y creación de nuevos productos. | Cada vez que se introducen nuevos productos o se modifican detalles existentes. | A través de un panel de administración accesible desde la landing page o sistema asociado. |
| Usuario | Explorar el catálogo de productos, precios, ubicaciones disponibles y los métodos de pago. | Cada vez que busco información sobre los productos o planificar una compra. | Visualización en la landing page desde cualquier dispositivo (móvil, tableta o computadora). |
| Vendedor | Identificar clientes interesados en productos específicos. Redirigirlos al WhatsApp de la tienda correspondiente. Proporcionar atención personalizada y gestionar consultas relacionadas con disponibilidad de productos. | Cada vez que un cliente muestra interés en adquirir un producto. | Herramienta de redirección implementada en la página web, conectada a WhatsApp. |