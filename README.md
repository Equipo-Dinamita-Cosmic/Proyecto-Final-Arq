# DOCUMENTACIÓN DEL PROYECTO FINAL

**Datapath monociclo MIPS de 32 bits en Verilog**
Arquitectura de Computadoras - Informática - 2026B

**Integrantes (Equipo Dinamita):**

- Miguel Gabriel Bibiano Mendoza
- Fernando Godinez Cisneros
- Ivan Torres Navarro

**Repositorio:** https://github.com/Equipo-Dinamita-Cosmic/Proyecto-Final-Arq
**Reporte web:** https://equipo-dinamita-cosmic.github.io/Proyecto-Final-Arq/

---

## 1. Resumen

Implementación en Verilog del datapath monociclo MIPS de 32 bits visto en clase. Ejecuta 13 instrucciones: `add`, `sub`, `slt`, `or`, `and` (formato R); `addi`, `slti`, `andi`, `ori`, `sw`, `lw`, `beq` (formato I); y `j` (formato J). En un ciclo de reloj se hace todo el recorrido de una instrucción: se lee la instrucción, se decodifica, se ejecuta en la ALU, se accede a memoria si hace falta y se escribe el resultado. Los registros, la memoria de datos y el PC se actualizan en el flanco de subida del reloj.

**Estado de validación:** el diseño se simuló en ModelSim con el testbench `MIPS_tb.v` (25 casos, una instrucción por caso). El log termina con `RESUMEN comprobaciones=71 fallas=0` (tiempo de simulación 751 ns), es decir, las 71 comprobaciones pasaron (evidencia 5, sección 16). Además, el diseño se revisó con un modelo de referencia en Python y con revisiones estáticas.

---

## 2. Estructura del repositorio

**Repositorio:** https://github.com/Equipo-Dinamita-Cosmic/Proyecto-Final-Arq
**Ramas:** `main` (código, evidencias y web), `Web` y `web-host` (ramas usadas para hospedar la página).

```text
codigos/
  MIPS.v        Módulo principal (top). Une todos los módulos.
  MemInstr.v    Memoria de instrucciones (ROM con el programa de prueba).
  Control.v     Unidad de control principal.
  ControlALU.v  Control de la ALU.
  Registros.v   Banco de 32 registros de 32 bits.
  Extensor.v    Extensor de inmediato (signo o ceros).
  MIPSALU.v     ALU del curso (slt con signo).
  MemDatos.v    Memoria de datos (RAM).
  MIPS_tb.v     Testbench de 25 casos, una instrucción por caso.
  Programa_tb.v Testbench que corre un programa completo (14 instrucciones).
evidencias/
  evidencia 1.jpeg ... evidencia 5.jpeg   Capturas de ModelSim (ondas y log de la simulación).
Web/
  Index.html    Reporte web (estructura y contenido).
  style.css     Estilos (diseño alusivo a circuitos).
  script.js     Descripciones de módulos y señales; ventana con el código al dar clic en el diagrama.
  codigo.js     Código Verilog de los módulos, embebido para mostrarlo en la página.
README.md       Solo el título del proyecto.
```

---

## 3. Cómo funciona (recorrido por formato)

Siempre: el PC apunta a la instrucción. `MemInstr` la entrega (`Instr`). `Control` decodifica el opcode (`Instr[31:26]`) y genera las señales. `ControlALU` combina `ALUOp` con `funct` (`Instr[5:0]`) para dar `ALUctl` a la ALU.

**Formato R (`add`, `sub`, `slt`, `or`, `and`):**
PC → MemInstr → Registros lee rs y rt → MIPSALU opera RD1 y RD2 → el resultado pasa por el mux MemtoReg (0) → se escribe en el registro rd (mux RegDst = 1). PC pasa a PC+4.

**Formato I aritmético/lógico (`addi`, `slti`, `andi`, `ori`):**
Registros lee rs. Extensor convierte el inmediato de 16 bits a 32 (con signo en `addi`/`slti`; con ceros en `andi`/`ori`). El mux ALUSrc (1) lo manda a la ALU. El resultado se escribe en rt (RegDst = 0). PC pasa a PC+4.

**`lw`:**
La ALU suma rs + inmediato con signo (dirección de byte). MemDatos lee esa dirección (MemRead = 1). El mux MemtoReg (1) lleva el dato a rt.

