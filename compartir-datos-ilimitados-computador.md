[![Jovanny.CO: Guía fácil en 4 pasos: ajusta Windows para usar los datos de tu celular](assets/brand/compartir-datos-ilimitados-computador-jovanny-co-header.png)](#paso-a-paso)

# ¿Tienes datos ilimitados, pero pocos para compartir con tu computador? Guía fácil para Windows

Por [Jovanny Medina Cifuentes](#quién-hizo-esta-guía), Analista de Sistemas y Desarrollador de Software · Cali, Colombia

Son las 11:59 de la noche. El trabajo está listo, le das a enviar y el computador se queda sin internet. Miras el celular y ahí todo funciona, porque tu plan es ilimitado. Lo que se acabó fueron los datos para compartir.

**La idea:** el celular y el computador les ponen un número distinto a los datos que envían. Aquí pones tu computador al mismo son del celular, para que los dos lleguen a la red con el mismo número. Son cuatro pasos de copiar y pegar, no se instala nada y se puede deshacer.

**Qué hace y qué no:** iguala ese número, que los técnicos llaman TTL. No te da más datos para compartir ni cambia tu plan: úsalo dentro de lo que tu plan permite.

## ¿Esta guía es para ti?

Sí, si cumples las tres condiciones:

- Tu computador tiene Windows 10 o Windows 11.
- Lo conectas directo al celular, por cable o por zona Wi-Fi. Esa zona también se llama punto de acceso, *hotspot* o, en iPhone, «Compartir Internet».
- Puedes instalar programas en él. Si es prestado, del colegio o del trabajo, pídele permiso a quien lo administra.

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

### ¿Por qué mi plan ilimitado tiene pocos datos para compartir?

Porque muchos planes tienen dos cuentas: los datos que usas en el celular y los que compartes con otros equipos. «Ilimitado» suele referirse solo a la primera.

### ¿Qué hago si se me acabaron los datos para compartir?

Mira en la app de tu operador qué día se renuevan y si puedes comprar más. Para una entrega urgente, envíala desde el celular o usa otra red.

### ¿Se puede quitar el límite de datos compartidos?

El límite hace parte de tu plan, y esta guía no lo quita. Si necesitas más, pregunta por un plan que comparta más.

### ¿Por qué el número es 65?

El celular usa 64 y le resta 1 a todo lo que pasa por él. Si el computador usa 65, sus datos salen del celular con 64, igual que los del celular.

### ¿Tengo que repetirlo cada vez?

No. Windows lo guarda, también después de reiniciar. Si tienes dudas, repite el paso 4.

### ¿Afecta el internet de mi casa?

No deberías notar ninguna diferencia. Es casi el mismo número que traen de fábrica los celulares.

### ¿Tengo que cambiar algo en el celular?

No. El cambio se hace solo en el computador. Si conectas varios, se hace en cada uno.

## ¿Quién hizo esta guía?

**Jovanny Medina Cifuentes** es Analista de Sistemas y Desarrollador de Software en Cali, Colombia, y desarrolla software para empresas desde el año 2000. Como analista, primero entiende qué pasa y por qué; después lo resuelve y lo explica fácil. Programa con los datos del celular, compartidos al portátil, para notar la lentitud antes que sus clientes.

Más sobre su trabajo en [Jovanny.CO](https://www.jovanny.co). La explicación técnica, con Linux y otros casos, está en la [guía del TTL](README.md).

---

Licencia [CC BY 4.0](LICENSE): puedes compartir y adaptar esta guía dando crédito a [Jovanny Medina Cifuentes](#quién-hizo-esta-guía). Los datos para citarla están en [`CITATION.cff`](CITATION.cff).

[![Jovanny.CO: Si ping marca TTL=65, el ajuste queda guardado y siempre puedes volver](assets/brand/compartir-datos-ilimitados-computador-jovanny-co-footer.png)](README.md)
