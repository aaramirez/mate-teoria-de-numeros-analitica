# Teoría de números analítica

> Los primos estudiados con análisis: funciones aritméticas y convolución de Dirichlet, órdenes medios, Chebyshev y Mertens, series de Dirichlet, la función zeta de Riemann, el teorema de los números primos, caracteres, el teorema de Dirichlet, sumas de Gauss, cribas y el método del círculo, con las demostraciones completas.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-teoria-de-numeros-analitica/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-teoria-de-numeros-analitica/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Funciones aritméticas y primos elementales

Sumar funciones aritméticas con cuidado ya dice mucho de los primos, sin variable compleja.

### 01. Funciones aritméticas y convolución de Dirichlet

Las funciones de los números (μ, φ, τ, σ, Λ), el anillo de la convolución de Dirichlet y la inversión de Möbius.

- Divisibilidad, primos y φ están en Matemáticas discretas; aquí, las funciones como objetos
- Funciones multiplicativas y completamente multiplicativas
- La función de Möbius μ y la identidad Σ_{d|n} μ(d) = [n = 1]
- La convolución de Dirichlet: un anillo conmutativo con unidad, con demostración
- La fórmula de inversión de Möbius y φ = μ * id
- La función de von Mangoldt Λ y log = Λ * 1
- Funciones de divisores τ y σ, y el producto de Euler formal

**Laboratorios**

- La tabla de funciones aritméticas: elige n hasta 1000 y mira μ, φ, τ, σ y Λ con la factorización de n
- La convolución como cuadrícula: elige f y g y mira cómo cada par de divisores d·e = n aporta a (f * g)(n)
- La inversión de Möbius animada: arma g = f * 1 a partir de f y recupera f con μ, paso a paso
- Multiplicativa o no: el laboratorio propone funciones y tú buscas el par coprimo que rompe la multiplicatividad
- La gráfica de μ: mira los signos de μ(n) hasta 10 000 como una caminata y la suma de Mertens M(x) que oscila

**Prácticas**

- Con SymPy (`mobius`, `totient`, `divisor_sigma`, `divisors`), implementa la convolución de Dirichlet y verifica φ = μ * id y σ = id * 1 hasta n = 5000. Qué observar: que las identidades valen sin excepción y cuánto se tarda la convolución ingenua.

**La idea clave:** Las funciones aritméticas forman un anillo con la convolución de Dirichlet, y μ es el inverso de la función constante 1.

### 02. Órdenes medios: sumar funciones aritméticas

Cómo se comportan en promedio funciones que saltan sin orden: sumación de Abel, Euler-Maclaurin y el método de la hipérbola.

- Las notaciones O, o y ~ y los órdenes medios
- La sumación por partes de Abel, con demostración
- La fórmula de Euler-Maclaurin y la constante de Euler γ
- El número medio de divisores: el método de la hipérbola de Dirichlet
- El problema de los divisores de Dirichlet y sus mejores exponentes
- El promedio de φ y la probabilidad 6/π² de que dos enteros sean coprimos
- Enteros libres de cuadrados

**Laboratorios**

- Lo que salta y lo que no: grafica τ(n) y su promedio (1/x)Σ τ(n) y mira el promedio acercarse a log x
- La hipérbola de Dirichlet: cuenta puntos de red bajo xy = N y mira por qué basta contar hasta √N
- Coprimos al azar: lanza pares de enteros y mira la frecuencia de coprimos converger a 6/π²
- Euler-Maclaurin a la vista: compara Σ 1/n con log x + γ y mira el error achicarse como 1/(2x)
- El residuo del problema de los divisores: grafica Δ(x) y compara su tamaño con x^(1/2), x^(1/3) y x^(1/4)

**Prácticas**

- En Python con NumPy, cuenta los pares coprimos en una cuadrícula N × N con `np.gcd.outer` para N = 100, 1000 y 3000. Qué observar: la proporción frente a 6/π² y el patrón de rayas que dibujan los no coprimos.

**La idea clave:** Una función aritmética caótica puede tener un promedio perfectamente regular, y la sumación por partes lo encuentra.