**`sw`:**
La ALU suma rs + inmediato con signo. MemDatos escribe RD2 (el valor de rt) en esa dirección (MemWrite = 1) en el flanco. No se escribe ningún registro.

**`beq`:**
La ALU resta rs - rt. Si Zero = 1 y Branch = 1, el siguiente PC es PC + 4 + 4 × inmediato (con signo). Si no, PC + 4.

**`j`:**
El siguiente PC es `{PC+4[31:28], Instr[25:0], 00}`: los 4 bits altos de PC+4, el índice de 26 bits y dos ceros. Sin ranura de retardo.

---

## 4. Módulos

### MIPS (`MIPS.v`)

- **Entradas:** `clk`
- **Salidas:** —
- Top: conecta todo. Contiene el PC, los multiplexores (`assign`) y el siguiente PC.

### MemInstr (`MemInstr.v`)

- **Entradas:** `Dir[31:0]` (PC)
- **Salidas:** `Instr[31:0]`
- ROM de 64 palabras; índice = PC/4. Trae precargado el programa de prueba.

### Control (`Control.v`)

- **Entradas:** `opcode[5:0]`
- **Salidas:** 9 controles + `ALUOp[2:0]`
- Tabla de control: un `case` por opcode.

### ControlALU (`ControlALU.v`)

- **Entradas:** `ALUOp[2:0]`, `funct[5:0]`
- **Salidas:** `ALUctl[3:0]`
- Traduce `ALUOp` (y `funct` en tipo R) al código de la ALU.

### Registros (`Registros.v`)

- **Entradas:** `clk`, `RegWrite`, `RA1`/`RA2`/`WA[4:0]`, `WD[31:0]`
- **Salidas:** `RD1[31:0]`, `RD2[31:0]`
- 32 registros de 32 bits; `$zero` siempre 0.

### Extensor (`Extensor.v`)

- **Entradas:** `Inm[15:0]`, `ExtCero`
- **Salidas:** `Ext[31:0]`
- Extensión con signo, o con ceros en `andi`/`ori`.

### MIPSALU (`MIPSALU.v`)

- **Entradas:** `ALUctl[3:0]`, `A[31:0]`, `B[31:0]`
- **Salidas:** `ALUOut[31:0]`, `Zero`
- ALU del curso (`slt` con signo). 0=AND, 1=OR, 2=suma, 6=resta, 7=slt.

### MemDatos (`MemDatos.v`)

- **Entradas:** `clk`, `MemRead`, `MemWrite`, `Dir[31:0]`, `WD[31:0]`
- **Salidas:** `RD[31:0]`
- RAM de 64 palabras; índice = Dir/4; escribe en el flanco.

**Instancias dentro de `MIPS.v`:** `IM` (MemInstr), `UC` (Control), `UA` (ControlALU), `RB` (Registros), `EXT` (Extensor), `ALU1` (MIPSALU), `DM` (MemDatos). Los multiplexores son `assign` con `?:` (`RegDest`, `ALUB`, `DatoReg`) y el siguiente PC (`PCmas4`, `PCbeq`, `PCsig`). El PC es un `reg` que cambia con `always @(posedge clk)`.

---

## 5. Señales de control

**Orden:** `RegDst ALUSrc MemtoReg RegWrite MemRead MemWrite Branch Jump ExtCero | ALUOp | ALUctl`

| Instr | Controles | ALUOp | ALUctl | Señales activas |
|-------|-----------|-------|--------|-----------------|
| add   | 100100000 | 010   | 0010   | RegDst RegWrite |
| sub   | 100100000 | 010   | 0110   | RegDst RegWrite |
| slt   | 100100000 | 010   | 0111   | RegDst RegWrite |
| or    | 100100000 | 010   | 0001   | RegDst RegWrite |
| and   | 100100000 | 010   | 0000   | RegDst RegWrite |
| addi  | 010100000 | 000   | 0010   | ALUSrc RegWrite |
| slti  | 010100000 | 101   | 0111   | ALUSrc RegWrite |
| andi  | 010100001 | 011   | 0000   | ALUSrc RegWrite ExtCero |
| ori   | 010100001 | 100   | 0001   | ALUSrc RegWrite ExtCero |
| lw    | 011110000 | 000   | 0010   | ALUSrc MemtoReg RegWrite MemRead |
| sw    | 010001000 | 000   | 0010   | ALUSrc MemWrite |
| beq   | 000000100 | 001   | 0110   | Branch |
| j     | 000000010 | 000   | 0010   | Jump |

