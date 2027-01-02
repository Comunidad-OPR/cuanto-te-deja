<picture><source media="(max-width: 600px)" srcset="arte/cuanto-te-deja-portada-cel.webp"><img src="arte/cuanto-te-deja-portada.webp" width="100%" alt="Cuánto te deja, skill gratis de OPR. Un producto de 100 que cuesta 60 deja 40. Con 20 por ciento de descuento deja 20, así que hay que vender el doble."></picture>

<p align="center">
  <a href="#instálala-en-claude"><img src="arte/boton-descargar-azul.webp" height="52" alt="Instalar en Claude"></a>
  <a href="#úsala-en-chatgpt"><img src="arte/boton-copiar.webp" height="52" alt="Usar en ChatGPT"></a>
</p>

<p align="center">Gratis. No necesitas cuenta de GitHub ni saber programar.</p>
<p align="center"><sub>Proyecto independiente de OPR Solutions. No está afiliado a Anthropic ni a OpenAI, ni respaldado por ellos.</sub></p>

**Seis cuentas que casi siempre se hacen a ojo: descuentos, clientes con entregas, qué hacer primero, cuánto preparar, proveedores y anuncios.**

Vender más y ganar más no son lo mismo. Un descuento, un cliente grande que pide entregas todos los días o un proveedor barato con flete aparte pueden dejarte menos de lo que parece, y eso no se ve hasta que haces la cuenta completa.

<picture><source media="(max-width: 600px)" srcset="arte/cuanto-te-deja-que-hace-cel.webp"><img src="arte/cuanto-te-deja-que-hace.webp" width="100%" alt="El hotel compra 20,000 al mes y deja 400. La fonda compra 8,000 y deja 1,700."></picture>

## Instálala en Claude

<picture><source media="(max-width: 600px)" srcset="arte/cuanto-te-deja-instala-cel.webp"><img src="arte/cuanto-te-deja-instala.webp" width="100%" alt="Tres pasos: descarga el ZIP, prende Code execution and file creation y súbela en Plugins, Add, Upload plugin."></picture>