### 03. Los teoremas de Chebyshev y de Mertens

El orden de magnitud de π(x) sin análisis complejo, el postulado de Bertrand y las tres estimaciones de Mertens.

- Las funciones π(x), θ(x) y ψ(x) y su equivalencia asintótica
- Las cotas de Chebyshev: x/log x es el orden de π(x), con demostración por los coeficientes binomiales
- El postulado de Bertrand: siempre hay un primo entre n y 2n
- Si π(x) log x / x tiene límite, ese límite es 1
- Los tres teoremas de Mertens: Σ log p / p, Σ 1/p y el producto Π(1 − 1/p)
- La divergencia de Σ 1/p como log log x
- Lo que no alcanza lo elemental y la demostración elemental de Selberg y Erdős, en una mirada

**Laboratorios**

- Contar primos: mueve x hasta 10⁷ y mira π(x) entre las dos cotas de Chebyshev
- El coeficiente central: elige n y mira qué primos dividen a C(2n, n) y con qué potencia
- Bertrand en la recta: elige n y mira el primo que siempre aparece entre n y 2n, con la cadena de primos de Landau
- La escalera de ψ(x): grafica ψ(x) y la recta y = x y mira los saltos en las potencias de primos
- Mertens en escala log log: compara Σ_{p≤x} 1/p con log log x + M y mira la constante aparecer

**Prácticas**

- Con `sympy.primerange` o una criba en NumPy, calcula π(x), θ(x) y ψ(x) hasta 10⁷ y grafícalas divididas por x. Qué observar: que θ(x)/x y ψ(x)/x se acercan a 1 mucho antes que π(x) log x / x.

**La idea clave:** Los primos se cuentan mejor con pesos log p: ψ(x) es la función natural y π(x) se recupera por sumación por partes.

## Parte 2 · Series de Dirichlet y la función zeta

Guardar una función aritmética en una serie de Dirichlet y estudiar la función compleja que resulta.

### 04. Series de Dirichlet y productos de Euler

Las series Σ a(n) n^(−s), sus abscisas de convergencia, el producto de Euler y el teorema de Landau.

- Una función aritmética como serie: de la convolución al producto de series
- Abscisas de convergencia y de convergencia absoluta
- Las series de Dirichlet son holomorfas en su semiplano (las funciones holomorfas están en Variable compleja)
- El producto de Euler para funciones multiplicativas, con demostración
- ζ(s), 1/ζ(s), ζ'(s)/ζ(s) y ζ(s)² en términos de 1, μ, Λ y τ
- El teorema de Landau para coeficientes no negativos
- Fórmulas de Perron: recuperar sumas parciales con una integral

**Laboratorios**

- El semiplano de convergencia: elige los coeficientes a(n) y mira la región donde la serie converge y dónde lo hace absolutamente
- El producto de Euler factor a factor: agrega primos uno a uno y mira el producto acercarse a ζ(s) para s real mayor que 1
- Coeficientes que se multiplican: elige dos series y mira la convolución de Dirichlet aparecer en el producto
- Perron en el plano: desplaza la recta vertical de integración y mira la suma parcial reconstruida como escalón

**Prácticas**

- Con mpmath, compara `zeta(s)` con el producto de Euler truncado sobre los primos menores que N para s = 2 y s = 1,1. Qué observar: lo rápido que converge en s = 2 y lo lento que lo hace cerca de s = 1, donde ζ tiene su polo.

**La idea clave:** La serie de Dirichlet convierte la convolución en producto y la multiplicatividad en un producto sobre los primos.

### 05. La función zeta de Riemann

La continuación analítica de ζ(s), la ecuación funcional, sus valores en los enteros y los ceros triviales.

- Riemann (1859): una memoria de ocho páginas
- El polo en s = 1 y la continuación a Re s > 0
- La función theta de Jacobi y la fórmula de sumación de Poisson
- La ecuación funcional ξ(s) = ξ(1 − s), con demostración (la función gamma está en Variable compleja)
- Los valores ζ(2k) con los números de Bernoulli y ζ(−n)
- Los ceros triviales y la franja crítica
- Crecimiento de ζ en las rectas verticales y la convexidad de Phragmén-Lindelöf