- **ALUOp:** `000` suma | `001` resta | `010` tipo R (usa funct) | `011` AND | `100` OR | `101` SLT
- **ALUctl:** `0000` AND | `0001` OR | `0010` suma | `0110` resta | `0111` slt (con signo)

En `sw`, `beq` y `j`, RegDst y MemtoReg son "no importa"; aquí se dejan en 0.

---

## 6. Instrucciones: opcode, funct y formato

| Instr | Fmt | opcode | funct  |
|-------|-----|--------|--------|
| add   | R   | 000000 | 100000 |
| sub   | R   | 000000 | 100010 |
| slt   | R   | 000000 | 101010 |
| or    | R   | 000000 | 100101 |
| and   | R   | 000000 | 100100 |
| addi  | I   | 001000 | —      |
| slti  | I   | 001010 | —      |
| andi  | I   | 001100 | —      |
| ori   | I   | 001101 | —      |
| sw    | I   | 101011 | —      |
| lw    | I   | 100011 | —      |
| beq   | I   | 000100 | —      |
| j     | J   | 000010 | —      |

```text
R: opcode[31:26] rs[25:21] rt[20:16] rd[15:11] shamt[10:6] funct[5:0]
I: opcode[31:26] rs[25:21] rt[20:16] inmediato[15:0]
J: opcode[31:26] índice[25:0]
```

---

## 7. Memorias

- **MemInstr:** ROM de 64 palabras de 32 bits. Índice = PC/4 (`Dir[7:2]`). Se llena en un bloque `initial` con el programa de prueba; el resto queda en 0 (NOP).
- **MemDatos:** RAM de 64 palabras de 32 bits. Índice = dirección/4. Direcciones válidas: múltiplos de 4 menores que `0x100`. Precarga: todo en 0 y `0x2A` en la dirección `0x20`.
- Solo se usan los bits `[7:2]` de la dirección; los demás se ignoran (simplificación didáctica).
- La instrucción `0x00000000` es un NOP: escribe en `$zero` y se descarta.
- **Registros:** `$zero` siempre vale 0 y descarta escrituras.

---

## 8. Pruebas (25 casos) y tabla de validación

Cada caso: se limpia todo, se carga el estado inicial, se ejecuta una instrucción con un flanco y se comparan controles, PC y el registro o memoria que cambia.

`ctl = {RegDst,ALUSrc,MemtoReg,RegWrite,MemRead,MemWrite,Branch,Jump,ExtCero,ALUctl[3:0]}`

Resultado de la simulación en ModelSim: `RESUMEN comprobaciones=71 fallas=0` (evidencia 5). En cada comprobación el log imprime esperado y observado; con `fallas=0` ambos coinciden en los 25 casos. Las líneas de T9 a T25 se ven completas en la evidencia 5; T1 a T8 quedan cubiertas por el resumen final (`fallas=0`).

En todos los casos, lo observado coincide con lo esperado: **[X] PASS  [ ] FAIL**.

