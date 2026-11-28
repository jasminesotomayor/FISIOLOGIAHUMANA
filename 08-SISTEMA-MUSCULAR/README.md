
# Sistema muscular – Fisiología humana

**Nivel:** Universitario – Medicina Humana  
**Unidad:** Fisiología muscular  
**Propósito:** Comprender los mecanismos fisiológicos de la contracción muscular, la transmisión neuromuscular y la regulación del calcio intracelular, relacionándolos con sus aplicaciones clínicas.

## Índice

1. [Organización del sistema muscular](#1-organización-del-sistema-muscular)
2. [Tipos de tejido muscular](#2-tipos-de-tejido-muscular)
3. [Estructura del sarcómero](#3-estructura-del-sarcómero)
4. [Unión neuromuscular](#4-unión-neuromuscular)
5. [Acoplamiento excitación-contracción](#5-acoplamiento-excitación-contracción)
6. [Ciclo de puentes cruzados](#6-ciclo-de-puentes-cruzados)
7. [Fisiología del músculo liso y cardíaco](#7-fisiología-del-músculo-liso-y-cardíaco)
8. [Tipos de contracción muscular](#8-tipos-de-contracción-muscular)
9. [Fibras musculares y fatiga](#9-fibras-musculares-y-fatiga)
10. [Datos clave](#10-datos-clave)
11. [Preguntas de autoevaluación](#11-preguntas-de-autoevaluación)
12. [Casos clínicos](#12-casos-clínicos)
13. [Referencias bibliográficas](#13-referencias-bibliográficas)

---

## 1. Organización del sistema muscular

El sistema muscular permite el movimiento corporal, el mantenimiento de la postura, la producción de calor y el funcionamiento de diversos órganos.

### Propiedades fisiológicas

- **Excitabilidad:** capacidad de responder a estímulos.
- **Contractilidad:** capacidad de generar tensión.
- **Extensibilidad:** capacidad de experimentar estiramiento.
- **Elasticidad:** capacidad de recuperar su longitud después de una deformación.

### Organización del músculo esquelético

```mermaid
flowchart TD
    A["Músculo esquelético"] --> B["Fascículos musculares"]
    B --> C["Fibras musculares"]
    C --> D["Miofibrillas"]
    D --> E["Sarcómeros"]
    E --> F["Filamentos delgados"]
    E --> G["Filamentos gruesos"]
    F --> H["Actina"]
    G --> I["Miosina"]
```

---

## 2. Tipos de tejido muscular

| Característica | Esquelético | Cardíaco | Liso |
|---|---|---|---|
| Control | Principalmente voluntario | Involuntario | Involuntario |
| Estriaciones | Presentes | Presentes | Ausentes |
| Sarcómeros | Presentes | Presentes | Ausentes |
| Núcleos | Múltiples | Uno o dos | Uno |
| Proteína reguladora | Troponina C | Troponina C | Calmodulina |
| Receptor de rianodina principal | RYR1 | RYR2 | Variable |
| Localización | Músculos esqueléticos | Corazón | Vísceras y vasos sanguíneos |

---

## 3. Estructura del sarcómero

El sarcómero es la unidad contráctil funcional del músculo estriado y se encuentra delimitado por dos líneas Z.

### Componentes principales

| Estructura | Función |
|---|---|
| Actina | Forma los filamentos delgados |
| Miosina | Forma los filamentos gruesos y genera fuerza |
| Tropomiosina | Regula el acceso a los sitios de unión de la actina |
| Troponina C | Se une al calcio |
| Troponina I | Inhibe la interacción actina-miosina |
| Troponina T | Une el complejo de troponina a la tropomiosina |
| Titina | Contribuye a la elasticidad y estabilidad del sarcómero |
| Nebulina | Participa en la organización de los filamentos delgados |

### Bandas del sarcómero

| Región | Característica durante la contracción |
|---|---|
| Banda A | Mantiene su longitud |
| Banda I | Disminuye |
| Zona H | Disminuye |
| Línea Z | Se aproxima a la línea Z opuesta |
| Línea M | Mantiene la organización central de los filamentos gruesos |

La contracción muscular ocurre mediante el deslizamiento de los filamentos de actina sobre los filamentos de miosina, sin que estos disminuyan su longitud.

---

## 4. Unión neuromuscular

La unión neuromuscular es una sinapsis química especializada entre una motoneurona alfa y una fibra muscular esquelética.

### Síntesis y almacenamiento de acetilcolina

| Proteína o enzima | Función |
|---|---|
| CHT1 | Transporta colina hacia la terminal presináptica |
| ChAT | Sintetiza acetilcolina a partir de colina y acetil-CoA |
| VAChT | Transporta acetilcolina hacia las vesículas sinápticas |
| Acetilcolinesterasa | Degrada acetilcolina en la hendidura sináptica |

### Proteínas SNARE

Participan en la fusión de las vesículas sinápticas con la membrana presináptica.

| Proteína | Localización o función |
|---|---|
| Sinaptobrevina o VAMP | Membrana vesicular |
| Sintaxina | Membrana presináptica |
| SNAP-25 | Asociada a la membrana presináptica |
| Sinaptotagmina | Sensor de calcio que regula la fusión vesicular |

La sinaptotagmina participa en la regulación de la exocitosis, pero no forma parte del complejo SNARE central.

### Mecanismo de transmisión neuromuscular

1. El potencial de acción llega a la terminal de la motoneurona.
2. Se abren canales de Ca²⁺ dependientes de voltaje.
3. Ingresa calcio a la terminal presináptica.
4. Se activa la maquinaria de fusión vesicular.
5. Se libera acetilcolina por exocitosis.
6. La acetilcolina se une al receptor nicotínico muscular Nm.
7. Se genera una corriente catiónica con entrada neta de Na⁺.
8. Se produce el potencial de placa motora.
9. Si se alcanza el umbral, se genera un potencial de acción muscular.
10. La acetilcolinesterasa degrada la acetilcolina.

### Mapa conceptual

```mermaid
flowchart TD
    A["Potencial de acción neuronal"] --> B["Apertura de canales de Ca²⁺"]
    B --> C["Entrada de calcio"]
    C --> D["Activación de sinaptotagmina y maquinaria SNARE"]
    D --> E["Liberación de acetilcolina"]
    E --> F["Receptor nicotínico Nm"]
    F --> G["Potencial de placa motora"]
    G --> H["Potencial de acción muscular"]
    H --> I["Contracción muscular"]
```

---

## 5. Acoplamiento excitación-contracción

Es el proceso mediante el cual una señal eléctrica desencadena la contracción muscular.

### Proteínas principales

| Proteína | Función |
|---|---|
| DHPR o CaV1.1 | Sensor de voltaje del túbulo T en músculo esquelético |
| RYR1 | Canal de liberación de calcio del retículo sarcoplásmico |
| Troponina C | Se une al calcio |
| SERCA | Transporta calcio hacia el retículo sarcoplásmico |
| Calsecuestrina | Almacena calcio dentro del retículo sarcoplásmico |

### Mecanismo fisiológico

1. El potencial de acción se propaga por el sarcolema.
2. La despolarización alcanza los túbulos T.
3. Se activa el sensor de voltaje DHPR.
4. DHPR activa mecánicamente al receptor RYR1.
5. Se libera Ca²⁺ desde el retículo sarcoplásmico.
6. El calcio se une a la troponina C.
7. La tropomiosina cambia de posición.
8. Se exponen los sitios de unión de la actina.
9. La miosina interactúa con la actina.
10. Se produce la contracción muscular.

### Relajación muscular

La bomba SERCA utiliza ATP para transportar Ca²⁺ nuevamente hacia el retículo sarcoplásmico.

Al disminuir el calcio citoplasmático, este se separa de la troponina C y la tropomiosina vuelve a bloquear los sitios de interacción actina-miosina.

### Mapa conceptual

```mermaid
flowchart TD
    A["Potencial de acción muscular"] --> B["Despolarización de túbulos T"]
    B --> C["Activación de DHPR"]
    C --> D["Activación de RYR1"]
    D --> E["Liberación de Ca²⁺"]
    E --> F["Unión a troponina C"]
    F --> G["Desplazamiento de tropomiosina"]
    G --> H["Interacción actina-miosina"]
    H --> I["Contracción muscular"]
    I --> J["Recaptación de Ca²⁺ mediante SERCA"]
    J --> K["Relajación muscular"]
```

---

## 6. Ciclo de puentes cruzados

La interacción entre actina y miosina permite generar fuerza y acortamiento muscular.

### Etapas

1. El ATP se une a la cabeza de miosina y permite su separación de la actina.
2. La miosina hidroliza ATP a ADP y fosfato inorgánico.
3. La cabeza de miosina adopta una conformación de alta energía.
4. La miosina se une a la actina cuando los sitios de unión están disponibles.
5. Se libera fosfato inorgánico y ocurre el golpe de fuerza.
6. Se libera ADP.
7. Una nueva molécula de ATP permite reiniciar el ciclo.

### Funciones del ATP

- Permite la separación de actina y miosina.
- Proporciona energía para el ciclo contráctil.
- Permite la recaptación de calcio mediante SERCA.
- Mantiene los gradientes iónicos mediante la Na⁺/K⁺-ATPasa.

La ausencia de ATP impide la separación adecuada de los puentes cruzados, mecanismo relacionado con el rigor mortis.

---

## 7. Fisiología del músculo liso y cardíaco

### Músculo liso

El músculo liso se encuentra en las paredes de vasos sanguíneos, órganos gastrointestinales, vías respiratorias y otras estructuras.

A diferencia del músculo estriado, no utiliza troponina como principal mecanismo regulador de la contracción.

### Mecanismo de contracción del músculo liso

1. Aumenta el calcio intracelular.
2. El calcio se une a la calmodulina.
3. Se activa la cinasa de la cadena ligera de miosina (MLCK).
4. Se fosforilan las cadenas ligeras reguladoras de miosina.
5. Se favorece la interacción actina-miosina.
6. Se produce la contracción.

La fosfatasa de la cadena ligera de miosina (MLCP) favorece la relajación mediante la desfosforilación de la miosina.

### Receptores del músculo liso

| Receptor | Señalización | Efecto fisiológico |
|---|---|---|
| Alfa 1 | Gq | Vasoconstricción |
| Muscarínico M3 | Gq | Contracción del músculo liso bronquial e intestinal |
| Beta 2 | Gs | Relajación del músculo liso bronquial |
| Angiotensina AT1 | Gq | Vasoconstricción |

### Músculo cardíaco

La despolarización activa canales de calcio tipo L. El calcio que ingresa estimula los receptores RYR2 y provoca una mayor liberación de calcio desde el retículo sarcoplásmico.

Este mecanismo se denomina liberación de calcio inducida por calcio.

### Cuadro comparativo

| Característica | Esquelético | Cardíaco | Liso |
|---|---|---|---|
| Regulador principal | Troponina C | Troponina C | Calmodulina |
| Liberación de calcio | DHPR-RYR1 | CaV1.2-RYR2 | Diversos mecanismos |
| Calcio extracelular | No es indispensable para una contracción aislada normal | Fundamental para activar la liberación de calcio | Participación importante y variable |
| Relajación | SERCA | SERCA y NCX | Disminución de calcio y acción de MLCP |

---

## 8. Tipos de contracción muscular

| Contracción | Característica | Ejemplo |
|---|---|---|
| Isométrica | Genera tensión sin cambio apreciable de longitud | Mantener una posición |
| Concéntrica | El músculo se acorta mientras genera fuerza | Elevar una pesa |
| Excéntrica | El músculo se alarga mientras genera fuerza | Descender una pesa de manera controlada |
| Isotónica | Cambio de longitud bajo tensión aproximadamente constante | Modelo de contracción con carga constante |

### Unidad motora

Una unidad motora está constituida por una motoneurona alfa y todas las fibras musculares que esta inerva.

El aumento de la fuerza muscular depende de:

- Reclutamiento de unidades motoras.
- Aumento de la frecuencia de estimulación.
- Longitud inicial del músculo.
- Características de las fibras musculares.

---

## 9. Fibras musculares y fatiga

### Clasificación de fibras musculares

| Característica | Tipo I | Tipo IIa | Tipo IIx |
|---|---|---|---|
| Contracción | Lenta | Rápida | Muy rápida |
| Metabolismo | Principalmente oxidativo | Oxidativo y glucolítico | Principalmente glucolítico |
| Mioglobina | Alta | Intermedia | Menor |
| Mitocondrias | Abundantes | Intermedias | Menos abundantes |
| Resistencia a la fatiga | Alta | Intermedia | Baja |
| Función | Resistencia y postura | Actividades mixtas | Movimientos explosivos |

### Fuentes de energía

- ATP almacenado.
- Fosfocreatina.
- Glucólisis.
- Fosforilación oxidativa.

### Fatiga muscular

Es la disminución reversible de la capacidad muscular para generar fuerza durante una actividad.

Puede relacionarse con:

- Alteraciones en la disponibilidad energética.
- Acumulación de fosfato inorgánico.
- Cambios en las concentraciones iónicas.
- Alteración de la liberación de calcio.
- Disminución de la activación nerviosa central.

La fatiga muscular es un proceso multifactorial y no depende exclusivamente de la acumulación de lactato.

---

## 10. Datos clave

- El sarcómero es la unidad contráctil del músculo estriado.
- La actina forma los filamentos delgados.
- La miosina forma los filamentos gruesos.
- ChAT sintetiza acetilcolina.
- VAChT almacena acetilcolina en vesículas.
- CHT1 permite la captación presináptica de colina.
- El receptor nicotínico Nm es ionotrópico.
- Las proteínas SNARE participan en la exocitosis.
- DHPR actúa como sensor de voltaje en músculo esquelético.
- RYR1 libera calcio del retículo sarcoplásmico.
- RYR2 participa en la contracción cardíaca.
- La troponina C se une al calcio.
- SERCA favorece la relajación muscular.
- El ATP permite separar la miosina de la actina.
- El músculo liso utiliza calmodulina y MLCK.
- Las fibras tipo I presentan mayor resistencia a la fatiga.

---

## 11. Preguntas de autoevaluación

### Pregunta 1

¿Qué enzima participa en la síntesis de acetilcolina?

A. Acetilcolinesterasa.  
B. SERCA.  
C. ChAT.  
D. VAChT.  
E. MLCK.

**Respuesta:** C.

**Fundamento:** La colina acetiltransferasa sintetiza acetilcolina utilizando colina y acetil-CoA.

### Pregunta 2

¿Qué receptor libera calcio desde el retículo sarcoplásmico del músculo esquelético?

A. RYR2.  
B. Receptor M3.  
C. Receptor beta 2.  
D. RYR1.  
E. Receptor Nm.

**Respuesta:** D.

**Fundamento:** RYR1 se activa mediante el acoplamiento con DHPR durante la despolarización muscular.

### Pregunta 3

¿A qué proteína se une el calcio para iniciar la regulación de la contracción del músculo esquelético?

A. Troponina I.  
B. Troponina C.  
C. Titina.  
D. Tropomiosina.  
E. Nebulina.

**Respuesta:** B.

**Fundamento:** La unión del calcio a troponina C favorece el desplazamiento de la tropomiosina.

### Pregunta 4

¿Qué proteína participa directamente en la recaptación de calcio hacia el retículo sarcoplásmico?

A. RYR1.  
B. DHPR.  
C. SERCA.  
D. SNAP-25.  
E. ChAT.

**Respuesta:** C.

**Fundamento:** SERCA utiliza ATP para transportar calcio hacia el retículo sarcoplásmico y favorecer la relajación.

### Pregunta 5

¿Qué proteína reguladora se une al calcio en el músculo liso?

A. Troponina C.  
B. Troponina T.  
C. Titina.  
D. Calmodulina.  
E. Sinaptobrevina.

**Respuesta:** D.

**Fundamento:** El complejo calcio-calmodulina activa MLCK y favorece la fosforilación de la miosina.

---

## 12. Casos clínicos

### Caso 1. Miastenia gravis

Una paciente presenta ptosis, visión doble y debilidad muscular que empeora con la actividad repetida y mejora con el reposo.

**Análisis fisiológico:**

- Existe una alteración autoinmunitaria de componentes postsinápticos de la unión neuromuscular.
- Frecuentemente se afectan los receptores nicotínicos musculares.
- Disminuye la eficacia del potencial de placa motora.
- Se altera la transmisión neuromuscular.

**Pregunta:** ¿Qué receptor se encuentra frecuentemente afectado?

**Respuesta:** Receptor nicotínico muscular Nm.

### Caso 2. Síndrome de Lambert-Eaton

Un paciente presenta debilidad muscular proximal asociada a una alteración autoinmunitaria de los canales presinápticos de calcio.

**Análisis fisiológico:**

- Disminuye la entrada presináptica de Ca²⁺.
- Disminuye la liberación de acetilcolina.
- Se reduce la eficacia de la transmisión neuromuscular.

**Pregunta:** ¿Qué canales se encuentran afectados?

**Respuesta:** Canales de calcio dependientes de voltaje, principalmente del tipo P/Q.

### Caso 3. Botulismo

Un paciente presenta visión borrosa, dificultad para deglutir y parálisis flácida descendente.

**Análisis fisiológico:**

- La toxina botulínica altera proteínas del complejo SNARE.
- Se dificulta la fusión de vesículas sinápticas.
- Disminuye la liberación de acetilcolina.
- Se altera la activación muscular.

**Pregunta:** ¿Qué mecanismo fisiológico se encuentra inhibido?

**Respuesta:** La exocitosis presináptica de acetilcolina.

### Caso 4. Hipertermia maligna

Durante un procedimiento anestésico, un paciente susceptible desarrolla rigidez muscular, aumento de la producción de CO2 y elevación de la temperatura corporal.

**Análisis fisiológico:**

- Existe una alteración de la regulación del calcio muscular.
- Frecuentemente se relaciona con variantes patogénicas de RYR1.
- Aumenta excesivamente el calcio intracelular.
- Aumentan la actividad metabólica y la producción de calor.

**Pregunta:** ¿Qué receptor se encuentra frecuentemente relacionado con esta alteración?

**Respuesta:** RYR1.

### Caso 5. Distrofia muscular de Duchenne

Un niño presenta debilidad muscular progresiva, dificultad para levantarse del suelo y aumento aparente del volumen de las pantorrillas.

**Análisis fisiológico:**

- Existe ausencia o deficiencia grave de distrofina funcional.
- Se altera la estabilidad estructural del sarcolema.
- Aumenta la susceptibilidad de las fibras musculares al daño durante la contracción.
- Se produce degeneración muscular progresiva.

**Pregunta:** ¿Qué proteína estructural se encuentra afectada?

**Respuesta:** Distrofina.

---

## 13. Referencias bibliográficas

- Hall, J. E., & Hall, M. E. (2021). *Guyton and Hall textbook of medical physiology* (14th ed.). Elsevier.
- Barrett, K. E., et al. (2019). *Ganong's review of medical physiology* (26th ed.). McGraw-Hill Education.
- Costanzo, L. S. (2018). *Physiology* (6th ed.). Elsevier.
- Boron, W. F., & Boulpaep, E. L. (2017). *Medical physiology* (3rd ed.). Elsevier.

---

**Nota académica:** Los casos clínicos son ficticios y tienen fines exclusivamente educativos.

