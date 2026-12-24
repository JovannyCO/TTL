[![Jovanny.CO: Guía fácil en 4 pasos: ajusta Windows para usar los datos de tu celular](assets/brand/guia-facil-ttl-windows-jovanny-co-header.png)](#paso-a-paso)

# ¿Pagas datos ilimitados, pero solo puedes compartir unos pocos con tu computador?

Por [Jovanny Medina Cifuentes](#quién-hizo-esta-guía), Analista de Sistemas y Desarrollador de Software · Cali, Colombia

Ya pagaste por datos ilimitados. En el celular lo son, pero en el computador, donde trabajas o estudias, te toca racionarlos o pagar otro internet.

**En corto:** muchos planes ilimitados lo son solo en el celular y traen un cupo aparte para compartir. El operador puede distinguir tu computador por un número que viaja con los datos, llamado **TTL**. En Windows lo cambias en cuatro pasos, sin instalar nada: con 65, al operador le llega 64, igual que desde el celular.

El ajuste quita esa señal, pero no aumenta tu cupo: mira [qué está comprobado y qué no](#qué-está-comprobado-y-qué-no). Esta es la guía fácil para Windows; el detalle técnico está en la [guía completa](README.md).

## ¿Por qué mi plan ilimitado limita los datos para compartir?

Porque son dos cuentas distintas: lo que gasta el celular y lo que gastan los equipos conectados a él. La palabra «ilimitado» suele cubrir solo la primera.

- **Un ejemplo:** una oferta de Claro de febrero de 2026 incluía navegación libre y «hasta 60GB para compartir internet con otros dispositivos» ([condiciones de la oferta](https://www.claro.com.co/portal/co/recursos_contenido/pdf/terminos-y-condiciones-plan-promocional-ilimitado-cliente-todo-claro.pdf)).
- **Le pasa a mucha gente:** en un estudio de Tigo de 2021, el 92% de los encuestados dijo que los datos que comparte tienen un límite. El 23% sintió frustración al enterarse ([Portafolio](https://www.portafolio.co/negocios/empresas/el-66-de-usuarios-moviles-comparte-datos-al-menos-3-veces-por-semana-555620)).

## ¿Se puede quitar el límite de datos compartidos?

El límite lo pone tu plan, y solo cambia si cambias de plan. Lo que sí puedes cambiar es el número que le muestra al operador que los datos salen del computador, y eso es lo que hace esta guía.

## ¿Qué hago si se me acabaron los datos para compartir?

Mira en la app de tu operador cuánto te queda y cuándo se renueva. Si todavía tienes, el problema puede ser otro, como la señal. Si se acabaron, puedes esperar la renovación, comprar más o pasarte a un plan que deje compartir más.

## ¿Cómo sabe el operador que es el computador?

Por el TTL. Todo lo que envías por internet lleva ese número, y cada equipo que lo reenvía le resta 1.

Lo que sale del celular llega al operador con 64. Lo que sale del computador pasa primero por el celular, que le resta 1, y llega con otro número:

| De dónde sale | Número inicial | Número que ve el operador |
|---|---|---|
| Del celular | 64 | 64 |
| De Windows, sin el ajuste | 128 | 127: se nota |
| De Windows, con el ajuste | 65 | 64: igual que el celular |

Por eso el ajuste es poner **65** en Windows.

## ¿Esta guía es para ti?

Sí, si cumples las tres condiciones:

- Tu computador tiene Windows 10 o Windows 11.
- Lo conectas directo al celular, por cable o por zona Wi-Fi. Esa zona también se llama punto de acceso, *hotspot* o, en iPhone, «Compartir Internet».
- Tienes permiso de administrador, el mismo que se necesita para instalar programas. Si el computador es del trabajo, pregúntale primero a quien lo administra.

Si usas Linux, sigue la [guía completa](README.md#cómo-cambiar-el-ttl-en-linux-y-wsl2). Los Mac, las tabletas, los televisores y las consolas no están cubiertos.

## Antes de empezar

- **No te da más datos.** Lo que gastes se sigue descontando de tu plan.
- **No es una garantía.** El operador puede notar que compartes datos por [otras señales](README.md#qué-no-hace).
- **No cambia tu contrato.** Revisa las condiciones de tu plan y [qué dice la ley en Colombia](README.md#qué-dice-la-ley-en-colombia).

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

## ¿Qué está comprobado y qué no?

Se midió el 23 de diciembre de 2026 con Windows 11 y un iPhone, en la red de un operador colombiano. Un servicio de internet mostró el número con el que le llegaban los datos de cada uno:

| Equipo | Número más alto que llegó |
|---|---|
| iPhone | 47 |
| Windows, antes del ajuste | 110 |
| Windows, después del ajuste | 47: igual que el iPhone |

Son menores que los de la tabla anterior porque, después de tu operador, los datos pasan por más equipos y cada uno resta 1.

- **Comprobado:** con el ajuste, los datos de Windows llegan con el mismo número que los del iPhone.
- **Sin comprobar:** que el operador deje de descontar de tu cupo para compartir lo que gasta el computador. Depende de cada operador.

Para saberlo en tu caso, mira tu cupo en la app del operador, usa el computador un rato y vuelve a mirarlo.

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

## ¿Quién hizo esta guía?

**Jovanny Medina Cifuentes** es Analista de Sistemas y Desarrollador de Software en Cali, Colombia, y desarrolla software para empresas desde el año 2000. Como analista, primero entiende qué pasa y por qué; después lo resuelve y lo comprueba donde se usa. Programa con los datos del celular, compartidos al portátil, para notar la lentitud antes que sus clientes.

Más sobre su trabajo en [Jovanny.CO](https://www.jovanny.co).

---

Esto no es asesoría legal: ante una duda sobre tu plan, revisa sus términos y condiciones.

Licencia [CC BY 4.0](LICENSE): puedes compartir y adaptar esta guía dando crédito a [Jovanny Medina Cifuentes](#quién-hizo-esta-guía). Los datos para citarla están en [`CITATION.cff`](CITATION.cff).

[![Jovanny.CO: Si ping marca TTL=65, el ajuste queda guardado y siempre puedes volver](assets/brand/guia-facil-ttl-windows-jovanny-co-footer.png)](README.md)