| Caso | Instrucción | Descripción | Código máquina | Estado inicial | Nota | Esperado |
|------|-------------|-------------|----------------|----------------|------|----------|
| T1  | `add $t2,$t0,$t1`  | add básico | `0x01095020` | PC=0x00000000, $8=0x0000000A, $9=0x00000014 | — | ctl=1001000000010 pc=00000004 $10=0000001e |
| T2  | `add $t2,$t0,$t1`  | add con negativo | `0x01095020` | PC=0x00000000, $8=0xFFFFFFFB, $9=0x00000003 | (-5)+3 = -2 | ctl=1001000000010 pc=00000004 $10=fffffffe |
| T3  | `sub $t2,$t0,$t1`  | sub básico | `0x01095022` | PC=0x00000000, $8=0x00000014, $9=0x00000007 | — | ctl=1001000000110 pc=00000004 $10=0000000d |
| T4  | `sub $t2,$t0,$t1`  | sub resultado negativo | `0x01095022` | PC=0x00000000, $8=0x00000005, $9=0x00000009 | 5-9 = -4 | ctl=1001000000110 pc=00000004 $10=fffffffc |
| T5  | `slt $t2,$t0,$t1`  | slt verdadero (con signo) | `0x0109502A` | PC=0x00000000, $8=0xFFFFFFFD, $9=0x00000002 | -3 < 2 | ctl=1001000000111 pc=00000004 $10=00000001 |
| T6  | `slt $t2,$t0,$t1`  | slt falso (iguales) | `0x0109502A` | PC=0x00000000, $8=0x00000007, $9=0x00000007, $10=0x00000055 | 7 < 7 es falso; $t2 previo 0x55 | ctl=1001000000111 pc=00000004 $10=00000000 |
| T7  | `slt $t2,$t0,$t1`  | slt falso (con signo) | `0x0109502A` | PC=0x00000000, $8=0x00000002, $9=0xFFFFFFFD | 2 < -3 es falso (con signo) | ctl=1001000000111 pc=00000004 $10=00000000 |
| T8  | `or $t2,$t0,$t1`   | or | `0x01095025` | PC=0x00000000, $8=0xF0F0F0F0, $9=0x0F0F00FF | — | ctl=1001000000001 pc=00000004 $10=fffff0ff |
| T9  | `and $t2,$t0,$t1`  | and | `0x01095024` | PC=0x00000000, $8=0xFF00FF00, $9=0x0FF00FF0 | — | ctl=1001000000000 pc=00000004 $10=0f000f00 |
| T10 | `add $zero,$t0,$t1` | add escribe en $zero | `0x01090020` | PC=0x00000000, $8=0x0000000A, $9=0x00000014 | $zero debe seguir en 0 | ctl=1001000000010 pc=00000004 $0=00000000 |
| T11 | `addi $t1,$t0,25`  | addi positivo | `0x21090019` | PC=0x00000000, $8=0x00000064 | — | ctl=0101000000010 pc=00000004 $9=0000007d |
| T12 | `addi $t1,$t0,-1`  | addi inmediato negativo | `0x2109FFFF` | PC=0x00000000, $8=0x00000064 | inmediato 0xFFFF extendido con signo | ctl=0101000000010 pc=00000004 $9=00000063 |
| T13 | `slti $t1,$t0,3`   | slti verdadero | `0x29090003` | PC=0x00000000, $8=0xFFFFFFFB | -5 < 3 | ctl=0101000000111 pc=00000004 $9=00000001 |
| T14 | `slti $t1,$t0,-1`  | slti falso, inmediato negativo | `0x2909FFFF` | PC=0x00000000, $8=0x00000000, $9=0x00000077 | 0 < -1 es falso | ctl=0101000000111 pc=00000004 $9=00000000 |
| T15 | `andi $t1,$t0,0x8001` | andi con bit 15 = 1 | `0x31098001` | PC=0x00000000, $8=0xFFFFFFFF | extensión con ceros: 0x00008001 | ctl=0101000010000 pc=00000004 $9=00008001 |
| T16 | `ori $t1,$t0,0x8000`  | ori con bit 15 = 1 | `0x35098000` | PC=0x00000000, $8=0x00010000 | extensión con ceros: 0x00018000 | ctl=0101000010001 pc=00000004 $9=00018000 |
| T17 | `sw $t1,8($t0)`    | sw | `0xAD090008` | PC=0x00000000, $8=0x00000010, $9=0xCAFEBABE | dirección 0x10+8 = 0x18 | ctl=0100010000010 pc=00000004 mem[0x18]=cafebabe |
| T18 | `sw $t1,-4($t0)`   | sw con desplazamiento negativo | `0xAD09FFFC` | PC=0x00000000, $8=0x00000020, $9=0xA5A5A5A5 | dirección 0x20-4 = 0x1C | ctl=0100010000010 pc=00000004 mem[0x1C]=a5a5a5a5 |
| T19 | `lw $t1,8($t0)`    | lw | `0x8D090008` | PC=0x00000000, $8=0x00000010, mem[0x18]=0x12345678 | dirección 0x18 | ctl=0111100000010 pc=00000004 $9=12345678 mem[0x18]=12345678 |
| T20 | `lw $zero,0($t0)`  | lw hacia $zero | `0x8D000000` | PC=0x00000000, $8=0x00000010, mem[0x10]=0x0BADF00D | $zero debe seguir en 0 | ctl=0111100000010 pc=00000004 $0=00000000 |
| T21 | `beq $t0,$t1,3`    | beq tomado | `0x11090003` | PC=0x00000040, $8=0x00000005, $9=0x00000005 | PC+4+4*3 = 0x50 | ctl=0000001000110 pc=00000050 |
| T22 | `beq $t0,$t1,3`    | beq no tomado | `0x11090003` | PC=0x00000040, $8=0x00000005, $9=0x00000006 | PC+4 = 0x44 | ctl=0000001000110 pc=00000044 |
| T23 | `beq $t0,$t1,-2`   | beq tomado hacia atrás | `0x1109FFFE` | PC=0x00000040, $8=0x00000009, $9=0x00000009 | PC+4+4*(-2) = 0x3C | ctl=0000001000110 pc=0000003c |
| T24 | `j 0x00000080`     | j | `0x08000020` | PC=0x00000010, $8=0x00000001 | destino 0x00000080 | ctl=0000000100010 pc=00000080 |
| T25 | `j 0x00000080`     | j con bits altos del PC | `0x08000020` | PC=0x30000010, $8=0x00000001 | 4 bits altos de PC+4 = 0x3 → 0x30000080 | ctl=0000000100010 pc=30000080 |

