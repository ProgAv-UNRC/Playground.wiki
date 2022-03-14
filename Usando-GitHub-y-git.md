# GitHub

## Crear un usuario

Si no tienen una cuenta de usuario en GitHub, van a necesitar [crear una](https://github.com/signup). De ser posible dediquen un poco de tiempo a configurar su perfil, de esa forma es más fácil para otras personas reconocer su cuenta.

## Aplicar al paquete educativo de GitHub (opcional)

GitHub es un servicio _Freemium_, eso quiere decir que es posible usarlo de manera gratuita, pero hay varias características que solo pueden ser utilizadas mediante una suscripción paga. Hace tiempo que GitHub ofrece un programa tanto para estudiantes como para docentes. Estos programas ofrecen, entre otras cosas, acceso a GitHub Pro. Si quieren [pedir un paquete de estudiantes](https://education.github.com/pack), pueden hacerlo en cualquier momento.

## Acceso a un repositorio GitHub mediante git

Una vez que hayan creado un repositorio, o haya un repositorio con el que quieran trabajar, van a tener dos formas posibles de usarlo mediante git, https o ssh. Dentro de un repositorio GitHub, por ejemplo el [repositorio de la materia](https://github.com/EstructurasUNRC/Playground), van a ver un botón que dice "Code" que al pulsarlo les va a ofrecer distintas opciones para clonar el repositorio y poder trabajar con el mismo, las opciones principales y más utilizadas son _HTTPS_ y _SSH_, al seleccionar una o la otra van a obtener un URL.

![Screenshot from 2022-03-14 18-24-59](https://user-images.githubusercontent.com/4238210/158264026-e1868f3f-180c-4619-a54e-fb77e791772a.png)

![Screenshot from 2022-03-14 18-26-23](https://user-images.githubusercontent.com/4238210/158264167-589641a0-f931-4169-9c8f-b7ed95fd77f2.png)

### Acceso mediante https

Si utilizan el URL marcado como _HTTPS_, el comando para clonar va a ser:

```
git clone https://github.com/EstructurasUNRC/Playground.git
```

En este caso, git va a pedir un usuario y una contraseña, y van a tener que usar los de su cuenta de GitHub. Sin embargo, hace Octubre del 2021, GitHub ya no acepta el uso de la contraseña para su uso fuera de la web, en cambio es necesario usar un _Personal Access Token_.

Para crearlo, necesitan ir a la página de GitHub, loguearse en su cuenta, y dirigirse a _Settings -> Developer settings -> Personal access tokens_. Ahí van a tener que generar un nuevo token, darle un nombre apropiado junto a los permisos asociados a ese token, al contrario de la contraseña que da acceso completo a su cuenta de GitHub, los tokens pueden tener permisos más específicos, para trabajar con un repositorio como vamos a hacer en la materia, recomendamos seleccionar solamente los permisos bajo _repo_ (el primer recuadro de permisos).

![Screenshot from 2022-03-14 18-40-34](https://user-images.githubusercontent.com/4238210/158266016-6a1d0ffa-9db4-4b7b-b42d-d9bf54673072.png)

Es importante que el token que es generado lo copien en algún lugar, una vez que completen el proceso no van a poder volver a ver cual era.

Una opción puede ser usar alguna herramienta de manejo de contraseñas como [KeePassXC](https://keepassxc.org/) (la cual es gratis, de código abierto, y disponible para múltiples plataformas).

Finalmente, el token generado lo van a usar en el campo de contraseña cuando git pida usuario y contraseña.

### Acceso mediante ssh

Si utilizan el URL marcado como _SSH_, el comando para clonar va a ser:

```
git clone git@github.com:EstructurasUNRC/Playground.git
```

