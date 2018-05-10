# Hydropower
Here a hydroelectric power plant wich accumulate energy from a turbin located downstream of a dam. This energy is used by a city wich is described as a dummy automaton (saw tooth simulation).
 
Here a graphical representation
![Image of representation](https://upload.wikimedia.org/wikipedia/commons/thumb/5/57/Hydroelectric_dam.svg/2000px-Hydroelectric_dam.svg.png)
Image taken from [here](https://commons.wikimedia.org/wiki/File:Hydroelectric_dam.svg)
## Tanks
*Tanks automaton* presents 5 variables:
- *l* the first water tank (as lake)
- *p* the energy tank (as power)
- *a* the pump valve aperture
- *b* is the consumption of energy by city

## Hybrid automaton description
### Dig and mill description
![Dig and mill](https://github.com/NicolaDes/ariadneExample/blob/master/.images/hydropower/hydropower.png)
 where
- *alpha* is the input section area of energy tank
- *beta* is the outlet section area of energy tank
- *psi* is a costant calculated following the famous relation formula: [psi = rho * eta * h * g](https://en.wikipedia.org/wiki/Hydropower)
### City Description linear
![City automaton](https://github.com/NicolaDes/ariadneExample/blob/master/.images/hydropower/hydropower_city.png)

### City Description self looped
![City automaton](https://github.com/NicolaDes/ariadneExample/blob/master/.images/hydropower/hydropower_city_self_loop.png)

### Hydropower controller
![Hydropower automaton](https://github.com/NicolaDes/ariadneExample/blob/master/.images/hydropower/hydropower_controller.png)