**Resumen de la tabla:** 25 de 25 casos PASS; 71 comprobaciones, 0 fallas.

**Cobertura:** `add` (T1, T2, T10), `sub` (T3, T4), `slt` (T5-T7), `or` (T8), `and` (T9), `addi` (T11, T12), `slti` (T13, T14), `andi` (T15), `ori` (T16), `sw` (T17, T18), `lw` (T19, T20), `beq` (T21-T23), `j` (T24, T25).

---

## 9. Programa completo (`Programa_tb`)

| Dirección | Código | Instrucción |
|-----------|--------|-------------|
| 0x00 | `0x20080005` | `addi $t0,$zero,5` |
| 0x04 | `0x20090007` | `addi $t1,$zero,7` |
| 0x08 | `0x01095020` | `add $t2,$t0,$t1` |
| 0x0C | `0xac0a0010` | `sw $t2,16($zero)` |
| 0x10 | `0x8c0b0010` | `lw $t3,16($zero)` |
| 0x14 | `0x8c110020` | `lw $s1,32($zero)` |
| 0x18 | `0x114b0001` | `beq $t2,$t3,1` |
| 0x1C | `0x200c0063` | `addi $t4,$zero,99` |
| 0x20 | `0x0109682a` | `slt $t5,$t0,$t1` |
| 0x24 | `0x01097022` | `sub $t6,$t0,$t1` |
| 0x28 | `0x0800000c` | `j 0x00000030` |
| 0x2C | `0x200f0063` | `addi $t7,$zero,99` |
| 0x30 | `0x01097825` | `or $t7,$t0,$t1` |
| 0x34 | `0x0800000d` | `j 0x00000034` |

**Precarga:** `$s0 = 0x0000000A` y `mem[0x20] = 0x2A`. Se ejecutan 14 flancos.

**Esperado al final:** `PC=0x00000034`

- `$8=0x5`, `$9=0x7`, `$10=0xC`, `$11=0xC`, `$12=0x0` (el `addi $t4` se salta), `$13=0x1`, `$14=0xFFFFFFFE`, `$15=0x7`, `$16=0xA`, `$17=0x2A`
- `mem[0x10]=0xC`, `mem[0x20]=0x2A`

El `beq` se toma (se salta el `addi $t4`) y el primer `j` se toma (se salta el `addi $t7,99`).

Precarga en `Programa_tb.v`: `banco[16]` (`$s0`) = `0x0000000A` (`mem[0x20] = 0x2A` viene en `MemDatos.v`).

Las 13 comprobaciones finales están en `Programa_tb.v` (PC, 10 registros y 2 palabras de memoria) y el log debe terminar con `RES PROGRAMA PASS comprobaciones=13`.

---

## 10. Cómo simular

Ejecutar desde la carpeta raíz del repo. Crear antes la carpeta `sim/` (no se sube a GitHub).

**ModelSim** (simulador usado por el equipo; en el repo los archivos están en `codigos/`):

```bash
vlog codigos/*.v
vsim -c MIPS_tb -do "run -all; quit" > sim/MIPS.log
vsim -c Programa_tb -do "run -all; quit" > sim/Programa.log
```

