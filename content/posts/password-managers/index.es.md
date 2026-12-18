---
date: '2026-12-15T14:27:07+01:00'
draft: false
title: 'Gestores de contraseñas'
tags:
    - Basics-Conceptos básicos
    - General
translationKey: password-managers
---

¡Hola a todos!

En el día de hoy, vamos a dar una pequeña introducción sobre los gestores de contraseñas, distintos tipos que existen en el mercado y los motivos por los cuales son realmente útiles a la hora de defendernos contra posibles atacantes y facilitarnos la vida a nivel empresarial.

## Introducción y el porqué de este post

Como profesional que ha estado en este sector durante años, he visto varios errores a nivel de seguridad relacionados con la gestión de información confidencial. Ya no solo hablando de contraseñas, sino información de tarjetas de crédito, API tokens, claves privadas, etc.

Muchas de ellas almacenadas en texto plano en un archivo txt, un archivo Word "protegido" por contraseña, o simplemente escritas en un papel. Esperando a que cualquier tercero acceda fácilmente a ellas.

Es por esto que creo que es necesario compartir la existencia de estos maravillosos programas, porque ya no es solo algo que los empleados de IT usemos. Sino que se trata de una herramienta que nos puede ayudar tanto en nuestro día a día (Ya que ¿quién genera una contraseña realmente aleatoria para cada servicio y las memoriza...?), como a nivel profesional, independientemente de nuestro puesto.

Además, contrario a lo que piensen muchos, estos son realmente fáciles de configurar y usar a diario.

Antes de nada, para entender la necesidad de los gestores, os debo dar un contexto de los problemas asociados a las contraseñas y el por qué suelen ocurrir incidentes o ataques con ellas.

Para aquellos que no tengáis mucho conocimiento en informática, no os preocupéis, trataré de explicarlo de la forma más simple posible.

### Problema 1. La fuerza bruta

Los ataques de fuerza bruta consisten en intentar "adivinar" una contraseña probando todas las combinaciones posibles.

Por ejemplo, si se tratara de una contraseña numérica de 4 dígitos de un candado, primero empezaríamos por el 0001, luego el 0002... Y así hasta llegar al correcto.

Como entenderéis, esto tarda un rato con un candado... Pero en el caso de las contraseñas en el mundo informático, este proceso es relativamente rápido. Podemos estar hablando de probar miles de combinaciones por minuto con programas como hydra.

#### ¿Cómo solucionamos este problema?

Simple, hacemos que a los atacantes les cueste muchísimo tiempo adivinar nuestra contraseña. Hasta tal punto de que no les salga rentable. Para ello, generaremos una contraseña muy compleja y larga. Con números, mayúsculas, minúsculas, caracteres especiales, etc...

Un ejemplo de una contraseña compleja y larga podría ser:
ZaxO!+)!0R2.9;v&4"9w)[
Esta podría tardar años en crackearse.

`Sin embargo, una contraseña muy larga es complicada de recordar...`

### Problema 2. El reuso de las contraseñas y los patrones repetitivos

**Tendemos a repetir las contraseñas** (o variantes de estas) en varios servicios. Si un atacante consigue acceso a dos de nuestras contraseñas, es probable que este intuya nuestro proceso de generación de las mismas.

¡Y ojo! Que tengan acceso a una de nuestras contraseñas *puede* no depender de nosotros. Una empresa puede haber sufrido un hackeo en sus bases de datos de las aplicaciones y nuestra contraseña haya sido expuesta por ese motivo.

Para poner un ejemplo de patrones repetitivos:
- En Facebook tengo como contraseña: perito-facebook-12.
- En Instagram tengo como contraseña: perito-instagram-13.

Por lo tanto, si consigo acceso a estas dos contraseñas, puedo intuir que la de tu Wallapop se trata de perito-wallapop-X. Siendo X un número entre el 0 al 100.

#### ¿Cómo solucionamos este problema?

Generando una contraseña compleja y sin patrones repetitivos distinta para cada servicio.

`Sin embargo, nos es complicado recordarlas debido a que no son simples...` (Válgase la redundancia).
### Problema 3. Los "recordatorios" simples

