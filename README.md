<div align="center">

# Pass the Bomb Idea

**Roblox experience inspired by Pass the Bomb. One player carries the bomb; the last player standing wins.**  
**Experiencia en Roblox inspirada en Pass the Bomb. Un jugador lleva la bomba; el último jugador en pie gana.**

[ ![ Play on Roblox ]( https://img.shields.io/badge/Play_on_Roblox-Visit_Game-brightgreen?style=flat-square&logo=roblox&logoColor=white ) ]( https://www.roblox.com/games/8321355573/Pass-The-Bomb-Idea )

</div>

---

## Demo / Demostración

**Live / En vivo:** [ Play on Roblox ]( https://www.roblox.com/games/8321355573/Pass-The-Bomb-Idea )

<!-- Add screenshots -->
![ Gameplay ]( ./docs/screenshots/gameplay.png )
![ Sudden Death ]( ./docs/screenshots/sudden-death.png )

## What it does / Qué hace

- One player carries a bomb that can be passed to others by touching them.  
  *Un jugador lleva una bomba que se puede pasar a otros al tocarlos.*

- Players who die are eliminated from the round.  
  *Los jugadores que mueren son eliminados de la ronda.*

- The last player remaining wins the match.  
  *El último jugador que queda gana la partida.*

- Sudden death activates when few players remain (outer map is removed).  
  *Se activa muerte súbita cuando quedan pocos jugadores (se elimina el mapa exterior).*

## Tech Stack / Tecnologías

- **Language / Lenguaje:** Luau
- **Engine:** Roblox
- **Project Sync:** Rojo 7.7.1
- **Toolchain Manager:** Rokit

## How to run it / Cómo correrlo

### Requirements / Requisitos

- Roblox Studio
- Rokit (to install the pinned Rojo version)

### Steps / Pasos

```bash
git clone https://github.com/alanotonielgarciahernandez/alan-otoniel-garcia-hernandez-pass-the-bomb-idea.git
cd alan-otoniel-garcia-hernandez-pass-the-bomb-idea
rokit install
rojo plugin install
```

Restart Roblox Studio after installing the plugin.
Open the place in Studio and run:

```bash
rojo serve
```

Then connect the Rojo plugin in Studio.

### Technical decisions / Decisiones técnicas
- The project is managed with Rojo so the game logic stays as version-controlled Luau files.  
  *El proyecto se gestiona con Rojo para que la lógica del juego permanezca como archivos Luau versionados.*

- Round, bomb, and map systems are split into separate modules for clearer organization.  
  *Los sistemas de ronda, bomba y mapa están separados en módulos para una organización más clara.*

- This is a practice project based on the original Pass the Bomb mechanics.  
  *Es un proyecto de práctica basado en las mecánicas originales de Pass the Bomb.*

### Status / Estado
Practice project. The published version is available on Roblox.  
*Proyecto de práctica. La versión publicada está disponible en Roblox.*

### License / Licencia
MIT
