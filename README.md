<p align="center">
  <img src="app/src/main/res/drawable/letra_logo.png" alt="Al Toque Logo" width="250"/>
</p>

# Al Toque

## 📋 Descripción

Aplicación móvil de delivery de comida que conecta clientes con repartidores, permitiendo realizar pedidos en línea con seguimiento GPS en tiempo real. Gestiona autenticación, catálogo de productos, carrito de compras y rutas de entrega.

## ✨ Funcionalidades

- **Autenticación dual** — Clientes mediante Firebase Auth; repartidores mediante autenticación local con SQLite.
- **Catálogo de productos** — Navegación por categorías con búsqueda en tiempo real y carga de imágenes desde URL vía Glide.
- **Carrito de compras persistente** — Almacenado en Firebase Realtime Database por usuario, con actualización dinámica de cantidades y precios.
- **Checkout con selección de dirección** — Ingreso de dirección mediante Google Places Autocomplete, GPS del dispositivo o selección interactiva en mapa Google Maps.
- **Seguimiento en vivo del repartidor** — Mapa con marcador dinámico del repartidor, destino del cliente y polyline de ruta, actualizado cada 2 segundos.
- **Chat y soporte** — Chat simulado cliente-repartidor con burbujas de mensaje y acceso directo a soporte vía WhatsApp.

## 🛠 Stack Tecnológico

| Capa | Tecnologías |
|------|------------|
| **Lenguaje** | Kotlin |
| **Frontend** | Android SDK, Jetpack (ViewPager2, DrawerLayout, NavigationView, SplashScreen API), Material Design |
| **Backend** | Firebase Authentication, Firebase Realtime Database |
| **Base de datos** | Firebase Realtime Database (clientes), SQLite (repartidores, pedidos, direcciones) |
| **Mapas y ubicación** | Google Maps SDK, Google Places API, Fused Location Provider (GPS) |
| **Red** | Retrofit 2 + Gson (consumo de API de productos) |
| **Imágenes** | Glide (carga y cache desde URL) |
| **Animaciones** | Lottie |

## 📁 Estructura del Proyecto

```
com.cibertec.proyectogrupo4_dami/
├── adapter/              # Adaptadores para RecyclerView
│   ├── CarritoAdapter.kt
│   ├── PedidoAdapter.kt
│   ├── ProductApiAdapter.kt
│   └── SliderAdapter.kt
├── data/                 # Capa de datos
│   ├── AppDatabaseHelper.kt    # SQLite helper
│   ├── FakeStoreApi.kt         # Interface Retrofit
│   └── ProductApiService.kt    # Cliente Retrofit
├── entity/               # Modelos de datos
│   ├── Carrito.kt
│   ├── Pedido.kt
│   ├── Producto.kt
│   └── Usuario.kt
├── Fragment/             # Fragmentos
│   ├── CarritoFragment.kt
│   ├── CategoriaFragment.kt
│   ├── Inicio_MenuActivity.kt  # Activity contenedora con Drawer
│   └── ProductsApiFragment.kt
└── ui/                   # Activities
    ├── AccesoActivity.kt              # Login cliente
    ├── AccesoRepartidorActivity.kt    # Login repartidor
    ├── CheckoutActivity.kt            # Confirmación de pedido
    ├── ContactoRepartidorActivity.kt  # Chat
    ├── EstadoPedidoActivity.kt        # Estado del pedido
    ├── FormularioEntregaActivity.kt   # Dirección de entrega
    ├── InicioSesionActivity.kt        # Landing / slider
    ├── RegistroActivity.kt            # Registro cliente
    ├── RegistroRepartidorActivity.kt  # Registro repartidor
    ├── RepartidorMenuActivity.kt      # Dashboard repartidor
    ├── RutaEntregaActivity.kt         # Mapa de ruta en vivo
    ├── SeleccionarUbicacionActivity.kt # Selector de ubicación en mapa
    └── SplashActivity.kt             # Pantalla de carga
```

## 🚀 Requisitos Previos

- Android Studio Hedgehog (2023.1.1) o superior
- JDK 11
- Dispositivo físico o emulador con Google Play Services
- Una cuenta de Firebase con proyecto activo
- Una clave de API de Google Maps (Maps SDK + Places API habilitados)

## 🔧 Configuración y Ejecución

1. **Clonar el repositorio**

   ```bash
   git clone https://github.com/tu_usuario/al-toque.git
   ```

2. **Configurar Firebase**

   - Descarga el archivo `google-services.json` desde la consola de Firebase y colócalo en la raíz del módulo `app/`.

3. **Configurar Google Maps API Key**

   - Abre (o crea) el archivo `local.properties` en la raíz del proyecto y agrega tu clave:

     ```properties
     MAPS_API_KEY=TU_API_KEY_DE_GOOGLE_MAPS
     ```

4. **Sincronizar y ejecutar**

   - Abre el proyecto en Android Studio.
   - Espera a que Gradle sincronice las dependencias.
   - Selecciona un dispositivo o emulador y presiona **Run**.

> **Nota:** La base de datos Firebase Realtime Database utilizada para el catálogo de productos y carrito de compras debe estar creada con las reglas de seguridad adecuadas. Las colecciones esperadas son `products/` y `usuarios/{uid}/CarritoCompras/`.