`MIPS_tb.v` y `Programa_tb.v` son dos tops distintos; compila y simula uno a la vez si ModelSim se queja de varios módulos top, por ejemplo: `vlog codigos/*.v ; vsim -c MIPS_tb`.

**Icarus Verilog:**

```bash
iverilog -s MIPS_tb -o sim/MIPS.vvp codigos/*.v && vvp sim/MIPS.vvp > sim/MIPS.log
iverilog -s Programa_tb -o sim/Programa.vvp codigos/*.v && vvp sim/Programa.vvp > sim/Programa.log
gtkwave MIPS.vcd
```

**Resultado correcto:** `MIPS.log` termina con `RESUMEN ... fallas=0` y `Programa.log` con `RES PROGRAMA PASS`. Cada línea `T5 r10 esperado=... observado=... PASS` es una comprobación; un `FAIL` indica el error.

**Ondas:** en `MIPS_tb` cada caso dura 30 ns y el flanco del caso N cae en `11 + 30*(N-1)` ns (T1 en 11 ns, T18 en 521 ns, T25 en 731 ns). Señales útiles: `PC`, `Instr`, `RegWrite`, `ALUctl`, `ALUOut`, `RegDest`, `DatoReg`, `MemWrite`, `PCsig`.

---

## 11. Decisiones de diseño y limitaciones

- Se reutilizó la `MIPSALU` del curso. Único cambio: `slt` compara con signo (`$signed`), como pide el proyecto.
- `ALUctl` de 4 bits (0 AND, 1 OR, 2 suma, 6 resta, 7 slt), igual que la `MIPSALU` del curso.
- Controles "no importa" fijados en 0. `funct` no soportado: sin efecto definido (fuera del alcance).
- Sin ranura de retardo en `beq` ni `j`. El PC arranca en 0 (no hay reset).
- Memorias de 64 palabras con indexación parcial (bits `[7:2]`).
- Las pruebas de `add`, `sub` y `addi` usan valores sin desbordamiento.
- `MIPSALU` conserva el código 12 (NOR) de la ALU del curso; el control no lo genera.
- El PC se inicializa con `initial PC = 0`; el banco de registros y las memorias se precargan en 0 con bloques `initial` (solo simulación).
- Las pruebas acceden con jerarquía (`DUV.RB.banco`, `DUV.DM.sram`, `DUV.IM.srom`) para cargar el estado inicial y revisar resultados.

---

## 12. Reparto del equipo y calendario

**Entrega: jueves 3 de diciembre de 2026**

- **A (Camino de datos):** `MIPS.v`, `Registros.v`, `MemDatos.v`, `MemInstr.v`, `Extensor.v`, `MIPSALU.v`; casos T1-T10; onda R; diagrama y memorias del reporte.
- **B (Control):** `Control.v`, `ControlALU.v`; casos T11-T23; onda I; tabla de controles e instrucciones.
- **C (Integración):** README, casos T24-T25 y programa; onda J; página web; problemas y soluciones.
- **Todos:** conclusión individual, declaración de IA y ensayo de defensa.

---

## 13. Declaración de uso de IA

- **Herramienta:** Claude (Anthropic).
- **Propósito:** borrador del código Verilog, generador de testbenches, plantilla del reporte y esta documentación.
- **Validación:** revisión del código por el equipo, simulación en ModelSim, comparación automática esperado/observado.
- **Material externo:** módulos de clase (MIPSALU, estilo de ROM y testbenches) y Patterson y Hennessy.

---

## 14. Referencias

- D. A. Patterson y J. L. Hennessy. *Computer Organization and Design: The Hardware/Software Interface*, 5.a ed., cap. 4.
- Patterson, D. A., & Hennessy, J. L. (2020). *Computer organization and design MIPS edition: The hardware/software interface* (6.ª ed.). Morgan Kaufmann. (la usada en el reporte web)
- Hennessy, J. L., & Patterson, D. A. (2017). *Computer architecture: A quantitative approach* (6.ª ed.). Morgan Kaufmann.
- Material y prácticas del curso (datapath monociclo, diapositiva 17).

---

## 15. Reporte web (contenido de la página)

