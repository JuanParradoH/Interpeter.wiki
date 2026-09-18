<table>
  <thead>
    <tr>
      <th>Caso</th>
      <th>Expresión</th>
      <th>Contexto inicial</th>
      <th>Resultado esperado</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td><code>AVANZAR</code></td>
      <td><code>enemigoPresente = false, energia = 50, vida = 100</code></td>
      <td>El personaje avanza.</td>
    </tr>
    <tr>
      <td>2</td>
      <td><code>AVANZAR + ATACAR</code></td>
      <td><code>enemigoPresente = true, energia = 50, vida = 100</code></td>
      <td>El personaje avanza y luego ataca.</td>
    </tr>
    <tr>
      <td>3</td>
      <td><code>SI ENEMIGO ENTONCES ATACAR SINO AVANZAR</code></td>
      <td><code>enemigoPresente = true, energia = 50, vida = 100</code></td>
      <td>El personaje ataca y elimina al enemigo.</td>
    </tr>
    <tr>
      <td>4</td>
      <td><code>SI ENEMIGO ENTONCES ATACAR SINO AVANZAR</code></td>
      <td><code>enemigoPresente = false, energia = 50, vida = 100</code></td>
      <td>El personaje avanza.</td>
    </tr>
    <tr>
      <td>5</td>
      <td><code>SI ENEMIGO ENTONCES (ATACAR + SI ENERGIA_SUFICIENTE ENTONCES AVANZAR SINO CURAR) SINO AVANZAR</code></td>
      <td><strong>A:</strong> <code>enemigoPresente = true, energia = 30, vida = 100</code><br><strong>B:</strong> <code>enemigoPresente = true, energia = 25, vida = 100</code></td>
      <td><strong>A:</strong> Ataca, la condición evalúa la nueva energía (10) y avanza.<br><strong>B:</strong> Ataca, la condición evalúa la nueva energía (5) y se cura.</td>
    </tr>
  </tbody>
</table>

<h3>Párrafo explicativo de la arquitectura del intérprete</h3>
<p>
  Las clases terminales son <code>Avanzar</code>, <code>Atacar</code> y <code>Curar</code>, ya que representan las instrucciones indivisibles de la gramática y operan directamente sobre el estado del sistema sin contener otras expresiones. Las clases no terminales son <code>Secuencia</code>, <code>SiEnemigoEntoncesSino</code> y <code>SiEnergiaSuficienteEntoncesSino</code>, debido a que implementan las reglas gramaticales recursivas al contener, evaluar y combinar otras expresiones hijas.
</p>
<p>
  En el objeto <code>Contexto</code> viajan las variables <code>enemigoPresente</code>, <code>energia</code> y <code>vida</code>. Esta información viaja y se transforma durante la interpretación porque las acciones terminales alteran el entorno en tiempo real; el contexto permite que las expresiones condicionales evaluadas posteriormente lean el nuevo estado resultante en lugar de basarse en los valores estáticos de entrada.
</p>