1. [Descarga el ZIP](https://github.com/Comunidad-OPR/cuanto-te-deja/releases/latest/download/cuanto-te-deja.zip) y no lo descomprimas.
2. Entra a [claude.ai](https://claude.ai) desde tu computadora. En **Settings > Capabilities**, prende **Code execution and file creation** (en algunas cuentas se llama **Create and edit files**).
3. Abre **Plugins > Add > Upload plugin** y sube el ZIP. Si tu menú dice **Customize**, entra a **Skills**, toca **+**, **Create skill** y **Upload a skill**.

Luego abre un chat y cuéntale tu caso con números:

```
Usa la skill cuanto-te-deja. Vendo a 100 algo que me cuesta 60 y quiero dar 20 por ciento de descuento. Vendo 50 al mes.
```

Puedes escribir los números o subir tu tabla. ¿Quieres probar la de clientes? Usa [esta lista inventada](ejemplos/clientes-con-entregas.csv).

## Úsala en ChatGPT

Ahí no se instala. [Descarga el ZIP](https://github.com/Comunidad-OPR/cuanto-te-deja/releases/latest/download/cuanto-te-deja.zip), súbelo a un chat nuevo y escribe:

```
Abre este ZIP, lee SKILL.md y sigue sus instrucciones. Vendo a 100 algo que me cuesta 60 y quiero dar 20 por ciento de descuento. Vendo 50 al mes.
```

La probamos así en el plan Go el 26 de diciembre de 2026 y dio el mismo resultado que en Claude.

## Qué te entrega

La respuesta en una frase, la cuenta para que la revises y qué haría con eso. Con la lista de ejemplo:

| Cliente | Te compra al mes | Te cuesta entregarle | Te deja |
|---|---|---|---|
| Fonda Lety | $8,000 | $700 | **$1,700** |
| Cafetería Norte | $11,000 | $1,800 | $1,280 |
| Hotel del Centro | $20,000 | $5,600 | **$400** |

El que más compra es el que menos deja, porque pide 16 entregas.

Y en la de cuánto preparar, a la fonda que le piden 50 en promedio le dice que haga **44**: gana 20 con la que vende y pierde 60 con la que tira, así que haciendo 44 le quedan $827 al día, y haciendo 50 le quedarían $773. También te da el margen en el que casi da lo mismo, para que redondees con tu experiencia. Es la cuenta de [estos datos inventados](ejemplos/lo-que-te-pidieron.csv), con costo de $60 y precio de $80, para que la pruebes tú.

## Las seis cuentas

<picture><source media="(max-width: 600px)" srcset="arte/cuanto-te-deja-decide-cel.webp"><img src="arte/cuanto-te-deja-decide.webp" width="100%" alt="Seis cuentas: descuentos, anuncios, clientes, proveedores, qué hacer primero y cuánto preparar."></picture>

- **Descuento:** cuánto te queda por pieza y cuántas veces más tendrías que vender para ganar lo mismo.
- **Clientes:** lo que compran, menos la mercancía y las entregas.
- **Qué hacer primero:** lo que deja cada **hora** de lo que se te llena, no cada pieza.
- **Cuánto preparar:** prueba cada cantidad contra los días que le diste y se queda con la que deja más dinero. No usa el promedio.
- **Proveedores:** lo que pagas completo, con flete y mínimo, entre las piezas que necesitas.
- **Anuncio:** lo que gastaste entre los que sí pagaron, y en cuántas compras lo recuperas.

La cuenta la hace un programa incluido en la skill, así que con los mismos datos sale igual. [Aquí están las pruebas](https://github.com/Comunidad-OPR/herramientas/blob/HEAD/pruebas/test_cuentas.py), con archivos inventados de los que ya sabíamos la respuesta.

## Más formas de pedírsela

<details>
<summary><b>¿Qué cliente me deja?</b></summary>

```
Usa cuanto-te-deja con esta lista de clientes, lo que me compran y las entregas que les hago.
```
</details>

<details>
<summary><b>¿Qué hago primero?</b></summary>

```
Usa cuanto-te-deja. Tengo 8 horas de horno. El pastel deja 120 y ocupa una hora, las galletas dejan 70 y ocupan 20 minutos.
```
</details>

<details>
<summary><b>¿Cuánto preparo?</b></summary>

```
Usa cuanto-te-deja. Los últimos ocho sábados me pidieron 52, 47, 61, 40, 55, 44, 58 y 43 comidas. Me cuesta 60 y la doy en 80.
```
</details>

<details>
<summary><b>¿Con qué proveedor?</b></summary>

```
Usa cuanto-te-deja. Necesito 200. Uno me da a 10 con envío, otro a 9 con mínimo de 500 y flete de 700.
```
</details>

<details>
<summary><b>¿Sirvió el anuncio?</b></summary>

```
Usa cuanto-te-deja. Gasté 3,000, llegaron 12 clientes y cada uno me deja 100.
```
</details>

## Qué no hace

- **No te dice si vas a vender más con el descuento.** Te dice cuánto más tendrías que vender.
- **No descuenta renta, sueldos ni impuestos.** Es lo que te deja cada venta antes de eso.
- **No sabe si va a llover o si hay partido.** Si ese día es distinto, ajusta tú cuánto preparar.
- **No decide por ti con quién quedarte.** Un cliente que deja poco puede dejar más si juntas sus entregas.

No la hemos probado en una cuenta gratis de Claude. Usa lo que Claude dice que viene en ese plan.

## Sigue con estas

- [Pide a tiempo](https://github.com/Comunidad-OPR/pide-a-tiempo), para saber qué pedir y qué mercancía ya no se vende.
- [Antes de firmar](https://github.com/Comunidad-OPR/antes-de-firmar), para revisar lo que te cobra tu proveedor.
- [El plugin Números](https://github.com/Comunidad-OPR/numeros), con 4 skills y 2 agentes en una sola descarga.

¿Quieres que GitHub te avise cuando la mejoremos? Con tu cuenta, arriba a la derecha toca **Watch > Custom > Releases**. Y si te sirvió, déjale una **estrella**.

---

<p align="center">Hecho por <a href="https://oprsolutions.mx">OPR Solutions</a> para su comunidad · <a href="https://instagram.com/soyoswaldoopr">@soyoswaldoopr</a><br>Tecnología clara para crecer.</p>
