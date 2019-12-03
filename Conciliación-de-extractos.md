Haga click sobre el Extracto que desea conciliar.

![image](https://user-images.githubusercontent.com/58488533/70096095-3eeacc00-15f4-11ea-98be-05011160b75d.png)

La lista de Movimientos, muestra los datos de los movimientos cargados en el extracto, las columnas más importantes son:

![image](https://user-images.githubusercontent.com/58488533/70096202-84a79480-15f4-11ea-83f8-5e42371624f0.png)

**Referencia1**: Número de la referencia del recibo. Las referencias generalmente están constituídas por: Código del estudiante + Número de mes. Ejemplo: 364201, 3642 corresponde al código del estudiante, 01 corresponde al mes de matrículas (02 a febrero, 03 a marzo, ..., 11 a noviembre, 12 a ruta de febrero, 13 a ruta de marzo, ...)

**Total**: Valor pagado en el banco

**Estado del Movimiento**: Estado del movimiento cuando se realizó la carga en el sistema.

1. _Ok_: El recibo se cruzó automáticamente.
2. _SinRecibo_: Quiere decir que no se encontró un recibo con esa referencia y valor en el sistema
3. _Error_: Indica que se presentó un error al momento de cruzar el recibo
4. _Ignorado_: Si un movimiento no corresponde a pagos del sistema, se le debe poner manualmente este estado.

Para ver cuántos movimientos no cruzaron filtramos los movimientos cuyo Estado no es OK.

![image](https://user-images.githubusercontent.com/58488533/70096793-ecaaaa80-15f5-11ea-9499-68e0ca5be3ee.png)

### Ignorar movimientos

Vamos a revisar el movimiento referencia 3689 por $278.000 al parecer es un pago realizado con el código del estudiante, hacemos click en Buscar Matrículas

![image](https://user-images.githubusercontent.com/58488533/70096941-37c4bd80-15f6-11ea-8395-3b88f741cf92.png)

Buscamos el estudiante código 3689 y damos click en abrir la información de matrícula.

![image](https://user-images.githubusercontent.com/58488533/70097015-6773c580-15f6-11ea-88e4-d4baea306b25.png)

En la ficha de recibos apreciamos que ningún recibo tiene un valor de $278.000 debe pertenecer a una deuda del año anterior.

![image](https://user-images.githubusercontent.com/58488533/70097158-bae61380-15f6-11ea-8156-05d1ff6fea78.png)

Volver al Extracto, ubicamos el movimiento en la columna de estado lo cambiamos por Ignorado y en Observaciones dejamos una justificación del porqué lo estamos Ignorando, luego hacemos click en Guardar.

![image](https://user-images.githubusercontent.com/58488533/70097416-57a8b100-15f7-11ea-8747-71586da835e8.png)