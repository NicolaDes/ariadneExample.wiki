# Crazy river
A pool in a water park is modeled. The model is referred to [crazy river](http://www.canevaworld.it/) aquatic pool.
The aim is to check the constraint and how the system behaves nearby close to limit constraints.
The real system has a lot of tanks, thus we simplified the automaton wich describe the system and we gives two different implementation one with 5 variable (hard crazy river) and the other with 4 (easy crazy river).
### Graphical view:
![crazy river view](https://github.com/NicolaDes/ariadneExample/blob/master/.images/crazy_river_hard/crazy_river.png)
### Tanks:
Tanks automaton presents 3 tanks wich can overflow indipendently. If the first tank overflow water, the excedeed water go on tank number 2, viceversa for tanks number 2. If tank number 2 goes in overflow the excedeed water is lost. There is a fourth tank wich takes a costant flow from each of 3 tanks and purify it. It must garantee a minimal level of water to purify water.
![crazy river view](https://github.com/NicolaDes/ariadneExample/blob/master/.images/crazy_river_hard/automaton.png)
### State description:
$S_0$ := overflow nowhere 

$S_1$ := overflow only on first tank 

$S_2$ := overflow only on second tank 

$S_3$ := overflow only on third tank 

$S_4$ := overflow on first and second tank 

$S_5$ := overflow on first and third tank 

$S_6$ := overflow on second and third tank 

$S_7$ := overflow on every tank
### Transition table:
|   | S0 | S1 | S2 | S3 | S4 | S5 | S6 | S7 |
|---|----|----|----|----|----|----|----|----|
| a := $z_1>H_1$| S1 | -  | S4 | S5 | -  | -  | S7 | -  |
| b := $z_2>H_2$ | S2 | S4 | -  | S6 | -  | S7 | -  | -  |
| c := $z_3>H_3$ | S3 | S5 | S6 | -  | S7 | -  | -  | -  |
| d := $ \beta_1 * a + \alpha_1 * z_1 < 0 $ | -  | S0 | -  | -  | S2 | S3 | -  | S6 |
| e :=  $ \beta_2 * a + \alpha_2 * z_2 < 0 $ | -  | -  | S0 | -  | S1 | -  | S3 | S5 |
| f :=  $ \beta_3 * a + \alpha_3 * z_3 < 0 $ | -  | -  | -  | S0 | -  | S1 | S2 | S4 |

## Controller
To simplify the controller execution, only the first tank is under lower control (wich means if $ z_1 < h_{min} $ then open valve $ a $), and the third tank is under upper control (wich means if $ z3 > H3 $ the close valve $ a $). This is correct in this context because the assumption is that first tank has the bigger output flow, so the overflow can fill the others lack.

### Valve
The valve has a variable (a) wich describes opening and closing states used by controller.

## Semplified crazy river
To semplify the execution the third tank is deleted and a time calculation is added:

### Automaton description:
![crazy river view](https://github.com/NicolaDes/ariadneExample/blob/master/.images/crazy_river_easy/automaton.png)

### State description
$S_0$ := overflow nowhere
$S_1$ := overflow only on first tank
$S_2$ := overflow only on second tank
$S_4$ := overflow on first and second tank

### Transition table:

|   | S0 | S1 | S2 | S4 | 
|---|----|----|----|----|
| a := $z_1>H_1$| S1 | -  | S4 | - |
| b := $z_2>H_2$ | S2 | S4 | -  | - |
| d := $ \beta_1 * a + \alpha_1 * z_1 < 0 $ | -  | S0 | - | S2 |
| e :=  $ \beta_2 * a + \alpha_2 * z_2 < 0 $ | -  | -  | S0 | S1 |