Carpeta `Web/` (HTML, CSS y JS; diseño alusivo a circuitos de CPU). Título: "Proyecto Final - CPU monociclo tipo MIPS". Secciones de la página, en orden:

1. **Integrantes:** los tres nombres del equipo Dinamita.
2. **Objetivo:** implementar o integrar el datapath monociclo MIPS de 32 bits visto en clase y demostrar por simulación las 13 instrucciones obligatorias, mostrando el recorrido de datos y las señales de control; todo documentado en la página como reporte técnico.
3. **Diagrama del circuito:** SVG interactivo (líneas verdes = datos y direcciones; amarillas = señales de control). Al hacer clic en un módulo se abre una ventana con su descripción y su código. Incluye los formatos de instrucción R, I y J.
4. **Módulos y controles:** tarjeta por módulo y tabla de señales de control.
5. **Organización de memorias:** tarjetas y tabla comparativa.
6. **Código Verilog:** cada archivo completo en un desplegable.
7. **Conclusiones individuales.**
8. **Referencias.**

### 15.1 Módulos del diagrama (como los describe la página)

| Módulo | Descripción |
|--------|-------------|
| PC | Registro con la dirección de la instrucción actual. |
| Sumador PC+4 | Calcula la siguiente dirección secuencial. |
| Memoria de Instr. | Entrega la instrucción de 32 bits según el PC. |
| Shift Left (jump) | Desplaza 2 bits el campo index (26 a 28 bits) para el salto tipo J. |
| Shift Left (branch) | Multiplica por 4 el inmediato extendido para el salto condicional. |
| Unidad de Control | Decodifica el opcode [31:26] y genera las señales de control. |
| Banco de Registros | Lee dos registros (AR1, AR2) y escribe uno (AW, DW) con en_BR activo. |
| Mux2 (RegDst) | Elige el registro destino entre rt [20:16] y rd [15:11]. |
| Sign Ext | Extiende el inmediato de 16 a 32 bits conservando el signo. |
| Mux3 (ALU_Src) | Elige entre DR2 y el inmediato como segundo operando de la ALU. |
| ALU | Operación aritmética o lógica y bandera zf. |
| ALU Control | Combina ALU Op y funct [5:0] para definir la operación de la ALU. |
| Memoria de Datos | Lectura y escritura (Address_In, Data_In) para lw y sw. |
| Mux1 (MemToReg) | Elige entre el dato de memoria y el resultado de la ALU. |
| Sumador de salto | Suma PC+4 con el desplazamiento para la dirección de branch. |
| Mux4 (Branch) | Elige entre PC+4 y la dirección de branch (Branch AND zf). |
| Mux5 (Jump) | Elige entre la salida del Mux4 y la dirección de jump. |

### 15.2 Señales de control (tabla de la página)

| Señal | Descripción |
|-------|-------------|
| RegDst | Selecciona rt o rd como registro destino. |
| ALU_Src | Selecciona registro o inmediato para la ALU. |
| MemToReg | Selecciona el dato que se escribe al registro. |
| en_BR | Habilita la escritura en el banco de registros. |
| MemRead | Habilita la lectura de la memoria de datos. |
| MemWrite | Habilita la escritura en la memoria de datos. |
| Branch | Activa el salto condicional junto con zf. |
| Jump | Activa el salto incondicional. |
| ALU Op | Indica a ALU Control el tipo de operación. |

### 15.3 Organización de memorias (tabla de la página)

| Memoria | Palabras x ancho | Índice | Lectura | Escritura |
|---------|------------------|--------|---------|-----------|
| Instrucciones | 64 x 32 bits | PC[7:2] | Combinacional | Solo precarga |
| Datos | 64 x 32 bits | ALUOut[7:2] | Combinacional (MemRead) | Flanco de subida (MemWrite) |
| Registros | 32 x 32 bits | RA1, RA2 / WA | Combinacional, 2 puertos | Flanco de subida (RegWrite) |

La ROM se precarga con el programa de prueba de 14 instrucciones (sección 9); el resto es 0 (NOP). La RAM inicia en 0, salvo la dirección `0x20`, que vale `0x2A`.

---

## 16. Evidencias

Todas son capturas de ModelSim (`MIPS_tb`, DUV = datapath MIPS).

