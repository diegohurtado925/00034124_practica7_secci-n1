# 00034124_practica7_secci-n1

¿Cual es la diferencia entre autenticacion y autorizacion?
Autenticación: Verifica quién eres, como que fuera una prueba de identidad

Autorización: Verifica qué puedes hacer (comprueba que permisos tenemos para acceder a un recurso).


¿Cual es la función del token JWT en la guía?
El token JWT (JSON Web Token) es una credencial digital que se usa después de la autenticación.

El servidor lo genera cuando inicias sesión.

la aplicación lo envía en cada solicitud a la API.

Permite al backend verificar la identidad y los permisos sin tener que volver a pedir el usuario y contraseña.