**Laboratorios**

- El coloreado de dominio de ζ: navega el plano complejo y mira el polo, los ceros triviales y los ceros en la recta crítica
- La simetría de ξ: mueve s y mira ξ(s) y ξ(1 − s) coincidir, reflejados en la recta Re s = 1/2
- Poisson en vivo: compara Σ e^(−πn²t) con su transformada y mira la identidad θ(1/t) = √t θ(t)
- ζ en los enteros: recorre los valores ζ(2), ζ(4), … y ζ(−1), ζ(−3), … y mira los números de Bernoulli detrás
- |ζ(1/2 + it)| en la recta crítica: arrastra t hasta 100 y mira los ceros como mínimos que tocan el eje

**Prácticas**

- Con mpmath, grafica `abs(zeta(0.5 + 1j*t))` para t entre 0 y 100 y encuentra los ceros con `zetazero(n)`. Qué observar: que el primer cero está en t ≈ 14,1347 y que la gráfica toca el cero exactamente en esos puntos.

**La idea clave:** La ecuación funcional refleja ζ en la recta Re s = 1/2: lo que pasa a un lado determina lo que pasa al otro.

### 06. Los ceros de zeta y la hipótesis de Riemann

No hay ceros en Re s = 1, la región libre de ceros, el conteo de Riemann-von Mangoldt y la hipótesis de Riemann.

- El producto de Hadamard de ξ(s), enunciado
- ζ(1 + it) ≠ 0: la desigualdad 3 + 4 cos θ + cos 2θ ≥ 0 de Mertens, con demostración
- La región libre de ceros de de la Vallée Poussin
- La fórmula de Riemann-von Mangoldt para N(T), con el principio del argumento (en Variable compleja)
- La función Z(t) de Hardy y el cálculo de ceros en la recta crítica
- La hipótesis de Riemann: enunciado, evidencia y consecuencias
- Hardy: infinitos ceros en la recta; Selberg y Levinson: una proporción positiva

**Laboratorios**

- La desigualdad de Mertens: mueve θ y mira 3 + 4 cos θ + cos 2θ nunca bajar de cero, y el producto |ζ³ζ⁴ζ| que impide el cero
- Contar ceros: elige T y compara N(T) con (T/2π) log(T/2πe) + 7/8, con los ceros reales marcados
- La Z de Hardy: grafica Z(t) y cuenta sus cambios de signo, cada uno un cero en la recta crítica
- La región libre de ceros: dibuja la franja crítica y la curva de de la Vallée Poussin que se acerca a Re s = 1
- Espaciamiento de ceros: compara el histograma de las distancias entre ceros consecutivos con el de una matriz aleatoria (Montgomery-Odlyzko)

**Prácticas**

- Con mpmath, calcula los primeros 2000 ceros con `zetazero`, normaliza sus espaciamientos y haz el histograma. Qué observar: que los ceros se repelen (pocos espaciamientos pequeños), como los autovalores de matrices aleatorias y no como puntos al azar.

**La idea clave:** Todo lo que se sabe de los primos con precisión viene de saber dónde no están los ceros de zeta.

## Parte 3 · El teorema de los números primos

π(x) ~ x / log x, demostrado, y lo que los ceros de zeta dicen del error.

### 07. El teorema de los números primos

Gauss lo conjeturó, Hadamard y de la Vallée Poussin lo demostraron; aquí, la demostración corta de Newman con su teorema tauberiano.

- Gauss a los 15 años: la densidad de los primos es 1/log x
- La reducción: basta probar ψ(x) ~ x, o que ∫ (θ(x) − x)/x² dx converge
- El teorema tauberiano analítico de Newman, con demostración completa por integración de contorno
- Ensamblar: ζ(1 + it) ≠ 0 y la continuación de ζ'/ζ
- π(x) ~ x / log x y π(x) ~ Li(x): cuál aproxima mejor
- Consecuencias: el n-ésimo primo es n log n y la densidad de enteros con k factores
- La demostración elemental de Selberg y Erdős y la controversia de 1949, en una sección

