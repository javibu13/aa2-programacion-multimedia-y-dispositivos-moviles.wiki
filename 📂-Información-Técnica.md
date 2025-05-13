
# 📂 Wiki Técnica

Esta página detalla aspectos internos del motor del juego y la estructura del proyecto para facilitar su ampliación y mantenimiento.

## 🚀 Arquitectura general

* El proyecto está desarrollado teniendo en cuenta el paradigma de **POO**.
* Las entidades del juego están organizadas en `core/src/main/java/com/sanvalero/aa2pmdm/entity`.
* Los managers se encuentra en `core/src/main/java/com/sanvalero/aa2pmdm/manager`.

* Las escenas se encuentran en `core/src/main/java/com/sanvalero/aa2pmdm/screen`.

## 🧠 Entidades y comportamiento

Cada entidad implementa una clase que extiende de `Entity`:

* `Player`: manejado por teclado, con salto, colisiones, recolección de objetos.
* `Enemy`: enemigos con movimiento propio. Tipos:

  * `Fly`: vuela horizontalmente
  * `Tank`: se mueve en suelo y cambia de dirección al chocar
  * `Fish`: salta desde el agua
* `Item`: monedas (`Coin`) y llaves (`Key`).

## 📊 Gestor de niveles

El cargador de niveles interpreta el archivo `.tmx` y crea las entidades en función de sus propiedades.

* Las capas del mapa deben tener nombres específicos (ver página "Creación de Niveles").
* Las propiedades de objetos determinan su tipo (`type=coin`, `enemy=fly`, etc).

## ⚖️ Colisiones y físicas

* Sistema de colisiones personalizado (sin Box2D).
* Cada entidad tiene una o más `hitbox`.
* Colisiones resueltas mediante verificación de intersección y respuesta manual.

## 🌐 Menús y flujo de pantallas

Las pantallas están definidas en clases como `MainMenuScreen`, `GameScreen`, `PauseScreen`...

* El cambio entre pantallas lo gestiona `Game`.

## 📅 Guardado de puntuaciones

* Las puntuaciones se almacenan en un archivo JSON local.
* Se actualizan automáticamente tras terminar un nivel.
* Se muestran en la tabla de récords accesible desde el menú principal.