Imaginémonos que mi perro imaginario se llama Firulais y mi año de nacimiento fuera 2001. Por lo tanto, para acordarme siempre, uso la contraseña firulais2001.

Si un atacante **investigara por encima mis redes sociales** mediante OSINT (Open source intelligence) o recabara un poco en mi vida, es probable que sacara mi contraseña de forma simple.
#### ¿Cómo solucionamos este problema?
No incluyendo nada de nuestra vida personal en la contraseña.

---

Ahora que sabemos los problemas, vamos a ver la solución unificada a todos ellos. Los gestores de contraseñas.
## ¿Qué es un gestor de contraseñas?

Los gestores de contraseñas son un programa o servicio que **nos permite almacenar y generar credenciales** (normalmente contraseñas) u otro tipo de datos confidenciales de forma segura y centralizada.

Las contraseñas que generemos desde el gestor serán aleatorias y, gracias a que el gestor almacena cada credencial, podremos tener una contraseña diferente para cada servicio/web.

Podemos imaginárnoslo como una caja fuerte donde almacenamos nuestros objetos más preciados (las contraseñas). Y al igual que una caja fuerte, esta requiere de una contraseña para abrirse; esta será la contraseña maestra, que será la "única" que realmente deberemos recordar. Ya que esta contraseña protege a las demás, esta deberá ser muy compleja y larga (y obviamente que no posea ninguno de los problemas vistos previamente).

¡¿**Así que solo tendríamos que saber una sola contraseña?!**

Bueno, desde mi punto de vista, deberíamos aprendernos también la de nuestro correo electrónico (y no tenerla almacenada en el gestor), ya que, en el caso de olvidar nuestra contraseña maestra o que alguien secuestre nuestro gestor de contraseñas, podríamos tratar de recuperar acceso a las cuentas gracias al correo.

## Tipos de gestores de contraseñas

Con esta introducción finalizada, voy a dar unos ejemplos de algunos gestores de contraseñas. Los dividiremos en dos:

- *Online*: Aquellos que requieren acceso a internet para acceder a nuestras credenciales. Podemos acceder a ellos normalmente mediante un enlace desde cualquier dispositivo.
- *Offline:* Aquellos que NO requieren acceso a internet para acceder a nuestras credenciales. Debemos tener un archivo conocido como base de datos que contendrá la información.

**¿Y hay algo más que influya aparte de la necesidad de internet?**

Sí, en mi caso tiendo a desconfiar de poner información realmente confidencial en los sistemas online. Ya que un atacante desde la otra punta del mundo puede acceder al portal del gestor y, si posee la contraseña maestra, acceder a mis demás contraseñas.

Sin embargo, con los gestores offline, el atacante tiene que tener acceso a mi contraseña maestra **y a mi archivo de base de datos**.

### Gestores offline

#### Keepass (y su familia)
![Keepass Example](images/compressed/es/keepass_compressed.webp)

<https://keepass.info/>

*Este programa es el mejor programa para mí, mis amigos y las personas con las que he trabajado en IT.*

Es gratuito, open source y gracias a su licencia GPL **podemos usarlo hasta en entornos corporativos sin necesidad de pagar una licencia.**

Si bien el software de Keepass **original** solo se encuentra soportado en Windows, Linux y MacOS, existen variaciones del mismo, basadas en el mismo código para Android (Keepass2Android), iOS (Strongbox) e incluso para Blackberry (KeePassBB).

Adicionalmente y gracias a la libertad del código, existen *plugins* que complementan y dan funcionalidades extra al software original, tales como uno que permite añadir un mejor soporte a las claves SSH, sincronizar la base de datos con Drive, etc...

Keepass almacena las credenciales en un archivo kdbx, nos permite seleccionar el algoritmo de encriptación de la base de datos, crear carpetas, cambiar los iconos e incluso ponerle un color a las credenciales con el fin de facilitarnos el orden.

Entre los datos, en su versión sin plugins nos permite guardar:
- Inicios de sesión.
- Adicionalmente, cada entrada tiene un apartado de notas; esto puede ser usado de forma polifacética.

Adicionalmente, nos permite configurar cosas como la fecha de caducidad de la contraseña o añadir un TOTP.

### Gestores online

#### Bitwarden

![Bitwarden Example](images/compressed/es/bitwarden_compressed.webp)