**Laboratorios**

- La carrera de las aproximaciones: mueve x hasta 10¹² (con valores conocidos) y compara π(x), x/log x y Li(x)
- El contorno de Newman: arrastra el radio y el corte del contorno y mira cómo cada pedazo de la integral se hace pequeño
- Densidad local: elige un intervalo [x, x + h] y compara los primos que caen con h/log x
- El n-ésimo primo: elige n y mira pₙ entre n log n y n(log n + log log n)
- Sin ζ(1 + it) ≠ 0 no hay teorema: el laboratorio coloca un cero ficticio en Re s = 1 y mira la oscilación que impediría ψ(x) ~ x

**Prácticas**

- En Python con NumPy y mpmath (`li`), calcula π(x) con una criba hasta 10⁸ y compara con `x/log(x)` y `li(x)`, en error relativo. Qué observar: que Li(x) gana por mucho y que π(x) < Li(x) en todo el rango calculado.

**La idea clave:** Que ζ no se anule en la recta Re s = 1 es exactamente lo que hace falta para que los primos tengan densidad 1/log x.

### 08. La fórmula explícita y el término de error

ψ(x) escrita como x menos una suma sobre los ceros de zeta, el error con y sin la hipótesis de Riemann, y los cambios de signo de Littlewood.

- La fórmula explícita de von Mangoldt: ψ(x) = x − Σ_ρ x^ρ/ρ − log 2π − ½ log(1 − x⁻²)
- Cada cero como una onda: amplitud x^(Re ρ) y frecuencia Im ρ
- El error con la región libre de ceros: x·exp(−c√(log x))
- La hipótesis de Riemann equivale a ψ(x) = x + O(√x log² x)
- Littlewood: π(x) − Li(x) cambia de signo infinitas veces; el número de Skewes
- El sesgo de Chebyshev, como adelanto de las progresiones aritméticas

**Laboratorios**

- La escalera reconstruida: suma los primeros N ceros en la fórmula explícita y mira cómo la curva suave se va convirtiendo en la escalera de ψ(x)
- La música de los primos: oye cada cero como un tono y mira su onda sumarse a la escalera
- Si la hipótesis fallara: mueve un cero fuera de la recta crítica y mira cómo crece el error
- π(x) − Li(x): grafica la diferencia y mira por qué el primer cambio de signo está tan lejos

**Prácticas**

- Con mpmath, implementa la fórmula explícita con los primeros 50, 200 y 1000 ceros (`zetazero`) y grafícala junto a ψ(x) hasta x = 100. Qué observar: los saltos en las potencias de primos que aparecen con más ceros, y el fenómeno de Gibbs en cada escalón.

**La idea clave:** Los primos son una suma de ondas, una por cada cero de zeta, y su error depende de cuán a la derecha esté el cero más alejado.

## Parte 4 · Caracteres y progresiones aritméticas

Separar los primos según su resto con caracteres, y medir las cancelaciones con sumas de Gauss.

### 09. Caracteres de grupos abelianos finitos y caracteres de Dirichlet

Los homomorfismos de un grupo abeliano finito al círculo, las relaciones de ortogonalidad y los caracteres módulo q.

- Los inversos módulo q y la función φ están en Matemáticas discretas; aquí, el grupo (Z/qZ)* y sus caracteres
- Caracteres de un grupo abeliano finito: el grupo dual es isomorfo al grupo
- Las relaciones de ortogonalidad, con demostración
- Caracteres de Dirichlet módulo q: principal, reales y complejos
- Detectar una clase de restos con caracteres
- Caracteres inducidos, primitivos y el conductor
- El símbolo de Legendre como el carácter cuadrático

**Laboratorios**

