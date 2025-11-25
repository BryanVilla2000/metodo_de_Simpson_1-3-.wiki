# Método de Simpson 1/3 - Integración Numérica

## 📋 Descripción del Proyecto

Este proyecto implementa el **Método de Simpson 1/3** para aproximar integrales definidas utilizando programación funcional en Scala.

## 🎯 Objetivos

- Aplicar conceptos de **Higher Order Functions** (funciones de orden superior)
- Implementar funciones como parámetros de otras funciones
- Resolver problemas de integración numérica mediante programación funcional

## 📐 Fundamento Teórico

### Fórmula del Método de Simpson 1/3

```
∫[a,b] f(x)dx ≅ (b - a) × [f(a) + 4f(x̄) + f(b)] / 6
```

Donde:
- `x̄ = (a + b) / 2` (punto medio del intervalo)

## 💻 Implementación

### Función de Integración

```scala
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  val xBarra = (a + b) / 2.0
  (b - a) * (f(a) + 4 * f(xBarra) + f(b)) / 6.0
}
```

**Parámetros:**
- `f: Double => Double` - Función a integrar (Higher Order Function)
- `a: Double` - Límite inferior de integración
- `b: Double` - Límite superior de integración

**Retorna:** `Double` - Aproximación de la integral definida

### Función de Cálculo de Error

```scala
def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
  math.abs(valorEsperado - valorObtenido)
}
```

**Parámetros:**
- `valorEsperado: Double` - Valor esperado de la integral
- `valorObtenido: Double` - Valor calculado por el método de Simpson

**Retorna:** `Double` - Error absoluto

## 🚀 Ejemplo de Uso

```scala
// Ejemplo: ∫[3,5] (-x² + 8x - 12)dx
val resultado = integracion(
  x => -math.pow(x, 2) + 8*x - 12,
  3,
  5
)
println(resultado) // ≅ 7.33

// Calcular error
val error = calcularError(7.33, resultado)
println(error)
```
