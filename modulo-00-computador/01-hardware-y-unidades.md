[📑 Índice del módulo](README.md) | [Siguiente ➡️](02-sistema-operativo-y-arranque.md)

# 1. Hardware y unidades

## Analogía: una cocina
| Componente | Qué hace | En la cocina |
|------------|----------|--------------|
| CPU (Central Processing Unit, procesador) | Ejecuta las instrucciones | El cocinero |
| RAM (Random Access Memory) | Guarda lo que se usa ahora; se borra al apagar | El mesón de trabajo |
| Almacenamiento (HDD / SSD) | Guarda todo de forma permanente | La despensa |
| Placa base (motherboard) | Conecta todos los componentes | La cocina misma |
| GPU (Graphics Processing Unit) | Procesa gráficos y cálculos en paralelo | Un ayudante especializado |
| NIC (Network Interface Card, tarjeta de red) | Conecta el equipo a la red; tiene la dirección MAC | La puerta de servicio |
| PSU (Power Supply Unit, fuente de poder) | Da energía | El gas |

- La CPU no trabaja directo sobre el disco: lo que va a usar lo trae primero a la RAM
  (de la despensa al mesón).
- La CPU tiene su propia memoria, pequeñísima y rapidísima: los **registros** y la **caché**.

### Velocidad vs capacidad
    Registros → Caché → RAM → SSD → HDD
    (más rápido, menos espacio)  →  (más lento, más espacio)

> 🔵 Blue team: lo que está a la izquierda es lo que desaparece primero. Por eso, en un incidente,
> la RAM se captura ANTES de apagar el equipo. Lo veremos en la hoja de Memoria.

## Unidades
| Unidad | Equivale a |
|--------|-----------|
| bit | 0 o 1 |
| byte | 8 bits |
| KB | 1024 bytes |
| MB | 1024 KB |
| GB | 1024 MB |
| TB | 1024 GB |

> Los fabricantes de discos usan 1000 en vez de 1024. Por eso un disco "de 500 GB"
> aparece con unos 465 GB en Windows.

## Bases numéricas
Las vas a ver todo el tiempo: en direcciones IP, direcciones MAC, hashes y direcciones de memoria.

| Base | Dígitos | Ejemplo | Dónde aparece |
|------|---------|---------|---------------|
| Binario (base 2) | 0–1 | `11000000` | IPs y máscaras de red, permisos |
| Decimal (base 10) | 0–9 | `192` | Uso diario |
| Hexadecimal (base 16) | 0–9 y A–F | `C0` | MAC, hashes, memoria |

### Binario → decimal
Cada posición vale el doble de la anterior, de derecha a izquierda.
Se suman los valores de las posiciones que tienen un 1:

    128  64  32  16   8   4   2   1
     1    1   0   0   0   0   0   0   → 128 + 64 = 192

### Decimal → binario
Se van restando los valores de mayor a menor. Si cabe, va un 1; si no, un 0:

    Ejemplo: 200
    200 − 128 = 72  → 1
     72 −  64 =  8  → 1
      8 < 32        → 0
      8 < 16        → 0
      8 −   8 =  0  → 1
      0 < 4, 2, 1   → 0 0 0
    Resultado: 11001000

### Hexadecimal
A=10, B=11, C=12, D=13, E=14, F=15. Un dígito hexadecimal equivale a 4 bits.

    C0 → C = 1100, 0 = 0000 → 11000000 → 192
    FF → F = 1111, F = 1111 → 11111111 → 255

En código y documentos, el hexadecimal suele escribirse con `0x` al inicio: `0xFF`.
En las direcciones MAC va por pares separados por dos puntos: `A4:5E:60:1B:2C:9F`.

## ✏️ Ejercicios
1. Convierte `10101010` a decimal.
2. Convierte `172` a binario.
3. Convierte `0x1F` a decimal.
4. ¿Cuántos bytes tiene un archivo de 3 KB?

<details>
<summary>Ver respuestas</summary>

1. 128 + 32 + 8 + 2 = **170**
2. 172 − 128 = 44 → 44 − 32 = 12 → 12 − 8 = 4 → 4 − 4 = 0 → **10101100**
3. 1 = 0001, F = 1111 → 00011111 → 16 + 8 + 4 + 2 + 1 = **31**
4. 3 × 1024 = **3072 bytes**
</details>

[📑 Índice del módulo](README.md) | [Siguiente ➡️](02-sistema-operativo-y-arranque.md)