- **Evidencia 1:** Ondas de los casos T20 a T25 (alrededor de 600 a 750 ns): reloj, controles observados (`ctl_obs`), caso, contador de pruebas y `fallas=0`, además de PC, Instr, PCbeq, PCsig, RD1, RD2, Ext, ALUB, Zero, RegDst y ALUSrc. Se ven los `beq` (T21 a T23) y los `j` (T24, T25).
- **Evidencia 2:** Caso T19 (`lw $t1,8($t0)`) en el flanco de 551 ns: `Instr=8d090008`, dirección `ALUOut=0x18`, dato leído `0x12345678` escrito en el registro 09; PC pasa de `0x0` a `0x4`. Panel con las tareas del testbench (`limpiar`, `ejecutar`, `revisar_ctl/pc/reg/mem`).
- **Evidencia 3:** Caso T1 (`add $t2,$t0,$t1`) en el flanco de 11 ns: `Instr=01095020`, `RD1=0x0a`, `RD2=0x14`, `ALUOut=0x1e` escrito en el registro 0a (rd); `ALUOp=2`, `ALUctl=2`.
- **Evidencia 4:** Caso T25 (`j` con bits altos del PC) en el flanco de 731 ns: `PC=0x30000010` pasa a `0x30000080`; `Instr=08000020`, Jump activo, `ALUOp=0`.
- **Evidencia 5:** Consola de ModelSim: líneas PASS de T9 a T25 (ctl, pc, registro o memoria) y el cierre `RESUMEN comprobaciones=71 fallas=0`, con `$finish` en `tb/MIPS_tb.v` línea 401, tiempo 751 ns.

---

## 17. Conclusiones individuales (tomadas de la página web)

### Miguel Gabriel Bibiano Mendoza

Para mí este proyecto me ayudó a entender cómo funcionan las computadoras por dentro. Vi cómo las compuertas y los módulos se combinan para armar un procesador que puede hacer muchas cosas distintas, como sumar, comparar, guardar datos en la memoria o saltar a otra parte del programa. Me quedó claro que una misma estructura puede hacer todo eso porque unas señales de control deciden qué hace con cada instrucción.

### Fernando Godinez Cisneros

Durante este proyecto final he aprendido cómo es que funciona un procesador al nivel de estructura más bajo posible, cómo es que este interactúa entre sus módulos y estos se describen en lenguaje de verilog y cómo terminan por construirse en el programa de Modelsim. El proyecto para mí fue una culminación de aprendizajes por los cuales he llegado a comprender el trabajo necesario que conlleva el más simple de los procesadores y cómo estos llegan a evolucionar a tal nivel que pueden ejecutar decenas de miles de instrucciones a la vez; para mí esto fue un descubrimiento fascinante a la vez que revelador.

Como conclusión personal a futuro que me llevo de esta materia es de tener en consideración el gigantesco trabajo que conlleva un simple CPU, y valorar más el esfuerzo de ingenieros y técnicos que han logrado la realización de los dispositivos que uso día a día sin conciencia de su enorme trasfondo.

### Ivan Torres Navarro

Durante este curso de Arquitectura de Computadoras he brindado atención a aspectos de hardware que antes daba por hecho o simplemente ignoraba en su totalidad.

He reflexionado acerca de la gran misión que debió haber conllevado a los primeros ingenieros que se vieron con la tarea de divisar un modelo estándar de computación acentuando su capacidad de adaptabilidad matemática ante diferentes escenarios de computo, en especial John von Neumann a quien previamente asociaba mayormente con conceptos de ciencia ficción.

Aunque no fuese algo que vimos explícitamente durante clase he reflexionado acerca del papel de la física cuántica en estos procesos de computo a estas escalas, el como la organización de los componentes de una computadora al más bajo de los niveles para mí parece emular una especie de circuito constante de partículas que solo llegan a tener la interpretación que se desea al frenárselas y divisar sus caminos haciendo de tal manera independientemente del comportamiento innato de esas partículas y sus 'intenciones' (por referirse a sus reacciones involuntarias a estímulos físicos) un nuevo desenlace de información computacional. El como la especie humana ha aprendido a moldear su ambiente y a arrear la energía de nuestro entorno para crear todo desde una calculadora hasta inteligencia artificial. Todo gracias a estos circuitos de baja escala que guían a los electrones como barcos en un canal de esclusas o un sistema industrial de producción masiva que moldea y genera para obtener un nuevo resultado final.
