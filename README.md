# 💱 Conversor de Monedas - Exchange Rate API

Aplicación de consola en Java que permite convertir entre diferentes monedas utilizando tasas de cambio en tiempo real a través de la API de ExchangeRate-API.

## 📋 Descripción

Este proyecto es un conversor de monedas interactivo que ofrece conversiones predefinidas entre las monedas más comunes (USD, MXN, EUR, BRL) y también permite realizar conversiones personalizadas entre cualquier par de monedas soportadas por la API.

## ✨ Características

- ✅ Conversiones predefinidas entre monedas populares
- ✅ Opción de conversión personalizada entre cualquier moneda
- ✅ Tasas de cambio actualizadas en tiempo real
- ✅ Interfaz de consola intuitiva y fácil de usar
- ✅ Sin dependencias externas (solo Java estándar)
- ✅ Manejo de errores robusto

## 🚀 Conversiones Predefinidas

1. Dólar (USD) → Peso Mexicano (MXN)
2. Peso Mexicano (MXN) → Dólar (USD)
3. Dólar (USD) → Euro (EUR)
4. Euro (EUR) → Dólar (USD)
5. Dólar (USD) → Real Brasileño (BRL)
6. Real Brasileño (BRL) → Dólar (USD)
7. Conversión personalizada (cualquier moneda)

## 🛠️ Requisitos

- Java JDK 8 o superior
- IntelliJ IDEA (recomendado) o cualquier IDE de Java
- Conexión a Internet
- API Key de ExchangeRate-API (gratuita)

2. **Obtén tu API Key gratuita:**
   - Visita: [ExchangeRate-API](https://www.exchangerate-api.com/)
   - Regístrate de forma gratuita
   - Copia tu API Key

3. **Configura tu API Key:**
   - Abre el archivo `CurrencyConverter.java`
   - En la línea 11, reemplaza `"TU_API_KEY"` con tu clave:
java
   private static final String API_KEY = "tu_clave_aqui";

4. **Compila y ejecuta:**
   - Abre el proyecto en tu IDE
   - Ejecuta la clase `CurrencyConverter`

## 💻 Uso

1. Ejecuta el programa
2. Selecciona una opción del menú (1-8)
3. Ingresa la cantidad a convertir
4. Obtén el resultado con la tasa de cambio actualizada

### Ejemplo de uso:

===========================================
   CONVERSOR DE MONEDAS - ExchangeRate API
===========================================

--- MENÚ DE CONVERSIÓN ---
1. Dólar (USD) → Peso Mexicano (MXN)
2. Peso Mexicano (MXN) → Dólar (USD)
3. Dólar (USD) → Euro (EUR)
4. Euro (EUR) → Dólar (USD)
5. Dólar (USD) → Real Brasileño (BRL)
6. Real Brasileño (BRL) → Dólar (USD)
7. Conversión personalizada
8. Salir

Selecciona una opción: 1

Ingresa la cantidad en USD: 100

✅ RESULTADO DE LA CONVERSIÓN:
   100.00 USD = 1697.50 MXN
   Tasa de cambio: 1 USD = 16.9750 MXN

## 🏗️ Estructura del Proyecto
convertidordemonedas/
│
├── src/
│   └── CurrencyConverter.java    # Clase principal
│
├── README.md                      # Este archivo
└── .gitignore                     

## 🔧 Tecnologías Utilizadas

- **Java** - Lenguaje de programación
- **HttpURLConnection** - Para realizar peticiones HTTP
- **ExchangeRate-API** - API de tasas de cambio

## 📝 Notas Importantes

- La API gratuita tiene un límite de 1,500 peticiones por mes
- Las tasas de cambio se actualizan diariamente
- El código no requiere librerías externas, solo Java estándar
- Se recomienda no compartir tu API Key públicamente

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para cambios importantes:

1. Haz fork del proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

**Irvin Francisco Jarquin Torres**
- GitHub: [@IrvinFranciscoJarquinTorres](https://github.com/IrvinFranciscoJarquinTorres)

## 🙏 Agradecimientos

- [ExchangeRate-API](https://www.exchangerate-api.com/) por proporcionar la API gratuita
- Alura Latam - ONE (Oracle Next Education) por la inspiración del proyecto


---

⭐ Si este proyecto te fue útil, ¡no olvides darle una estrella!
