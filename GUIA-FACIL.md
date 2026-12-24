# Guía fácil: ajusta Windows para compartir los datos del celular

Por [Jovanny Medina Cifuentes](README.md#sobre-el-autor) · Cali, Colombia

Cuando tu computador navega con los datos del celular, el operador puede notarlo por un número que viaja con esos datos. Aquí cambias ese número en Windows en cuatro pasos: copias, pegas y compruebas. No se instala nada y se puede deshacer.

El detalle técnico está en la [guía completa](README.md).

## ¿Esta guía es para ti?

Sí, si cumples las tres condiciones:

- Tu computador tiene Windows 10 o Windows 11.
- Lo conectas directo al celular, por zona Wi-Fi o por cable.
- Tienes permiso de administrador, el mismo que se necesita para instalar programas. Si el computador es del trabajo, pregúntale primero a quien lo administra.

Si usas Linux, sigue la [guía completa](README.md#cómo-cambiar-el-ttl-en-linux-y-wsl2). Los Mac, las tabletas, los televisores y las consolas no están cubiertos.

## ¿Qué nota el operador?

Todo lo que envías por internet lleva un número, llamado **TTL**. Cada equipo que lo reenvía le resta 1.

Lo que sale del celular llega al operador con 64. Lo que sale del computador pasa primero por el celular, que le resta 1, y llega con otro número:

| De dónde sale | Número inicial | Número que ve el operador |
|---|---|---|
| Del celular | 64 | 64 |
| De Windows, sin el ajuste | 128 | 127: se nota |
| De Windows, con el ajuste | 65 | 64: igual que el celular |

Por eso el ajuste es poner **65** en Windows.

## Antes de empezar

- **No te da más datos.** Lo que gastes se sigue descontando de tu plan.
- **No es una garantía.** El operador puede notar que compartes datos por [otras señales](README.md#qué-no-hace).
- **No cambia tu contrato.** Muchos planes tienen un límite para compartir datos: revisa las condiciones del tuyo y [qué dice la ley en Colombia](README.md#qué-dice-la-ley-en-colombia).

## Paso a paso

### 1. Abre la ventana de comandos como administrador

1. Haz clic derecho en el botón **Inicio** de Windows.
2. Elige **Terminal (Administrador)**. En Windows 10 se llama **Windows PowerShell (Administrador)**.
3. Windows pregunta si permites hacer cambios en el dispositivo. Elige **Sí**.

Se abre una ventana para escribir texto. Es normal que se vea tan sencilla.

### 2. Pega el primer comando

Copia esta línea, pégala en la ventana con **Ctrl + V** y presiona **Enter**:

```powershell
netsh int ipv4 set glob defaultcurhoplimit=65
```

Si salió bien, responde **Aceptar** u **Ok**.

### 3. Pega el segundo comando

Haz lo mismo con esta línea. Son dos porque internet usa dos tipos de direcciones, IPv4 e IPv6, y cada uno guarda su propio número:

```powershell
netsh int ipv6 set glob defaultcurhoplimit=65
```

### 4. Comprueba que quedó

En la misma ventana, pega esta línea y presiona **Enter**:

```powershell
ping 127.0.0.1
```

Salen varias líneas parecidas. Si terminan en **TTL=65**, ya quedó: puedes cerrar la ventana.

## ¿Y si algo no sale bien?

- **Dice que necesitas permisos o ejecutar como administrador:** cierra la ventana y repite desde el paso 1. Fíjate en elegir la opción que dice **(Administrador)**.
- **Termina en TTL=128:** el cambio no se guardó. Repite los pasos 1 y 2, y revisa que copiaste la línea completa.
- **No aparece la opción de administrador o Windows pide una contraseña que no tienes:** tu usuario no tiene ese permiso. Pídele ayuda a quien administra el computador.

## ¿Cómo lo deshago?

Abre la ventana como en el paso 1 y pega estas dos líneas, una por una. Dejan Windows con su número original:

```powershell
netsh int ipv4 set glob defaultcurhoplimit=128
```

```powershell
netsh int ipv6 set glob defaultcurhoplimit=128
```

## Preguntas frecuentes

### ¿Tengo que repetirlo cada vez que comparto datos?

No. Windows lo guarda, también después de reiniciar. Si tienes dudas, repite el paso 4.

### ¿Afecta el internet de mi casa o de la oficina?

No deberías notar ninguna diferencia. Es casi el mismo número que traen de fábrica los celulares y los Mac, que es 64.

### ¿Tengo que cambiar algo en el celular?

No. El cambio se hace solo en el computador.

### ¿Sirve si conecto varios computadores al celular?

Sí, pero hay que hacerlo en cada uno.

### ¿Y si entre el celular y el computador hay otro aparato, como un repetidor o un router?

El número puede ser otro. La guía completa explica [cuál usar](README.md#qué-valor-de-ttl-usar).

---

Esto no es asesoría legal: ante una duda sobre tu plan, revisa sus términos y condiciones.

Licencia [CC BY 4.0](LICENSE): puedes compartir y adaptar esta guía dando crédito al [autor](README.md#sobre-el-autor).
