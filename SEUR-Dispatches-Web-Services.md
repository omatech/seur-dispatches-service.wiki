# SEUR Dispatches Web Services

This package implements web service dispatch calls corresponding to **version 1.21** of SEUR web service.

## Available calls

### consultaListadoExpedicionesStr

Request inputs:

    * Tipo de expedición ("in0"): valor alfanumérico obligatorio (máx. 1 carácter). Los valores permitidos serán:
        ◦ ‘L’: llegadas
        ◦ ‘S’: salidas

    * Número de expedición ("in1"): valor alfanumérico (máx. 30 caracteres)

    * Número de seguimiento ("in2"): valor numérico (máx. 15 dígitos)

    * Número de referencia ("in3"): valor alfanumérico (máx. 50 caracteres)

    * CCC ("in4"): debe ser un valor o un conjunto de valores permitidos para el usuario que realiza la consulta. Cada CCC será con formato alfanumérico (máx. 10 caracteres). Si no se especifica la búsqueda se realizará por todos los CCC’s que el usuario tenga asignado. El formato de la cadena de CCCs será ‘<CCC1>’,’<CCC2>’,…

    * Fecha desde ("in5"): fecha obligatoria (formato de la fecha dd-mm-yyyy)

    * Fecha hasta ("in6"): fecha obligatoria (formato de la fecha dd-mm-yyyy)

    * Situación ("in7"): valor alfanumérico obligatorio (máx. 1 carácter). Los valores permitidos serán:
        ◦ Vacío: todas las situaciones
        ◦ Resto: Se deben solicitar los datos de situaciones al Sistema Maestro de SEUR

    * Nombre (Remitente/Destinatario) ("in8"): valor alfanumérico (máx. 50 caracteres)
 
    * Población (Origen/Destino) ("in9"): valor alfanumérico (máx. 25 caracteres)

    * ECB ("in10"): valor alfanumérico (máx. 50 caracteres)

    * Servicio cambio("in11"): valor numérico obligatorio, admitirá los siguientes valores:
        ◦ 1: seleccionado
        ◦ 0: no seleccionado

    * Usuario ("in12"): valor alfanumérico obligatorio (min. 4 caracteres - máx. 25 caracteres)

    * Password ("in13"): valor alfanumérico obligatorio (min. 6 caracteres - máx. 12 caracteres)

    * Publica ("in14"): valor alfanumérico obligatorio (minimo 1 – máx. 1 caracteres)
        ◦ S: Consulta de forma pública.
        ◦ N: Consulta de forma privada.


### consultaDetalleExpedicionesStr

Request inputs:

    * Tipo de expedición ("in0"): valor alfanumérico obligatorio (máx. 1 carácter). Los valores permitidos serán:
        ◦ ‘L’: llegadas
        ◦ ‘S’: salidas

    * Identificador de Expedición en los Sistemas SEUR  ("in1"): valor alfanumérico 

    * Usuario ("in2"): valor alfanumérico obligatorio (min. 4 caracteres - máx. 25 caracteres)

    * Password ("in3"): valor alfanumérico obligatorio (min. 6 caracteres - máx. 12 caracteres)