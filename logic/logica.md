# ViajaYa

## Descripción

**ViajaYa** es una aplicación móvil diseñada para facilitar la compra de boletos de autobuses interprovinciales en Ecuador. Su objetivo es centralizar en una sola plataforma la oferta de diferentes cooperativas de transporte, permitiendo a los usuarios consultar rutas, horarios y adquirir sus boletos de forma rápida y segura.

La aplicación busca automatizar un proceso que tradicionalmente se realiza de manera presencial o mediante distintos canales de comunicación, ofreciendo una experiencia más cómoda tanto para los pasajeros como para las cooperativas afiliadas.

---

## Objetivo del Proyecto

Desarrollar una aplicación móvil que permita la compra de boletos de autobuses interprovinciales mediante la integración con diversas cooperativas de transporte, tales como:

* Cooperativa Baños
* Cooperativa Putumayo
* Otras cooperativas afiliadas

El propósito es simplificar el proceso de compra, reducir tiempos de espera y ofrecer una plataforma moderna para la gestión de viajes.

---

## Prototipo

En esta primera etapa, el proyecto fue desarrollado como un prototipo en **Scratch**, con el objetivo de definir el flujo de navegación y la interfaz de usuario antes de la implementación definitiva.

Actualmente el prototipo se encuentra organizado en diferentes vistas o pantallas.

### Pantallas iniciales

1. Pantalla de presentación (Logo).
2. Pantalla de inicio de sesión (Login).

A partir de estas vistas se desarrolla el flujo principal de navegación de la aplicación.

---

## Características principales

* Inicio de sesión de usuarios.
* Consulta de cooperativas disponibles.
* Compra de boletos de transporte interprovincial.
* Automatización del proceso de adquisición de pasajes.
* Interfaz móvil sencilla e intuitiva.

---

## Estado del Proyecto

🚧 En desarrollo.

Actualmente se encuentra en fase de prototipado y diseño del flujo de navegación mediante Scratch.

---

## Tecnologías utilizadas

* Scratch (Prototipo)
* Git
* GitHub

---

## Flujo Principal de la Aplicación

El siguiente diagrama describe el flujo principal que sigue un usuario al utilizar la aplicación **ViajaYa**.

1. Iniciar sesión o registrarse.
2. Seleccionar la cooperativa de transporte.
3. Elegir el lugar de origen.
4. Elegir el destino del viaje.
5. Seleccionar la fecha y hora disponibles.
6. Escoger el asiento de preferencia.
7. Ingresar la información necesaria para realizar el pago.
8. Confirmar la compra del boleto.
9. Recibir el comprobante de pago y el boleto electrónico:

   * Disponible dentro de la aplicación.
   * Enviado al correo electrónico registrado.
10. Regresar a la pantalla principal para realizar otra consulta o compra.

**Nota:** Durante cualquier etapa del proceso, el usuario puede regresar a la pantalla anterior o cancelar la compra, retornando al menú principal sin completar la transacción.

---

## Pseudocódigo

### Pantalla 1: Pantalla de Inicio (Splash Screen)

```text
Inicio

Mostrar el logo de ViajaYa

Esperar 3 segundos

Ir a la pantalla de Inicio de Sesión

Fin
```

---

### Pantalla 2: Inicio de Sesión

```text
Inicio

Mostrar formulario de Inicio de Sesión

El usuario puede:

1. Iniciar sesión

    Ingresar correo electrónico
    Ingresar contraseña

    Verificar credenciales

    Si las credenciales son correctas entonces
        Ir a la pantalla principal
    Sino
        Mostrar mensaje:
        "Correo o contraseña incorrectos"

2. Registrarse

    Solicitar:
        - Nombre completo
        - Correo electrónico
        - Contraseña

    Registrar usuario

    Ir a la pantalla principal

3. Olvidé mi contraseña

    Solicitar correo electrónico

    Enviar código de verificación al correo

    Mostrar pantalla para ingresar el código

    Verificar código

    Si el código es correcto
        Permitir crear una nueva contraseña
    Sino
        Mostrar mensaje de error

4. Iniciar sesión con Google

    Autenticar con cuenta de Google

    Si la autenticación es correcta
        Ir a la pantalla principal
    Sino
        Mostrar mensaje de error

Fin
```

---

## Pseudocódigo del Flujo Principal

```text
Inicio

Mostrar pantalla principal

Mientras el usuario no cancele el proceso

    Seleccionar cooperativa

    Seleccionar lugar de origen

    Seleccionar destino

    Seleccionar fecha y hora del viaje

    Mostrar asientos disponibles

    Seleccionar asiento

    Ingresar datos para el pago

    Procesar pago

    Si el pago es exitoso entonces

        Generar boleto electrónico

        Generar comprobante de pago

        Guardar boleto en la aplicación

        Enviar boleto y comprobante al correo electrónico

        Mostrar mensaje:
        "Compra realizada con éxito"

        Regresar a la pantalla principal

    Sino

        Mostrar mensaje:
        "No fue posible procesar el pago"

        Permitir reintentar o cancelar

Fin Mientras

Fin
```

## Próximas mejoras

* Integrar todas las pantallas funcionales.
* Incorporar la consulta de horarios y rutas.
* Implementar el sistema de compra de boletos.
* Integrar múltiples cooperativas de transporte.


## Desarrolladores
Hecho por: Andrés Lugmaña, Dana Murillo y Fernando Enriquez