# Resposta natural de um circuito RLC paralelo:

## Caso superamortecido ($\omega_0^2 < \alpha^2$):

$\alpha = \frac{1}{2RC}$

$\omega_0^2 = \frac{1}{LC}$

$s_1 = -\alpha + \sqrt{\alpha^2 - \omega_0^2}$

$s_2 = -\alpha - \sqrt{\alpha^2 - \omega_0^2}$

$v(t) = A_1e^{s1t} + A_1e^{s2t}$

### Para calcular as constantes resolver o sistema: 

$v(0+) = A_1 + A_2$

$\frac{dv(0^+)}{dt} = \frac{i_c(0^+)}{C} = s_1A_1 + s_2A_2$

## Caso subamortecido ($\omega_0^2 > \alpha^2$):

$\omega_d = \sqrt{\omega_0^2 - \alpha^2}$

$v(t) = B_1e^{-\alpha t}cos \omega_dt + B_2e^{-\alpha t} sen \omega_dt$

### Para calcular as constantes resolver o sistema:

$v(0^+) = V_0 = B_1$

$\frac{dv(0^+)}{dt} = \frac{i_c(0^+)}{C} = -\alpha B_1 +  \omega_d B_2$

## Caso criticamente amortecido ($\omega_0^2 = \alpha^2$):

$s_1 = S_2 = -\alpha$

$v(t) = D_1te^{-\alpha t} + D_2e^{-\alpha t}$

### Para calcular as constantes resolver o sistema: 

$v(0^+) = V_0 = D_2$

$\frac{dv(0^+)}{dt} = \frac{i_c(0^+)}{C} = D_1 -\alpha D_2$