- La tabla de caracteres: elige q y mira todos los caracteres módulo q como flechas en el círculo unitario
- Ortogonalidad dibujada: suma χ(n) sobre un periodo y mira las flechas cerrarse en cero salvo para el principal
- El filtro de clases: elige una clase a mod q y mira cómo la combinación de caracteres apaga todas las demás
- Primitivo o inducido: elige un carácter y mira si su periodo verdadero es menor que q
- El carácter cuadrático: colorea los residuos cuadráticos módulo p y mira la simetría de su patrón

**Prácticas**

- En Python con NumPy, construye los caracteres módulo q a partir de una raíz primitiva (`sympy.primitive_root`) y verifica las relaciones de ortogonalidad con la matriz de caracteres. Qué observar: que la matriz dividida por √φ(q) es unitaria.

**La idea clave:** Los caracteres son las frecuencias de un grupo abeliano finito: con ellos se aísla cualquier clase de restos.

### 10. Las funciones L y el teorema de Dirichlet en progresiones aritméticas

Infinitos primos en cada progresión a + qn con a coprimo con q, con la demostración de que L(1, χ) no se anula.

- Euclides para 4n + 3 y por qué el caso general necesita análisis
- Las funciones L(s, χ) y su producto de Euler
- La estrategia: Σ_{p ≡ a} 1/p como combinación de log L(s, χ)
- L(1, χ) ≠ 0 para χ complejo, con demostración
- L(1, χ) ≠ 0 para χ real: el caso difícil, con demostración
- El teorema de Dirichlet, ensamblado
- El teorema de los números primos en progresiones y el sesgo de Chebyshev: los primos 4n + 3 van adelante

**Laboratorios**

- La carrera de los primos: elige q y mira cuántos primos caen en cada clase hasta x, con la proporción 1/φ(q)
- L(1, χ) en el plano: para cada carácter módulo q, mira las sumas parciales de L(1, χ) en espiral hacia un punto que no es el origen
- El sesgo de Chebyshev: grafica π(x; 4, 3) − π(x; 4, 1) y mira cuánto tiempo va adelante el 3
- Un cero que no aparece: si L(1, χ) fuera cero, la página muestra cómo la suma sobre primos tendría que divergir hacia el lado equivocado
- Los últimos dígitos: mira la proporción de primos que terminan en 1, 3, 7 y 9 y la correlación entre dígitos consecutivos (Lemke Oliver y Soundararajan)

**Prácticas**

- Con una criba en NumPy, cuenta los primos hasta 10⁷ en cada clase módulo 10 y módulo 12, y calcula `mpmath.nsum` de L(1, χ) para un carácter real. Qué observar: las proporciones casi iguales y el valor de L(1, χ), positivo y lejos de cero.

**La idea clave:** Para contar primos en una clase se suman sobre todos los caracteres, y el teorema descansa en que ninguna L(1, χ) se anula.

### 11. Sumas de Gauss y sumas de caracteres

Las sumas de Gauss y su módulo √q, la reciprocidad cuadrática que se desprende, la ecuación funcional de L y la desigualdad de Pólya-Vinogradov.

- La suma de Gauss τ(χ) = Σ χ(n) e^(2πin/q)
- |τ(χ)| = √q para χ primitivo, con demostración
- La suma de Gauss cuadrática y su signo
- La ley de reciprocidad cuadrática demostrada con sumas de Gauss
- La ecuación funcional de L(s, χ) para χ primitivo
- La desigualdad de Pólya-Vinogradov: Σ χ(n) en un intervalo es O(√q log q)
- Sumas de Kloosterman y la cota de Weil, en una mirada

**Laboratorios**

- La caminata de Gauss: suma los términos χ(n) e^(2πin/q) como flechas y mira el punto final a distancia √q del origen
- Las curvas de las sumas cuadráticas: dibuja Σ e^(2πin²/q) parcial a parcial y mira las espirales de Cornu
- Reciprocidad en la tabla: elige p y q primos impares y compara (p/q) y (q/p) con la regla de los signos
- Pólya-Vinogradov: elige un intervalo y mira la suma del carácter quedar dentro de la banda √q log q
- Kloosterman a la vista: grafica las sumas de Kloosterman para un primo y mira que todas caben en [−2√p, 2√p]

**Prácticas**

