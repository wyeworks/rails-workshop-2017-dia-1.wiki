¡Bienvenido al wiki del workshop de Ruby on Rails!

En este workshop vamos a construir una aplicación sencilla basada en la aplicación [Trello](https://trello.com/). La idea es que esa aplicación permita gestionar _Boards_, _Listas_ y _Tarjetas_.

## Requisitos

- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [Vagrant](https://www.vagrantup.com/downloads.html)
- Editor de código con soporte para Ruby/HTML/CSS/JS (puede ser [Sublime](https://www.sublimetext.com/) o [Atom](https://atom.io/)).

Tenemos una máquina virtual donde ya están preinstaladas todas las herramientas necesarias para poder realizar el workshop. Para crearse una instancia de esa máquina debemos correr los siguientes comandos en una terminal de comandos:

```bash
vagrant init wyeworks/workshop-ruby-on-rails-2017
vagrant up --provider virtualbox
```

Estos dos comandos descargan nuestro template de máquina virtual con todas las herramientas instaladas y crean una nueva instancia lista para usar.

Para verificar que haya quedado funcionando correctamente podemos conectarnos a esa máquina virtual a través de ssh:

```bash
vagrant ssh
```

y, una vez conectados, correr el siguiente comando que nos indicará la versión de Rails instalada (5.1.1):

```bash
rails --version
```

## Lista de pasos del workshop

### Día 1

1. [Setup del proyecto](https://github.com/wyeworks/rails-workshop-2017-dia-1/wiki/1.1:-Setup-del-Proyecto)
2. [CRUD de boards](https://github.com/wyeworks/rails-workshop-2017-dia-1/wiki/1.2:-CRUD-de-Boards)
3. [Estilos CSS](https://github.com/wyeworks/rails-workshop-2017-dia-1/wiki/1.3:-Estilos-CSS)
4. [Barra de navegación y layout](https://github.com/wyeworks/rails-workshop-2017-dia-1/wiki/1.4:-Barra-de-Navegaci%C3%B3n-y-Layout)
5. [Validaciones](https://github.com/wyeworks/rails-workshop-2017-dia-1/wiki/1.5:-Validaciones)
6. [Mejoras al formulario de boards](https://github.com/wyeworks/rails-workshop-2017-dia-1/wiki/1.6:-Mejoras-al-formulario-de-boards)
7. [Autenticación](https://github.com/wyeworks/rails-workshop-2017-dia-1/wiki/1.7:-Autenticaci%C3%B3n)
8. [Asociaciones](https://github.com/wyeworks/rails-workshop-2017-dia-1/wiki/1.8:-Asociaciones)
9. [Deployment en Heroku](https://github.com/wyeworks/rails-workshop-2017-dia-1/wiki/1.9:-Deployment)

### Bonus track

[Desafíos: Solucionar tests que están fallando y agregar listas a los boards](https://drive.google.com/file/d/0B2EVqmUnV6dJSnFPQVlud3dKekE/view)

Para preguntas sobre los desafíos podemos comunicarnos a través de nuestro [team de slack](https://goo.gl/a1fWHN).