<https://bitwarden.com/es-la/>

Bitwarden es un servicio que posee varios planes, siendo estos uno gratuito para uso personal con algunas limitaciones, otro de pago para un ámbito personal, otro para familias y, por último, uno para empresas.

La ventaja principal de Bitwarden se encuentra en la *capacidad de hostearlo de forma local*, dándonos la posibilidad de tener mayor privacidad o control (por ejemplo, permitiendo solo el acceso al gestor mediante una VPN local).

En su versión gratuita, nos permite almacenar:
- Inicios de sesión.
- Tarjetas bancarias.
- Identidades de usuario.
- Claves de SSH.
- Notas cifradas.

Además de permitirnos almacenar las credenciales en carpetas.

Como ventaja frente a otros gestores vistos anteriormente, nos ofrece la posibilidad de que cada vez que queramos entrar a una entrada debamos meter de nuevo la contraseña maestra.

Gracias a todos estos motivos, este es mi gestor online preferido y el que he usado en actividades menos "críticas", por ejemplo, para almacenar mis credenciales de proyectos de clase.

#### LastPass

![Lastpass Example](images/compressed/es/lastpass_compressed.webp)

<https://www.lastpass.com/es>

LastPass es uno de los servicios pioneros en este sector.

Este servicio, al igual que Bitwarden, posee un modelo freemium donde podemos crear una cuenta de forma gratuita, pero habrá algunas funciones capadas.

La limitación más importante es que solo podremos acceder desde 1 dispositivo, no nos permitirá compartir con otras personas ciertas contraseñas y limitará el tamaño de los archivos que podemos subir. Pero para mi gusto, al ser un gestor de contraseñas de uso personal, no creo que estas limitantes sean imprescindibles.

Sin embargo, cabe destacar que este posee una interfaz gráfica más bonita bajo mi punto de vista.

En cuanto a los datos que podemos almacenar, estos son:

- Inicios de sesión (pudiendo compartirlos con otros usuarios).
- Claves SSH.
- Tarjetas bancarias.
- Direcciones.
- Cuentas bancarias.
- Notas seguras.

Además de permitirnos crear carpetas para organizar los datos.

Personalmente empecé usando este gestor, pero con el paso de los años y debido al ciberataque que sufrió, dejé de usarlo para mis proyectos.

## Algunas consideraciones/consejos

1. A la hora de crear una contraseña maestra, haz que esta sea de verdad compleja. Usa números, mayúsculas, minúsculas, caracteres especiales y que sea larga (a poder ser más de 20 caracteres).
2. Aumenta las iteraciones. En algunos gestores como Keepass, se permite cambiar el número de iteraciones que se deben realizar para hacer el desencriptado. Esto se traduce en un mayor tiempo a la hora de abrir la base de datos. Sin embargo, hace más complicado a los atacantes realizar fuerza bruta a tu base de datos.
3. Si la página web o servicio donde estés configurando algo te solicita preguntas de seguridad, puedes generar cadenas de texto aleatorias como respuesta y guardarlas en el apartado de notas de esa credencial.
4. Si estás haciendo uso de varios factores de autenticación (2FA, MFA), se generan unos códigos de backup. También puedes almacenarlos en el apartado de notas de una credencial. Aunque es más recomendable almacenarlas en otro archivo de base de datos.
5. Muchos gestores tienen la posibilidad de importar/exportar entradas o grupos. Esto puede ser útil para migrarlas de un gestor a otro. Por ejemplo, si tienes un libro de Excel con las contraseñas, puedes pasarlo al gestor convirtiéndolo primero a un CSV.
6. Un gestor de contraseñas no sustituye al doble factor de autenticación; debes seguir usándolo, a poder ser en un dispositivo móvil antes que en el propio gestor.
7. Si ocurre una filtración de credenciales, algunos gestores online avisan. Pero siempre puedes usar webs como <https://haveibeenpwned.com/> para verificar si se ha filtrado tu contraseña.
8. En algún momento puedes llegar a olvidar la contraseña maestra. Guarda una copia de la misma en un lugar seguro, como una caja fuerte.
---
`Los gestores de contraseñas son el primer y más sencillo paso para una mejor seguridad.`