- En Python con NumPy, calcula τ(χ) para el carácter de Legendre módulo p para todos los primos hasta 500 y compara con √p o i√p. Qué observar: el signo que depende de p mod 4, el que costó a Gauss cuatro años demostrar.

**La idea clave:** En una suma de caracteres casi todo se cancela: lo que queda es del tamaño de la raíz cuadrada del módulo.

## Parte 5 · Cribas y el método del círculo

Dos técnicas que alcanzan problemas donde la zeta sola no llega: los primos gemelos y escribir números como sumas.

### 12. Cribas: de Eratóstenes a los primos gemelos acotados

La criba de Legendre, la de Brun y la de Selberg, y lo que se sabe de los primos gemelos y de los huecos entre primos.

- La criba de Eratóstenes (en Matemáticas discretas) como inclusión-exclusión: la fórmula de Legendre
- Por qué la inclusión-exclusión completa falla: demasiados términos
- La criba de Brun: la suma de los inversos de los primos gemelos converge
- La criba de Selberg y el método de los cuadrados mínimos
- El teorema de Bombieri-Vinogradov: la hipótesis de Riemann en promedio
- Zhang, Maynard y Tao: huecos acotados entre primos
- Lo que sigue abierto: los primos gemelos, Goldbach y la barrera de paridad

**Laboratorios**

- La criba de Legendre: elige los primos que criban y mira la predicción y el conteo real, con el error que crece
- La constante de Brun: suma 1/p + 1/(p + 2) sobre los gemelos hasta x y mira lo lento que converge
- Los huecos entre primos: grafica pₙ₊₁ − pₙ y compara con log pₙ y con los récords conocidos
- La criba de Selberg: mueve los pesos λ_d y mira cómo la cota superior baja hasta el óptimo
- Admisible o no: elige una tupla (0, 2, 6, …) y mira si cubre todas las clases de algún primo, la condición de Hardy-Littlewood

**Prácticas**

- Con una criba en NumPy, cuenta los primos gemelos hasta 10⁸ y compara con la predicción de Hardy-Littlewood 2C₂ ∫ dt/log² t. Qué observar: lo bien que acierta la conjetura y la suma parcial de Brun, todavía lejos de su límite ≈ 1,902.

**La idea clave:** Cribar es incluir y excluir con astucia: se renuncia a la fórmula exacta para ganar una cota que sirve.

### 13. El método del círculo: particiones y sumas de primos

Contar representaciones con integrales sobre el círculo unidad: la fórmula asintótica de Hardy-Ramanujan y el teorema de Vinogradov.

- La idea: el número de representaciones como coeficiente de una serie, y el coeficiente como integral (la serie de las particiones está en Combinatoria algebraica)
- Arcos mayores y arcos menores
- La fórmula de Hardy-Ramanujan para p(n), con la transformación modular de la función eta
- La serie de Rademacher: una fórmula exacta
- El problema de Waring y la función G(k)
- El teorema de Vinogradov: todo impar grande es suma de tres primos, y la conjetura débil de Goldbach (Helfgott, 2013)

**Laboratorios**

- La función generatriz en el círculo: mira |Σ p(n) zⁿ| sobre círculos de radio cercano a 1 y los picos en las raíces de la unidad
- Arcos mayores y menores: mueve el umbral y mira qué parte del círculo aporta el término principal
- Hardy-Ramanujan frente a la cuenta exacta: elige n hasta 1000 y compara p(n) con su asintótica y con la serie de Rademacher
- Tres primos: elige un impar y mira todas sus representaciones como suma de tres primos frente a la predicción
- Goldbach en gráfica: dibuja el cometa de Goldbach, el número de representaciones de cada par como suma de dos primos

**Prácticas**

- Con SymPy (`npartitions`) y mpmath, compara p(n) con la fórmula de Hardy-Ramanujan y con los primeros términos de Rademacher para n hasta 500. Qué observar: que tres términos de Rademacher ya dan el entero exacto al redondear.

**La idea clave:** El número de formas de escribir algo es una integral, y cerca de las raíces de la unidad está casi toda su masa.
